# BindExceptionConverter

`guru.nicks.commons.exception.converter.BindExceptionConverter` — module `commons-exception-converter`.

Converts Spring's `org.springframework.validation.BindException` into `guru.nicks.commons.exception.http.BadRequestException` (HTTP 400), preserving the binding result as the cause so field errors remain accessible.

## Overview

- Mapping: `BindException` → `BadRequestException` — `@RootHttpStatus(HttpStatus.BAD_REQUEST)`, i.e. HTTP **400**.
- Default conversion: `BadRequestException` wraps the original exception as its cause; the field errors inside the binding result stay available to downstream rendering (`FieldErrorDiscovererVisitor` reads them from the cause).
- Registered automatically as a bean `bindExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.BindExceptionConverter;
import guru.nicks.commons.exception.http.BadRequestException;
import org.springframework.validation.BeanPropertyBindingResult;
import org.springframework.validation.BindException;

var bindingResult = new BeanPropertyBindingResult(new Object(), "request");
bindingResult.rejectValue("email", "NotBlank");

BusinessException e = new BindExceptionConverter()
        .convert(new BindException(bindingResult));
// -> BadRequestException (HTTP 400) whose cause is the BindException with its field errors
```

## Examples

### Field errors survive conversion

```java
import guru.nicks.commons.exception.http.BadRequestException;
import org.springframework.validation.BindException;
import org.springframework.validation.FieldError;

BadRequestException e = new BindExceptionConverter().convert(bindException);

for (FieldError fieldError : ((BindException) e.getCause()).getFieldErrors()) {
    // render field/field errors to the caller, e.g. via FieldErrorDiscovererVisitor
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

    public Optional<BusinessException> translate(BindException cause) {
        return exceptionConverterFinderVisitor.visit(cause);
    }
}
```

## Notes

- `MethodArgumentNotValidException` (the `@Valid`-on-parameter flavor of binding failure) extends `BindException`, so the registry's superclass scan resolves it to this converter as well — no dedicated converter needed.
- Override by declaring your own `BindExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [FieldErrorDiscovererVisitor](../visitor/FieldErrorDiscovererVisitor.md) — renders the field errors kept as the cause
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
