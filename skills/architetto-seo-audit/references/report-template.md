# Template Output Audit SEO

Usa questa struttura per ogni audit completo. Sezioni in **grassetto** sono obbligatorie; le altre opzionali in base al contesto. Non usare emoji. Tono: professionale, deciso, decisionale.

---

## Template completo (Markdown)

```markdown
# Audit SEO — [Nome Cliente / Dominio]

**Data**: YYYY-MM-DD
**Periodo dati**: [es. 2025-11-01 → 2026-04-30]
**Analista**: Architetto SEO Audit
**Scope**: [Full site / Top 50 URL / Sezione X / Multi-dominio]

---

## 1. Sommario Esecutivo

[Max 1 pagina. Il CEO leggerà SOLO questa.]

**Stato attuale**: [2-3 frasi sul livello SEO complessivo. Voto sintetico: Critico/Carente/Sufficiente/Buono/Eccellente.]

**Top 3 problemi critici**:
1. [Issue Critica 1 — 1 frase]
2. [Issue Critica 2 — 1 frase]
3. [Issue Critica 3 — 1 frase]

**Top 3 opportunità**:
1. [Opportunità 1 con stima qualitativa di impatto]
2. [Opportunità 2]
3. [Opportunità 3]

**Investimento richiesto** (qualitativo):
- Quick Wins (7-14 giorni): [Sforzo totale]
- Programma 90 giorni: [Sforzo totale]
- Strategici 90-180 giorni: [Sforzo totale]

**Risultato atteso a 90 giorni** (se eseguito tutto il piano): [descrizione qualitativa, non numeri inventati]

---

## 2. Metodologia & Strumenti Utilizzati

**Strumenti & Connettori**:
- [GSC: collegato / non collegato]
- [GA4: collegato / non collegato]
- [Semrush MCP: collegato / non collegato]
- [Ahrefs MCP: collegato / non collegato]
- [PageSpeed/CrUX: usato]
- [DataForSEO: usato per X]

**Skill plugin invocate**:
- claude-seo: [lista skill usate]
- searchfit-seo: [lista]
- toprank: [lista]
- seo-geo: [lista]

**Dati raccolti**:
- Crawl: [N pagine]
- Periodo GSC: [date]
- Sample analizzato: [es. top 50 URL per traffic]

**Limitazioni dichiarate**:
- [Es. "GSC non collegato — metriche di traffico stimate da Ahrefs."]
- [Es. "Crawl limitato a 500 pagine; sito ne ha ~3200; campionamento per pattern."]

---

## 3. Diagnosi

### 3.1 Tecnico

[Per ogni issue, usa la scheda standard sotto. Ordina per Severità decrescente.]

**[T-01] Title issue**
- Cosa: [descrizione fattuale]
- Perché conta: [impatto su SEO/business]
- Evidenza: [URL, dato, screenshot, fonte tool]
- Come risolverla: [istruzioni operative passo-passo. Se serve, includi snippet di codice/HTML/HTACCESS]
- Priorità: Critico
- Sforzo: M (1-3 giorni)
- Impatto previsto: Alto
- Confidenza: Alta
- Owner suggerito: Dev

**[T-02] ...**

[Aree da coprire — solo se rilevanti:]
- Crawlability (robots.txt, sitemap, blocchi)
- Indexability (noindex erroneo, canonical, parametri URL)
- Core Web Vitals (LCP, INP, CLS — pass rate)
- Mobile usability
- HTTPS / Security
- URL structure
- Redirect (catene, loop, 302→301)
- Schema / Structured data (presenza, validità, rich result eligibility)
- JS rendering (HTML grezzo vs renderizzato)
- IndexNow / sitemap submission

### 3.2 Contenuto & Keyword

**[C-01] ...**

[Aree:]
- Quality / E-E-A-T (author, expertise, citazioni, freshness)
- Thin content (pagine <300 parole con intent significativo)
- Cannibalizzazione (>1 pagina ranka per stessa query)
- Keyword gap (vs competitor)
- Intent mismatch SERP vs pagina
- Title / meta CTR-test (impressioni alte, CTR basso)
- Internal linking dei contenuti

### 3.3 Autorità & Backlink

**[A-01] ...**

[Aree:]
- Profilo backlink (DR, RD count, growth)
- Anchor distribution (branded vs exact match vs spam)
- Toxic backlinks (DR <10 + spam pattern)
- Backlink gap vs competitor
- Broken backlinks (recovery via 301)
- Brand mentions non linkate
- Editorial outreach opportunities

### 3.4 Locale (se rilevante)

**[L-01] ...**

[Aree:]
- Google Business Profile (completezza, categoria, foto, post)
- NAP consistency (citation, directory)
- Recensioni (volume, response rate, sentiment)
- Schema LocalBusiness
- Pagine location (se multi-location)
- Geo-grid ranking (presenza in area target)

### 3.5 Internazionale (se rilevante)

**[I-01] ...**

[Aree:]
- Hreflang correttezza e reciprocità
- Struttura (CCTLD vs sottocartelle vs sottodomini)
- Localizzazione contenuti (non solo traduzione)
- Targeting GSC International
- Currency, address, telefono per mercato

### 3.6 GEO / AI Search

**[G-01] ...**

[Aree:]
- Visibilità in AI Overviews / ChatGPT / Perplexity / Gemini per query brand e non-brand
- llms.txt presente?
- Passage-level citability (struttura risposta diretta)
- FAQ schema per query "answer-first"
- Brand mention in domini autorevoli citati dagli AI
- Citation share-of-voice vs competitor

### 3.7 Conversione & SEO-to-Revenue

**[R-01] ...**

[Aree:]
- Intent commerciale delle top landing organiche
- Conversion rate per pagina organica (GA4)
- CTA above the fold sulle pagine commerciali
- Schema Product / Review / Offer / FAQ
- Page speed sulle landing commerciali (LCP <2.5s)
- Cross-link da contenuti informativi a pagine commerciali

---

## 4. Matrice di Priorità

| ID | Issue | Categoria | Severità | Impatto | Sforzo | Confidenza | Score | Owner |
|----|-------|-----------|----------|---------|--------|------------|-------|-------|
| T-01 | [titolo breve] | Tecnico | Critico | Alto | M | Alta | 9.2 | Dev |
| C-03 | [titolo breve] | Contenuto | Alto | Alto | S | Alta | 8.5 | Content |
| ... | | | | | | | | |

**Score** = (Reach 1-10 × Impact 1-10 × Confidence 0-1) / Effort 1-10. Ordinato decrescente, ma le issue Critiche stanno sempre in cima.

---

## 5. Quick Wins (7-14 giorni)

[Lista delle 5-10 azioni con il miglior rapporto impatto/sforzo. Per ognuna:]

**QW-01: [Titolo]**
- Azione: [cosa fare, in 1-2 frasi]
- Pagine/scope coinvolto: [es. top 10 pagine commerciali]
- Sforzo: [ore/giorni]
- Owner: [chi]
- KPI di successo: [come misuro che ha funzionato]

---

## 6. Progetti Strategici

[Iniziative con sforzo L/XL ma impatto alto a 90-180 giorni.]

**SP-01: [Titolo]**
- Obiettivo: [stato atteso]
- Scope: [cosa include / cosa esclude]
- Fasi: [breakdown in milestone]
- Sforzo totale: [stima]
- Owner: [chi]
- Dipendenze: [da cosa dipende]
- KPI di successo: [come misuro]
- ROI atteso: [qualitativo]

---

## 7. Roadmap

### Settimana 1-2 (Quick Wins)
- [QW-01]
- [QW-02]
- ...

### Mese 1 (30 giorni)
- [Issue Tecniche Alte]
- [Refresh contenuti top]
- [Setup tracking]

### Mese 2-3 (60-90 giorni)
- [Content gap principali]
- [Cluster keyword + linking]
- [Link building]
- [GEO foundations]

### Mese 4-6 (90-180 giorni)
- [Progetti strategici]
- [Internazionalizzazione / nuovi cluster / programmatic]

---

## 8. KPI di Successo & Misurazione

**KPI primari**:
| KPI | Baseline (oggi) | Target 90gg | Target 180gg | Strumento |
|-----|-----------------|-------------|--------------|-----------|
| Organic sessions/mese | [N] | [N o "+X% rispetto baseline"] | [N] | GA4 |
| Organic conversions/mese | [N] | [N] | [N] | GA4 |
| Top-10 ranking per keyword set | [N keyword in top10] | [N] | [N] | Semrush/Ahrefs |
| CWV pass rate | [%] | [%] | [%] | CrUX |
| Indexed pages | [N] | [N] | [N] | GSC |
| Domain Rating / AS | [N] | [N] | [N] | Ahrefs/Semrush |

**Cadence di review**:
- Settimanale: stato Quick Wins
- Mensile: review KPI primari + adjustment roadmap
- Trimestrale: review completa, nuovo audit lite

**Setup dashboard suggerito**: Looker Studio + connettori GSC + GA4 + Semrush. Template disponibile su richiesta.

---

## Appendice A — File / Asset prodotti durante l'audit

[Es.]
- `crawl-2026-05-02.csv` (N URL)
- `keyword-gap-vs-competitor.xlsx`
- `backlink-toxic-disavow-list.txt`
- `schema-snippets/` (JSON-LD pronti da incollare)

## Appendice B — Glossario

[Definizioni dei termini SEO citati nel report — utile per business owner non tecnici.]

## Appendice C — Limitazioni e Caveat

[Tutte le limitazioni dichiarate nello svolgimento dell'audit.]

---

**Fine report**
```

---

## Linee guida di scrittura

- **Numeri specifici, non range vaghi.** Non "qualche centinaio di pagine"; scrivi "237 pagine con noindex".
- **Ogni evidenza linkata.** Se citi una pagina problematica, dai l'URL completo. Se citi un dato GSC, indica il periodo.
- **Snippet pronti all'uso.** Quando la fix è codice (HTML, .htaccess, JSON-LD, robots.txt), includi lo snippet pronto.
- **Stima realistica.** Nessun "+100% traffico in 30 giorni". Stime qualitative ("recupero significativo per cluster X") sono accettabili; numeri solo se basati su benchmark documentati.
- **Owner sempre dichiarato.** Mai "qualcuno deve...". Sempre "Dev / SEO / Content / PR / Cliente".
- **Niente sezioni vuote.** Se non hai trovato nulla in una categoria (es. nessun problema locale perché non è un business locale), scrivi "Non applicabile" e spiega perché.

## Output condensato (per richieste rapide)

Se l'utente chiede una "audit lite" o "sintesi", riduci a:
1. Sommario Esecutivo (1 pagina)
2. Top 10 issue prioritizzate (tabella)
3. Quick Wins (5)
4. Roadmap 30/90 giorni

Salta le sezioni 3 dettagliate.

## Output ultra-condensato (per singola URL)

Per `seo-page` su singola URL:
1. Verdetto (1 frase)
2. 5 issue principali (scheda completa)
3. 3 quick wins
4. Snippet ottimizzati pronti (title, meta, schema)
