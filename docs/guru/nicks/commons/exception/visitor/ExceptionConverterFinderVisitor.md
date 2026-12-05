# ExceptionConverterFinderVisitor

`guru.nicks.commons.exception.visitor.ExceptionConverterFinderVisitor` — module `commons-exception-converter`.

Reflection visitor that, for any given `Throwable`, finds the matching `guru.nicks.commons.exception.ExceptionConverter` via `ExceptionConverterRegistry` and applies it, yielding a `BusinessException`. This is the runtime glue between a caught exception and the converter table.

## Overview

- Extends `ReflectionVisitor<BusinessException>` and exposes a single `@ReflectionVisitorMethod`-annotated `visit(Throwable)` method.
- `visit(...)` returns `Optional.empty()` when the registry has no converter for the exception; otherwise the converted `BusinessException`.
- Being a `ReflectionVisitor`, it also implements `Function<Object, Optional<BusinessException>>` — call `apply(...)`/`visit(...)` or hand the method reference to `SubclassBeforeSuperclassExceptionIterator#acceptUntilResult(...)`.
- Auto-registered as a bean by `CommonsExceptionConverterAutoConfiguration` (`@ConditionalOnMissingBean`).

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.visitor.ExceptionConverterFinderVisitor;
import lombok.RequiredArgsConstructor;

import java.util.Optional;

@RequiredArgsConstructor
public class GlobalExceptionHandler {

    private final ExceptionConverterFinderVisitor exceptionConverterFinderVisitor;

    public Optional<BusinessException> convert(Throwable t) {
        return exceptionConverterFinderVisitor.visit(t);
    }
}
```

## Examples

### Direct visit

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.http.ServiceTimeoutException;
import guru.nicks.commons.exception.visitor.ExceptionConverterFinderVisitor;

import java.net.ConnectException;
import java.util.Optional;

Optional<BusinessException> e = exceptionConverterFinderVisitor.visit(new ConnectException("refused"));
// -> Optional[ServiceTimeoutException] converted by ConnectExceptionConverter

Optional<BusinessException> unknown = exceptionConverterFinderVisitor.visit(new java.sql.SQLException("boom"));
// -> Optional.empty() unless your application registered a converter for SQLException
```

### Walking the whole cause chain

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.SubclassBeforeSuperclassExceptionIterator;
import guru.nicks.commons.exception.visitor.ExceptionConverterFinderVisitor;

import java.util.Optional;

Optional<BusinessException> converted = new SubclassBeforeSuperclassExceptionIterator(t)
        .acceptUntilResult(exceptionConverterFinderVisitor::visit);
// tries the most specific exception first, stops at the first successful conversion
```

## Notes

- The visitor dispatches by exact-or-superclass parameter matching of visitor methods; since this class only registers `visit(Throwable)`, every argument reaches the registry, which then does the fine-grained converter lookup (including superclass scan and caching).
- Spring bean type is `ExceptionConverterFinderVisitor`; override it by declaring your own bean of the same type (all auto-configured beans use `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverterRegistry](../mapper/ExceptionConverterRegistry.md) — the lookup engine behind `visit(...)`
- [ExceptionConverter](../ExceptionConverter.md) — what gets applied
- [SubclassBeforeSuperclassExceptionIterator](../SubclassBeforeSuperclassExceptionIterator.md) — chain traversal helper
- [Module README](../../../../../../README.md)
