# Workflow Dettagliato dei 7 Step

Espansione operativa del workflow descritto in SKILL.md. Tutti i comandi sono indicativi: usa `references/plugin-commands.md` per la mappa completa.

---

## Step 1 — Briefing & Scoping

**Obiettivo**: avere ciò che serve per partire, niente di più.

**Input minimi**:
- Dominio o lista URL
- Mercato/lingua principale
- Obiettivo business (lead, e-commerce, traffico info, brand, locale)
- Quali connettori sono attivi (GSC, GA4, Semrush, Ahrefs)

**Output dello step**: un mini-brief interno (1 paragrafo) che riassume il target e dichiara la strategia di audit.

**Anti-pattern**: fare 8 domande prima di iniziare. Massimo 3 in una sola message; se l'utente risponde parzialmente, fa nulla — parti.

---

## Step 2 — Crawl & Architettura

**Obiettivo**: avere la mappa completa del sito.

**Tasks** (eseguibili in parallelo):

1. **Sitemap & Robots**
   - Fetch `/robots.txt` e tutte le sitemap referenziate
   - Validare con `claude-seo:seo-sitemap`
   - Conta URL, controlla sitemap-index, lastmod plausibili
   
2. **Crawl tecnico**
   - `claude-seo:seo-technical` (default 500 pagine — alza se sito grande, abbassa se single-page)
   - In parallelo: connettore Semrush "Site Audit" e Ahrefs "Site Audit" (se disponibili) per cross-validation
   
3. **Architettura URL**
   - Profondità di clic (depth) per ogni URL
   - Pattern URL (/product/, /blog/, /category/, ecc.)
   - Canonical: presenti? coerenti?
   - Redirect: 301 vs 302, catene >1 hop, loop
   
4. **Hreflang** (se multilingua)
   - `claude-seo:seo-hreflang` — validare reciprocità, `x-default`, errori code lingua/paese

**Checklist crawl**:
- [ ] Sitemap valida + URL count plausibile (vs URL "Indexed" GSC)
- [ ] robots.txt non blocca asset critici (CSS/JS)
- [ ] Nessuna URL con noindex per errore (es. tutte le pagine prodotto)
- [ ] Canonical sempre auto-referenziale (a meno di varianti volute)
- [ ] Redirect chain ≤ 1 hop
- [ ] HTTPS forzato; nessuna mixed content
- [ ] Pagine HTTP redirect 301 a HTTPS

**Pitfall comuni**:
- Sito JS-heavy: il crawl potrebbe vedere HTML vuoto. Usa rendering server-side check tramite `claude-seo:seo-technical` (verifica HTML grezzo vs renderizzato).
- Crawl limit raggiunto su sito enorme (10k+ URL): in tal caso, campiona per pattern (top di ogni cluster) anziché crawl esaustivo.

---

## Step 3 — Segnali Tecnici, Contenuto, Autorità

**Obiettivo**: estrarre tutti i segnali "raw" da analizzare nello Step 5.

### 3a. Tecnici

**Core Web Vitals**:
- Field data CrUX (28-day): pass rate per LCP / INP / CLS
- Lab data PageSpeed (top 5-10 URL: home, top categoria, top prodotto, top blog, contact)
- `claude-seo:seo-google` o `toprank:seo-analysis`

**Mobile usability**:
- GSC URL Inspection
- Touch target size, viewport, font size

**Schema / Structured Data**:
- Eseguire `claude-seo:seo-schema` su URL sample
- Validare con Google Rich Results Test (logica del tool)
- Per ogni tipo di pagina principale (home, prodotto, articolo, autore), confermare schema appropriato

**JS rendering**:
- HTML grezzo vs renderizzato (User-Agent Googlebot)
- Verificare che contenuto critico sia in HTML iniziale

**Indexation**:
- GSC Index Coverage report → conteggio Excluded per motivo
- Confronto: URL in sitemap vs URL indicizzati (gap = tech debt)

### 3b. Contenuto & Keyword

**Top pagine attuali**:
- GSC: top 50 pagine per impressioni e per click (28d e 12m)
- Ahrefs Site Explorer "Top pages" by traffic (cross-check)
- GA4: top landing organiche per sessioni

**Per le top pagine**, eseguire `claude-seo:seo-page` su:
- Title (lunghezza, keyword, brand, CTR-test)
- Meta description (CTR-driven, intent)
- H1 unico, hierarchy semantica
- Body: copertura intent (informational/transactional/navigational/commercial)
- Internal links in/out
- Schema appropriato

**Quality / E-E-A-T**:
- `claude-seo:seo-content` su sample pagine
- Author bylines, dichiarazione expertise, citazioni, freshness
- Pagine "About", "Editorial Policy", "Contact" presenti?

**Thin content**:
- Pagine <300 parole con intent informational/commercial → flag
- Pagine duplicate (canonical mancanti, parametri URL, paginazione)

**Cannibalizzazione**:
- GSC: query con >1 pagina che ranka → consolidare o specializzare

**Search Experience**:
- `claude-seo:seo-sxo` per detectare mismatch SERP (es. SERP è informativa ma la nostra è commerciale)

**Keyword research**:
- `toprank:keyword-research` (con GSC) per opportunità basate su query già impressionate
- `claude-seo:seo-cluster` per gruppi semantici via SERP overlap
- Semrush Keyword Magic + Ahrefs Keywords Explorer per gap competitor

### 3c. Autorità & Backlink

**Profilo backlink**:
- Ahrefs Site Explorer (preferito): referring domains count, growth/loss 12m, DR distribution
- Anchor distribution: branded vs exact match vs naked URL vs spam
- Toxic / spammy backlinks (Ahrefs DR <10 + spam patterns + anchor manipulati)
- `claude-seo:seo-backlinks` per consolidato cross-source

**Brand mentions / GEO**:
- `claude-seo:seo-geo` per visibilità AI Overviews / ChatGPT / Perplexity
- `toprank:geo-optimizer` come secondo passaggio
- `searchfit-seo:ai-visibility`
- Mentions non linkate (recovery opportunity → email outreach)

---

## Step 4 — Competitor & Gap Analysis

**Obiettivo**: capire dove siamo vs chi rankamo nelle SERP target.

**Identificare i competitor reali**:
- Semrush "Organic Competitors" o Ahrefs "Competing Domains" (con almeno 100+ keyword overlap)
- NON solo i competitor "dichiarati" dal cliente — spesso sbagliano. Validare con dati.
- Selezionare i 3-5 più rilevanti per overlap topic (non per dimensione)

**Per ogni competitor**:
- Top 20 pagine per traffic stimato
- Keyword Gap: keyword che loro rankano e tu no (filtro: KD reasonable, intent compatibile, volume >10/mese)
- Content Gap (Ahrefs): topic che loro coprono e tu no
- Backlink Gap: referring domains comuni tra i competitor che linkano loro ma non te
- Architettura contenuti / hub topici (`claude-seo:seo-cluster` su loro dominio)

**Output**: una **matrice di gap** strutturata:

| Categoria | Voce | Esempio |
|---|---|---|
| Keyword Gap | "audit seo gratis", KD 22, V 1300 | Competitor X ranka #3, noi non rankamo |
| Content Gap | Tutorial step-by-step su X | 3/5 competitor hanno una guida, noi no |
| Backlink Gap | Domain ABC.com (DR 65) | Linka 2/5 competitor, mai noi |

---

## Step 5 — Identificazione Issue & Opportunità

**Obiettivo**: lista grezza di tutto ciò che non va o può migliorare. Non filtrare ancora.

Per ogni elemento crea una scheda con i campi del template (vedi `report-template.md`):
- ID
- Titolo
- Categoria
- Cosa
- Perché conta
- Evidenza (con fonte)
- Come risolverla (placeholder se Step 6 dovrà rifinire)

**Categorizza** in:
1. Tecnico (crawl, index, CWV, schema, mobile, JS)
2. On-Page (title, meta, H, intent)
3. Contenuto (E-E-A-T, thin, cannibalizzazione, freshness)
4. Keyword / Strategia (gap, mismatch intent, opportunità)
5. Autorità (backlink, brand mentions, link building)
6. Locale (GBP, NAP, recensioni, citation, schema locale)
7. Internazionale (hreflang, struttura, market entry)
8. GEO / AI Search (citation in AI, llms.txt, brand presence)
9. Conversione / SEO-to-Revenue (intent commerciale, CTA, schema prodotto, FAQ)

**Anti-pattern**: scartare un'opportunità solo perché "difficile". Includila e poi nello Step 6 la collochi con sforzo XL e priorità in base all'impatto.

---

## Step 6 — Prioritizzazione

Vedi `references/prioritization-matrix.md` per criteri.

Per ogni issue:
1. **Severità**: Critico / Alto / Medio / Basso
2. **Impatto previsto** sul KPI primario: Alto / Medio / Basso (qualitativo, no numeri inventati)
3. **Sforzo**: S (≤4h) / M (1-3 giorni) / L (1-2 settimane) / XL (>2 settimane)
4. **Confidenza** dell'impatto: Alta / Media / Bassa
5. **Score RICE-like**: `(Reach × Impact × Confidence) / Effort` — usa scala 1-10 per ognuno

Ordina la lista per Score decrescente. Le issue Critiche vanno comunque in cima a prescindere dallo score.

**Definizione di Critico** (almeno una di queste):
- Blocca l'indicizzazione di asset critici (es. tutto il sito noindex per errore)
- Espone a penalty algoritmica o manuale
- Distrugge ricavi attivi (es. sito in down, redirect rotto su URL ad alto traffico)
- Sicurezza / GDPR / legale (es. mixed content credenziali, schema falso)

---

## Step 7 — Piano d'Azione & Roadmap

**Struttura**:

### 7-14 giorni (Quick Wins)
- Fix Critici tecnici
- Top 5 quick wins (Score alto + Sforzo S)
- Esempio: meta tag su 10 pagine con high impressions/low CTR; fix canonical errati; redirect catene; recupero broken backlinks

### 30 giorni
- Issue Tecniche Alte (CWV, schema, hreflang fix)
- Refresh contenuti su top 10 pagine (intent + E-E-A-T)
- Internal linking su orphan pages prioritarie
- Setup tracking baseline KPI

### 60-90 giorni
- Content gap principali (5-10 nuove pagine pilastro)
- Cluster keyword + linking interno mappato
- Link building mirato (target list 20 domini)
- GEO optimization (llms.txt, FAQ schema, citation strategy)

### 90-180 giorni
- Strategici: nuovi cluster, internazionalizzazione, refactor architettura
- Autorità: digital PR, brand building
- Programmatic SEO se applicabile

**Per ogni intervento**:
- Owner suggerito (Dev / SEO / Content / PR / Cliente)
- Sforzo
- KPI di successo
- Dipendenze

**Misurazione**:
- KPI primari (organic traffic, organic revenue, ranking top-10 keyword set, CWV pass rate)
- Frequenza review: settimanale per Quick Wins, mensile per progetti
- Setup di un dashboard (suggerire Looker Studio + GSC + GA4)

---

## Esecuzione parallela: cosa lanciare insieme

Quando esegui lo Step 2-3, lancia in parallelo (un solo turn con multipli tool calls):
- `claude-seo:seo-technical` (crawl + tecnico)
- `claude-seo:seo-google` (GSC + CrUX se collegato)
- Connettore Semrush Site Audit
- Connettore Ahrefs Site Explorer overview
- `searchfit-seo:keyword-clustering` o `toprank:keyword-research` con seed keyword principali

Aspetta tutti i risultati, poi correla. Risparmi 50-70% del tempo totale dell'audit.

## Quando interrompere e chiedere

Interrompi e chiedi solo se:
- Manca il dominio/target
- L'output di un tool è ambiguo e impatta significativamente la diagnosi (es. il sito sembra avere 2 versioni www/non-www e GSC è collegato solo a una)
- L'utente deve decidere uno scope (es. "audit solo del blog o tutto il sito?")

Tutto il resto: decidi tu e dichiaralo nel report.
