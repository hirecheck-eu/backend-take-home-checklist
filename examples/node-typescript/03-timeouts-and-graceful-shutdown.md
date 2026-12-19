# Timeouts and graceful shutdown (Node.js / TypeScript)

## Before (fails review)

```ts
const rate = await fetch("https://fx.example.com/rate").then((r) => r.json()); // no timeout, no status check
app.listen(3000);                                                              // SIGTERM drops in-flight requests
```

## After (passes review)

```ts
async function getRate(currency: string): Promise<string> {
  const res = await fetch(`${config.fxUrl}/rate?c=${encodeURIComponent(currency)}`, {
    signal: AbortSignal.timeout(5_000),
  });
  if (!res.ok) throw new HttpError(502, "fx_unavailable", `FX service returned ${res.status}`);
  const body = RateResponse.parse(await res.json());
  return body.rate; // keep as string/decimal, not float
}

// Retry only idempotent calls (GET), bounded, with backoff + jitter
async function withRetry<T>(fn: () => Promise<T>, attempts = 3): Promise<T> {
  for (let i = 1; ; i++) {
    try { return await fn(); }
    catch (e) {
      if (i >= attempts) throw e;
      await new Promise((r) => setTimeout(r, 200 * 2 ** i + Math.random() * 100));
    }
  }
}

const server = app.listen(config.port, () => logger.info({ port: config.port }, "listening"));
server.headersTimeout = 10_000;
server.requestTimeout = 30_000;

async function shutdown(signal: string) {
  logger.info({ signal }, "shutting down");
  const force = setTimeout(() => process.exit(1), 10_000).unref();
  server.close(async () => {
    await pool.end();            // close DB pool
    clearTimeout(force);
    process.exit(0);
  });
}
process.on("SIGTERM", () => void shutdown("SIGTERM"));
process.on("SIGINT", () => void shutdown("SIGINT"));
```

- In Docker, run `node` directly (`CMD ["node", "dist/server.js"]`), not via `npm start`, so signals reach the process.
