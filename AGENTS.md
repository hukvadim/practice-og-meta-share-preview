# AGENTS.md — Картка посилання для Telegram і Viber

Завдання DevGuide: https://devguide.com.ua/practice/og-meta-share-preview · starter v1.3.0 · категорія: website

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- `site-navigation` — Усі 4 сторінки відкриваються, меню працює, дизайн не змінено.
- `unique-metadata` — Унікальні title/description у межах довжини; без дублів.
- `social-metadata` — На всіх сторінках повний набір canonical, Open Graph і Twitter Card.
- `share-image-icons` — Файли зображення й іконок відкриваються, мають потрібні формати, розміри й вагу; фавікон видно у вкладці браузера.
- `https-links` — Після дозволеної публікації HTTPS-адреси сторінок і ресурсів відповідають реальним URL.
- `messenger-preview` — Після дозволеної публікації вручну перевірена реальна картка в Telegram або Viber.

Паспорт: `task.slug` = `og-meta-share-preview`, `task.version` = `1.3.0`.
