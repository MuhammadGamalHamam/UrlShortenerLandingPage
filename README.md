# UrlShortenerLandingPage

> Shortly URL shortener landing page - shorten links, copy them and track advanced statistics - a Frontend Mentor challenge built with HTML, CSS and JavaScript.

![HTML](https://img.shields.io/badge/HTML-Static-E34F26)
![CSS](https://img.shields.io/badge/CSS-Plain-1572B6)
![Platform](https://img.shields.io/badge/Platform-Web-0175C2)

## What is it?

Built as a Frontend Mentor challenge solution: a landing page for "Shortly", a link-shortening service. It has a header with navigation, a hero, a shorten form that calls a real shortening API, an "Advanced Statistics" section, a "Boost your links today" call to action, and a footer.

## Features

- Header with logo, navigation (Features, Pricing, Resources), Login / Sign Up links and a mobile hamburger menu
- Hero: "More than just shorter links" with a working illustration
- Shorten form: paste a link, hit "Shorten It!" and get a short link back with a Copy button
- Advanced Statistics: Brand Recognition, Detailed Records, Fully Customizable
- Boost CTA: "Boost your links today" with a "Get Started" button
- Footer with Features / Resources / Company columns and social icons

## Tech stack

| Layer | Technology |
|---|---|
| Markup | HTML (`index.html`, 187 lines) |
| Styling | CSS (`css/style.css`) |
| JavaScript | Vanilla JS (`js/main.js`, 119 lines) - fetch + copy to clipboard |
| API | shrtco.de (`https://api.shrtco.de/v2/shorten`, no API key) |
| Icons | Font Awesome 5.12.0-2 via cdnjs (with SRI) |

## Getting started

No build step - open `index.html` in a browser, or serve the folder with any static server:

```bash
git clone https://github.com/MuhammadGamalHamam/UrlShortenerLandingPage.git
cd UrlShortenerLandingPage
```

## Project structure

```
index.html        # Nav, hero, shorten form, statistics, boost CTA, footer
css/style.css     # All styles
js/main.js        # Shorten flow (119 lines)
images/           # Logo, icons, hero illustration, backgrounds (16 files)
design/           # Frontend Mentor design files
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
