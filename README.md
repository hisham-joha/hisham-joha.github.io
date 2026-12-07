# Hisham Joha — Oprichter & DevOps Specialist · MnBaladna

Personal site of **Hisham Joha**, founder and DevOps specialist of [MnBaladna](https://mnbaladna.com) (من بلدنا) — the platform that connects local Arab and international shops and restaurants in the Netherlands with their customers.

🌐 **Live:** [hisham-joha.github.io](https://hisham-joha.github.io)

---

## Concept: *The Root*

As DevOps, Hisham is literally `root`. The page starts from one node — Hisham — and everything MnBaladna branches from it, in the MnBaladna brand: orange `#FF8400`, green `#90CA45`, Poppins, orbit rings and the Dutch-houses skyline.

## Sections

| # | Section | What it shows |
|---|---------|---------------|
| 01 | Hero | Name, role, one-line story, links |
| 02 | Verhaal / Story | From one web shop to a platform, quote, timeline (2017 → now) |
| 03 | Numbers | Cities, languages, services, apps, since 2021 |
| 04 | Stamboom / Tree | Hisham → MnBaladna → customers · shop owners · couriers |
| 05 | Apps | Customer, Store and Delivery apps with real screenshots and store links |
| 06 | Pers / Press | Omroep Almere, FoodClicks, Twinkle |
| 07 | Contact | Email, tech profiles, all MnBaladna socials |

## Languages

Dutch (default), English and Arabic (RTL). Switch with the buttons in the header, or link directly:

- `/` — Nederlands
- `/?lang=en` — English
- `/?lang=ar` — العربية

The choice is remembered in `localStorage`. All copy lives in the `T` object at the bottom of `index.html`.

## Structure

```
hisham-joha.github.io/
├── index.html        # HTML, CSS, JS and translations — no build step
└── assets/img/       # photo, MnBaladna logo/mark, app icons & screenshots, skyline, OG image
```

## SEO

- `schema.org/Person` JSON-LD linked to the MnBaladna `Organization`, with press coverage as `subjectOf`
- Open Graph / Twitter card (`assets/img/og-image.jpg`)
- `hreflang` alternates for nl / en / ar

## Local preview

```bash
git clone https://github.com/hisham-joha/hisham-joha.github.io.git
cd hisham-joha.github.io
python3 -m http.server 8000   # open http://localhost:8000
```

---

© Hisham Joha · Oprichter van MnBaladna
