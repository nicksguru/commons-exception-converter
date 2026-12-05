# PropertyReferenceExceptionConverter

`guru.nicks.commons.exception.converter.PropertyReferenceExceptionConverter` — module `commons-exception-converter`.

Converts Spring Data's `org.springframework.data.core.PropertyReferenceException` — a non-existing property name passed to the framework (typically a `?sort=` / `OrderBy` clause referencing an unknown property) — into `guru.nicks.commons.exception.http.BadRequestException` (HTTP 400), adding a synthetic `FieldError` naming the missing property so clients see which field was wrong.

## Overview

- Mapping: `PropertyReferenceException` → `BadRequestException` — `@RootHttpStatus(HttpStatus.BAD_REQUEST)`, i.e. HTTP **400**.
- Overrides `convert(...)`: builds a `FieldError("request", cause.getPropertyName(), null, true, new String[]{"NoSuchProperty"}, null, "No such property")` inside a `BeanPropertyBindingResult`, wraps it into a `BindException`, and constructs `new BadRequestException(bindException)`.
- The property name is intentionally kept unmasked in the field error (it is the field itself), and the code `NoSuchProperty` makes the case machine-recognizable.
- Registered automatically as a bean `propertyReferenceExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.http.BadRequestException;
import guru.nicks.commons.exception.converter.PropertyReferenceExceptionConverter;
import org.springframework.validation.FieldError;

var cause = new org.springframework.data.core.PropertyReferenceException(
        "createdAtX", java.util.List.of("createdAt", "id"));

BadRequestException e = new PropertyReferenceExceptionConverter().convert(cause);
// -> BadRequestException (HTTP 400) whose cause BindException contains:
//    FieldError[field=createdAtX, code=NoSuchProperty, message="No such property"]
```

## Examples

### Inspecting the produced field error

```java
import guru.nicks.commons.exception.http.BadRequestException;
import org.springframework.validation.BindException;
import org.springframework.validation.FieldError;

BadRequestException e = new PropertyReferenceExceptionConverter().convert(cause);

FieldError fieldError = ((BindException) e.getCause()).getFieldError();
// fieldError.getField() -> "createdAtX" (from cause.getPropertyName())
// fieldError.getCodes() -> contains "NoSuchProperty"
// fieldError.getDefaultMessage() -> "No such property"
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

- The `BindException` produced here is the reason a plain `Bad request` response is *not* enough: `FieldErrorDiscovererVisitor` can pick the field error from the cause and render `field=createdAtX, code=NoSuchProperty` to the caller.
- The constructor call `new BadRequestException(new BindException(result))` relies on the `(Throwable)` constructor generated for `BadRequestException`.
- Override by declaring your own `PropertyReferenceExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI; custom-`convert(...)` style
- [FieldErrorDiscovererVisitor](../visitor/FieldErrorDiscovererVisitor.md) — renders the synthetic field error
- [BindExceptionConverter](BindExceptionConverter.md) — plain bind failures (HTTP 400)
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
