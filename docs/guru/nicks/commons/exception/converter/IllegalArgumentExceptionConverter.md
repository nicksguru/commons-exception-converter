# IllegalArgumentExceptionConverter

`guru.nicks.commons.exception.converter.IllegalArgumentExceptionConverter` — module `commons-exception-converter`.

Converts `java.lang.IllegalArgumentException` — the workhorse exception for invalid arguments in Java code and libraries — into `guru.nicks.commons.exception.http.BadRequestException` (HTTP 400).

## Overview

- Mapping: `IllegalArgumentException` → `BadRequestException` — `@RootHttpStatus(HttpStatus.BAD_REQUEST)`, i.e. HTTP **400**.
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception becomes the cause, its message is not copied (leak prevention).
- Covers all subclasses, e.g. `NumberFormatException` (registry superclass scan).
- Registered automatically as a bean `illegalArgumentExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.IllegalArgumentExceptionConverter;
import guru.nicks.commons.exception.http.BadRequestException;

BusinessException e = new IllegalArgumentExceptionConverter()
        .convert(new IllegalArgumentException("page index must not be negative"));
// -> BadRequestException (HTTP 400) with the IllegalArgumentException as cause
```

## Examples

### Defensive argument checks

```java
import guru.nicks.commons.exception.http.BadRequestException;

public void setPageSize(int pageSize) {
    if (pageSize < 0) {
        throw new IllegalArgumentExceptionConverter()
                .convert(new IllegalArgumentException("pageSize must not be negative"));
        // -> HTTP 400 instead of HTTP 500
    }
}
```

### Subclass coverage

```java
import guru.nicks.commons.exception.http.BadRequestException;

BadRequestException e = new IllegalArgumentExceptionConverter()
        .convert(new java.lang.NumberFormatException("abc"));
// NumberFormatException extends IllegalArgumentException -> same converter, HTTP 400
```

## Notes

- Because `IllegalArgumentException` is so widespread, this converter is also the effective fallback for many library failures; map more specific exceptions in dedicated converters registered for subclasses so they win (registry lookup is subclass-first).
- Override by declaring your own `IllegalArgumentExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [ExceptionConverterRegistry](../mapper/ExceptionConverterRegistry.md) — subclass-first lookup order
- [IllegalStateExceptionConverter](IllegalStateExceptionConverter.md) — the state-related sibling (HTTP 409)
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
