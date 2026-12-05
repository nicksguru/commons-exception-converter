# HttpMessageNotReadableExceptionConverter

`guru.nicks.commons.exception.converter.HttpMessageNotReadableExceptionConverter` — module `commons-exception-converter`.

Converts Spring's `org.springframework.http.converter.HttpMessageNotReadableException` — raised when the request body cannot be deserialized (malformed JSON, wrong types inside the payload) — into `guru.nicks.commons.exception.http.BadRequestException` (HTTP 400).

## Overview

- Mapping: `HttpMessageNotReadableException` → `BadRequestException` — `@RootHttpStatus(HttpStatus.BAD_REQUEST)`, i.e. HTTP **400**.
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception becomes the cause.
- Registered automatically as a bean `httpMessageNotReadableExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.HttpMessageNotReadableExceptionConverter;
import guru.nicks.commons.exception.http.BadRequestException;

import org.springframework.http.converter.HttpMessageNotReadableException;

BusinessException e = new HttpMessageNotReadableExceptionConverter()
        .convert(new HttpMessageNotReadableException("JSON parse error: unexpected token", rootCause));
// -> BadRequestException (HTTP 400) with the original exception as cause
```

## Examples

### In a Spring application

A client posting `{"orderId": "not-a-number"}` to a `@RequestBody` endpoint triggers this exception in the message converters; translation happens in the advice layer:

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

- Wrong `Content-Type` headers are a different failure — `HttpMediaTypeNotSupportedExceptionConverter` maps those to HTTP 415.
- The Jackson cause inside the original exception may mention field names; the default conversion does not copy any message into the response, in line with the framework's no-message-leak rule.

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [HttpMediaTypeNotSupportedExceptionConverter](HttpMediaTypeNotSupportedExceptionConverter.md) — wrong-Content-Type counterpart (HTTP 415)
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
