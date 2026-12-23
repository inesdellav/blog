# AGENTS.md

Guida per agenti AI che lavorano in questo repo. Per gli umani vedi `README.md`.

## Cos'è

Blog personale statico: **Hugo** (≥ 0.168.0, extended) + tema **Anubis2** (`themes/anubis2`,
incluso nel repo) + **GitHub Pages** via Actions. Nessun Node/Bun, nessun bundler.

- URL: <https://www.colorimancanti.it/> — `baseURL` in `hugo.toml`, dominio in `static/CNAME`.
- Lingua: italiano, `defaultContentLanguage = 'it'`, contenuti in `content/` (non in sottocartella lingua).
- Tema a monte: <https://github.com/hugo-theme-anubis2/hugo-theme-anubis2> (vendored, v1.11.1).
  Gli override del sito stanno in `layouts/`.

## Comandi

```bash
hugo server -D                            # dev server
hugo --minify --gc                        # build in public/
```

Non c'è un runner di test: la verifica è `hugo --minify --gc` che deve finire senza errori.

## Mappa del codice

| Percorso | Ruolo |
|---|---|
| `hugo.toml` | Config: `baseURL`, lingua, menu, `params` (autore), `[params.anubis2]` |
| `content/about.md` | Pagina "Chi sono?" (`layouts/page.html` del tema) |
| `content/posts/` | Sezione blog; la home elenca `where .RegularPages "Type" "in" site.Params.mainSections` |
| `content/archive/_index.md` | Pagina `/archive/`, raggruppata per mese da `layouts/archive/section.html` |
| `i18n/it.yaml` | Stringhe UI in italiano (il tema ha en/zh/…, non it) |
| `layouts/archive/section.html` | Template archivio (il tema non ne fornisce uno) |
| `layouts/_partials/head/favicons.html` | Override: `favicon.svg` + `apple-touch-icon` (il tema linka un `favicon.ico` inesistente) |
| `static/` | favicon, apple-touch-icon, icone PWA, `CNAME` |
| `themes/anubis2/` | Tema Anubis2 vendored (**non modificare**: gli override vanno in `layouts/`, `assets/`, `i18n/`) |
| `.github/workflows/deploy.yml` | Build Hugo + deploy su Pages |

## Invarianti

1. **Non modificare `themes/anubis2/`**: sovrascrivi in `layouts/` / `assets/` / `i18n/` / `static/`,
   che hanno precedenza sul tema. Così un aggiornamento del tema = sostituire la cartella.
2. **Chiavi `[params.anubis2]` minuscole.** Il tema rifiuta/avvisa sulle chiavi camelCase e sui
   vecchi `params.*` a livello di sito (es. `params.colorTheme`, `params.rssIcon`): usa sempre
   `params.anubis2.*`. Elenco valido in `themes/anubis2/PARAMS.md`.
3. **Radice del sito.** Il sito vive in radice sul dominio personalizzato `www.colorimancanti.it`;
   `baseURL` deve restare `https://www.colorimancanti.it/` e `static/CNAME` deve contenere
   `www.colorimancanti.it`.
4. **Niente ricerca interna.** Anubis2 non ha ricerca: non reintrodurre `outputs`/FlexSearch/Algolia
   (erano roba del vecchio tema Zen).
5. **Contenuti.** Frontmatter YAML: `title` obbligatorio (senza titolo il post esce con il titolo
   vuoto); `date`, `description`, `categories`, `tags` opzionali. Articoli in `content/posts/`.
6. **`robots.txt`** viene dal tema: in produzione `Disallow:` è vuoto (indicizzabile), in sviluppo
   `Disallow: /`. Non aggiungere un override in `layouts/` se non è voluto.
