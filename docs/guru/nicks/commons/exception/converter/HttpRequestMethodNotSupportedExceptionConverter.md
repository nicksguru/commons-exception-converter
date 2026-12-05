# HttpRequestMethodNotSupportedExceptionConverter

`guru.nicks.commons.exception.converter.HttpRequestMethodNotSupportedExceptionConverter` — module `commons-exception-converter`.

Converts Spring's `org.springframework.web.HttpRequestMethodNotSupportedException` — the HTTP method used is not mapped by any handler (e.g. `DELETE` on a GET-only endpoint) — into `guru.nicks.commons.exception.http.MethodNotAllowedException` (HTTP 405).

## Overview

- Mapping: `HttpRequestMethodNotSupportedException` → `MethodNotAllowedException` — `@RootHttpStatus(HttpStatus.METHOD_NOT_ALLOWED)`, i.e. HTTP **405**.
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception (which knows the supported methods) becomes the cause.
- Registered automatically as a bean `httpRequestMethodNotSupportedExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.HttpRequestMethodNotSupportedExceptionConverter;
import guru.nicks.commons.exception.http.MethodNotAllowedException;

import org.springframework.web.HttpRequestMethodNotSupportedException;

import java.util.List;

BusinessException e = new HttpRequestMethodNotSupportedExceptionConverter()
        .convert(new HttpRequestMethodNotSupportedException("PATCH", List.of("GET", "POST")));
// -> MethodNotAllowedException (HTTP 405) with the original exception as cause
```

## Examples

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

- Requests for URLs that do not exist at all raise `NoResourceFoundException` instead — see `NoResourceFoundExceptionConverter` (HTTP 404).
- `java.util.List` import needed for the supported-methods varargs in the example above.
- Override by declaring your own `HttpRequestMethodNotSupportedExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [NoResourceFoundExceptionConverter](NoResourceFoundExceptionConverter.md) — unknown-URL counterpart (HTTP 404)
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
