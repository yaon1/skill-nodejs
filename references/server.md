# HTTP-сервер и API на Node

## Что выбрать
| Ситуация | Выбор |
|---|---|
| Несколько маршрутов, без зависимостей | `node:http` |
| Новый API: схемы, плагины, логи | Fastify (`npm i fastify`) |
| В проекте уже Express | Express, не переписывать |

## node:http — каркас
```js
import { createServer } from 'node:http';
import { fileURLToPath } from 'node:url';

export function app() {
  return createServer(async (req, res) => {
    const url = new URL(req.url, 'http://localhost');
    const send = (code, body) => {
      res.writeHead(code, { 'content-type': 'application/json' });
      res.end(JSON.stringify(body));
    };
    try {
      if (req.method === 'GET' && url.pathname === '/health') return send(200, { ok: true });
      if (req.method === 'POST' && url.pathname === '/items') {
        let raw = '';
        for await (const chunk of req) raw += chunk;
        const data = JSON.parse(raw || '{}');
        if (!data.name) return send(400, { error: 'name required' });
        return send(201, { id: 1, name: data.name });
      }
      send(404, { error: 'not found' });
    } catch (err) {
      if (err instanceof SyntaxError) return send(400, { error: 'bad json' });
      console.error(err);
      send(500, { error: 'internal' });
    }
  });
}

if (process.argv[1] === fileURLToPath(import.meta.url)) {
  const server = app().listen(Number(process.env.PORT ?? 3000));
  for (const sig of ['SIGTERM', 'SIGINT'])
    process.on(sig, () => server.close(() => process.exit(0)));
}
```

## Fastify — каркас
```js
import Fastify from 'fastify';

export function build() {
  const app = Fastify({ logger: true, ajv: { customOptions: { coerceTypes: false } } });
  app.get('/health', async () => ({ ok: true }));
  app.post('/items', {
    schema: { body: { type: 'object', required: ['name'], properties: { name: { type: 'string', minLength: 1 } } } },
  }, async (req, reply) => reply.code(201).send({ id: 1, name: req.body.name }));
  return app;
}
```
Тест без порта: `const res = await build().inject({ method: 'GET', url: '/health' })`.
Запуск: `await app.listen({ port, host: '0.0.0.0' })` — в контейнере без `host` сервер слушает только localhost.

## Fastify: типы в схеме
По умолчанию Fastify приводит типы (`{title: 5}` → "5" и проходит валидацию). Для строгой проверки — `ajv: { customOptions: { coerceTypes: false } }`, как в каркасе выше.

## Правила
- Ошибки: ожидаемые (валидация, нет записи) → 4xx с понятным `error`; неожиданные → лог и 500 без стека наружу.
- `process.on('unhandledRejection', …)` — логировать и завершаться: процесс в неизвестном состоянии лучше перезапустить.
- CORS нужен, только если фронтенд на другом домене; в разработке вместо него — прокси Vite (скилл `vite`).
- Статику фронтенда в продакшене отдаёт nginx или CDN; Node — только API.
- Секреты — только из `process.env`; в коде и логах их нет.
- Большие файлы — потоками: `await pipeline(createReadStream(p), res)` из `node:stream/promises`.
