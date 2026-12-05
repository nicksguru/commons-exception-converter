# MethodArgumentMismatchExceptionConverter

`guru.nicks.commons.exception.converter.MethodArgumentMismatchExceptionConverter` — module `commons-exception-converter`.

Converts Spring MVC's `org.springframework.web.method.annotation.MethodArgumentTypeMismatchException` — raised e.g. when a request contains a string that cannot be converted to an enum member or method parameter type — into `guru.nicks.commons.exception.http.BadRequestException` (HTTP 400).

## Overview

- Mapping: `MethodArgumentTypeMismatchException` → `BadRequestException` — `@RootHttpStatus(HttpStatus.BAD_REQUEST)`, i.e. HTTP **400**.
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception (which knows the parameter name and required type) becomes the cause.
- Registered automatically as a bean `methodArgumentMismatchExceptionConverter()`.
- The companion `FieldErrorDiscovererVisitor` renders such failures as a field error with the capitalized code and `Enumeration` when an enum value was expected.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.MethodArgumentMismatchExceptionConverter;
import guru.nicks.commons.exception.http.BadRequestException;

BusinessException e = new MethodArgumentMismatchExceptionConverter().convert(typeMismatchException);
// typeMismatchException: raised by Spring MVC for e.g. GET /orders?status=SHIPPD
// -> BadRequestException (HTTP 400) with the original exception as cause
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

### Field-error rendering

When the exception flows through `FieldErrorDiscovererVisitor`, the DTO reports the masked parameter name, the capitalized error code (e.g. `TypeMismatch`), and `Enumeration` in the expected-type slot when the message mentions an enum — so `?status=SHIPPD` yields an actionable error without leaking Java class names.

## Notes

- Generic conversion failures (body values, non-parameter contexts) usually produce `ConversionFailedException` instead — see `ConversionFailedExceptionConverter`.
- Override by declaring your own `MethodArgumentMismatchExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [ConversionFailedExceptionConverter](ConversionFailedExceptionConverter.md) — generic type-conversion counterpart
- [FieldErrorDiscovererVisitor](../visitor/FieldErrorDiscovererVisitor.md) — field-error rendering for this exception
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
