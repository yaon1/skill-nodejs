# Тесты на node:test

Встроенный раннер, зависимостей не нужно. `npm test` = `node --test` (ищет `*.test.js`, `test/**`).

## API-тест
```js
import { test, before, after } from 'node:test';
import assert from 'node:assert/strict';
import { app } from './server.js';

let server, base;
before(async () => {
  server = app();
  await new Promise((r) => server.listen(0, r));          // свободный порт
  base = `http://127.0.0.1:${server.address().port}`;
});
after(() => new Promise((r) => server.close(r)));        // иначе тесты висят

test('health', async () => {
  const res = await fetch(base + '/health');
  assert.equal(res.status, 200);
});
```

## Моки
```js
test('шлёт письмо', async (t) => {
  const send = t.mock.fn(async () => ({ ok: true }));
  await new Mailer({ send }).welcome('a@b.c');
  assert.equal(send.mock.callCount(), 1);
});
```
Время: `t.mock.timers.enable({ apis: ['setTimeout'] })`, затем `t.mock.timers.tick(1000)`.

## Полезные флаги
- `--test-timeout=10000` — тест не повиснет навсегда (обязательно в `run_command`: предел 600 с)
- `--test-only` + `test.only(...)` — один тест
- `--test-name-pattern="health"` — по имени
- `--experimental-test-coverage` — покрытие

## Тесты висят или процесс не завершается
1. Запусти один файл с `--test-timeout`.
2. Ищи незакрытое: сервер без `close`, `setInterval` без `clearInterval`, соединение с базой, keep-alive сокеты `fetch`.
3. Закрывай там же, где создал: `after`/`t.after`.
4. На старом Node (18) `fetch` держит соединения дольше — тесты идут секундами. Ставь свежий Node.
