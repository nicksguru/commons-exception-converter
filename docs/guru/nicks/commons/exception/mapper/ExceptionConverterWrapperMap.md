# ExceptionConverterWrapperMap

`guru.nicks.commons.exception.mapper.ExceptionConverterWrapperMap` — module `commons-exception-converter`.

A view of `ExceptionConverterMap` whose values are wrappers accepting **any** `Throwable`: the wrapper performs a runtime cast to the converter's declared source type before delegating. It lets `ExceptionConverterRegistry` invoke a converter found by superclass matching without compile-time type gymnastics.

## Overview

- Extends `SubclassBeforeSuperclassMap<Throwable, ExceptionConverter<Throwable, ? extends BusinessException>>`; key order is identical to the source `ExceptionConverterMap`.
- `of(ExceptionConverterMap)` wraps every converter once; wrappers are anonymous `ExceptionConverter` implementations that cast the argument to `S` and delegate to `converter.convert(...)`.
- Wrapping (instead of subclassing) matters because converters may be auto-generated subclasses that ByteBuddy cannot intercept ('Class definition not found').

## Quick Start

```java
import guru.nicks.commons.exception.converter.ConnectExceptionConverter;
import guru.nicks.commons.exception.mapper.ExceptionConverterMap;
import guru.nicks.commons.exception.mapper.ExceptionConverterWrapperMap;

var wrappers = ExceptionConverterWrapperMap.of(
        ExceptionConverterMap.of(java.util.List.of(new ConnectExceptionConverter())));

var generalized = wrappers.get(java.net.ConnectException.class);
guru.nicks.commons.exception.BusinessException e = generalized.convert(new java.net.ConnectException("refused"));
// -> ServiceTimeoutException, same as calling ConnectExceptionConverter directly
```

## Examples

### Any-Throwable signature for registry code

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.mapper.ExceptionConverterWrapperMap;

public BusinessException convert(Throwable t, ExceptionConverterWrapperMap wrappers) {
    var converter = wrappers.get(t.getClass()); // ExceptionConverter<Throwable, ? extends BusinessException>
    return converter.convert(t);                // compiles without unchecked casts in caller code
}
```

The unchecked cast lives inside the wrapper: if `t` is not actually an `S`, the wrapper throws `ClassCastException` at runtime.

## Notes

- The runtime cast is intentional: `ExceptionConverterRegistry.verifyConverters(...)` relies on the `ClassCastException` from a mismatched wrapper to detect converters registered under the wrong key, and treats it as the expected signal.
- `generalizeExceptionConverter(...)` is private — the only public entry point is `of(ExceptionConverterMap)`.

## See Also

- [ExceptionConverterMap](ExceptionConverterMap.md) — the source map being wrapped
- [ExceptionConverterRegistry](ExceptionConverterRegistry.md) — builds and verifies this map at startup
- [Module README](../../../../../../README.md)
