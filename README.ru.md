# chekoff

[English version](README.md)

Бэкенд и бэк-офис для **ChekOff** — Android-приложения, которое читает данные ЭБУ автомобиля по OBD2 (адаптер ELM327) и объясняет их простым языком.

Бэк-офис — кабинет владельца продукта: воронка, юнит-экономика, покупки и возвраты, разбор отказов подключения. Пользователи приложения его не видят.

> **Статус:** ранняя стадия разработки. Сейчас в репозитории каркас проекта.

## Структура репозитория

```
chekoff/
  web/    интерфейс бэк-офиса на Angular
  api/    сервис на NestJS: API мобильного приложения (/app/v1/*) и API бэк-офиса (/admin/*)
```

## Стек

- **web:** Angular 22 (standalone, zoneless), Angular Material, Tailwind CSS v4
- **api:** NestJS 12 (ESM, TypeScript strict), Vitest
- **база данных:** PostgreSQL + TypeORM, схема меняется только миграциями

API — модульный монолит: один сервис, одна база данных, отдельные группы маршрутов и guards для мобильного приложения и бэк-офиса.

## Запуск

Нужны Node.js и npm. Angular CLI и Nest CLI не обязательны (подойдёт `npx`).

```bash
# интерфейс бэк-офиса → http://localhost:4200
cd web
npm ci
npm start

# API → http://localhost:3000
cd api
npm ci
npm run start:dev
```

Команды сборки и тестов — в `web/README.ru.md` и `api/README.ru.md`.

## Безопасность

Секреты (доступ к базе данных, ключи подписи, сервисные аккаунты магазинов) хранятся только в переменных окружения и никогда не коммитятся. Файлы `.env` в `.gitignore`; нужные переменные описаны в `.env.example`.

## Соглашения

Коммиты — в формате [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `chore:`, `docs:`).
