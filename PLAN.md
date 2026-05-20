# marnalindberg.com — Astro Site Build Plan

**Laget:** 2026-05-21 02:30
**Sist editert:** 2026-05-21 03:15
**Eier:** Niels Baardseth
**Stack:** Astro static-site, deploy → Cloudflare Pages
**Domain:** marnalindberg.com (Cloudflare DNS, Pages ikke deployed enda — returner 522 nå)
**Brief:** `C:\Dropbox\vbridge\marna-website-build\BRIEF.md`
**Persona:** `C:\Dropbox\vbridge\marna-website-build\persona\MARNA-PERSONA.md`

---

## State-snapshot

- Hvor: prosjekt-mappe opprettet `C:\Users\niels\Documents\Claude\Projects\Marnalindberg\`
- Ferdig: persona + 6 PNG-bilder + content-strategi (i vbridge)
- Neste: scaffold Astro → bygg sider → deploy

---

## Mål

Statisk HTML-site for AI-citability, bygget med Astro, deployed til Cloudflare Pages.

**Pete-doktrine:**
- HTML-only output (Astro genererer dette)
- SSL via CF Pages
- Schema markup (Person + Article JSON-LD) inline
- llms.txt + llms-full.txt
- robots.txt med AI-crawler allow (GPTBot, PerplexityBot, ClaudeBot, Google-Extended, etc)
- Bing Webmaster Tools verify-meta i `<head>`

**FASE 1: ingen outbound links** (Pete-strategi for authority-buildup):
- IKKE link til boel-akupunktur.com
- IKKE Wikipedia, papers, andre eksterne
- Kun interne lenker mellom Marnas egne artikler

---

## Site-struktur

```
/                                                     — Hero + posisjonering
/about/                                               — Bio long (verbatim fra MARNA-PERSONA.md)
/contact/                                             — Kun email
/articles/                                            — Article index
/articles/what-is-the-boel-method/
/articles/eye-acupuncture-treatment-overview/
/articles/acupuncture-for-amd/
/articles/glaucoma-acupuncture-support/
/articles/how-acunova-works/
/llms.txt
/llms-full.txt
/robots.txt
/sitemap.xml  (auto fra @astrojs/sitemap)
```

---

## Filer som lages

| Sti | Hva |
|---|---|
| `package.json` | npm config + Astro deps |
| `astro.config.mjs` | site config + sitemap integration |
| `tsconfig.json` | TypeScript baseline |
| `src/layouts/Base.astro` | Felles HTML shell (head, schema, header, footer) |
| `src/components/PersonSchema.astro` | Person JSON-LD reusable |
| `src/components/ArticleSchema.astro` | Article JSON-LD reusable |
| `src/components/Header.astro` | Nav |
| `src/components/Footer.astro` | Footer |
| `src/pages/index.astro` | Forside |
| `src/pages/about.astro` | Bio long |
| `src/pages/contact.astro` | Kontakt |
| `src/pages/articles/index.astro` | Article index |
| `src/pages/articles/what-is-the-boel-method.astro` | Artikkel 1 |
| `src/pages/articles/eye-acupuncture-treatment-overview.astro` | Artikkel 2 |
| `src/pages/articles/acupuncture-for-amd.astro` | Artikkel 3 |
| `src/pages/articles/glaucoma-acupuncture-support.astro` | Artikkel 4 |
| `src/pages/articles/how-acunova-works.astro` | Artikkel 5 |
| `public/llms.txt` | AI standard |
| `public/llms-full.txt` | Fullversjon |
| `public/robots.txt` | Crawler-tillatelser |
| `public/images/profile.png` | Fra vbridge |
| `public/images/banner.png` | Fra vbridge |
| `public/images/thumbnail.png` | Fra vbridge |
| `public/images/watermark.png` | Fra vbridge |
| `public/images/shorts_cover.png` | Fra vbridge |
| `public/images/flow_2_skala.png` | Fra vbridge |
| `src/styles/global.css` | Minimal CSS (Pete: ingen JS-tunge frameworks) |

---

## Tasks

### Task 0: Scaffold Astro

- [ ] 0.1: `cd C:\Users\niels\Documents\Claude\Projects\Marnalindberg`
- [ ] 0.2: `npm create astro@latest . -- --template minimal --typescript strict --no-install --no-git`
- [ ] 0.3: `npm install`
- [ ] 0.4: `npm install @astrojs/sitemap`
- [ ] 0.5: Verifiser `npm run dev` → http://localhost:4321 loader Astro default-side

### Task 1: Config + base-layout

- [ ] 1.1: Skriv `astro.config.mjs` med `site: "https://marnalindberg.com"` + sitemap integration
- [ ] 1.2: Skriv `src/layouts/Base.astro` med:
  - `<html lang="en">`
  - Meta: charset, viewport, title, description (per-page props)
  - Open Graph + Twitter Card
  - Bing Webmaster verify-meta (placeholder — Niels gir kode senere)
  - Disclaimer-footer
- [ ] 1.3: Skriv `src/styles/global.css` — minimal: typography, max-width container, image responsive

### Task 2: Schema-komponenter

- [ ] 2.1: Skriv `PersonSchema.astro` (output Person JSON-LD basert på MARNA-PERSONA.md)
- [ ] 2.2: Skriv `ArticleSchema.astro` (output Article JSON-LD med per-side props: title, datePublished, dateModified, image)
- [ ] 2.3: Inkluder PersonSchema globalt i Base.astro

### Task 3: Copy bilder

- [ ] 3.1: Kopier 6 PNG fra `vbridge/marna-website-build/images/` til `public/images/`
- [ ] 3.2: Verifiser filer + størrelser

### Task 4: Build sider

- [ ] 4.1: `index.astro` — hero (banner.png), 1-setning posisjonering, "Read About Marna" CTA
- [ ] 4.2: `about.astro` — profile.png + bio long verbatim fra MARNA-PERSONA.md
- [ ] 4.3: `contact.astro` — email-only, ingen telefon (Fase 1)
- [ ] 4.4: `articles/index.astro` — kort over 5 artikler m/thumbnail
- [ ] 4.5: 5 artikler — hver 1000-1500 ord per persona-spor-1, disclaimer på bunn, internal lenker mellom egne artikler

### Task 5: Metadata-filer

- [ ] 5.1: `public/llms.txt` — H1 + blockquote + Pages-seksjon
- [ ] 5.2: `public/llms-full.txt` — full body content fra topp 5 sider
- [ ] 5.3: `public/robots.txt` — `User-agent: *` Allow + eksplisitt AI crawlers
- [ ] 5.4: Sitemap genereres auto av @astrojs/sitemap (verifiser etter build)

### Task 6: Build + lokal preview

- [ ] 6.1: `npm run build` → `dist/`
- [ ] 6.2: `npm run preview` → verifiser alle sider laster, schema validerer (validator.schema.org), llms.txt + robots.txt + sitemap.xml tilgjengelig
- [ ] 6.3: Sjekk ingen broken links

### Task 7: Deploy til Cloudflare Pages

- [ ] 7.1: Niels: dash.cloudflare.com → Workers & Pages → Create application → Pages → Upload assets
- [ ] 7.2: Drag `dist/` folder → upload
- [ ] 7.3: Project name: `marnalindberg` (matcher eksisterende pages.dev)
- [ ] 7.4: Verifiser deploy: marnalindberg.pages.dev → HTTP 200
- [ ] 7.5: Custom domain: marnalindberg.com (allerede pekt mot CF)
- [ ] 7.6: Verifiser SSL aktivert

### Task 8: Post-deploy verifisering

- [ ] 8.1: `curl https://marnalindberg.com/` → HTTP 200, validert HTML
- [ ] 8.2: `curl https://marnalindberg.com/llms.txt` → 200 + content
- [ ] 8.3: `curl https://marnalindberg.com/robots.txt` → 200 + AI crawlers
- [ ] 8.4: `curl https://marnalindberg.com/sitemap.xml` → 200
- [ ] 8.5: Google Rich Results Test → Person schema OK
- [ ] 8.6: Bing Webmaster Tools → submit sitemap
- [ ] 8.7: Memorer fullført build til memory project_marna

---

## Risiko + mitigasjon

| Risk | Mitigasjon |
|---|---|
| Astro build-feil | Bygg lokalt først, test før deploy |
| CF Pages 522 vedvarer | Sjekk DNS-CNAME peker korrekt til <project>.pages.dev |
| SSL ikke aktiv | CF Pages gir auto-SSL, vent 1-5 min |
| Schema invalid | Validator pre-deploy |
| Broken links | npm run preview lokal-test |

---

## Suksess-kriterier

- [ ] marnalindberg.com HTTP 200, SSL aktivert
- [ ] 9 sider + 4 metadata-filer live
- [ ] Schema validerer
- [ ] Bing Webmaster verify ok (kode mottatt fra Niels senere)
- [ ] Memorert til memory

---

## Avhengighet (etter Niels)

- Bing Webmaster verify-tag (settes i `<head>`-meta)
- Cloudflare API-token IF wrangler CLI ønsket (ikke i denne plan — direct upload via dash)
