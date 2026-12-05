# NoResourceFoundExceptionConverter

`guru.nicks.commons.exception.converter.NoResourceFoundExceptionConverter` — module `commons-exception-converter`.

Converts Spring MVC's `org.springframework.web.servlet.resource.NoResourceFoundException` — raised when no handler and no static resource matches the request URL — into `guru.nicks.commons.exception.http.NotFoundException` (HTTP 404).

## Overview

- Mapping: `NoResourceFoundException` → `NotFoundException` — `@RootHttpStatus(HttpStatus.NOT_FOUND)`, i.e. HTTP **404**.
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception (which knows the requested path) becomes the cause.
- Registered automatically as a bean `noResourceFoundExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.NoResourceFoundExceptionConverter;
import guru.nicks.commons.exception.http.NotFoundException;

import org.springframework.web.servlet.resource.NoResourceFoundException;

BusinessException e = new NoResourceFoundExceptionConverter()
        .convert(new NoResourceFoundException(
                org.springframework.http.HttpMethod.GET, "/api/v1/orders/missing"));
// -> NotFoundException (HTTP 404) with the original exception as cause
```

## Examples

### In a Spring application

Bot URLs and stale client links hitting unknown paths are translated without any controller code:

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

- A URL that *exists* but not for the used HTTP method raises `HttpRequestMethodNotSupportedException` instead — that maps to HTTP 405 (`HttpRequestMethodNotSupportedExceptionConverter`).
- Override by declaring your own `NoResourceFoundExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [HttpRequestMethodNotSupportedExceptionConverter](HttpRequestMethodNotSupportedExceptionConverter.md) — wrong-method counterpart (HTTP 405)
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
