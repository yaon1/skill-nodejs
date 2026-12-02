---
name: nodejs
description: Node.js: свежий Node без root, npm, HTTP-сервер и API, тесты node:test — когда бэкенд или утилиты на Node
---

# Node.js

## Перед началом
- Версии смотри командой, не по памяти: `node -v`, `npm -v`, `npm view <пакет> version`.
- Системный Node в песочнице старый (18.x). Vite 8, Angular 21 и свежие пакеты его не принимают. Ставь свежий LTS в домашнюю папку — см. `references/install.md`. Остальные скиллы ссылаются сюда.
- В каждой команде `run_command` заново: `export PATH=$HOME/.local/node/<папка>/bin:$PATH` (переменные между вызовами не сохраняются).
- Проекты держи в папке проекта (например `.scratch/<имя>`), не в `/tmp`: там запрещено исполнять файлы, и `node_modules/.bin/*` падает с «Permission denied».
- Docker и баз данных в песочнице нет; фоновые процессы умирают вместе с командой.

## Порядок
1. `npm init -y`, в `package.json` поставь `"type": "module"`, скрипты `start` и `test` (`node --test`).
2. Без фреймворка — `node:http`; маршрутов больше десятка, нужны схемы и плагины — Fastify; готовый код на Express — оставь Express. Подробнее — `references/server.md`.
3. Импорты ESM с расширением: `./db.js`, а не `./db`. Встроенные модули с префиксом `node:`.
4. Настройки — из окружения: `node --env-file=.env server.js` или `process.loadEnvFile()`. Файл `.env` не читай и не выводи, в git не добавляй; заведи `.env.example` с именами переменных.
5. Сервер экспортируй функцией (`export function app()`), а `listen` делай только при прямом запуске — так его можно тестировать.
6. Обработай SIGTERM/SIGINT: `server.close()`, закрыть соединения, выйти с кодом 0.
7. TypeScript на Node 22.6+ можно запускать без сборки: `node app.ts` (только стираемые типы: `import type`, без enum и namespace). Настройка типов — скилл `typescript`.

## Проверка
- Тесты: `npm test` → в конце `fail 0`. Шаблон — `references/testing.md`.
- Смоук одной командой (фон умрёт после неё):
  `(PORT=3456 timeout 5 node server.js & sleep 1; node -e "fetch('http://127.0.0.1:3456/health').then(r=>r.text()).then(console.log)"; wait)`
- `npm ls --depth=0` без ошибок; `npm audit --omit=dev` — посмотри высокие уязвимости.

## Частые ошибки
| Ошибка | Причина | Что делать |
|---|---|---|
| `Unsupported engine`, `ERR_REQUIRE_ESM` в чужом пакете, синтаксис не разбирается | системный Node 18 | поставь свежий, `references/install.md` (не `npx node@22` — качает Node на каждый запуск) |
| `sh: tsc: Permission denied` | проект в `/tmp` | перенеси в папку проекта |
| `ERR_MODULE_NOT_FOUND` на своём файле | импорт без `.js` | добавь расширение |
| `require is not defined in ES module scope` | смешаны CJS и ESM | `import`, или `createRequire`, или `.cjs` |
| `EADDRINUSE` | порт занят прошлым запуском | в тестах `listen(0)`, в смоуке другой порт |
| `node --test` долго висит или не завершается | не закрыт сервер или таймер | `after(() => server.close())`, `--test-timeout=10000`; см. `references/testing.md` |
| Fastify пропускает `{title: 5}` | приведение типов ajv | `coerceTypes: false`, см. `references/server.md` |
| `import.meta.main` undefined | старый Node | `process.argv[1] === fileURLToPath(import.meta.url)` |

## Соседние скиллы
- типы и `tsconfig` — `typescript`; язык и DOM без сервера — `javascript`
- сборка фронтенда и dev-прокси к этому API — `vite`
- контейнер и выкладка — `docker-compose`

## Файлы
- `references/install.md` — установка свежего LTS без root (скрипт), переключение версий
- `references/server.md` — node:http, Fastify, Express: каркас, ошибки, JSON, CORS, остановка
- `references/testing.md` — node:test: API-тесты, моки, зависшие тесты
