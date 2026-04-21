# Krešo Murgić — Korporativna sigurnost u turizmu

Landing page za vanjskog menadžera korporativne sigurnosti u turističkom sektoru.

## Tech

- [Astro 5](https://astro.build) — statički build
- [Tailwind CSS v4](https://tailwindcss.com) (via Vite plugin)
- [@astrojs/sitemap](https://docs.astro.build/en/guides/integrations-guide/sitemap/)
- Netlify (hosting + Forms)

## Lokalni razvoj

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # produkcijski build u dist/
npm run preview  # pregled buildanog outputa
```

Node verzija: `20` (vidi `.nvmrc`).

## Deploy na Netlify

### Opcija A — Git-based (preporučeno)

1. Push repo na GitHub / GitLab / Bitbucket.
2. U Netlifyju: **Add new site → Import existing project** → odaberi repo.
3. Build postavke se same učitaju iz `netlify.toml`:
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Node 20
4. Klik **Deploy**.

### Opcija B — Netlify CLI

```bash
npm i -g netlify-cli
netlify login
netlify init      # poveži s novim ili postojećim siteom
netlify deploy --build --prod
```

### Opcija C — Drag & drop

`npm run build` pa drag-and-drop `dist/` foldera u Netlify dashboard.

## Netlify Forms

Kontakt forma je već konfigurirana:

- `name="contact"`, `data-netlify="true"`, honeypot polje
- Submit redirecta na `/hvala`
- Submissions dostupni u Netlify dashboardu pod **Forms → contact**

Da bi se primale obavijesti na email: **Site settings → Forms → Form notifications**.

## Što zamijeniti prije produkcije

| Što                              | Gdje                                                        |
| -------------------------------- | ----------------------------------------------------------- |
| Domena (`kresomurgic.hr`)        | `astro.config.mjs`, `public/robots.txt`, `Layout.astro`     |
| Email (`kontakt@kresomurgic.hr`) | `src/components/Contact.astro`                              |
| LinkedIn URL                     | `src/components/Contact.astro`                              |
| OG slika `og-image.jpg`          | `public/og-image.jpg` (1200×630)                            |
| Tekst u "O meni"                 | `src/components/About.astro` (godine iskustva, bio)         |

## Struktura

```
src/
  layouts/Layout.astro     # SEO, OG, JSON-LD, fontovi
  components/              # Modularne sekcije
  pages/
    index.astro            # Landing
    hvala.astro            # Thanks page (form submit)
  styles/global.css        # Tailwind + design tokeni
public/                    # Statički assets
astro.config.mjs           # Sitemap, prefetch, kompresija
netlify.toml               # Build + headers + cache
```
