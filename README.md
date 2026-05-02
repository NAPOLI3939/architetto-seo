# Architetto SEO Audit

Plugin per Claude Code che fornisce uno skill da **Senior SEO Auditor & SEO Architect**: esegue audit SEO completi, basati su dati concreti, e produce piani d'azione prioritizzati.

## Cosa fa

- Orchestra (non duplica) i plugin SEO già installati: `claude-seo`, `searchfit-seo`, `seo-geo`, `toprank`
- Integra i connettori MCP per dati live: GSC, GA4, Semrush, Ahrefs, DataForSEO
- Segue un workflow strutturato in 7 step: briefing → crawl → segnali → competitor → issue → prioritizzazione → roadmap
- Per ogni issue produce: cosa, perché, evidenza, come risolverla, priorità, sforzo, impatto, confidenza, owner
- Output decisionale, niente eufemismi, raccomandazioni operative

## Installazione

```
/plugin marketplace add <user>/architetto-seo
/plugin install architetto-seo@architetto-seo
```

Sostituisci `<user>` con il proprietario del repo GitHub.

## Uso

Si attiva automaticamente su richieste tipo "audit SEO di X", "perché non rankamo", "review SEO sito", "controlla SEO". Anche invocabile esplicitamente.

## Struttura

```
architetto-seo/
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
└── skills/
    └── architetto-seo-audit/
        ├── SKILL.md
        ├── references/        (workflow, template, plugin map)
        └── evals/             (test cases)
```

## License

MIT
