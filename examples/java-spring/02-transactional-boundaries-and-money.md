# Transactional boundaries and money (Java / Spring Boot)

## Before (fails review)

```java
@Service
public class TransferService {
    public void importAll(List<Row> rows) {
        rows.forEach(this::importRow);          // self-invocation: @Transactional ignored
    }

    @Transactional
    public void importRow(Row row) throws IOException {
        double fee = row.amount() * 0.015;      // floating-point money
        fxClient.fetchRate(row.currency());     // HTTP call while holding a DB transaction
        accountRepo.debit(row.accountId(), row.amount() + fee);
        if (row.isInvalid()) throw new IOException("bad row"); // checked: NO rollback by default
    }
}
```

## After (passes review)

```java
@Service
@RequiredArgsConstructor
public class TransferService {
    private final FxClient fxClient;
    private final TransferWriter writer;   // separate bean → goes through the proxy

    public ImportReport importAll(List<Row> rows) {
        var report = new ImportReport();
        for (Row row : rows) {
            BigDecimal rate = fxClient.fetchRate(row.currency()); // outside any transaction
            try {
                writer.apply(row, rate);
                report.ok(row);
            } catch (InvalidRowException e) {
                report.rejected(row, e.getMessage());
            }
        }
        return report;
    }
}

@Component
class TransferWriter {
    private static final BigDecimal FEE_RATE = new BigDecimal("0.015");

    @Transactional(rollbackFor = InvalidRowException.class)
    public void apply(Row row, BigDecimal rate) throws InvalidRowException {
        BigDecimal amount = row.amount();                                  // BigDecimal from parsing
        BigDecimal fee = amount.multiply(FEE_RATE).setScale(2, RoundingMode.HALF_EVEN);
        accountRepo.debit(row.accountId(), amount.add(fee).multiply(rate).setScale(2, RoundingMode.HALF_EVEN));
        if (row.isInvalid()) throw new InvalidRowException("bad row " + row.lineNo());
    }
}
```

- Parse money with `new BigDecimal(String)`, never `new BigDecimal(double)`.
- Store as `NUMERIC(19,4)` (or integer minor units); compare with `compareTo`, not `equals`.
- Keep transactions short; do I/O before or after.
