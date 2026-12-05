# MissingRequestValueExceptionConverter

`guru.nicks.commons.exception.converter.MissingRequestValueExceptionConverter` — module `commons-exception-converter`.

Converts Spring MVC's `org.springframework.web.bind.MissingRequestValueException` — the base type for missing request values (`@RequestParam`, request parts, cookies) — into `guru.nicks.commons.exception.http.BadRequestException` (HTTP 400) with a clean, fixed message.

## Overview

- Mapping: `MissingRequestValueException` → `BadRequestException` — `@RootHttpStatus(HttpStatus.BAD_REQUEST)`, i.e. HTTP **400**.
- Overrides `convert(...)`: returns `new BadRequestException("Missing request value", cause)` — the original message may contain framework details, so it is replaced by a fixed phrase.
- Covers subclasses such as `org.springframework.web.bind.MissingServletRequestParameterException` via the registry superclass scan.
- Registered automatically as a bean `missingRequestValueExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.http.BadRequestException;
import guru.nicks.commons.exception.converter.MissingRequestValueExceptionConverter;

import org.springframework.web.bind.MissingServletRequestParameterException;

BadRequestException e = new MissingRequestValueExceptionConverter()
        .convert(new MissingServletRequestParameterException("page", "int"));
// -> BadRequestException (HTTP 400), message "Missing request value", original exception as cause
```

## Examples

### Missing query parameter

```java
import guru.nicks.commons.exception.http.BadRequestException;
import org.springframework.web.bind.MissingServletRequestParameterException;

BadRequestException e = new MissingRequestValueExceptionConverter()
        .convert(new MissingServletRequestParameterException("userId", "java.util.UUID"));
// -> HTTP 400, "Missing request value"
```

### In a Spring application (typical path)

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

- Missing *headers* have their own converter (`MissingRequestHeaderExceptionConverter`, message `"Missing request header"`); both share the `BadRequestException` target.
- When `FieldErrorDiscovererVisitor` processes a `MissingServletRequestParameterException`, the field error reads `Missing mandatory parameter` with code `NotNull` — the two mechanisms complement each other.
- Override by declaring your own `MissingRequestValueExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI; custom-`convert(...)` style
- [MissingRequestHeaderExceptionConverter](MissingRequestHeaderExceptionConverter.md) — missing-header sibling
- [FieldErrorDiscovererVisitor](../visitor/FieldErrorDiscovererVisitor.md) — field-error rendering
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
