# BusinessExceptionConverter

`guru.nicks.commons.exception.converter.BusinessExceptionConverter` — module `commons-exception-converter`.

The identity converter: returns any `guru.nicks.commons.exception.BusinessException` as-is. It is the safety net that lets the exception pipeline pass already-business exceptions through untouched instead of double-wrapping them.

## Overview

- Mapping: `BusinessException` → `BusinessException` (identity); overrides `convert(...)` explicitly because re-instantiating an arbitrary (possibly subclass) business exception through a `(Throwable)` constructor would lose its extra state.
- HTTP status is whatever the concrete exception declares via `guru.nicks.commons.exception.RootHttpStatus` or inherits from its parents.
- Being registered for the *root* type, it converts every `BusinessException` subclass that no more specific converter covers (registry lookup goes subclass-first).
- Registered automatically as a bean `businessExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.BusinessExceptionConverter;
import guru.nicks.commons.exception.http.NotFoundException;

BusinessException original = new NotFoundException("user 42");

BusinessException converted = new BusinessExceptionConverter().convert(original);
// -> the very same instance (converted == original)
```

## Examples

### Pass-through in the pipeline

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.mapper.ExceptionConverterRegistry;
import lombok.RequiredArgsConstructor;

import java.util.Optional;

@RequiredArgsConstructor
public class Dispatcher {

    private final ExceptionConverterRegistry exceptionConverterRegistry;

    public Optional<BusinessException> translate(Throwable t) {
        // a BusinessException is 'converted' to itself;
        // a ConnectException, meanwhile, is translated by its own converter
        return exceptionConverterRegistry.findConverter(t)
                .map(converter -> converter.convert(t));
    }
}
```

## Notes

- The `convert(BusinessException)` override is the reason this class exists: without it, the default factory would try `new <subclass>(cause)` on each concrete business exception — classes without such a constructor would fail at startup verification.
- Error-code / HTTP-status resolution for the returned exception is done by `ErrorCodeMapper` implementations, not by this converter.

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [ErrorCodeMapper](../mapper/ErrorCodeMapper.md) — resolves HTTP status / error code of the passed exception
- [ExceptionConverterRegistry](../mapper/ExceptionConverterRegistry.md) — lookup order guarantees
- [Module README](../../../../../../README.md)
