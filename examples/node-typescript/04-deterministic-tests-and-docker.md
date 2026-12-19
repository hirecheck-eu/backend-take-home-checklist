# Deterministic tests and Docker (Node.js / TypeScript)

## Before (fails review)

```ts
export const isExpired = (dueAt: Date) => dueAt.getTime() < Date.now();

let created: Order;                                  // shared between tests → order-dependent
it("creates", async () => { created = await createOrder(sample); });
it("reads", async () => { expect(await getOrder(created.id)).toBeDefined(); });
```

## After (passes review)

```ts
export const isExpired = (dueAt: Date, now: () => Date = () => new Date()) =>
  dueAt.getTime() < now().getTime();

describe("isExpired", () => {
  const now = () => new Date("2026-01-15T10:00:00Z");
  it("is true one ms after due", () => expect(isExpired(new Date("2026-01-15T09:59:59.999Z"), now)).toBe(true));
  it("is false at due time", () => expect(isExpired(new Date("2026-01-15T10:00:00Z"), now)).toBe(false));
});

// or with fake timers (Vitest/Jest): vi.useFakeTimers(); vi.setSystemTime(new Date("2026-01-15T10:00:00Z"));

describe("orders", () => {
  beforeEach(async () => { await db.query("TRUNCATE orders RESTART IDENTITY CASCADE"); });
  it("reads a created order", async () => {
    const o = await createOrder(sample);
    expect(await getOrder(o.id)).toMatchObject({ sku: sample.sku });
  });
});
```

## One-command startup

```dockerfile
FROM node:24-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:24-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
CMD ["node", "dist/server.js"]
```

```yaml
# compose.yaml
services:
  db:
    image: postgres:17
    environment: { POSTGRES_PASSWORD: postgres, POSTGRES_DB: app }
    healthcheck: { test: ["CMD-SHELL", "pg_isready -U postgres"], interval: 2s, retries: 15 }
  app:
    build: .
    env_file: .env.example
    ports: ["3000:3000"]
    depends_on: { db: { condition: service_healthy } }
```

- Commit `package-lock.json`, pin Node in `.nvmrc` / `"engines"`.
- `.env.example` holds placeholders only; `.env` is in `.gitignore`.
