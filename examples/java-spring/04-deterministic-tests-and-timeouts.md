# Deterministic tests and timeouts (Java / Spring Boot)

## Before (fails review)

```java
public boolean isExpired(Invoice i) {
    return i.dueDate().isBefore(LocalDate.now());        // untestable, timezone-dependent
}

RestTemplate rest = new RestTemplate();                   // no timeouts: can hang forever

@Test void expiresTomorrow() throws Exception {
    Thread.sleep(1000);                                    // flaky, slow
    assertTrue(service.isExpired(invoiceDueYesterday()));
}
```

## After (passes review)

```java
@Configuration
class TimeConfig {
    @Bean Clock clock() { return Clock.systemUTC(); }
}

@Service
@RequiredArgsConstructor
class InvoiceService {
    private final Clock clock;
    boolean isExpired(Invoice i) { return i.dueDate().isBefore(LocalDate.now(clock)); }
}

@Bean
RestClient fxRestClient(RestClient.Builder builder) {
    var factory = new SimpleClientHttpRequestFactory();
    factory.setConnectTimeout(Duration.ofSeconds(2));
    factory.setReadTimeout(Duration.ofSeconds(5));
    return builder.requestFactory(factory).baseUrl("https://fx.example.com").build();
}

class InvoiceServiceTest {
    Clock fixed = Clock.fixed(Instant.parse("2026-01-15T10:00:00Z"), ZoneOffset.UTC);
    InvoiceService service = new InvoiceService(fixed);

    @Test void dueYesterdayIsExpired() {
        assertThat(service.isExpired(new Invoice(LocalDate.parse("2026-01-14")))).isTrue();
    }
    @Test void dueTodayIsNotExpired() {
        assertThat(service.isExpired(new Invoice(LocalDate.parse("2026-01-15")))).isFalse();
    }
}
```

- Each test builds its own data; no shared mutable static state; no `@TestMethodOrder` dependencies.
- Use Testcontainers (or H2 only if the task allows) and make `./mvnw test` / `./gradlew test` pass on a clean clone.
- Graceful shutdown: `server.shutdown=graceful` and `spring.lifecycle.timeout-per-shutdown-phase=20s`.
