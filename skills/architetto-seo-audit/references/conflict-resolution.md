# Risoluzione Conflitti tra Strumenti SEO

I tool SEO **non concordano mai al 100%**. Aspettarsi numeri identici da Semrush, Ahrefs e GSC è ingenuo. Sapere **perché differiscono** e dichiararlo nel report è la differenza tra un consulente esperto e un dilettante.

---

## Conflitti tipici e come risolverli

### 1. Volume di una keyword

**Sintomo**: Semrush dice 2400/mese, Ahrefs 1800, Google Keyword Planner 1000-10000.

**Perché**:
- Semrush e Ahrefs usano clickstream + scraping + machine learning su database diversi
- Keyword Planner aggrega in range, non in valori puntuali
- Stagionalità non sempre considerata

**Come risolvere**:
- Per **decisioni strategiche** (creare contenuto sì/no), prendi il valore più conservativo o la media
- Per **prioritizzazione** (cluster A vs cluster B), conta il **rapporto** non l'assoluto: se entrambi i tool dicono che A ha 3× il volume di B, l'ordine è chiaro
- Se la keyword è già nelle tue impressioni GSC, fidati di GSC come "domanda reale per cui sei già visibile"

**Cosa scrivere nel report**:
> "Volume stimato: 1.500-2.400/mese (Semrush 2.400, Ahrefs 1.800, GSC mostra 1.230 impressioni/mese in posizione media 23). La domanda è chiaramente significativa; valutare nella forchetta bassa per stime conservative."

---

### 2. Numero di backlink / referring domains

**Sintomo**: Ahrefs 12.500 backlink / 850 RD. Semrush 9.800 / 720. Moz 5.400 / 410.

**Perché**:
- Ahrefs ha il crawl più profondo e fresco (tipicamente)
- Semrush ha database diverso, leggermente meno esaustivo per dominio
- Moz free tier è molto limitato

**Come risolvere**:
- Per "salute del profilo backlink", **Ahrefs è il riferimento**
- Per detect di backlink tossici, usa **entrambi** Ahrefs + Semrush e prendi l'intersezione (più conservativo)
- Per growth/loss trend, fidati di un solo tool per coerenza temporale

**Cosa scrivere**:
> "Profilo backlink (riferimento Ahrefs): 850 referring domains, DR 42. Crescita +12% in 12 mesi. Cross-check con Semrush conferma trend (720 RD, AS 38)."

---

### 3. Posizione SERP per una keyword

**Sintomo**: GSC dice posizione media 8.4. Semrush rank tracker dice 12. Ahrefs dice 10.

**Perché**:
- GSC è una **media pesata su tutti i geo/device/personalizzazioni** dove appari
- Semrush e Ahrefs prendono **snapshot** da location specifiche (default desktop USA)
- Per query con SERP volatile, la differenza può essere enorme

**Come risolvere**:
- Per query target di mercato locale (es. Italia), **configura il rank tracker** di Semrush/Ahrefs su Italia + IT
- Per "performance reale" con tutti gli utenti, **GSC è la fonte primaria**
- Per "performance in geo specifica", usa Semrush/Ahrefs con il giusto location setting

**Cosa scrivere**:
> "Posizione media GSC ultimo 28d: 8.4 (italia, mix desktop/mobile). Rank tracker Semrush (Italia desktop) la colloca a 12. La discrepanza è coerente con SERP feature (PAA + AI Overview che spostano la posizione 'classica')."

---

### 4. Indexed pages

**Sintomo**: GSC dice "indexed" 1.840. site:dominio in Google dice "circa 2.300". Crawl Screaming Frog/Semrush dice 3.150 URL accessibili.

**Perché**:
- `site:` operator è una stima molto imprecisa, da non usare per decisioni
- GSC Index Coverage è la fonte autoritativa
- La differenza tra crawl (3.150 URL accessibili) e indexed (1.840) è il vero dato di salute: 41% delle pagine non indicizzate.

**Come risolvere**:
- Sempre **GSC Coverage** per "indexed real"
- Per "indicizzabili totali", il crawl interno
- La differenza è il tuo **technical debt di indicizzazione** → indagare su "Excluded" reasons in GSC

**Cosa scrivere**:
> "Indexed pages (GSC Coverage): 1.840. Crawl interno: 3.150 URL accessibili e indicizzabili. Gap: 41% delle pagine non indicizzate. Cause principali da Coverage: 'Crawled - not indexed' (820), 'Discovered - not indexed' (310), 'Duplicate' (180). Investigare prioritariamente."

---

### 5. Site Audit issues count

**Sintomo**: Semrush Site Audit rileva 47 errori critici. Ahrefs Site Audit ne rileva 28. Screaming Frog ne mostra 35. Numeri diversi.

**Perché**:
- Ogni tool ha la sua tassonomia di "error vs warning vs notice"
- Frequenza di crawl diversa
- Profondità di crawl diversa (fino a quante pagine)

**Come risolvere**:
- **Non sommare i numeri** — è meaningless
- Concentrati sulle **categorie di issue** che entrambi i tool segnalano (segno che il problema esiste)
- Su 1 issue critica concordata → urgente. Su issue segnalata da uno solo → da validare manualmente

**Cosa scrivere**:
> "Site Audit consolidato (Semrush + Ahrefs, intersezione): 18 errori critici concordi e 24 warning. Issue principali concordi: redirect chains (12), missing canonical (8), duplicate content (15)."

---

### 6. Traffic stimato

**Sintomo**: Semrush stima 12k organic monthly. Ahrefs 8k. SimilarWeb 18k. GA4 reale: 22k.

**Perché**:
- Tutti i tool esterni **sottostimano** il traffico reale (vedono solo top keyword)
- GA4 + GSC sono fonte primaria
- SimilarWeb panel-based, fluttuante

**Come risolvere**:
- Se hai GA4: **GA4 è verità** per traffico totale, **GSC** per traffico SEO disambiguato
- Senza accesso GA4: presenta range con disclaimer chiaro
- Per **competitor** (dove non hai GA4), usa il valore più alto dei tool esterni come "almeno" (i numeri reali sono ancora più alti)

**Cosa scrivere**:
> "Traffico organico mensile (GA4 + GSC, ultimi 90gg): ~22k sessioni / mese. Stime esterne (Semrush 12k, Ahrefs 8k) sottostimano del 45-65% — tipico, perché i tool vedono solo le top 5-10% delle keyword."

---

### 7. Competitor

**Sintomo**: Cliente dice "i miei competitor sono X, Y, Z". Semrush "Organic Competitors" mostra A, B, C (e Y).

**Perché**:
- I competitor di brand/business sono diversi dai competitor SERP
- Spesso il cliente non sa chi davvero gli sottrae traffico

**Come risolvere**:
- Identifica **3-5 competitor SERP reali** dai tool, ortogonalmente alla lista cliente
- Includi 1-2 dei "competitor brand dichiarati" come confronto
- Spiega al cliente la differenza nel report

**Cosa scrivere**:
> "Competitor SERP reali (per overlap keyword >100): A.com (320 keyword in comune), B.com (240), C.com (180). I competitor brand dichiarati Y.com sono confermati (95 keyword in comune); X.com e Z.com hanno overlap minimo (<20 keyword) e non rappresentano una minaccia SEO diretta."

---

## Principio generale: dichiarare confidenza

Per ogni affermazione di dato, classifica:

| Confidenza | Quando |
|---|---|
| **Alta** | 2+ fonti concordi + dato di prima parte (GSC/GA4) |
| **Media** | 1 fonte + 1 cross-check qualitativo, oppure dati storici stabili |
| **Bassa** | 1 sola fonte di terze parti, o dato volatile |

**Non scrivere mai un numero senza fonte.** "Il sito ha 42 pagine senza canonical" → da dove viene? Aggiungi "(Semrush Site Audit, crawl 2026-04-30, depth 5)".

---

## Quando i dati sono troppo conflittuali per concludere

Se 3 fonti danno 3 numeri molto diversi e nessuno è autoritativo, **non concludere**: dichiara l'incertezza e proponi un'azione di chiarimento.

Esempio:
> "Il volume per la keyword 'X' è incerto: Semrush 4.400, Ahrefs 1.200, Google Trends mostra trend stabile ma senza valore assoluto. Raccomandazione: pubblicare un articolo pilota di copertura ottimale (M effort) e valutare le impressioni reali GSC dopo 60 giorni prima di scalare la strategia su questo cluster."

Questo è meglio che inventare un numero o nascondere l'incertezza.
