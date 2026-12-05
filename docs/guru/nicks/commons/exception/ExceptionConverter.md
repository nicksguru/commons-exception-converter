# ExceptionConverter

`guru.nicks.commons.exception.ExceptionConverter` — module `commons-exception-converter`.

SPI interface that maps a 3rd-party (or any) exception `S` to a business exception `T` — a subclass of `guru.nicks.commons.exception.BusinessException`. Implement it and expose the class as a Spring bean: the converter registry collects all such beans, so a global exception handler can turn arbitrary exceptions into uniform, HTTP-status-aware business errors.

## Overview

- Extends Spring's `org.springframework.core.convert.converter.Converter<S, T>`; the default `convert(S)` instantiates `T` through a cached factory which invokes `T`'s public constructor taking a single `Throwable` — the original exception becomes the cause.
- `getSourceClass()` / `getTargetClass()` resolve `S` and `T` from the generic type parameters via reflection — no manual class literals needed. `S` is found first because both parameters are `Throwable` and `S` comes first in `Converter`.
- The original `Exception#getMessage()` is never revealed to the caller (security); the response text comes from the error-code translation dictionary instead.
- `STATIC_THIS` is the interface's own `Class`, used as the anchor for generic-type resolution.
- Implementing beans are indexed by `ExceptionConverterRegistry` and applied by `ExceptionConverterFinderVisitor`.

## Quick Start

```java
import guru.nicks.commons.exception.ExceptionConverter;
import guru.nicks.commons.exception.http.ServiceTimeoutException;

import java.net.ConnectException;

public class ConnectExceptionConverter
        implements ExceptionConverter<ConnectException, ServiceTimeoutException> {
}
```

That is the complete built-in implementation: declaring `S` and `T` is enough — `convert(...)` is inherited.

## Examples

### Default conversion (wrap as cause)

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.ConnectExceptionConverter;
import guru.nicks.commons.exception.http.ServiceTimeoutException;

import java.net.ConnectException;

BusinessException businessError = new ConnectExceptionConverter()
        .convert(new ConnectException("Connection refused: /10.0.0.1:5432"));
// -> ServiceTimeoutException (HTTP 504) whose cause is the original ConnectException;
//    the original message is NOT copied over
```

### Generic-type introspection

```java
import java.net.ConnectException;

var converter = new ConnectExceptionConverter();

Class<?> source = converter.getSourceClass(); // java.net.ConnectException
Class<?> target = converter.getTargetClass(); // guru.nicks.commons.exception.http.ServiceTimeoutException
```

### Custom conversion logic

Override `convert(...)` when a plain re-wrap is not enough — e.g. `MissingRequestHeaderExceptionConverter` replaces the overly technical original message:

```java
import guru.nicks.commons.exception.http.BadRequestException;
import org.springframework.web.bind.MissingRequestHeaderException;

public class MissingRequestHeaderExceptionConverter
        implements ExceptionConverter<MissingRequestHeaderException, BadRequestException> {

    @Override
    public BadRequestException convert(MissingRequestHeaderException cause) {
        return new BadRequestException("Missing request header", cause);
    }
}
```

### End-to-end: exception chain to business exception

At startup `ExceptionConverterRegistry` indexes all converter beans by their source class (subclasses before superclasses, so a `java.sql.SQLException` converter wins over an `Exception` one). At request time, `ExceptionConverterFinderVisitor` finds and applies the matching converter; to react to the *most specific* exception anywhere in the cause chain, walk the chain in subclass-first order:

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.SubclassBeforeSuperclassExceptionIterator;
import guru.nicks.commons.exception.visitor.ExceptionConverterFinderVisitor;

import java.util.Optional;

public Optional<BusinessException> translate(Throwable t,
        ExceptionConverterFinderVisitor exceptionConverterFinderVisitor) {
    return new SubclassBeforeSuperclassExceptionIterator(t)
            .acceptUntilResult(exceptionConverterFinderVisitor::visit);
}
```

## Notes

- The target class must have a **public** constructor accepting a single `Throwable` — otherwise the cached factory (see `ExceptionUtils.getExceptionFactory(...)` in `commons-utils`) cannot instantiate it and `convert(...)` throws `IllegalStateException`.
- A missing/wrong generic type parameter makes `getSourceClass()` / `getTargetClass()` throw `IllegalStateException`.
- `convert(...)` never copies the source message: message leakage into REST responses is prevented by design; each error code has translations plus an English fallback maintained elsewhere.

## See Also

- [ExceptionConverterRegistry](mapper/ExceptionConverterRegistry.md) — indexes converter beans and finds one for an exception
- [ExceptionConverterFinderVisitor](visitor/ExceptionConverterFinderVisitor.md) — applies the matching converter to an exception
- [SubclassBeforeSuperclassExceptionIterator](SubclassBeforeSuperclassExceptionIterator.md) — walks the cause chain, most specific exception first
- [Module README](../../../../../README.md)
- Cucumber tests: [ExceptionConverter.feature](../../../../../src/test/resources/cucumber/ExceptionConverter.feature)
