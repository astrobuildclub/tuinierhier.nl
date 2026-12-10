# tuinierhier.nl

> Nieuwe website voor Tuinierhier (Eefje Peddemors), tuinfluencer: over Eefje, diensten, nieuws en contact. Vervangt de huidige Webflow-site.

| | |
|---|---|
| **Klant** | Tuinierhier (contactpersonen: zie Notion) |
| **Bedrijf** | MIERAS |
| **Status** | WIP: Astro-versie staat op Netlify, tuinierhier.nl draait nog op Webflow |
| **Live** | https://tuinierhier.nl (nog Webflow, die stuurt nu door naar `www`) |
| **Netlify** | team All This, site `tuinierhier` |
| **CMS** | geen: statische site, nieuws als Markdown in de repo |
| **Repo** | [github.com/astrobuildclub/tuinierhier.nl](https://github.com/astrobuildclub/tuinierhier.nl) |
| **Notion** | [Repo-inventaris → tuinierhier.nl](https://app.notion.com/p/3f3a14629244814993eae1ce2c957353) |

## Stack

- Astro 7 · Node 22 (`.nvmrc`) · static (`output: 'static'`)
- Styling: SCSS met Utopia (fluid type/space) en Tailwind 4 (`src/styles/tailwind.css`) · Fonts: Manrope (zelf gehost), new-spirit en anchor-web (Typekit)
- Animatie: GSAP (ScrollTrigger) en Lenis (smooth scroll), met `prefers-reduced-motion`
- Consent: volgens `_standards/CONSENT.md` (geen banner nodig) · Statistiek: geen · Hosting: Netlify

## Lokaal starten

```bash
nvm use
npm install
npm run dev            # http://localhost:4321
```

Overige scripts: `npm run build` (draait eerst `astro check`), `npm run preview`.

### Environment-variabelen

Geen.

## Structuur

```
src/
  components/   animations/, common/, features/ (blog, seo), layout/, sections/
  content/      nieuws/ (berichten), teksten/ (vaste teksten), links.json
  data/         siteData.json (site-naam, OG-beeld)
  lib/          nieuws.ts, teksten.ts (ophalen en sorteren)
  js/           jsonLD.js, nav.js, utils.js
  layouts/      MainLayout, MainHead, NieuwsPost
  pages/        index, nieuws/, rss.xml
  styles/       SCSS: reset, typography, utopia, variables
public/         robots.txt, llms.txt, favicon, fonts, video en beelden
```

## Content en CMS

- Geen CMS. Alle vaste teksten staan als Markdown in `src/content/teksten/` (zie "Teksten bewerken" hieronder).
- Nieuws: een Markdown-bestand per bericht in `src/content/nieuws/`. De bestandsnaam is de URL (`/nieuws/<slug>`). Frontmatter:

  ```yaml
  title: "Titel (ook de <title> van de pagina)"
  description: "Intro onder de titel en meta-description"
  pubDate: 2023-10-07T12:00:00Z   # nieuwste eerst; zelfde dag → sorteer met de tijd
  heroImage:
    src: "../../assets/blog/foto.jpg"
    alt: "Beschrijf wat er op de foto te zien is"
  links:                          # optioneel, onder het bericht
    - label: "grijsgroen.org"
      url: "https://grijsgroen.org/aflevering-6/"
  ```

  Afbeeldingen in de tekst: `![alt](../../assets/blog/foto.jpg)`, dan maakt Astro er WebP in de juiste maten van. Een wijziging start een Netlify-build; werk ook `public/llms.txt` bij.
- Home toont de nieuwste 3 berichten met "Laad meer" (per 3) en "Bekijk archief" eronder; `/nieuws` toont alles.
- Sanity is niet nodig (zie Notion). `~/Code/_standards/SANITY.md` geldt hier niet.

### Teksten bewerken

Alle vaste teksten staan als Markdown in `src/content/teksten/`. Gewoon de tekst aanpassen; lege regel = nieuwe alinea, `[tekst](url)` = link.

| Bestand | Waar op de site |
|---|---|
| `sidebar.md` | Witte zijbalk, bovenaan (mobiel: footer) |
| `intro-links.md` · `intro-rechts.md` | Blauwe intro, linker- en rechterkolom (laatste alinea rechts is iets minder vet) |
| `diensten.md` | Kop "Diensten" (`titel`) |
| `diensten/*.md` | Eén dienst per bestand: `titel`, `intro` (vet), tekst = body, `volgorde` |
| `contact.md` | Groene sectie: `label` ("samenwerken?"), `titel`, tekst = body |
| `privacy.md` | Pagina `/privacy` (link in de footer): `titel`, `intro`, `bijgewerkt` (datum), tekst = body. Opmaak als een nieuwsbericht (`src/styles/prose.scss`) |
| `../links.json` | Instagram, LinkedIn, e-mail: één lijst voor zijbalk én contact (`volgorde`) |

Nieuwe dienst: kopieer een bestand in `diensten/` en pas `volgorde` aan.

### Hero-video

Achtergrond van de hero: gedimd, uitgezoomd bij scrollen, zonder geluid, in een lus. Hij hoeft dus niet scherp te zijn, wel licht. Huidig: `bloemenhommel-desktop.mp4` (1280×720, 1,4 MB) en `bloemenhommel-mobile.mp4` (408×720, 0,5 MB), gemaakt met de presets hieronder vanaf de oude transcode van 3,4 MB. Alleen MP4: een WebM vanaf deze bron werd groter (2 MB).

| | Desktop (liggend) | Mobiel (staand, optioneel) | Poster |
|---|---|---|---|
| Bestand | `bloemenhommel-desktop.mp4` (+ evt. `.webm`) | `bloemenhommel-mobile.mp4` | `bloemenhommel-poster.jpg` |
| Afmeting | 1280×720 (16:9) | 720×1280 (9:16), midden uitgesneden | 1280×720 |
| Duur | 6–10 s, naadloze lus | idem | eerste frame |
| Framerate | 25 fps, constant | 25 fps | |
| Codec | MP4: H.264 High · WebM: VP9 | idem | JPG, kwaliteit ~75 |
| Geluid | **geen audiospoor** | geen | |
| Doel | MP4 ≤ 1,2 MB · WebM ≤ 0,9 MB | ≤ 0,8 MB | ≤ 120 kB |

**Handbrake-presets:** importeer [`docs/video/handbrake-presets.json`](docs/video/handbrake-presets.json) (*Presets → Import from File*). Dan heb je een map "Tuinierhier website" met *Website desktop (MP4)*, *Website mobiel (MP4, 9:16)* en *Website desktop (WebM)*. Start altijd vanaf het origineel, niet vanaf de huidige transcode. Bij de mobiele preset hangt de uitsnede af van de bron. Zet hem in het tabblad *Dimensions* bij *Cropping: Custom*, links én rechts:

| Bron | Links/rechts | Uitvoer |
|---|---|---|
| 1280×720 (huidige transcode, staat in de preset) | 437 | 406×720 |
| 1920×1080 | 656 | 608×1080 |
| 3840×2160 (4K) | 1312 | 720×1280 |
| Staand (telefoon) | 0 | 720×1280 |

Formule: breedte bij 9:16 = bronhoogte × 9/16, afgerond op een even getal. Uitsnede per kant = (bronbreedte − die breedte) / 2. Hoe hoger de bron, hoe scherper de mobiele versie: 406×720 is krap, maar acceptabel voor een gedimde achtergrond.

**Handmatig in Handbrake** (zelfde instellingen):

1. Preset *General → Fast 720p30* als basis.
2. **Summary:** Format MP4, ✓ *Web Optimized* (moov-atom vooraan: start sneller), ✓ *Align A/V Start*.
3. **Dimensions:** 1280×720 (mobiel: *Cropping* custom naar 9:16, dan 720×1280).
4. **Video:** Encoder *H.264 (x264)*, Framerate *25*, *Constant Framerate*, Quality *RF 28* (te blokkerig? 26), Encoder Preset *Slow*, Profile *High*, Level *4.0*.
5. **Audio:** alle sporen verwijderen.
6. WebM: zelfde instellingen, Format *WebM*, Encoder *VP9*, Quality *CQ 34*.
7. Poster: in QuickTime het eerste frame exporteren, of `ffmpeg -i hero-1280.mp4 -frames:v 1 -q:v 4 hero-poster.jpg`.

Bestanden in `public/assets/`, en in `src/components/sections/Hero.astro` de lijst `video.sources` en `video.poster` aanpassen. Mobiele versie bovenaan met `media: "(max-width: 767px) and (orientation: portrait)"`. Een WebM alleen toevoegen (vóór de MP4) als hij echt kleiner is.

## Privacy, toegankelijkheid en SEO

- Consent: geen statistiek of embeds. Manrope is zelf gehost (`@fontsource/manrope`). Typekit (new-spirit, anchor-web) blijft extern: Adobe Fonts mag je niet zelf hosten. Dat stuurt het IP-adres van bezoekers naar Adobe; staat in de privacyverklaring (`/privacy`, concept: de [haakjes] moeten nog ingevuld).
- WCAG 2.2 AA: animaties respecteren `prefers-reduced-motion` (de hero-video start dan niet); hero-video heeft een pauzeknop; skip-link naar `#inhoud`.
- SEO en AI readiness volgens `~/Code/_standards/SEO.md`: meta en Open Graph (`Seo.astro`), JSON-LD (`src/js/jsonLD.js`), sitemap (`@astrojs/sitemap`), `public/robots.txt`, `public/llms.txt` (met de hand bijhouden).

## Deploy

### Branches

| Branch | Deploy | URL |
|---|---|---|
| `main` | Productie | https://tuinierhier.netlify.app |
| `staging` | Branch deploy (goedgekeurde features, nog niet live) | https://staging--tuinierhier.netlify.app |
| PR's | Deploy preview | link in de PR |

Features gaan via een PR naar `staging`. Naar `main` alleen gebundelde releases (PR `staging → main`) en hotfixes. Deploy previews met alleen documentatie (`*.md` in de root, `.github/`) worden overgeslagen; Markdown-content in `src/content/` bouwt wel. `staging` en `main` bouwen altijd. Zie `~/Code/_standards/DEPLOY.md`.

Netlify: team All This, site [`tuinierhier`](https://app.netlify.com/projects/tuinierhier).

## Bekende issues en afspraken

- Overstap van Webflow naar Netlify staat nog open. Domein altijd zonder `www`: in Netlify `tuinierhier.nl` als primair domein, `www` stuurt door. Alleen het A-record en de `www`-CNAME wijzigen: nameservers en MX blijven staan, want de mail loopt via de huidige DNS.
- `npm audit`: 5 meldingen (moderate), één keten `css-what` → `svgo` → `astro`. Raakt alleen de build met eigen SVG's; wacht op een update van svgo/Astro. Niet `--force` gebruiken: dat zet Astro terug naar 5.15.

---

Eigenaar: MIERAS · Wat er gedaan is: zie [`CHANGELOG.md`](CHANGELOG.md) · Werkafspraken voor ontwikkelaars en AI-agents: [`AGENTS.md`](AGENTS.md)
