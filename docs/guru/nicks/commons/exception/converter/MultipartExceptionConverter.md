# MultipartExceptionConverter

`guru.nicks.commons.exception.converter.MultipartExceptionConverter` — module `commons-exception-converter`.

Converts Spring's `org.springframework.web.multipart.MultipartException` — thrown when the request size or an uploaded file size exceeds the limit — into `guru.nicks.commons.exception.http.ContentTooLargeException` (HTTP 413).

## Overview

- Mapping: `MultipartException` → `ContentTooLargeException` — `@RootHttpStatus(HttpStatus.CONTENT_TOO_LARGE)`, i.e. HTTP **413**.
- The relevant limits are configured via `spring.servlet.multipart.max-request-size` and `spring.servlet.multipart.max-file-size` (per the class Javadoc).
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception becomes the cause.
- Covers subclasses such as `MaxUploadSizeExceededException` (registry superclass scan).
- Registered automatically as a bean `multipartExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.MultipartExceptionConverter;
import guru.nicks.commons.exception.http.ContentTooLargeException;

import org.springframework.web.multipart.MultipartException;

BusinessException e = new MultipartExceptionConverter()
        .convert(new MultipartException("Could not parse multipart servlet request"));
// -> ContentTooLargeException (HTTP 413) with the MultipartException as cause
```

## Examples

### Upload guard

```java
import guru.nicks.commons.exception.http.ContentTooLargeException;
import org.springframework.web.multipart.MultipartException;

public ContentTooLargeException translate(MultipartException cause) {
    return new MultipartExceptionConverter().convert(cause);
    // raised by Spring MVC when the upload breaches spring.servlet.multipart.* limits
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

- Tune limits in `application.yml` (e.g. `spring.servlet.multipart.max-file-size: 10MB`); this converter only fixes the HTTP status of the failure, not the limits themselves.
- Override by declaring your own `MultipartExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
