# AGENTS.md — Сайт для репетитора з математики із записом на пробний урок

Завдання DevGuide: https://devguide.com.ua/practice/math-tutor-landing · starter v1.0.0 · категорія: website

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- facts: Досвід, приклади балів і формат уроку відповідають даним, без гарантій.
- pricing: Три ціни та тривалість із навчальних матеріалів.
- lesson-steps: Є чотири послідовні кроки уроку.
- review-slider: Три підписані заглушки відгуків можна гортати дотиком і клавіатурою.
- booking: Кнопки зверху й унизу ведуть на навчальний варіант запису; реальний Viber лише після підтвердження.
- responsive: На 375px зручно читати і натискати, на десктопі без горизонтального overflow.

Паспорт: `task.slug` = `math-tutor-landing`, `task.version` = `1.0.0`.
