# Webhook idempotency and signature verification (Node.js / TypeScript)

## Before (fails review)

```ts
app.post("/webhooks/payments", express.json(), async (req, res) => {
  const event = req.body;                       // signature never verified
  const amount = event.amount * 1.2;            // float money
  await db.query("INSERT INTO payments (id, amount) VALUES ($1, $2)", [event.id, amount]);
  res.sendStatus(200);                          // retried delivery → duplicate or 500
});
```

## After (passes review)

```sql
CREATE TABLE processed_events (event_id text PRIMARY KEY, processed_at timestamptz NOT NULL DEFAULT now());
```

```ts
import { createHmac, timingSafeEqual } from "node:crypto";

function verify(raw: Buffer, header: string | undefined, secret: string): boolean {
  if (!header) return false;
  const expected = createHmac("sha256", secret).update(raw).digest();
  const given = Buffer.from(header, "hex");
  return given.length === expected.length && timingSafeEqual(given, expected);
}

app.post("/webhooks/payments", express.raw({ type: "application/json" }), async (req, res) => {
  if (!verify(req.body, req.header("x-signature"), config.webhookSecret)) {
    return res.status(401).json({ error: "invalid_signature" });
  }
  const event = PaymentEvent.parse(JSON.parse(req.body.toString("utf8"))); // zod schema
  const amountMinor = BigInt(event.amountMinor);                           // integer cents

  await db.tx(async (t) => {
    const r = await t.query(
      "INSERT INTO processed_events (event_id) VALUES ($1) ON CONFLICT DO NOTHING", [event.id]);
    if (r.rowCount === 0) return;                                          // already processed
    await t.query("INSERT INTO payments (id, amount_minor) VALUES ($1, $2)", [event.id, amountMinor.toString()]);
  });
  res.sendStatus(200);                                                     // duplicates also get 200
});
```

- Verify the signature over the **raw** body, with a constant-time comparison.
- Dedupe with a primary key / unique constraint inside the same transaction as the side effect.
- The secret comes from config (env), with a placeholder in `.env.example`.
