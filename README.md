# goit-markup-hw-05

Верстка макета WebStudio: модальне вікно із формою заявки, форма підписки у
футері, SVG-спрайт іконок, ефекти `hover`/`focus` та плавні переходи.

## Що реалізовано

- **Модальне вікно** (`css/modal.css`, `js/modal.js`): бекдроп на весь в'юпорт,
  вікно по центру, кнопка закриття; відкривається/закривається перемиканням
  класу `is-open` на бекдропі (`data-modal`, `data-modal-open`,
  `data-modal-close`).
- **Форма заявки** в модалці: поля Name, Phone, Email, Comment, кастомний
  чекбокс згоди з галочкою з SVG-спрайта.
- **Форма підписки** у футері з прихованим `<label>`.
- Усі нові іконки додані в `images/icons.svg`.

## Структура проєкту

```
goit-markup-hw-05/
├── css/
│   ├── common.css
│   ├── features.css
│   ├── footer.css
│   ├── header.css
│   ├── hero.css
│   ├── main.css
│   ├── modal.css
│   ├── portfolio.css
│   └── team.css
├── images/
│   ├── hero-bg.jpg
│   ├── icons.svg
│   ├── portfolio-1.jpg … portfolio-6.jpg
│   └── team-1.jpg … team-4.jpg
├── js/
│   └── modal.js
├── .gitignore
├── .prettierrc.json
├── index.html
└── README.md
```

## Запуск і форматування

Відкрийте `index.html` через Live Server. Форматування коду:

```
npx prettier --write .
```
