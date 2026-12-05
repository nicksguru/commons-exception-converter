# HttpMediaTypeNotSupportedExceptionConverter

`guru.nicks.commons.exception.converter.HttpMediaTypeNotSupportedExceptionConverter` — module `commons-exception-converter`.

Converts Spring's `org.springframework.web.HttpMediaTypeNotSupportedException` — the client posted a `Content-Type` no endpoint accepts — into `guru.nicks.commons.exception.http.UnsupportedMediaTypeException` (HTTP 415).

## Overview

- Mapping: `HttpMediaTypeNotSupportedException` → `UnsupportedMediaTypeException` — `@RootHttpStatus(HttpStatus.UNSUPPORTED_MEDIA_TYPE)`, i.e. HTTP **415**.
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception becomes the cause.
- Registered automatically as a bean `httpMediaTypeNotSupportedExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.HttpMediaTypeNotSupportedExceptionConverter;
import guru.nicks.commons.exception.http.UnsupportedMediaTypeException;

import org.springframework.http.MediaType;
import org.springframework.web.HttpMediaTypeNotSupportedException;

import java.util.List;

BusinessException e = new HttpMediaTypeNotSupportedExceptionConverter()
        .convert(new HttpMediaTypeNotSupportedException(
                new MediaType("text", "csv"), List.of(MediaType.APPLICATION_JSON)));
// -> UnsupportedMediaTypeException (HTTP 415) with the original exception as cause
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

- Unreadable request *bodies* (malformed JSON etc.) are a different exception — `HttpMessageNotReadableExceptionConverter` maps those to HTTP 400.
- Override by declaring your own `HttpMediaTypeNotSupportedExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [HttpMessageNotReadableExceptionConverter](HttpMessageNotReadableExceptionConverter.md) — malformed-body counterpart (HTTP 400)
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
