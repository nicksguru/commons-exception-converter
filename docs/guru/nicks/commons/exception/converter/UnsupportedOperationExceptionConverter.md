# UnsupportedOperationExceptionConverter

`guru.nicks.commons.exception.converter.UnsupportedOperationExceptionConverter` — module `commons-exception-converter`.

Converts `java.lang.UnsupportedOperationException` — an operation that is intentionally not implemented or not supported (common subclass: `org.apache.commons.lang3.NotImplementedException`) — into `guru.nicks.commons.exception.http.NotImplementedException` (HTTP 501).

## Overview

- Mapping: `UnsupportedOperationException` → `NotImplementedException` — `@RootHttpStatus(HttpStatus.NOT_IMPLEMENTED)`, i.e. HTTP **501**.
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception becomes the cause, its message is not copied.
- Covers all subclasses (registry superclass scan), including commons-lang3's `NotImplementedException` mentioned in the class Javadoc.
- Registered automatically as a bean `unsupportedOperationExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.UnsupportedOperationExceptionConverter;
import guru.nicks.commons.exception.http.NotImplementedException;

BusinessException e = new UnsupportedOperationExceptionConverter()
        .convert(new UnsupportedOperationException("bulk import is not implemented yet"));
// -> NotImplementedException (HTTP 501) with the UnsupportedOperationException as cause
```

## Examples

### Stub method

```java
import guru.nicks.commons.exception.http.NotImplementedException;
import org.apache.commons.lang3.NotImplementedException;

public void bulkImport(java.util.List<String> rows) {
    throw new UnsupportedOperationExceptionConverter()
            .convert(new NotImplementedException("TODO")); // commons-lang3 subclass
    // -> HTTP 501 to the caller
}
```

### Leaked immutable-collection failures

```java
import guru.nicks.commons.exception.http.NotImplementedException;

import java.util.List;

public NotImplementedException onImmutableMutation(UnsupportedOperationException cause) {
    // e.g. List.of("a", "b").add("c") thrown somewhere deep in library code and caught here
    return new UnsupportedOperationExceptionConverter().convert(cause);
    // -> HTTP 501
}
```

## Notes

- Immutable collections (`List.of(...)`, `Collections.unmodifiableList(...)`) throw `UnsupportedOperationException` from mutation methods; if such an exception leaks to the handler layer, it lands here — arguably imprecise (the client did nothing wrong), which is a good reason to keep such operations away from request paths.
- Override by declaring your own `UnsupportedOperationExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [IllegalStateExceptionConverter](IllegalStateExceptionConverter.md) — wrong-state failures (HTTP 409)
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
