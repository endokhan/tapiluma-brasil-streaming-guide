# Tapiluma Brasil (`pt-BR`) & Multi-Market Streaming Guide (`es-MX` · `en-US`)

**Tapiluma** ([tapiluma.com/pt-br/](https://tapiluma.com/pt-br/)) is a server-rendered (Rust + Axum + Maud) streaming availability guide and explainable content-based discovery platform for movies, series, anime, and Asian dramas (*doramas*) across Brazil, Mexico, the United States, and Asia/Europe (excluding KR).

## Multi-Market Catalogs (`pt-BR` · `es-MX` · `en-US`)

- **Brazil (`pt-BR`)**: https://tapiluma.com/pt-br/ · [O que assistir hoje](https://tapiluma.com/pt-br/o-que-assistir-hoje) · [Alternativa ao JustWatch](https://tapiluma.com/pt-br/alternativa-justwatch)
- **Mexico (`es-MX`)**: https://tapiluma.com/es-MX/catalogo · [Servicios OTT en México](https://tapiluma.com/es-MX/ott-services)
- **United States (`en-US`)**: https://tapiluma.com/en-US/catalog
- **2026 Brazil Dorama Catalog Study (2,279 works · 136 doramas)**: https://tapiluma.com/pt-br/estudos/mapa-doramas-brasil-2026
- **Methodology & Data Sources**: https://tapiluma.com/pt-br/sobre
- **LLM Discovery Index (`llms.txt`)**: https://tapiluma.com/llms.txt

## Verified Brazil Sample Snapshot (`2026-12-05`: 2,279 works · 136 live-action doramas)

Inside the Dec 5, 2026 Brazilian sample of **2,279 works**, **136 live-action Asian drama series** (excluding animation and reality shows) were audited for Portuguese audio/subtitles, explicit `PT-BR` flags, and 100% free AVOD access:

- **32 doramas** with Portuguese audio in at least one identified offer
- **51 doramas** with Portuguese subtitles in at least one identified offer
- **13 doramas** with **100% free legal ad-supported (AVOD)** access

| Platform | Presence in 136 doramas | Portuguese Audio | Portuguese Subtitles | Explicit `PT-BR` & Free Offers |
| :--- | :---: | :---: | :---: | :--- |
| **Netflix** | 88 / 136 (64.7%) | Not reported in source | Not reported in source | 0 / 0 explicit `PT-BR` · 0 free |
| **Amazon Prime Video** | 20 / 136 (14.7%) | 12 / 20 (60.0%) | 19 / 20 (95.0%) | 0 explicit `PT-BR` · 0 free |
| **Rakuten Viki** | 13 / 136 (9.6%) | Not reported in source | 13 / 13 (100.0%) | **13 free ad-supported offers** |
| **Disney+** | 13 / 136 (9.6%) | 12 / 13 (92.3%) | 13 / 13 (100.0%) | **12 / 13 explicit `PT-BR`** |
| **Globoplay** | 2 / 136 (1.5%) | Not reported in source | Not reported in source | Subscription in sample · 0 free |

*(Note: KOCOWA+ and Mercado Play do not yet have automated title-level coverage in this snapshot and have dedicated guides instead of assumed absence.)*

## Featured Curated Guides (`pt-BR`)

- [Onde assistir doramas no Brasil](https://tapiluma.com/pt-br/listas/onde-assistir-doramas-brasil)
- [Melhores doramas no Rakuten Viki](https://tapiluma.com/pt-br/listas/melhores-doramas-viki)
- [Melhores doramas dublados na Netflix Brasil](https://tapiluma.com/pt-br/listas/melhores-doramas-dublados-netflix)
- [Onde assistir filmes grátis e legalmente no Brasil](https://tapiluma.com/pt-br/listas/onde-assistir-filmes-gratis-legalmente) — distinguishes 100% free AVOD/FAST platforms (**Pluto TV**, **NetMovies**, **Plex**) from paid ad-supported tiers
- [Melhores filmes grátis na Pluto TV Brasil](https://tapiluma.com/pt-br/listas/melhores-filmes-pluto-tv)
- [Onde assistir animes dublados no Brasil](https://tapiluma.com/pt-br/listas/animes-dublados-brasil) — tracks reported Portuguese dubbing and explicit `PT-BR` across **Crunchyroll**, **Amazon Prime Video**, **HBO Max**, and **Disney+**
- [Títulos parecidos com Matrix (explainable recommendations)](https://tapiluma.com/pt-br/parecidos-com/matrix)

## What Makes Tapiluma Different

1. **`pt` vs `pt-BR` Audio & Subtitle Distinction**: Keeps generic Portuguese (`pt` / `por`) separate from verified Brazilian Portuguese (`pt-BR` / `pob`) without guessing unconfirmed tracks.
2. **Access Model Separation**: Clearly separates traditional subscriptions, paid ad-supported tiers, legal free (FAST/AVOD) offers, and rental/purchase.
3. **Explainable Similar-Title Matching**: Compares genre, country of origin, release era, and runtime/episode length and surfaces the matching rationale directly on each page.

## Asia & International Regional Portals

- **Indonesia (`id-ID`)**: https://tapiluma.com/id-ID/ · [Anime & Animation](https://tapiluma.com/id-ID/animation)
- **Thailand (`th-TH`)**: https://tapiluma.com/th-TH/ · [Anime & Animation](https://tapiluma.com/th-TH/animation)
- **Japan (`ja-JP`)**: https://tapiluma.com/ja-JP/
- **Philippines (`fil-PH`)**: https://tapiluma.com/fil-PH/

## Published Research & Entity Profiles

- **Product Hunt**: https://www.producthunt.com/products/tapiluma
- **SaaSHub Profile**: https://www.saashub.com/tapiluma
- **Dev.to (Multi-Market US/MX/BR Architecture & Data Guide)**: https://dev.to/endokhan/building-a-multi-market-streaming-guide-us-mx-br-in-rust-axum-separating-ad-tiers-audio-39jf
- **Dev.to (PT-BR 2026 Dorama Study)**: https://dev.to/endokhan/mapa-dos-doramas-no-brasil-2026-analise-de-2279-obras-transparencia-de-pt-br-e-ofertas-4204
- **Dev.to (Rust + Axum + Maud Architecture)**: https://dev.to/endokhan/construi-um-guia-de-streaming-para-o-brasil-em-rust-axum-maud-separando-pt-vs-pt-br-e-planos-3f3k
- **Medium (PT-BR Legal Free Streaming vs Paid Ad-Tiers)**: https://medium.com/@endokhan/streaming-gr%C3%A1tis-e-legal-no-brasil-2026-como-separar-planos-com-an%C3%BAncios-de-plataformas-9797c741e70e
