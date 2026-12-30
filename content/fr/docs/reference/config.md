---
title: "Référence de configuration YAML"
weight: 95
description: "Référence champ par champ du fichier de configuration YAML de bouine : listen, storage, cluster, routes, upstream pools, métriques, admin, tracing, cloudflare, fastly, expérimental."
---

## Référence des champs

### `listen`

| Champ | Par défaut | Description |
|------|---------|-------------|
| `http` | `":8080"` | Adresse du listener HTTP/1.1 |
| `https` | — | Adresse du listener HTTPS (H1) |
| `admin` | `":9000"` | Adresse du serveur d'administration |
| `max_connections` | `0` | Nombre maximal de connexions data-plane simultanées (0 = défaut intégré **65536 depuis v0.6.0**, précédemment 4096 ; 0 désactive le plafond). Protège contre l'épuisement des FD. Les connexions keep-alive inactives occupent aussi un slot : dimensionnez pour toute la population cliente qu'un seul front CDN produit, pas seulement le pic de concurrence ; chaque connexion acceptée épingle ~32 KiB, donc 65536 connexions épinglent au plus ~2 GiB — réduisez sur les petits pods. Les connexions au-delà de la limite reçoivent un `503 + Connection: close` instantané à l'accept, compté exactement par `bouine_conn_rejections_total` (le log warn est limité à une ligne par 10 s par listener). |
| `idle_timeout` | `120s` | Timeout keep-alive des connexions data-plane inactives. Avec un proxy amont (upstream) en face, gardez son timeout keep-alive inactif **en dessous** de cette valeur pour que le proxy ferme les connexions inactives en premier. |
| `tcp_quickack` | `true` (Linux) | Active TCP_QUICKACK sur les connexions acceptées pour réduire la latence (no-op sur les autres plateformes) |
| `tcp_fast_open` | `false` | Active le TCP Fast Open côté serveur sur les listeners data-plane (Linux uniquement, no-op ailleurs). **Défaut passé de activé à désactivé en v0.5.29** — les déploiements qui comptaient sur l'ancien défaut doivent le mettre à `true` explicitement. Avec un cookie TFO mis en cache par le noyau, les octets de requête partent dans le SYN du client : un RTT économisé sur chaque nouvelle connexion. |
| `read_timeout` | `30s` | Durée maximale de lecture de l'en-tête et du corps d'une requête (depuis v0.5.9). C'est la défense anti-slowloris — ce n'est **pas** un deadline de bout en bout (les fetch origin sont bornés par `fetch_timeout`). À augmenter pour des clients mobiles lents ou de gros uploads. Doit rester sous le filet de sécurité de 5 minutes du data-plane. |

### `storage`

| Champ | Par défaut | Description |
|------|---------|-------------|
| `hot_max_bytes` | `1GiB` | Taille maximale du tier hot en RAM |
| `warm_dir` | — | Répertoire du tier warm (mmap) |
| `warm_max_bytes` | — | Taille maximale du tier warm sur disque |

### `upstream_pools[]`

| Champ | Description |
|------|-------------|
| `name` | Nom du pool, référencé par `routes[].pool` |
| `targets[]` | Liste des adresses des serveurs d'origine |
| `health.active` | Health check actif (path, interval, timeout, unhealthy_threshold) |
| `health.passive` | Health check passif (consecutive_5xx, eject_for) |

### `routes[]`

| Champ | Description |
|------|-------------|
| `name` | Label lisible utilisé dans le label Prometheus `route` et le dashboard. Par défaut : hôte + prédicat de chemin. **Depuis v0.7.0 l'identité effective de la route (name explicite, sinon nom dérivé + prédicat de match complet) doit être unique dans la config** — les noms dérivés en collision, auparavant fusionnés silencieusement en un seul label `route`, échouent désormais à la validation (#951) |
| `match.path_prefix` | Correspondance par préfixe de chemin |
| `match.host` | Correspondance par hôte (vide = tous). Depuis v0.5.27 un `*.` initial effectue une correspondance par suffixe ancrée sur la frontière de label : `*.staging.example.com` couvre tout l'arbre de sous-domaines, jamais l'hôte nu |
| `match.path` | Motif RE2 ancré appliqué au chemin de requête, query exclue, ex. `^/[a-z]{2}-[a-z]{2}/l/campaign-.*$` (depuis v0.5.27). Mutuellement exclusif avec `path_prefix` ; motifs non ancrés, regex invalides, > 512 B et octets de contrôle rejetés ; compilés une seule fois au démarrage. Une route ultérieure entièrement couverte par une route antérieure (hôte, chemin, méthodes) est du dead config : rapportée en Error au boot, le boot continue |
| `match.methods` | Correspondance par méthodes HTTP |
| `pool` | Nom du upstream pool |
| `cache.ttl_default` | TTL par défaut si l'origine n'envoie pas d'en-têtes de fraîcheur |
| `cache.ttl_override` | Override le TTL interne de bouine. Depuis v0.5.29 l'override ne s'applique qu'aux réponses de succès et de redirection (statut < 400) — les réponses d'erreur stockables suivent l'échelle de TTL du negative caching (fraîcheur explicite de l'origine > `negative_ttl` > heuristique > `ttl_default`) au lieu d'être épinglées fraîches pour toute la durée de l'override |
| `cache.stale_while_revalidate` | Durée pendant laquelle le contenu périmé est servi pendant la revalidation |
| `cache.stale_if_error` | Durée pendant laquelle le contenu périmé est servi en cas d'erreur d'origine |
| `cache.stayin_alive` | Servir le contenu périmé indéfiniment si l'origine est down (voir [Stayin Alive](/docs/configuration/cache-policy/#stayin-alive)). **Depuis v0.7.0, un avertissement de validation non fatal est émis quand le pool d'origine d'une route `stayin_alive` n'a ni `health.passive.consecutive_5xx` ni health check actif** (#933) — sans signal d'éjection, la porte de grâce du reaper ne peut jamais s'enclencher ; l'avertissement est aussi levé par l'insight dashboard `cache-stayinalive-no-health-signal` |
| `cache.compression` | Compression edge opt-in sur le chemin de remplissage (depuis v0.7.0, ADR-0075) : `enabled`, `encodings` (`br`/`zstd`/`gzip`), `content_types` (obligatoire si enabled), `min_size` (défaut 1024), `max_size` (défaut et plafond dur 1 MiB). Les remplissages compressés sont estampillés `Vary: Accept-Encoding` ; `compression.enabled` + `key.verbatim_encoding: true` est rejeté. Voir [Compression sur le chemin de remplissage](/docs/configuration/cache-policy/#compression-sur-le-chemin-de-remplissage-depuis-v0-7-0) |
| `cache.negative_ttl` | TTL pour les réponses d'erreur cachables. Depuis v0.5.22 accepte aussi une map par statut — `negative_ttl: {404: 1m, 5xx: 10s, 410: 0}` (codes exacts 400–599, classes `4xx`/`5xx`, un code exact prime sur sa classe, `0` désactive ce statut) — qui prime sur `ttl_default`/fraîcheur heuristique pour les statuts couverts. Voir [Mise en cache négative](/docs/configuration/cache-policy/#negative-caching). |
| `cache.jitter_percent` | Pourcentage aléatoire appliqué au TTL |
| `cache.enabled` | Active ou désactive le cache pour cette route (par défaut: true). **Depuis v0.7.0, aussi honoré sur les routes proxées (pool)** (ADR-0074) : la route devient un reverse proxy pur — chaque requête à méthode sûre prend le chemin BYPASS (ni lookup, ni stockage, ni RPC peer, ni partage de fetch), répond `X-Cache: BYPASS`, applique quand même les policies de la route, et transfère les en-têtes de fraîcheur de l'origine tels quels. Les réglages de stockage sur une route désactivée sont rejetés comme config morte à la validation |
| `cache.bypass_on_cookie` | Si `true`, toute requête portant un en-tête `Cookie` non vide ne touche jamais le cache sur cette route : ni lookup, ni stockage, ni partage de fetch en cours — elle est proxiée vers l'origine (`X-Cache: BYPASS`). L'équivalent Varnish `return (pass)` pour `req.http.Cookie` ; conçu pour les routes SSR personnalisées (depuis v0.5.26). Voir [Cookie bypass](/docs/configuration/cache-policy/#cookie-bypass-since-v0526). |
| `cache.bypass_on_cookie_names` | Noms de cookies qui contournent entièrement le cache pour une requête qui en porte l'un d'eux — même contrat que `bypass_on_cookie`, limité aux noms listés (depuis v0.5.27). Les requêtes ne portant que des cookies non listés participent au cache selon RFC 9111. Correspondance insensible à la casse sur le token de nom, dans chaque position et sur chaque ligne `Cookie` répétée. Plafond 16 noms ; mutuellement exclusif avec `bypass_on_cookie`. Voir [Cookie-name bypass](/docs/configuration/cache-policy/#cookie-name-bypass-since-v0527). |
| `cache.bypass_on_user_agent` | Motifs glob `*` d'User-Agent qui contournent entièrement le cache (depuis v0.5.27) : la requête est proxiée vers l'origine avec `X-Cache: BYPASS`. Correspondance insensible à la casse sur la chaîne UA complète ; `*` est le seul joker ; un motif exact correspond à la chaîne entière (`*Bot*` pour une sous-chaîne). Plafond 16 entrées / 256 o. À déclarer une fois via `route_defaults.cache.bypass_on_user_agent`. Voir [User-Agent bypass](/docs/configuration/cache-policy/#user-agent-bypass-since-v0527). |
| `cache.key.cookie_presence` | Noms de cookies dont la **présence** (jamais la valeur) ajoute un bit de clé chacun à la clé de variante Vary (depuis v0.5.27) — pour les origines qui rendent un contenu différent selon l'existence d'un cookie de consentement. Plafond 16 noms (jusqu'à 2^N combinaisons) ; mutuellement exclusif avec les deux boutons de bypass ; identique sur tous les nœuds du cluster. Voir [Cookie presence keying](/docs/configuration/cache-policy/#cookie-presence-keying-since-v0527). |
| `cache.max_fetch_concurrency` | — (supprimé en v0.9.0) : le contrôle d'admission des fetchs origin est désormais un sémaphore au niveau du pool, dimensionné par `connect.max_concurrent_fetches` (défaut 256). Les configs définissant `cache.max_fetch_concurrency` échouent au parsing strict — supprimez la clé |
| `cache.max_variants` | Plafond de variantes Vary distinctes stockées par clé primaire pour cette route (défaut intégré 1024, depuis v0.5.25 ; négatif rejeté, le plafond ne peut pas être désactivé ; `vary_cap_hits_total` s'incrémente quand il est atteint) |
| `cache.fetch_timeout` | Timeout origin par route (en-tête + corps). Sans valeur explicite, la route hérite de `connect.response_header_timeout` du pool (défaut 30s) ; avec une valeur, elle est appliquée telle quelle — une route peut dépasser le réglage du pool (sémantique depuis v0.5.11) ; les fetchs sans slot (refresh/revalidation en arrière-plan depuis v0.7.6) démarrent le chrono au début du fetch |
| `cache.fetch_wait_timeout` | Durée d'attente d'un slot de fetch (borné par `connect.max_concurrent_fetches` au niveau pool depuis v0.9.0) avant shedding (défaut 100ms, max 1s) : objet périmé servi si disponible, sinon 503 + `Retry-After: 1`. Seuls les fetchs de remplissage foreground font la queue ici |
| `request.forwarded` | Injection d'en-têtes d'identité client sur les fetchs vers l'origine (depuis v0.5.27) : `X-Forwarded-For` (ajoute l'adresse du peer immédiat de bouine, jamais de réécriture), `X-Forwarded-Proto` (le schéma reçu), `X-Forwarded-Host` (le Host reçu) et `Via: 1.1 bouine` (RFC 9110 §7.6.3). Quatre formes YAML : `standard` (les quatre en-têtes), une liste de tokens (`[client_ip, proto]`), l'opt-out (`false`/`none`), ou le mapping complet avec `max_append` (défaut 5, plage 1–64). Jamais sur le chemin de hit, jamais dans la clé de cache. Exige un pool ; mutuellement exclusif avec les `header_set` visant les mêmes en-têtes. À déclarer une fois via `route_defaults.request.forwarded`. Voir la section « En-têtes forwarded » ci-dessous |

### `route_defaults`

Déclare une fois des blocs par route au lieu de les répéter sur chaque route (depuis v0.5.27). Fusionnés dans chaque route avant validation ; seuls les blocs ayant des sémantiques de fusion définies sont acceptés — tout autre champ est rejeté au décodage.

```yaml
route_defaults:
  request:
    forwarded: standard        # hérité par toute route qui n'opte pas out
  cache:
    bypass_on_user_agent: ["*ShoppingFeedBot*"]
```

- **`request.forwarded`** : une route sans bloc `forwarded` hérite du défaut en entier ; un preset ou une liste de tokens **remplace** les drapeaux du défaut (seul `max_append` retombe dessus) ; la forme mapping fait un **OU** champ par champ ; `false`/`none` désactive pour la route. Les routes statiques ignorent le défaut hérité.
- **`cache.bypass_on_user_agent`** : chaque route sans liste propre hérite du défaut en entier ; la liste propre d'une route la **remplace** (jamais une union) ; une liste vide explicite (`[]`) désactive pour la route ; les routes statiques n'héritent de rien.
- **`cache.stayin_alive`** (depuis v0.7.0, #934) : les routes qui ne définissent pas `stayin_alive` héritent du défaut ; une clé présente (true ou false) gagne toujours. Les routes désactivées (`cache.enabled: false`) sont ignorées par les fusions `bypass_on_user_agent` / `key.cookie_values`.

### `cluster`

| Champ | Description |
|------|-------------|
| `enabled` | Active le clustering |
| `mode` | `strong` ou `eventual` |
| `join[]` | Liste des adresses seed pour le gossip |
| `peer_max_idle_conn_duration` | Durée de vie des connexions peer inactives (défaut 120s). Doit rester **en dessous** de `admin.idle_timeout` (défaut 300s) — la validation de config rejette toute combinaison explicite qui viole cet ordre |
| `peer_fetch_concurrency` | RPC peer-fetch/put simultanés par nœud (plage 1–128, depuis v0.5.11 ; **défaut relevé à 64 en v0.6.0** — après 16 depuis v0.5.29 et 4 avant — car un pool trop petit fait attendre les peer hits derrière des fetchs en cours et ajoute de la latence de queue en mode strong). En mode strong la plupart des hits sont des peer hits : à augmenter avec `peer_max_conns_per_host` sous charge. Les deux RPC transportent un objet encodé borné par le plafond wire du cluster (64 MiB) : `/v1/peer/put` échappe à `admin.max_body_bytes`, et un objet trop gros pour le wire est ignoré avant l'envoi et compté dans `bouine_peer_put_oversize_total` (depuis v0.7.6) |
| `peer_tcp_fast_open` | Active le TCP Fast Open sortant (`TCP_FASTOPEN_CONNECT`) sur les dials peer — peer fetch/put et broadcast d'invalidation (depuis v0.5.29, défaut désactivé). Opt-in, Linux 4.11+ uniquement ; les dials bouine↔bouine utilisent TFO de bout en bout quand le côté répondant active aussi `listen.tcp_fast_open`. Advisory : un dial n'échoue jamais à cause de lui |
| `ban_ttl` | Durée de rétention des bans d'invalidation avant élagage par le reaper (défaut 24h, ≥ 1s si défini, depuis v0.5.20 ; **modifiable à chaud depuis v0.6.0** via `bouine config set cluster.ban_ttl 45m`) |
| `tls` | Configuration mTLS pour la communication entre peers |

### `tls`

| Champ | Description |
|------|-------------|
| `certs[]` | Liste des certificats (cert_file + key_file) |
| `min_version` | Version TLS minimale (par défaut: 1.2) |

### `cloudflare`

| Champ | Description |
|------|-------------|
| `zone_id` | ID de zone Cloudflare |
| `api_token` | Jeton API Cloudflare (permission Cache Purge) |
| `async` | Mode asynchrone (par défaut: true) |
| `propagate` | Quelles opérations propager (purge, ban, refresh) |

### `fastly` (depuis v0.9.0)

Propagation CDN Fastly. Voir [Propagation CDN](/docs/operations/cloudflare/) pour les endpoints unifiés `/v1/cdn/status` et `/v1/cdn/propagate`.

| Champ | Description |
|------|-------------|
| `service_id` | ID de service Fastly (non secret) |
| `api_token` | Jeton API Fastly avec permissions de purge. Préférez la variable d'env `FASTLY_API_TOKEN` |
| `async` | Mode asynchrone (par défaut: true) |
| `timeout` | Timeout par appel API Fastly (défaut: 10s) |
| `batch.max_pending` | Max items retenus dans un batch (défaut 10000) ; au-delà, refusés et comptés `batch_full` |
| `propagate.purge` | Propager `POST /v1/purge` vers Fastly |
| `propagate.ban` | Propager les bans par surrogate-key vers Fastly (soft purge). Les bans par path/host n'ont pas d'équivalent Fastly |
| `propagate.refresh` | Propager `POST /v1/refresh` vers Fastly (soft purge) |
| `propagate.writes` | Opt-in : propager les écritures data-plane (POST/PUT/DELETE invalidants) vers Fastly |

### `tracing`

| Champ | Description |
|------|-------------|
| `endpoint` | Point de terminaison OTLP (format `host:port`, pas URL) |
| `service_name` | Nom du service pour les traces (par défaut: "bouine") |
| `sampling_rate` | Taux d'échantillonnage (0.0 à 1.0) |

### `metrics`

| Champ | Description |
|------|-------------|
| `traffic_classes` | Jusqu'à 8 populations de trafic nommées, appariées par motifs d'hôte (depuis v0.5.27). Ajoute un label `traffic_class` toujours présent sur `bouine_requests_total`, `bouine_request_duration_seconds` et `bouine_response_bytes_total`, plus un attribut `traffic_class` dans les logs d'accès. Chaque classe : un nom unique en minuscules (`unclassified` est réservé — le fallback) et jusqu'à 64 motifs d'hôte (hôte exact, `*.` initial ou `.*`/`*` final). L'ordre de déclaration est la précédence (premier match gagnant) ; une classe ultérieure entièrement masquée par une classe antérieure est rapportée en Error au boot, le boot continue. Voir [Supervision → traffic classes](/docs/operations/monitoring/#traffic-classes) |

```yaml
metrics:
  traffic_classes:
    - name: checkout
      hosts: ["checkout.example.com"]
    - name: marketing
      hosts: ["*.example.com"]   # correspondance par suffixe sur la frontière de label
```

### `admin`

| Champ | Description |
|------|-------------|
| `token` | Jeton bearer pour l'authentification de l'API d'administration |
| `max_body_bytes` | Plafond de corps de requête des endpoints `POST` de l'admin (défaut 1MiB). Le RPC write-to-owner (`/v1/peer/put`) en est **exempté** (depuis v0.7.6) : il transporte un objet encodé complet et est borné par le plafond wire du cluster (64 MiB), sinon un objet de plus de 1 MiB récupéré depuis l'origine par un non-owner n'était jamais livré à son owner. Les handlers peer d'invalidation gardent leurs propres limites. |
| `idle_timeout` | Timeout keep-alive des connexions du serveur d'admin (défaut 300s), y compris les RPC peer du cluster (`/v1/peer/*`). Gardez `cluster.peer_max_idle_conn_duration` en dessous de cette valeur. |

## En-têtes forwarded

`routes[].request.forwarded` (depuis v0.5.27) injecte des en-têtes
d'identité client sur les requêtes **vers l'origine uniquement** — miss,
proxy invalidant (POST/PUT/DELETE), bypass, revalidation, streaming/SSE
et fetchs en arrière-plan. Le chemin de hit n'est pas touché, et ces
en-têtes n'entrent jamais dans la clé de cache ni dans les en-têtes de
requête stockés.

| En-tête | Token | Comportement |
|---|---|---|
| `X-Forwarded-For` | `client_ip` | Ajoute l'adresse du peer immédiat de bouine (l'edge) à la chaîne portée — les entrées existantes ne sont jamais réécrites |
| `X-Forwarded-Proto` | `proto` | **Fixé** au schéma sur lequel bouine a reçu la requête — pas celui utilisé vers l'origine |
| `X-Forwarded-Host` | `host` | **Fixé** au Host reçu par bouine ; indique à une origine multi-hôtes quel nom a été demandé — à apparier avec `connect.preserve_host` |
| `Via` | `via` | Ajoute `1.1 bouine` selon RFC 9110 §7.6.3 |

Quatre formes YAML :

```yaml
request:
  forwarded: standard           # les quatre en-têtes, une ligne
  forwarded: [client_ip, proto]  # exactement ces en-têtes
  forwarded: false              # opt-out explicite (tue un route_default)
  forwarded:                    # mapping complet, champ par champ
    client_ip: true
    proto: true
    max_append: 10              # plafond de chaîne, défaut 5 (plage 1–64)
```

Les chaînes XFF et `Via` sont plafonnées à `max_append` entrées (les plus
récentes — les plus à droite — sont conservées) et au budget de 8 KiB par
en-tête. Les fetchs en arrière-plan (revalidation SWR, refresh-before-expiry,
recharge après shed) injectent proto/host/`Via` mais n'ajoutent jamais
`X-Forwarded-For` — il n'y a pas de peer vivant, et rejouer l'adresse du
demandeur original attribuerait l'identité d'un utilisateur à un refresh
anonyme. `forwarded` exige un pool (rejeté sur les routes statiques).

## TCP Fast Open

bouine prend en charge TCP Fast Open sur trois surfaces, toutes
**désactivées par défaut depuis v0.5.29** (précédemment, un
`listen.tcp_fast_open` non défini signifiait « activé sur Linux ») :

| Surface | Clé | Direction |
|---|---|---|
| Listeners data-plane | `listen.tcp_fast_open` | TFO côté serveur sur les accepts |
| Dials origine | `upstream_pools[].connect.tcp_fast_open` | `TCP_FASTOPEN_CONNECT` côté client, par pool |
| Dials peer | `cluster.peer_tcp_fast_open` | `TCP_FASTOPEN_CONNECT` sur peer fetch/put et broadcast d'invalidation |

Avec un cookie TFO mis en cache par le noyau, les premiers octets de
requête partent dans le paquet SYN — un RTT complet économisé sur chaque
nouvelle connexion. L'option est advisory : des peers ou origines sans TFO
côté serveur n'émettent jamais de cookie et le dial retombe silencieusement
sur le handshake habituel, donc il n'y a aucun coût à l'activer. Linux
uniquement (4.11+ côté client ; no-op ailleurs) ; le noyau est sondé une
fois au démarrage. Les dials bouine↔bouine utilisent TFO de bout en bout
quand les deux côtés l'activent — `cluster.peer_tcp_fast_open` côté
appelant, `listen.tcp_fast_open` côté répondant — et les noyaux des peers
doivent avoir `net.ipv4.tcp_fastopen` avec le bit serveur.

> **Note de mise à jour (v0.5.29) :** les déploiements qui comptaient sur
> l'ancien défaut côté listener doivent définir `listen.tcp_fast_open: true`
> explicitement après la mise à niveau.

## Configuration à chaud

Depuis v0.6.0, deux surfaces d'exécution existent en complément du redémarrage :

- **Boutons de configuration à chaud** (`bouine config get/set/diff`, `GET|POST /v1/config/hot`) : modifient des champs réellement appliquables à chaud sur un démon en cours d'exécution. Boutons actuels : `cluster.ban_ttl`, `url_ring_sample_rate`, et par pool `pool:<name>.health.passive.consecutive_5xx` / `pool:<name>.health.passive.eject_for`. Les overrides runtime sont éphémères (perdus au redémarrage, dérive visible via `bouine config diff`) et `bouine config set` se propage à tous les peers vivants en mode strong (`POST /v1/peer/config/hot`).
- **`bouine config reload` / `POST /v1/config/reload`** (expérimental, derrière `experimental.config_reload`) : ré-applique un fichier de config à un démon en cours, applique le sous-ensemble à chaud, et rapporte applied / unchanged / NEEDS RESTART. **Depuis v0.7.0 (phase 2, #951, ADR-0075)** : reload ne s'applique qu'au **fichier de config de boot** du démon (un `path` / `--file` différent est rejeté avec un 400), la table de routes et les cibles des pools upstream sont échangées à chaud en un seul snapshot atomique, et en cluster strong le reload se propage à tous les peers vivants (`POST /v1/peer/config/reload`) avec un compteur de génération et le SHA-256 de la config résolue — rapport `applied_all` vs `applied_local_only`, divergence `${VAR}` rapportée comme `stale_config`, peers rejoignants rattrapés à la jointure, et champ `config_gen` dans `GET /v1/status` pour une alerte d'écart de génération. Les avertissements de validation non fatals (ex. route `stayin_alive` sans signal de santé, #933) sont exposés dans les logs de reload. Voir [Fonctionnalités expérimentales](/docs/configuration/experimental/).

```bash
bouine config get
bouine config set cluster.ban_ttl 45m
bouine config set cluster.ban_ttl 45m --dry-run
bouine config diff
bouine config reload --file /etc/bouine/config.yaml
```

Depuis v0.8.0, `bouine config set` et `bouine config reload` refusent les
écritures en clair vers des remotes non loopback sauf si le remote nommé
définit `allow-insecure: true`. Cela inclut `config set --dry-run`, qui
envoie le jeton d'administration. Un serveur nommé avec `--server` ou
`BOUINE_SERVER` ne peut pas donner cet opt-in : utilisez `https://` ou un
remote `kube://`.
