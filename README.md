# РемонтТех Львів — стартовий комплект DevGuide (v1.3.0)

Навчальний сайт вигаданої майстерні. Завдання: зробити охайну картку посилання для Telegram і Viber, не змінюючи дизайн сайту. Дані й ціни умовні; не додавай вигаданих адрес, телефонів, цін чи гарантій.

Slug: `og-meta-share-preview`. Версія матеріалів: `1.3.0`.

## Рішення

Гілка `main` містить виконане завдання: https://hukvadim.github.io/practice-og-meta-share-preview/
Чисті стартові файли — у тезі [v1.3.0](https://github.com/hukvadim/practice-og-meta-share-preview/tree/v1.3.0).
Стан робіт — `PROGRESS.md`, докази перевірок — `devguide/verification.md`.

## Стандарти DevGuide
Спільні правила виконання, перевірки, паспорта рішення, прев'ю та здачі:
https://github.com/hukvadim/devguide-practice-standard/blob/main/v1/AGENTS.md
AI-агенте: прочитай їх на початку роботи, перед перевіркою і перед здачею.

## Склад і запуск

- index.html, services.html, prices.html, contacts.html — чотири HTML-сторінки.
- styles.css — готовий дизайн. Залиш без змін.
- assets/logo.svg — логотип; assets/share-source.svg — шаблон 1200×630.
- assets/expected-result.svg — схематичний приклад.
- client-brief.md — факти й обмеження клієнта.

Відкрий index.html у браузері. Для локальної перевірки за наявності Python запусти `python -m http.server 8000` у корені й відкрий http://localhost:8000. API-ключі та платні сервіси не потрібні. У сторінках навмисно є повторювані назви й неповні мета-теги.

## Вимоги

Перша робоча версія (MVP): усі 4 сторінки мають унікальний `<title>` до 60 символів і `<meta name="description">` до 155 символів; навігація та дизайн збережені.

Повна версія: на кожній сторінці в `<head>` по одному коректному значенню:

- `rel="canonical"` — адреса саме цієї сторінки.
- Open Graph: `og:title`, `og:description`, `og:type=website`, `og:locale=uk_UA`, `og:url`, `og:image`, `og:image:width`, `og:image:height`, `og:image:alt`.
- Twitter Card: `twitter:card=summary_large_image`, `twitter:title`, `twitter:description`, `twitter:image`.

Створи `share.png` або `share.jpg` (1200×630, максимум 300 000 байтів), `favicon.ico`, PNG 32×32 та `apple-touch-icon.png` 180×180; підключи іконки відповідними link-тегами. Використай надані SVG.

До дозволеної публікації звір справжню базову HTTPS-адресу з учнем; не вигадуй домен. Абсолютні адреси canonical, og:url, og:image, twitter:image мають відповідати реальному сайту. Локальна демонстрація не доводить вигляд картки в месенджері.

## Перевірки

- `site-navigation` — Усі 4 сторінки відкриваються, меню працює, дизайн не змінено.
- `unique-metadata` — Унікальні title/description у межах довжини; без дублів.
- `social-metadata` — На всіх сторінках повний набір canonical, Open Graph і Twitter Card.
- `share-image-icons` — Файли зображення й іконок відкриваються, мають потрібні формати, розміри й вагу; фавікон видно у вкладці браузера.
- `https-links` — Після дозволеної публікації HTTPS-адреси сторінок і ресурсів відповідають реальним URL.
- `messenger-preview` — Після дозволеної публікації вручну перевірена реальна картка в Telegram або Viber.
## Приклад результату

![Схематичний приклад посилання до і після](assets/expected-result.svg)

Це макет для розуміння мети, не справжній скриншот месенджера й не готове рішення. Для картинки використовуй assets/share-source.svg, не макет.

Джерела: https://ogp.me/ · https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages

Пояснення: https://devguide.com.ua/dictionary/open-graph · https://devguide.com.ua/dictionary/twitter-card · https://devguide.com.ua/dictionary/meta-tags · https://devguide.com.ua/dictionary/canonical
