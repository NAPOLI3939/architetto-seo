# Connettori MCP per Audit SEO

Il valore di un audit di livello enterprise dipende dall'**accesso a dati live**. Questa reference indica come e cosa estrarre da ciascun connettore MCP.

## Priorità connettori

In ordine di valore aggiunto per un audit:
1. **Google Search Console (GSC)** — verità "casa" (clic, impressioni, posizione, query reali)
2. **Google Analytics 4 (GA4)** — comportamento utente, conversioni, traffico per canale
3. **Semrush** — keyword/competitor/backlink desktop, ottimo per gap analysis
4. **Ahrefs** — backlink (gold standard), pagine top, content gap, broken backlinks
5. **DataForSEO** — alternativa/integrazione per SERP scraping live, Google Maps, multilingue
6. **PageSpeed / CrUX** — Core Web Vitals field data
7. **Moz API / Bing Webmaster** — fallback gratuiti per backlink/index

Se l'utente ha SOLO GSC + GA4, l'audit è già del 70% utile. Senza nessun connettore proprietario, sei in modalità "desktop-only": dichiaralo apertamente e indica nel report che le metriche di traffico sono stimate (es. da Semrush/Ahrefs free tiers o dati pubblici).

---

## 1. Google Search Console

**Come collegarlo**: tramite plugin `toprank:setup-cms` o `claude-seo:seo-google` (richiede OAuth GCP); spesso pre-configurato.

**Report da estrarre**:
- **Search Analytics** — query, pages, paesi, dispositivi, CTR, posizione media (ultimi 28d e 16 mesi se disponibile)
- **URL Inspection API** — stato indicizzazione, canonical scelto, ultima crawl, mobile usability, structured data per le top URL
- **Sitemaps** — sitemap inviate, errori, URL discovered/indexed
- **Index Coverage** — Excluded, Error, Valid, Valid with warnings
- **Core Web Vitals (CrUX)** — pass rate, page experience
- **Performance per query nuove** (anonymous queries di GSC se accessibile)

**Casi d'uso chiave**:
- Identificare pagine con high impressions / low CTR → quick win meta tag
- Pagine con high impressions / posizione 5-15 → opportunità di "spinta" (refresh contenuto + link interni)
- Cali di traffico per query → diagnosi update Google + cannibalizzazione
- Query per cui rankamo ma con landing sbagliata → SXO mismatch

---

## 2. Google Analytics 4

**Report**:
- Acquisition by source/medium (organic search isolato)
- Engagement rate, bounce rate, avg session per landing page organica
- Conversion path attribuzione organica
- Audience: nuovi vs ritorno, geo, device

**Casi d'uso**:
- Validare che il traffico in arrivo converta (SEO-to-revenue)
- Identificare top landing organiche con conversion rate basso → CRO + SXO
- Confrontare bounce rate per pagina con benchmark di settore

---

## 3. Semrush MCP

Connettore con suite enterprise. Comandi tipici (i tool exact names dipendono dall'installazione MCP):

**Domain Overview**
- Authority Score, traffic, keywords, backlinks
- Trend storico organic traffic e ranking distribution

**Site Audit**
- Issues per priorità (Errors / Warnings / Notices)
- Health score
- Crawlability, HTTPS, internal linking, markup, performance

**Organic Research**
- Organic keywords (con KD, position, traffic %)
- Top pages
- Position changes
- Competitors (via Semrush Organic Competitors)

**Keyword Research**
- Keyword Magic / Keyword Overview
- Volume, KD, CPC, intent, SERP features
- Keyword Gap (vs competitor)

**Backlink Analytics**
- Authority Score, referring domains, backlinks
- Anchor text distribution
- Toxic score
- Backlink Gap

**Casi d'uso chiave**:
- Verifica gap keyword vs top 3 competitor SERP
- Identificare backlink di qualità che competitor hanno e tu no (link building target)
- Site audit per crawlare cose che GSC non vede (es. orphan pages a profondità >3)

---

## 4. Ahrefs MCP

Gold standard per backlink. Tool tipici:

**Site Explorer**
- Domain Rating + URL Rating
- Organic keywords + traffic
- Top pages by traffic
- Referring domains + backlinks
- Anchor distribution
- Broken backlinks (link a pagine 404 sul tuo sito → opportunity da redirect)
- Linked anchors internal/external
- Pages by internal links (orphan detection)
- Pages by traffic
- Pages history (gain/loss)

**Keywords Explorer**
- Volume, KD, parent topic, SERP overview
- Matching terms, related terms, search suggestions
- Volume by country, history

**Site Audit**
- Issues per categoria
- Crawl di profondità

**Brand Radar / AI Search**
- Mentions, citations, share-of-voice in AI responses
- Cited domains/pages

**Web Analytics**
- Sources, channels, devices, country
- Top pages, entry/exit pages, UTM

**Casi d'uso chiave**:
- Identificare **broken backlinks** (link rotti che puntano al tuo dominio) → recupero immediato di link equity con redirect 301
- **Pages by internal links** ascending → orphan pages da collegare
- **Content gap** vs competitor + Volume by country → pagine prioritarie da creare
- **Brand Radar** → visibilità AI search, citation pages

---

## 5. DataForSEO MCP

Quando lo usi:
- SERP live scraping (Google, Bing, Yahoo, YouTube, Google Images)
- Google Maps SERP per local
- Keyword data per mercati dove Semrush/Ahrefs sono deboli
- On-page audit
- Business listings audit
- AI visibility check

Spesso copre paesi e lingue dove altri tool sono carenti.

---

## 6. PageSpeed Insights API + CrUX

- **Lab data**: LCP, INP, CLS, TBT, Speed Index su singola URL
- **Field data CrUX**: percentile reale 28-day e history 25 weeks per origin/URL
- Issues e suggerimenti

Usa via `claude-seo:seo-google` o `toprank:seo-analysis`.

---

## 7. Moz API / Bing Webmaster (fallback gratuiti)

Quando i connettori paid mancano:
- Moz: Domain Authority, Page Authority, link metrics free tier
- Bing Webmaster: search performance Bing, crawl info, backlinks (gratuito ma limitato)
- Common Crawl: backlink graph (nightly, gratuito)

---

## Strategie di cross-validation dei dati

Quando estrai dati da più connettori, **non fidarti di un solo numero**. Esempi:

- **Volume keyword**: Semrush spesso più alto di Ahrefs (database più grande in alcuni mercati). Per decisioni strategiche, prendi la media o il valore più conservativo.
- **Backlink count**: Ahrefs > Semrush > Moz tipicamente. Per "domain rating" come indicatore, Ahrefs è più affidabile.
- **Traffic stimato**: tutti gli stimati esterni sono inferiori al reale (GA4 verità). Usa GSC per impressioni/clic.
- **Crawl issues**: Semrush e Ahrefs Site Audit possono dare numeri diversi per "broken links" — entrambi falsano, fai un test manuale a campione (10 URL) per validare.
- **Posizione SERP**: posizione GSC è una media; posizione Semrush/Ahrefs è snapshot. Per query con SERP volatile, GSC è più rappresentativa.

**Regola**: se due fonti concordano, citalo come "confidenza Alta"; se solo una, "Media"; se conflittuali, indica entrambe e dichiara quale ritieni corretta e perché.

---

## Setup minimo prima di avviare un audit

Prima di partire, verifica:
- [ ] GSC collegato per il dominio target?
- [ ] GA4 collegato?
- [ ] Semrush MCP attivo? (se no, dichiara "no Semrush data")
- [ ] Ahrefs MCP attivo?
- [ ] Lingua/paese impostati correttamente nei tool (Italia + italiano in default)?

Se mancano connettori critici, chiedilo all'utente UNA volta sola, in modo conciso:
> "Per un audit con dati reali ho bisogno almeno di GSC. Hai accesso e puoi collegarlo? Altrimenti procedo con dati desktop (Semrush/Ahrefs) e te lo dichiaro nel report."

Non bloccare l'audit per ore aspettando setup: se non rispondono, **procedi in modalità desktop-only** e dichiaralo.
