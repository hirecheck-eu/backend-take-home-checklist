# Validation and error responses (Java / Spring Boot)

## Before (fails review)

```java
@PostMapping("/orders")
public Order create(@RequestBody OrderRequest req) {
    return orderService.create(req);   // null quantity → NPE → 500 with stack trace
}

@GetMapping("/orders")
public List<Order> all() { return orderRepository.findAll(); } // unbounded
```

## After (passes review)

```java
public record OrderRequest(
    @NotBlank String sku,
    @NotNull @Positive Integer quantity,
    @NotNull @DecimalMin(value = "0.00", inclusive = false) BigDecimal unitPrice) {}

@PostMapping("/orders")
public ResponseEntity<OrderDto> create(@Valid @RequestBody OrderRequest req) {
    return ResponseEntity.status(HttpStatus.CREATED).body(orderService.create(req));
}

@GetMapping("/orders")
public Page<OrderDto> list(@PageableDefault(size = 20) @MaxPageSize(100) Pageable pageable) {
    return orderRepository.findAll(pageable).map(OrderDto::from);
}

@RestControllerAdvice
class ApiErrors {
    private static final Logger log = LoggerFactory.getLogger(ApiErrors.class);

    @ExceptionHandler(MethodArgumentNotValidException.class)
    ProblemDetail invalid(MethodArgumentNotValidException e) {
        var pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
        pd.setProperty("errors", e.getBindingResult().getFieldErrors().stream()
            .map(f -> Map.of("field", f.getField(), "message", String.valueOf(f.getDefaultMessage())))
            .toList());
        return pd;
    }

    @ExceptionHandler(NotFoundException.class)
    ProblemDetail notFound(NotFoundException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
    }

    @ExceptionHandler(Exception.class)
    ProblemDetail unexpected(Exception e) {
        String id = UUID.randomUUID().toString();
        log.error("Unhandled error {}", id, e);                 // details stay in logs
        var pd = ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "Unexpected error");
        pd.setProperty("errorId", id);
        return pd;
    }
}
```

`@MaxPageSize` is illustrative; alternatively set `spring.data.web.pageable.max-page-size=100`.
Also set `server.error.include-stacktrace=never`.
