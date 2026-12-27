# RemontTech Lviv: a DevGuide starter kit (v1.3.0)

A practice website of a fictional repair shop. The task: make a neat link card for Telegram and Viber without changing the website design. The data and prices are samples; do not add made-up addresses, phone numbers, prices or warranties.

Slug: `og-meta-share-preview`. Materials version: `1.3.0`.

## DevGuide standards
Shared rules for the work, the checks, the solution passport, the preview and the submission:
https://github.com/hukvadim/devguide-practice-standard/blob/main/v1/AGENTS.en.md
AI agent: read them at the start of the work, before the checks and before the submission.

## Contents and how to run

- index.html, services.html, prices.html, contacts.html: four HTML pages.
- styles.css: the finished design. Leave it unchanged.
- assets/logo.svg: the logo; assets/share-source.svg: a 1200×630 template.
- assets/expected-result.svg: a schematic example.
- client-brief.md: the client's facts and limits.

Open index.html in a browser. For a local check, if you have Python, run `python -m http.server 8000` in the root folder and open http://localhost:8000. API keys and paid services are not needed. The pages deliberately have repeated titles and incomplete meta tags.

## Requirements

First working version (MVP): all 4 pages have a unique `<title>` of up to 60 characters and a `<meta name="description">` of up to 155 characters; the navigation and design are kept.

Full version: every page has one correct value of each in `<head>`:

- `rel="canonical"`: the address of this very page.
- Open Graph: `og:title`, `og:description`, `og:type=website`, `og:locale=uk_UA`, `og:url`, `og:image`, `og:image:width`, `og:image:height`, `og:image:alt`.
- Twitter Card: `twitter:card=summary_large_image`, `twitter:title`, `twitter:description`, `twitter:image`.

Create `share.png` or `share.jpg` (1200×630, 300,000 bytes at most), `favicon.ico`, a 32×32 PNG and `apple-touch-icon.png` 180×180; connect the icons with the matching link tags. Use the SVG files provided.

Before a permitted publication, check the real base HTTPS address with the student; do not make up a domain. The absolute addresses canonical, og:url, og:image, twitter:image must match the real website. A local demo does not prove how the card looks in a messenger.

## Checks

- `site-navigation`: All 4 pages open, the menu works, the design is unchanged.
- `unique-metadata`: Unique titles/descriptions within the length limits; no duplicates.
- `social-metadata`: All pages have the full set of canonical, Open Graph and Twitter Card.
- `share-image-icons`: The image and icon files open and have the needed formats, sizes and weight; the favicon is visible in the browser tab.
- `https-links`: After a permitted publication, the HTTPS addresses of pages and files match the real URLs.
- `messenger-preview`: After a permitted publication, the real card is checked by hand in Telegram or Viber.
## Example of the result

![A schematic example of the link before and after](assets/expected-result.svg)

This is a mockup that explains the goal, not a real messenger screenshot and not a ready solution. For the picture use assets/share-source.svg, not the mockup.

Sources: https://ogp.me/ · https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages

Explanations: https://devguide.com.ua/en/dictionary/open-graph · https://devguide.com.ua/en/dictionary/twitter-card · https://devguide.com.ua/en/dictionary/meta-tags · https://devguide.com.ua/en/dictionary/canonical
