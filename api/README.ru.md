# chekoff — api

[English version](README.md)

Сервис на NestJS 12 (ESM, TypeScript strict) для ChekOff: API мобильного приложения (`/app/v1/*`) и API бэк-офиса (`/admin/*`) в одном модульном монолите.

## Команды

| Команда | Что делает |
| --- | --- |
| `npm ci` | Установить зависимости из `package-lock.json` |
| `npm run start:dev` | Запуск в режиме наблюдения на http://localhost:3000 (порт из `PORT`) |
| `npm run start:debug` | Запуск в режиме наблюдения с отладчиком |
| `npm run build` | Сборка в `dist/` |
| `npm run start:prod` | Запуск собранной версии |
| `npm run lint` | Проверка кода oxlint |
| `npm run format` | Форматирование Prettier |
| `npm test` | Юнит-тесты (Vitest) |
| `npm run test:e2e` | End-to-end тесты |
| `npm run test:cov` | Покрытие тестами |

## Конфигурация

Вся конфигурация и секреты — из переменных окружения. Файлы `.env` не коммитим; переменные описываем в `.env.example`.
