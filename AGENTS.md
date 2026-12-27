# AGENTS.md: Make a site link look good in Telegram and Viber

DevGuide task: https://devguide.com.ua/en/practice/og-meta-share-preview · starter v1.3.0-en · category: website

1. The shared DevGuide rules (work, checks, solution passport, preview, submission). Read them at the start,
   before the checks and before the submission:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.en.md
   If the address is not available: first ask the student to explain the task in their own words and do not start without it,
   keep PROGRESS.md, and at the end create devguide/solution.json and devguide/media/preview.webp (a real screenshot).
   Do not write down secrets or private data.
2. The requirements of this task are in README.md.
3. Checks for `checks` in devguide/solution.json (id: what to check):

- site-navigation: All 4 pages open, the menu works, the design is unchanged.
- unique-metadata: Unique titles/descriptions within the length limits; no duplicates.
- social-metadata: All pages have the full set of canonical, Open Graph and Twitter Card.
- share-image-icons: The image and icon files open and have the needed formats, sizes and weight; the favicon is visible in the browser tab.
- https-links: After a permitted publication, the HTTPS addresses of pages and files match the real URLs.
- messenger-preview: After a permitted publication, the real card is checked by hand in Telegram or Viber.

Passport: `task.slug` = `og-meta-share-preview`, `task.version` = `1.3.0`.
