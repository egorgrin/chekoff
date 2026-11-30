# chekoff — web

[English version](README.md)

Интерфейс бэк-офиса ChekOff на Angular 22 (standalone-компоненты, zoneless), Angular Material и Tailwind CSS v4.

## Команды

| Команда | Что делает |
| --- | --- |
| `npm ci` | Установить зависимости из `package-lock.json` |
| `npm start` | Сервер разработки на http://localhost:4200 с автоперезагрузкой |
| `npm run build` | Продакшен-сборка в `dist/` |
| `npm run watch` | Сборка для разработки в режиме наблюдения |
| `npm test` | Юнит-тесты (Vitest) |

## Правила стилей

- **Tailwind** — раскладка, отступы, сетка, типографика, свои простые блоки.
- **Компоненты Angular Material** меняются только через тему (`mat.theme`) и миксины `mat.<компонент>-overrides` в `src/material-theme.scss`. Их внутренний DOM и CSS-классы не трогаем.
- **Свои сложные компоненты** — обычный CSS в файле стилей компонента.
- **Цвета** — токены Material пробрасываются в Tailwind через `@theme inline` в `src/styles.css`, поэтому свои компоненты и Material в одной палитре.
