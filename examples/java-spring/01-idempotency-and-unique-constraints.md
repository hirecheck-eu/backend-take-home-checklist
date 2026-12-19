# Idempotency and unique constraints (Java / Spring Boot)

## Before (fails review)

```java
@PostMapping("/payments")
public Payment create(@RequestBody CreatePayment req) {
    if (paymentRepository.existsByExternalId(req.externalId())) {   // check...
        throw new IllegalStateException("duplicate");
    }
    return paymentRepository.save(new Payment(req.externalId(), req.amount())); // ...then act (racy)
}
```

Two concurrent retries both pass the `exists` check and insert twice. A retry after a timeout returns 500 instead of the original result.

## After (passes review)

```sql
ALTER TABLE payment ADD CONSTRAINT uk_payment_external_id UNIQUE (external_id);
```

```java
@PostMapping("/payments")
public ResponseEntity<PaymentDto> create(
        @RequestHeader("Idempotency-Key") @NotBlank String key,
        @Valid @RequestBody CreatePayment req) {
    return paymentService.createOnce(key, req)
        .map(r -> ResponseEntity.status(r.created() ? 201 : 200).body(r.payment()));
}

@Service
class PaymentService {
    @Transactional
    public Optional<Result> createOnce(String key, CreatePayment req) {
        var existing = repo.findByIdempotencyKey(key);
        if (existing.isPresent()) return Optional.of(new Result(existing.get().toDto(), false));
        try {
            var saved = repo.saveAndFlush(new Payment(key, req.externalId(), req.amount()));
            return Optional.of(new Result(saved.toDto(), true));
        } catch (DataIntegrityViolationException e) {
            // lost the race: the other request committed first
            throw new ConflictException("Payment with this key is already being processed");
        }
    }
}
```

- The database is the source of truth for uniqueness.
- Same key → same response (200), not a duplicate row.
- Mention in the README how a concurrent duplicate is handled (409 or replay).
