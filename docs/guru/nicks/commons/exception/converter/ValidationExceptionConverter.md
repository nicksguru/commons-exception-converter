# ValidationExceptionConverter

`guru.nicks.commons.exception.converter.ValidationExceptionConverter` — module `commons-exception-converter`.

Converts Jakarta Validation's `jakarta.validation.ValidationException` — the base type for validation failures outside Spring binding — into `guru.nicks.commons.exception.http.BadRequestException` (HTTP 400).

## Overview

- Mapping: `ValidationException` → `BadRequestException` — `@RootHttpStatus(HttpStatus.BAD_REQUEST)`, i.e. HTTP **400**.
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception becomes the cause.
- Covers subclasses like `ConstraintViolationException` via the registry superclass scan; `FieldErrorDiscovererVisitor` renders their violations as field errors.
- Registered automatically as a bean `validationExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.ValidationExceptionConverter;
import guru.nicks.commons.exception.http.BadRequestException;

import jakarta.validation.ValidationException;

BusinessException e = new ValidationExceptionConverter()
        .convert(new ValidationException("HV000183: unable to initialize jakarta.validation.Validator"));
// -> BadRequestException (HTTP 400) with the ValidationException as cause
```

## Examples

### Programmatic validation guard

```java
import guru.nicks.commons.exception.http.BadRequestException;
import jakarta.validation.ConstraintViolationException;
import jakarta.validation.Validator;

public <T> void checkValid(Validator validator, T bean) {
    var violations = validator.validate(bean);
    if (!violations.isEmpty()) {
        throw new ValidationExceptionConverter().convert(new ConstraintViolationException(violations));
        // -> HTTP 400; violations remain inspectable via the cause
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

- Spring `@Valid` binding failures go through `BindExceptionConverter` instead (they raise Spring exceptions, not Jakarta ones); this converter covers direct `Validator.validate(...)` usage and other `ValidationException` sources.
- Override by declaring your own `ValidationExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [BindExceptionConverter](BindExceptionConverter.md) — Spring binding counterpart
- [FieldErrorDiscovererVisitor](../visitor/FieldErrorDiscovererVisitor.md) — renders constraint violations
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
