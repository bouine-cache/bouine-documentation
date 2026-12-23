# Presentations

Slide decks for introducing bouine to developers and operators.

## `bouine-intro-deck.pptx`

**"Bouine — The cloud-native HTTP cache"** — a 15-slide, 16:9 deck aimed at
developers and operators evaluating an HTTP cache for their company.

Outline:

1. Title
2. Why caching still matters
3. The current landscape — and its pain (CDN / Varnish / NGINX)
4. What is Bouine?
5. Architecture
6. Why Bouine wins (differentiators vs Varnish / NGINX)
7. Correctness you can verify (95.6% RFC 9111 conformance)
8. Performance (zero-alloc hit path)
9. Kubernetes-native
10. Operator experience
11. Security & trust
12. Honest status & roadmap
13. Try it in 5 minutes
14. Adopt with low risk
15. Get involved / Q&A

### Use it in Google Slides

1. Open [Google Slides](https://slides.google.com) and create a new presentation.
2. **File → Import slides → Upload** and select `bouine-intro-deck.pptx`.
3. Choose **"Replace styles"** or keep the source styling, then import.

It also opens directly in PowerPoint, Keynote, and LibreOffice Impress.

> Speaker note: slide 12 (honest status & roadmap) is deliberate — naming the
> gaps (HTTP/2, VCL shim not yet shipped) builds credibility with technical
> audiences and pre-empts the obvious first question.
