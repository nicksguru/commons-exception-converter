# ConversionFailedExceptionConverter

`guru.nicks.commons.exception.converter.ConversionFailedExceptionConverter` — module `commons-exception-converter`.

Converts Spring's `org.springframework.core.convert.ConversionFailedException` — raised when an HTTP request carries a value of the wrong type, e.g. a string where an integer is expected — into `guru.nicks.commons.exception.http.BadRequestException` (HTTP 400).

## Overview

- Mapping: `ConversionFailedException` → `BadRequestException` — `@RootHttpStatus(HttpStatus.BAD_REQUEST)`, i.e. HTTP **400**.
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception (with the offending value and target type) becomes the cause.
- Registered automatically as a bean `conversionFailedExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.ConversionFailedExceptionConverter;
import guru.nicks.commons.exception.http.BadRequestException;

import org.springframework.core.convert.ConversionFailedException;
import org.springframework.core.convert.TypeDescriptor;

var sourceType = TypeDescriptor.valueOf(String.class);
var target = TypeDescriptor.valueOf(Integer.class);
var cause = new ConversionFailedException(sourceType, target, "42x", new NumberFormatException("42x"));

BusinessException e = new ConversionFailedExceptionConverter().convert(cause);
// -> BadRequestException (HTTP 400) with the ConversionFailedException as cause
```

## Examples

### In a Spring application

Request binding failures like `GET /orders?page=abc` surface as this exception in the MVC layer; the visitor + registry translate it without any controller code:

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

- Enum-binding failures (`?sort=UNKNOWN` for an enum parameter) produce `MethodArgumentTypeMismatchException` instead — see `MethodArgumentMismatchExceptionConverter`.
- Override by declaring your own `ConversionFailedExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [MethodArgumentMismatchExceptionConverter](MethodArgumentMismatchExceptionConverter.md) — the enum / method-argument flavor
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
