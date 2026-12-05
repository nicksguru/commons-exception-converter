# ExceptionConverterRegistry

`guru.nicks.commons.exception.mapper.ExceptionConverterRegistry` — module `commons-exception-converter`.

Spring bean that indexes all `guru.nicks.commons.exception.ExceptionConverter` beans and finds the right one for any thrown exception — including by superclass scan. Use it (directly or via `ExceptionConverterFinderVisitor`) as the single lookup point for exception-to-business-exception translation.

## Overview

- Constructed with `List<ExceptionConverter<?, ?>>` (all converter beans); `@PostConstruct init()` builds the `ExceptionConverterMap` (subclass-first order) and its `ExceptionConverterWrapperMap`.
- `findConverter(Throwable)` returns `Optional<ExceptionConverter<Throwable, ? extends BusinessException>>`: direct class lookup first, then the first map key that `isAssignableFrom(exceptionClass)`.
- Lookup results are cached in a Caffeine cache (`maximumSize` = `CacheConstants.DEFAULT_CAFFEINE_CACHE_CAPACITY`, `expireAfterAccess` = `CACHE_TTL_DAYS` = **14 days**) because the scan iterates all converters.
- Startup verification (`verifyConverters`) fails fast with `IllegalStateException` if a subclass converter is masked by an earlier superclass converter, and smoke-converts a `"test message"` instance of every mapped exception class.
- The full converter index is logged at INFO level as a JSON-style map at startup.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.mapper.ExceptionConverterRegistry;
import lombok.RequiredArgsConstructor;

import java.util.Optional;

@RequiredArgsConstructor
public class ExceptionTranslator {

    private final ExceptionConverterRegistry exceptionConverterRegistry;

    public Optional<BusinessException> translate(Throwable t) {
        return exceptionConverterRegistry.findConverter(t)
                .map(converter -> converter.convert(t));
    }
}
```

## Examples

### Inheritance-aware lookup

```java
import guru.nicks.commons.exception.converter.ConnectExceptionConverter;

import java.util.List;
import java.util.Optional;

var registry = new ExceptionConverterRegistry(List.of(new ConnectExceptionConverter()));

registry.findConverter(new java.net.ConnectException("refused"));
// -> Optional[ConnectExceptionConverter] (exact class match)

var registry2 = new ExceptionConverterRegistry(List.of(new IllegalArgumentExceptionConverter()));

registry2.findConverter(new java.lang.NumberFormatException("not a number"));
// -> Optional[IllegalArgumentExceptionConverter] — NumberFormatException extends IllegalArgumentException,
//    and the registry scans map keys with isAssignableFrom

registry2.findConverter(new java.sql.SQLException("boom"));
// -> Optional.empty() — nothing registered covers it
```

### Startup verification

```java
import guru.nicks.commons.exception.converter.ConnectExceptionConverter;
import guru.nicks.commons.exception.converter.IllegalArgumentExceptionConverter;

import java.util.List;

// superclass registered BEFORE its subclass -> init() throws
new ExceptionConverterRegistry(List.of(
        new IllegalArgumentExceptionConverter(),
        new ConnectExceptionConverter() /* fine, unrelated hierarchies */));
// ok

// masked-order example: if IllegalArgumentExceptionConverter came after a converter for
// java.lang.Exception, init() would throw IllegalStateException("Wrong map key order: ...")
```

The smoke test instantiates each mapped exception class with message `"test message"` (via commons-beanutils `ConstructorUtils.invokeConstructor`) and runs the wrapped converter through it; an unexpected error — anything other than the intentional `ClassCastException` of a wrongly-keyed wrapper — aborts startup.

## Notes

- `CACHE_TTL_DAYS` is a public constant (`14`); the cache expires by *access*, so frequently converted exception classes never leave the cache.
- The debug log on cache miss deliberately does not name the concrete converter because the value stored is the generic catch-all wrapper (`ExceptionConverterWrapperMap`).
- Subclass-before-superclass ordering of the underlying map is what makes the first-match scan safe; `verifyConverters` guards the invariant at startup rather than trusting insertion order.

## See Also

- [ExceptionConverterMap](ExceptionConverterMap.md) / [ExceptionConverterWrapperMap](ExceptionConverterWrapperMap.md) — the data structures built here
- [ExceptionConverterFinderVisitor](../visitor/ExceptionConverterFinderVisitor.md) — visitor facade over `findConverter`
- [ExceptionConverter](../ExceptionConverter.md) — the converter SPI
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — registers this bean automatically
- [Module README](../../../../../../README.md)
- Cucumber tests: [ExceptionConverterRegistry.feature](../../../../../../src/test/resources/cucumber/ExceptionConverterRegistry.feature)
