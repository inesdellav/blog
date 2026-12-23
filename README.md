# Colori Mancanti

Blog personale di Ines Della Vedova. Sito statico in [Hugo](https://gohugo.io/), tema
[Anubis2](https://github.com/hugo-theme-anubis2/hugo-theme-anubis2) (`themes/anubis2`, incluso nel
repo), pubblicato su GitHub Pages.

- Sito: <https://www.colorimancanti.it/>
- Lingua: italiano (`defaultContentLanguage = 'it'`), contenuto non in sottocartella → gli URL stanno in radice.

## Requisiti

Hugo **extended** ≥ 0.168.0. (L'extended serve solo se aggiungi CSS in SCSS: il tema compila i suoi
`.css` direttamente. Il tema dichiara `min_version = 0.158.0`.)

```bash
# macOS
brew install hugo
# Debian/Ubuntu
sudo dpkg -i hugo_extended_0.168.0_linux-amd64.deb
```

## Comandi

```bash
hugo server -D                            # dev server su http://localhost:1313/
hugo --minify --gc                        # build in public/
```

## Struttura

```
hugo.toml                  # configurazione sito (lingua, menu, params.anubis2)
content/
  about.md                 # pagina "Chi sono?"
  posts/                   # sezione blog (elencata in home e in /posts/)
  archive/_index.md        # pagina /archive/ (template in layouts/archive/section.html)
i18n/it.yaml               # stringhe di interfaccia in italiano (il tema ha en/zh/…, non it)
layouts/
  archive/section.html     # archivio per mese (il tema non ne ha uno)
  _partials/head/favicons.html  # favicon.svg + apple-touch-icon
static/                    # favicon, apple-touch-icon, icone PWA, CNAME
themes/anubis2/            # tema Anubis2 vendored (non è un submodule)
.github/workflows/deploy.yml
```

## Note sul tema

- Il tema è **vendored**: sono file normali del repo, non un submodule. Aggiornarlo significa
  riscaricarlo e sostituire la cartella; per non perdere nulla, tieni le personalizzazioni in
  `layouts/`, `assets/`, `i18n/`, `static/` di sito (hanno precedenza sul tema).
- Configurazione del tema sotto `[params.anubis2]` in `hugo.toml`, con chiavi **minuscole**
  (es. `enablecolorthemeswitcher`, `colortheme = 'auto'`). Elenco completo: `themes/anubis2/PARAMS.md`.
- CSS/JS personalizzati: metti i file in `assets/css/` e `assets/js/` e dichiarali in
  `[params.anubis2] customcss` / `customjs` (non serve toccare il tema).
- Non c'è ricerca interna: il tema non la prevede (Zen usava FlexSearch + Algolia, rimossi).

## Deploy

`.github/workflows/deploy.yml` costruisce il sito con Hugo e lo pubblica su GitHub Pages
(`actions/upload-pages-artifact` + `actions/deploy-pages`) a ogni push su `main`.

L'URL di destinazione è in `baseURL` dentro `hugo.toml`:
`https://www.colorimancanti.it/`. Il dominio personalizzato è dichiarato in `static/CNAME`
(che Hugo copia in `public/`), quindi non serve rinominare il repository.

Per il dominio servono, una volta sola, lato DNS e GitHub:

1. In `inesdellav.github.io` (o `<user>.github.io`) crea un record `CNAME` per `www` →
   `<user>.github.io`.
2. Per l'apice `colorimancanti.it`, aggiungi il redirect/`A` record verso gli IP di GitHub Pages.
3. In **Settings → Pages** imposta *Custom domain* = `www.colorimancanti.it` e attiva
   *Enforce HTTPS*.
