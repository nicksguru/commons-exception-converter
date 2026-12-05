# ExceptionConverterMap

`guru.nicks.commons.exception.mapper.ExceptionConverterMap` — module `commons-exception-converter`.

Ordered map from exception classes to their `guru.nicks.commons.exception.ExceptionConverter` instances, arranged so that **subclasses go before their parent classes** — otherwise a superclass converter would mask the subclass one. This is the data structure behind `ExceptionConverterRegistry` lookups.

## Overview

- Extends `SubclassBeforeSuperclassMap<Throwable, ExceptionConverter<?, ?>>`: iteration order is subclass-first, and `get(...)` / entry scans rely on that order.
- `of(Iterable<ExceptionConverter<?, ?>>)` builds the map, extracting each converter's source class via `getSourceClass()`.
- Duplicate coverage aborts with `IllegalStateException` naming both colliding converters.

## Quick Start

```java
import guru.nicks.commons.exception.converter.ConnectExceptionConverter;
import guru.nicks.commons.exception.converter.IllegalArgumentExceptionConverter;
import guru.nicks.commons.exception.mapper.ExceptionConverterMap;

ExceptionConverterMap map = ExceptionConverterMap.of(java.util.List.of(
        new IllegalArgumentExceptionConverter(),
        new ConnectExceptionConverter()));

map.get(java.net.ConnectException.class);               // ConnectExceptionConverter
map.get(java.net.UnknownHostException.class);           // null — no registration covers it here
```

## Examples

### Subclass-before-superclass ordering

```java
import guru.nicks.commons.exception.mapper.ExceptionConverterMap;

ExceptionConverterMap map = ExceptionConverterMap.of(converters);

map.forEach((exceptionClass, converter) ->
        System.out.println(exceptionClass.getSimpleName() + " -> "
                + converter.getClass().getSimpleName()));
// keys are ordered so that a key which is assignable from a later key always comes first
```

### Collision detection

```java
import guru.nicks.commons.exception.mapper.ExceptionConverterMap;

ExceptionConverterMap.of(java.util.List.of(
        new IllegalArgumentExceptionConverter(),
        new IllegalArgumentExceptionConverter()));
// throws IllegalStateException: "Collision detected for exception converter [...]: its source class
//  [java.lang.IllegalArgumentException] is already converted by [...]"
```

## Notes

- The map itself does no assignability fallback — matching an exception to a converter by superclass is `ExceptionConverterRegistry`'s job (`isAssignableFrom` scan); this class only guarantees the correct iteration order for that scan.
- `getSourceClass()` failures (missing generic parameter) surface as `IllegalStateException` while `of(...)` is building the map.

## See Also

- [ExceptionConverterRegistry](ExceptionConverterRegistry.md) — consumes this map at startup
- [ExceptionConverterWrapperMap](ExceptionConverterWrapperMap.md) — throwable-generalized view of the same map
- [ExceptionConverter](../ExceptionConverter.md) — the converter SPI stored as map values
- [Module README](../../../../../../README.md)
