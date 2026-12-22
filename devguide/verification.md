# Перевірка

Дата: 2026-12-22. Перевіряв Claude Code на опублікованому сайті
https://hukvadim.github.io/practice-og-meta-share-preview/. Це самоперевірка, не перевірка DevGuide.

## site-navigation

Чотири сторінки відповідають 200, усі посилання меню на кожній сторінці — теж 200.
`styles.css`, `assets/` і вміст `<body>` збігаються з тегом `v1.3.0`.

## unique-metadata

| Сторінка | title, символів | description, символів |
| --- | --- | --- |
| Головна | 47 | 112 |
| Послуги | 35 | 139 |
| Ціни | 40 | 137 |
| Контакти | 43 | 115 |

Ліміти: 60 і 155. Чотири різні title, чотири різні description, по одному тегу на сторінку.

## social-metadata

На кожній сторінці рівно по одному: canonical, `og:title`, `og:description`, `og:type`, `og:locale`,
`og:url`, `og:image`, `og:image:width`, `og:image:height`, `og:image:alt`, `twitter:card`,
`twitter:title`, `twitter:description`, `twitter:image`.

## share-image-icons

| Файл | Тип | Розмір | Вага |
| --- | --- | --- | --- |
| share.png | image/png | 1200×630 | 22 107 Б |
| favicon.ico | image/vnd.microsoft.icon | 32×32 | 687 Б |
| favicon-32x32.png | image/png | 32×32 | 665 Б |
| apple-touch-icon.png | image/png | 180×180 | 2 882 Б |

Файли перевірено. Чи видно фавікон у вкладці, має подивитися людина, тому статус — `manual`.

## https-links

canonical і `og:url` кожної сторінки збігаються з її справжньою HTTPS-адресою. `og:image` і
`twitter:image` відкриваються за HTTPS з кодом 200.

## messenger-preview

Не перевірено. Надішли посилання собі в Telegram або Viber і подивись на картку.
