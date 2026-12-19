# Input validation and error handling (Node.js / TypeScript)

## Before (fails review)

```ts
app.post("/orders", async (req, res) => {
  const order = await createOrder(req.body as Order);  // cast is not validation
  res.json(order);
});

app.get("/orders", async (_req, res) => res.json(await db.query("SELECT * FROM orders"))); // unbounded

app.use((err: any, _req, res, _next) => res.status(500).json({ error: err.stack })); // leaks internals
```

## After (passes review)

```ts
import { z } from "zod";

const CreateOrder = z.object({
  sku: z.string().min(1),
  quantity: z.number().int().positive(),
  unitPriceMinor: z.number().int().positive(),
});

class HttpError extends Error {
  constructor(public status: number, public code: string, message: string, public details?: unknown) { super(message); }
}

app.post("/orders", async (req, res, next) => {
  const parsed = CreateOrder.safeParse(req.body);
  if (!parsed.success) {
    return res.status(400).json({
      error: "validation_failed",
      details: parsed.error.issues.map((i) => ({ field: i.path.join("."), message: i.message })),
    });
  }
  try { res.status(201).json(await createOrder(parsed.data)); } catch (e) { next(e); }
});

const Page = z.object({ limit: z.coerce.number().int().min(1).max(100).default(20), cursor: z.string().optional() });

app.get("/orders", async (req, res, next) => {
  const q = Page.safeParse(req.query);
  if (!q.success) return res.status(400).json({ error: "invalid_query" });
  try { res.json(await listOrders(q.data)); } catch (e) { next(e); }
});

app.use((err: unknown, req: Request, res: Response, _next: NextFunction) => {
  if (err instanceof HttpError) return res.status(err.status).json({ error: err.code, message: err.message, details: err.details });
  const errorId = randomUUID();
  logger.error({ err, errorId, path: req.path }, "unhandled error");   // details only in logs
  res.status(500).json({ error: "internal_error", errorId });
});
```

- Express 5 forwards rejected promises automatically; on Express 4 use `next(e)` as above.
- Also handle `unhandledRejection` by logging and exiting; don't swallow errors.
