# DateTimeParseExceptionConverter

`guru.nicks.commons.exception.converter.DateTimeParseExceptionConverter` — module `commons-exception-converter`.

Converts `java.time.format.DateTimeParseException` — thrown when a date/time string cannot be parsed, e.g. a bad `Instant` query parameter — into `guru.nicks.commons.exception.http.BadRequestException` (HTTP 400).

## Overview

- Mapping: `DateTimeParseException` → `BadRequestException` — `@RootHttpStatus(HttpStatus.BAD_REQUEST)`, i.e. HTTP **400**.
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception (with the parse error index) becomes the cause.
- Registered automatically as a bean `dateTimeParseExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.DateTimeParseExceptionConverter;
import guru.nicks.commons.exception.http.BadRequestException;

import java.time.format.DateTimeParseException;

BusinessException e = new DateTimeParseExceptionConverter()
        .convert(new DateTimeParseException("Text could not be parsed", "2026-13-45", 5));
// -> BadRequestException (HTTP 400) with the DateTimeParseException as cause
```

## Examples

### Parsing user input defensively

```java
import guru.nicks.commons.exception.http.BadRequestException;

import java.time.LocalDate;

public LocalDate parseDate(String raw) {
    try {
        return LocalDate.parse(raw);
    } catch (java.time.format.DateTimeParseException e) {
        throw new DateTimeParseExceptionConverter().convert(e); // HTTP 400 to the caller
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

- Spring MVC usually wraps unparseable date parameters in `ConversionFailedException` / `MethodArgumentTypeMismatchException`; this converter matters when your code calls `LocalDate.parse(...)` and friends directly.
- Override by declaring your own `DateTimeParseExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [ConversionFailedExceptionConverter](ConversionFailedExceptionConverter.md) — the Spring type-mismatch counterpart
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
