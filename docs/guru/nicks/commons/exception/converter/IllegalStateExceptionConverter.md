# IllegalStateExceptionConverter

`guru.nicks.commons.exception.converter.IllegalStateExceptionConverter` — module `commons-exception-converter`.

Converts `java.lang.IllegalStateException` — an operation attempted in a wrong object state, e.g. modifying an already-submitted order — into `guru.nicks.commons.exception.http.ConflictException` (HTTP 409).

## Overview

- Mapping: `IllegalStateException` → `ConflictException` — `@RootHttpStatus(HttpStatus.CONFLICT)`, i.e. HTTP **409**.
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception becomes the cause, its message is not copied.
- Covers all subclasses (registry superclass scan).
- Registered automatically as a bean `illegalStateExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.IllegalStateExceptionConverter;
import guru.nicks.commons.exception.http.ConflictException;

BusinessException e = new IllegalStateExceptionConverter()
        .convert(new IllegalStateException("order is already paid"));
// -> ConflictException (HTTP 409) with the IllegalStateException as cause
```

## Examples

### State-guard in business code

```java
import guru.nicks.commons.exception.http.ConflictException;

public void cancel(Order order) {
    if (order.isPaid()) {
        throw new IllegalStateExceptionConverter()
                .convert(new IllegalStateException("cannot cancel a paid order"));
        // -> HTTP 409 to the caller
    }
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

- `IllegalStateException` raised by framework internals (reactor, iterators, etc.) also lands here — 409 tells the client the request conflicts with current server state, which is usually the most honest status available for such failures.
- Override by declaring your own `IllegalStateExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [IllegalArgumentExceptionConverter](IllegalArgumentExceptionConverter.md) — the argument-related sibling (HTTP 400)
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
