# NoFallbackAvailableExceptionConverter

`guru.nicks.commons.exception.converter.NoFallbackAvailableExceptionConverter` — module `commons-exception-converter`.

Converts Spring Cloud CircuitBreaker's `org.springframework.cloud.client.circuitbreaker.NoFallbackAvailableException` — thrown by the Resilience4j circuit breaker when an open ('broken') circuit has no fallback — into `guru.nicks.commons.exception.http.ServiceTimeoutException` (HTTP 504).

## Overview

- Mapping: `NoFallbackAvailableException` → `ServiceTimeoutException` — `@RootHttpStatus(HttpStatus.GATEWAY_TIMEOUT)`, i.e. HTTP **504**.
- Rationale: an open circuit means a downstream service is (temporarily) unavailable — a gateway timeout, not a client or server coding error.
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception (with the triggering business exception) becomes the cause.
- Registered automatically as a bean `noFallbackAvailableExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.NoFallbackAvailableExceptionConverter;
import guru.nicks.commons.exception.http.ServiceTimeoutException;

import org.springframework.cloud.client.circuitbreaker.NoFallbackAvailableException;

BusinessException e = new NoFallbackAvailableExceptionConverter()
        .convert(new NoFallbackAvailableException("no fallback available", rootCause));
// -> ServiceTimeoutException (HTTP 504) with the original exception as cause
```

## Examples

### Circuit-breaker guard

```java
import guru.nicks.commons.exception.http.ServiceTimeoutException;
import org.springframework.cloud.client.circuitbreaker.NoFallbackAvailableException;

public ServiceTimeoutException translate(NoFallbackAvailableException cause) {
    return new NoFallbackAvailableExceptionConverter().convert(cause);
    // raised when the circuit is open and no fallback method was specified
}
```

### In a Spring application

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.visitor.ExceptionConverterFinderVisitor;
import lombok.RequiredArgsConstructor;

import java.util.Optional;

@RequiredArgsConstructor
public class ControllerAdvice {

    private final ExceptionConverterFinderVisitor exceptionConverterFinderVisitor;

    public Optional<BusinessException> translate(Throwable t) {
        return exceptionConverterFinderVisitor.visit(t);
    }
}
```

## Notes

- Direct connection failures (host refusing connections) map to the same `ServiceTimeoutException` target via `ConnectExceptionConverter` — both flavors end up as HTTP 504.
- Override by declaring your own `NoFallbackAvailableExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [ConnectExceptionConverter](ConnectExceptionConverter.md) — sibling converter with the same target
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
