# Catalogo Comandi Plugin SEO

Mappa di tutti i comandi/skill disponibili nei 4 ecosistemi SEO installati. Usa questa come reference operativa per decidere **quale tool chiamare per ogni step dell'audit**.

Convenzione:
- `plugin:nome-skill` = invoca via tool `Skill` con argomento `plugin:nome-skill`.
- `/comando` = comando slash classico (lo invochi tramite il tool Skill se è una skill, oppure descrivendolo come slash command nella conversazione).
- I plugin possono avere nomi/identificativi che variano leggermente fra ambienti — se un comando non è disponibile nella sessione corrente, prova la variante con prefisso diverso oppure usa la skill equivalente di un altro plugin.

---

## 1. claude-seo (Anthropic SEO Suite)

Suite completa con sub-skill specializzate. Audit a 360°.

### Audit & Analisi Generali
| Skill | Quando usarla |
|---|---|
| `claude-seo:seo` | Entry point generico — audit qualunque sito/business |
| `claude-seo:seo-audit` | Full website audit con delegazione parallela a sub-agent (fino a 500 pagine, 15 specialisti) |
| `claude-seo:seo-page` | Analisi profonda di una singola pagina (on-page, contenuto, schema, immagini, perf) |
| `claude-seo:seo-plan` | Strategic SEO plan per nuovo sito o esistente, con template per industria |
| `claude-seo:seo-flow` | FLOW framework (Find→Leverage→Optimize→Win), prompt evidence-led |

### Tecnico
| Skill | Quando usarla |
|---|---|
| `claude-seo:seo-technical` | Crawlability, indexability, security, URL, mobile, CWV, structured data, JS rendering, IndexNow |
| `claude-seo:seo-sitemap` | Validazione XML sitemap, generazione, template per industria |
| `claude-seo:seo-hreflang` | Audit + generazione hreflang multilingua/multiregione |
| `claude-seo:seo-images` | Alt text, dimensioni, formati (WebP/AVIF), responsive, lazy load, CLS, image search rank |
| `claude-seo:seo-drift` | Baseline + diff degli elementi SEO nel tempo (monitoraggio regressioni) |

### Contenuto & Intent
| Skill | Quando usarla |
|---|---|
| `claude-seo:seo-content` | Quality, E-E-A-T, AI citation readiness, thin content detection |
| `claude-seo:seo-cluster` | Topic clustering basato su sovrapposizione SERP reale (non similarità testuale), hub-and-spoke |
| `claude-seo:seo-sxo` | Search Experience Optimization — analisi SERP "all'indietro" per detectare mismatch page-type vs intent, user stories da intent signals |

### Schema / Structured Data
| Skill | Quando usarla |
|---|---|
| `claude-seo:seo-schema` | Detect, validate, generate Schema.org JSON-LD |

### Locale & Maps
| Skill | Quando usarla |
|---|---|
| `claude-seo:seo-local` | GBP optimization, NAP consistency, citation, recensioni, local schema, multi-location, industry-specific |
| `claude-seo:seo-maps` | Geo-grid rank tracking, GBP audit via API, review intelligence (Google/TripAdvisor/Trustpilot), NAP cross-platform, competitor radius mapping |

### Autorità / Backlink
| Skill | Quando usarla |
|---|---|
| `claude-seo:seo-backlinks` | Referring domains, anchor text distribution, toxic link, gap competitor (free APIs Moz/Bing/CommonCrawl + DataForSEO se collegato) |

### Competitor & Programmatic
| Skill | Quando usarla |
|---|---|
| `claude-seo:seo-competitor-pages` | Genera pagine "X vs Y", "alternatives to X", feature matrix, schema, CRO |
| `claude-seo:seo-programmatic` | Programmatic SEO planning — template, URL pattern, internal linking automation, thin content safeguard |

### E-commerce
| Skill | Quando usarla |
|---|---|
| `claude-seo:seo-ecommerce` | Google Shopping visibility, Amazon marketplace, product schema, competitor pricing, marketplace keyword gaps |

### GEO / AI Search
| Skill | Quando usarla |
|---|---|
| `claude-seo:seo-geo` | Optimize for AI Overviews, ChatGPT search, Perplexity — brand mention, citation, llms.txt, passage-level citability |

### API & Dati Live
| Skill | Quando usarla |
|---|---|
| `claude-seo:seo-google` | Google Search Console (Search Analytics + URL Inspection + Sitemaps), PageSpeed Insights v5, CrUX field data 25-week, Indexing API v3, GA4 organic traffic |
| `claude-seo:seo-dataforseo` | Live SERP, keyword research (volume/difficulty/intent/trends), backlink, on-page via DataForSEO MCP |

### Image Generation
| Skill | Quando usarla |
|---|---|
| `claude-seo:seo-image-gen` | Generazione AI di OG images, hero images, schema images, infografiche (richiede nanobanana-mcp / Gemini) |

---

## 2. searchfit-seo

Skill complementari, ottime per workflow rapidi e content strategy.

| Skill | Quando usarla |
|---|---|
| `searchfit-seo:seo-audit` | Audit comprehensive (alternativo / complementare a claude-seo:seo-audit) |
| `searchfit-seo:technical-seo` | Audit tecnico (CWV, crawlability, indexation, robots) |
| `searchfit-seo:on-page-seo` | Optimize singola pagina (meta, intent, headings) |
| `searchfit-seo:broken-links` | Trova e fixa 404, link morti |
| `searchfit-seo:internal-linking` | Strategia link interni, orphan pages, link equity |
| `searchfit-seo:schema-markup` | Genera JSON-LD per qualsiasi tipo di pagina |
| `searchfit-seo:keyword-clustering` | Raggruppa keyword in cluster topici → mappa contenuti |
| `searchfit-seo:content-strategy` | Piano contenuti completo, gap analysis, calendar |
| `searchfit-seo:content-brief` | Brief dettagliato per singolo articolo/pagina |
| `searchfit-seo:create-topic` | Topic plan con keyword mapping e angle competitivo |
| `searchfit-seo:create-content` | Genera articolo SEO-ottimizzato (title, meta, headings, body, schema, internal links) |
| `searchfit-seo:content-translation` | Traduzione + localizzazione + hreflang + adattamento culturale |
| `searchfit-seo:ai-visibility` | Tracking presenza brand in risposte AI (ChatGPT/Claude/Gemini/Perplexity) |
| `searchfit-seo:seo-check` | Quick check pagina/file (title, meta, headings, immagini, structured data) |

Comandi slash equivalenti spesso disponibili: `/seo-check`, `/generate-schema`, `/keyword-cluster`, `/create-topic`, `/create-content`, `/translate-content`.

---

## 3. seo-geo (prefisso `seo:` o nome plugin variabile)

Plugin spesso pubblicato come "Aaron's SEO/GEO" o simile. Comandi tipici:

| Comando | Quando usarlo |
|---|---|
| `/seo:audit-page` | Audit on-page singola URL |
| `/seo:check-technical` | Check tecnico generale |
| `/seo:generate-schema` | Schema markup |
| `/seo:optimize-meta` | Title + meta description ottimizzati |
| `/seo:keyword-research` | Keyword research |
| `/seo:write-content` | Scrittura contenuti SEO |
| `/seo:setup-alert` | Setup alert per drift / nuovi competitor |
| `/seo:geo-drift-check` | Drift in visibilità su motori generativi |

Se i comandi `/seo:` non sono disponibili in sessione, usa equivalenti `claude-seo:` o `searchfit-seo:`. Sono ridondanti per design — la ridondanza è una feature, non un bug: usala per **cross-validation**.

---

## 4. toprank

Plugin con focus su dati reali da Google Search Console + ottimizzazione conversion-aware. Connettività GSC obbligatoria per il massimo del valore.

| Skill / Comando | Quando usarlo |
|---|---|
| `toprank:seo-analysis` | **Audit completo con dati GSC reali** — output: report con quick wins + piano azione 30 giorni ordinato per impatto |
| `toprank:seo-page` | Audit singola pagina (E-E-A-T, Helpful Content, on-page, intent) |
| `toprank:keyword-research` | Keyword discovery + prioritizzazione (volume, competizione, intent, business relevance) |
| `toprank:meta-tags-optimizer` | Title/meta/OG/Twitter cards con varianti A/B + SERP preview |
| `toprank:schema-markup-generator` | JSON-LD validato Google rich results |
| `toprank:broken-link-checker` | Crawl + report broken link interni/esterni |
| `toprank:content-writer` | Blog post / landing page seguendo E-E-A-T + Helpful Content |
| `toprank:geo-optimizer` | GEO — make content rank in AI search (ChatGPT, Claude, Perplexity, Gemini, AI Overviews) |
| `toprank:setup-cms` | Connetti CMS (WordPress, Strapi, Contentful, Ghost) |
| `toprank:gemini` | Second opinion da Gemini (utile per validazione cross-model) |

**Setup raccomandato per audit massimale**: collegare GSC + (se disponibile) Google Ads via `toprank` prima di avviare l'audit. Senza GSC il plugin perde il 60% del suo valore.

---

## 5. Awesome Claude Plugins (esplorazione)

Repository community (`https://github.com/anthropics/claude-code` o equivalente) con plugin aggiuntivi. **Esplora attivamente** quando:
- Il sito è in una nicchia particolare (legal, healthcare, real estate) — potrebbe esistere un plugin verticalizzato.
- Serve un'integrazione specifica (Shopify SEO, WooCommerce SEO, Webflow SEO).
- Si usa un CMS particolare (Wagtail, Sanity, Strapi).

Non bloccare l'audit per cercare un plugin "perfetto"; usa quelli installati per il 95% e segnala al cliente se vale la pena installarne altri.

---

## Cross-Plugin Mapping

Per ogni esigenza, hai più strumenti. Scegli per **disponibilità connettori** e **profondità desiderata**:

| Esigenza | Strumento primario | Strumento secondario (cross-check) |
|---|---|---|
| Audit completo sito | `claude-seo:seo-audit` o `toprank:seo-analysis` (se GSC) | `searchfit-seo:seo-audit` |
| Audit tecnico | `claude-seo:seo-technical` | `searchfit-seo:technical-seo` |
| Singola pagina | `claude-seo:seo-page` | `toprank:seo-page` + `searchfit-seo:on-page-seo` |
| Schema | `claude-seo:seo-schema` | `searchfit-seo:schema-markup` o `toprank:schema-markup-generator` |
| Keyword research | `toprank:keyword-research` (con GSC) | `claude-seo:seo-dataforseo` + Semrush/Ahrefs MCP |
| Cluster keyword | `claude-seo:seo-cluster` (SERP overlap) | `searchfit-seo:keyword-clustering` |
| Internal linking | `searchfit-seo:internal-linking` | (manualmente da `claude-seo:seo-technical`) |
| Backlink | `claude-seo:seo-backlinks` + Ahrefs MCP | Semrush MCP |
| Local | `claude-seo:seo-local` + `claude-seo:seo-maps` | — |
| International / hreflang | `claude-seo:seo-hreflang` | `searchfit-seo:content-translation` |
| GEO / AI search | `claude-seo:seo-geo` | `toprank:geo-optimizer` + `searchfit-seo:ai-visibility` |
| E-commerce | `claude-seo:seo-ecommerce` | — |
| Schema di pagina | `claude-seo:seo-schema` | `searchfit-seo:schema-markup` |
| Quick win pagina | `searchfit-seo:seo-check` | — |
| Drift / monitoring | `claude-seo:seo-drift` | `seo:setup-alert` se disponibile |

**Regola d'oro**: usa il primario per il pass principale, il secondario solo se i risultati sembrano sospetti o serve un cross-check.
