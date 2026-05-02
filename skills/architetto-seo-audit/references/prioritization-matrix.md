# Matrice di Prioritizzazione

Come decidere cosa va prima e cosa dopo, in modo difendibile. Questa è la differenza tra un audit "lista di 80 cose" inutile e un audit che muove il business.

---

## Le 4 dimensioni

Per ogni issue, valuta:

### 1. Severità
| Livello | Definizione |
|---|---|
| **Critico** | Blocca indicizzazione, espone a penalty, distrugge revenue attivo, problema legale/sicurezza. Va risolto SUBITO. |
| **Alto** | Causa perdita misurabile di traffico/ranking/conversioni in modo continuativo. Va risolto entro 30 giorni. |
| **Medio** | Riduce performance ma non blocca. Va risolto entro 90 giorni. |
| **Basso** | Best practice non rispettata, impatto marginale. Roadmap >90 giorni o "se avanza tempo". |

**Esempi Critico**:
- Tutto il sito con `<meta name="robots" content="noindex">`
- robots.txt che blocca asset CSS/JS critici
- Manual action o algorithmic penalty visibile
- Sito hackato / contenuto spam iniettato
- Schema falso (cloaking, rating fake, fake price)
- Mixed content su pagine con form credenziali
- Migrazione fallita: redirect rotti su 80% del traffico organico

**Esempi Alto**:
- CWV fail su 60% delle pagine top traffic
- Cannibalizzazione su keyword commerciali principali
- Sitemap con 60% URL non indicizzati
- Backlink loss del 30%+ in 3 mesi senza spiegazione
- 500+ broken backlink mai redirezionati
- Hreflang errati su sito multi-lingua

**Esempi Medio**:
- Title generici / non ottimizzati su 30% delle pagine
- Internal linking debole (orphan pages senza link interni)
- Schema mancante su pagine prodotto
- Contenuti vecchi (>2 anni) mai aggiornati su top traffic
- Mobile usability minor issue (touch target piccoli)

**Esempi Basso**:
- Title leggermente sopra i 60 caratteri
- Alt text mancante su immagini decorative
- Sitemap.xml non listata in robots.txt (ma comunque inviata in GSC)
- Schema BreadcrumbList mancante su sito small

### 2. Impatto previsto
Stima qualitativa dell'effetto sul KPI primario del cliente, NON quantitativa (a meno di benchmark documentabili).

| Livello | Significato |
|---|---|
| **Alto** | Move-the-needle: si vede in GSC/GA4 entro 30-60 giorni se eseguito correttamente |
| **Medio** | Miglioramento misurabile a 60-90 giorni |
| **Basso** | Miglioramento marginale o di lungo periodo |

### 3. Sforzo
| Sigla | Tempo | Esempi |
|---|---|---|
| **S** | ≤ 4 ore | Update title/meta su una pagina, fix robots.txt, push sitemap, aggiungere FAQ schema, fixare 1 redirect |
| **M** | 1-3 giorni | Refresh di 5-10 pagine, fix CWV su template, schema su tutte le product pages, internal linking massivo |
| **L** | 1-2 settimane | Migrazione URL parziale, content cluster nuovo (5 articoli), link building outreach 1 round, programmatic SEO setup |
| **XL** | >2 settimane | Re-architecture, internazionalizzazione, refactor JS rendering, programmatic SEO scale, link building enterprise |

### 4. Confidenza
Quanto sei sicuro che l'impatto previsto si manifesterà?

| Livello | Significato |
|---|---|
| **Alta** | Dati supportano la diagnosi da almeno 2 fonti; intervento è best practice consolidata |
| **Media** | Una sola fonte o intervento meno "canonico"; testare prima di scalare |
| **Bassa** | Diagnosi basata su segnali deboli o intervento speculativo |

---

## Score RICE-like

Formula:

```
Score = (Reach × Impact × Confidence) / Effort
```

Scale:
- **Reach** (1-10): quante pagine/utenti tocca? 1=singola URL marginale, 10=tutto il sito
- **Impact** (1-10): mappato da Alto/Medio/Basso → 8/5/2
- **Confidence** (0-1): Alta=1.0, Media=0.7, Bassa=0.4
- **Effort** (1-10): S=1, M=3, L=6, XL=10

**Esempio**:
- Issue: "Ottimizzare meta description su top 20 pagine impressioni"
- Reach: 6 (top 20 pagine, ~40% del traffico organico totale)
- Impact: 5 (Medio — CTR boost, limite max stimato +20%)
- Confidence: 1.0 (dati GSC chiari)
- Effort: 3 (M — 1 giorno e mezzo)
- Score: (6 × 5 × 1.0) / 3 = **10**

Vs.

- Issue: "Re-architecture tutta la sezione blog in cluster"
- Reach: 8
- Impact: 8 (Alto)
- Confidence: 0.7 (Media — dipende dall'esecuzione)
- Effort: 10 (XL)
- Score: (8 × 8 × 0.7) / 10 = **4.5**

Quindi il primo intervento ha priorità maggiore — pur essendo meno ambizioso — perché ROI per ora investita è migliore.

---

## Eccezioni alla formula

**Le issue Critiche vanno SEMPRE in cima**, indipendentemente dal Score. Una penalty manuale ha "Score 4" matematicamente ma è prima priorità assoluta perché distrugge il business.

**Issue con dipendenze** vanno re-ordinate per rispettare la sequenza tecnica:
- Es. fix CWV deve precedere ottimizzazione meta tag (perché un sito lento non beneficia del CTR boost)
- Migrazione URL deve precedere link building (sennò sprechi link verso URL che cambieranno)

**Quick Wins** (Score alto + Effort S) vanno comunque eseguiti per primi, anche se ci sono interventi con Score più alto ma Effort L/XL: i quick win generano momentum, evidenza per il cliente e cassa per finanziare i progetti grandi.

---

## Heuristics utili per la prioritizzazione

- **Effort: S, Impact: Alto/Medio** → sempre Quick Win, fai entro 7 giorni
- **Effort: XL, Confidence: Bassa** → quasi mai (rischio troppo alto rispetto al ritorno incerto)
- **Reach: 1, Impact: Alto** → solo se URL ad altissimo valore (es. pagina prodotto top revenue)
- **Confidence: Bassa, Effort: M+** → fare un test pilota prima (un'URL/sezione campione) e poi scalare

---

## Pacchetti di intervento (raggruppamento per esecuzione)

Spesso ha senso raggruppare issue simili in "pacchetti" di lavoro per ammortizzare il setup:
- **Pacchetto Title/Meta Top Traffic**: tutte le issue di title/meta sulle top 50 pagine GSC → un singolo blocco di lavoro M
- **Pacchetto Schema**: tutti gli schema mancanti su template prodotto/articolo → un singolo blocco M
- **Pacchetto CWV**: tutte le ottimizzazioni di velocità sul template principale → blocco L
- **Pacchetto Internal Linking**: sweep completo di link interni con tool → blocco S/M

I pacchetti tendono a essere più efficienti dello sparpagliare interventi individuali.

---

## Cosa NON fare

- **Non prioritizzare per "sforzo facile"** se l'impatto è zero. Compilare alt-text su 1000 immagini decorative è "facile" ma sposta nulla.
- **Non prioritizzare per "cose belle da avere"** (es. dashboard fancy, refactor codice, micro-ottimizzazioni schema secondarie) prima dei fondamentali.
- **Non lasciare le issue Critiche in fondo** "perché tecniche complicate". Se sono critiche, vanno risolte. Punto.
- **Non promettere ROI specifico in %** senza benchmark. È un classico modo di perdere credibilità (e clienti).
