# ErrorDictionaryServiceImpl

`guru.nicks.commons.exception.impl.ErrorDictionaryServiceImpl` — module `commons-exception-converter`.

Abstract base implementation of `ErrorDictionaryService`: takes a raw error-code-to-translations map, sanitizes it, exposes it as an immutable sorted dictionary, and computes a stable content checksum usable as a dictionary version. Extend it once per error-code enum with your translation source (e.g. resource bundles or database rows).

## Overview

- Constructor sanitizes the input: drops `null` error codes, `null`/empty locale maps, locales with a blank `Locale#getLanguage()` (the documented result of ill-formed language tags), and blank messages; logs an error if *everything* was filtered and a warning if more than half was.
- The dictionary is stored as an immutable `ImmutableSortedMap` sorted by error-code name — thread-safe and log-friendly.
- `getSupportedLocales()` is extracted from the dictionary and sorted by language, then country.
- `getDictionaryVersion()` = `ChecksumUtils.computeJsonChecksum(...)` over the dictionary with keys pre-sorted (enum names and `Locale#toLanguageTag()`s), so the checksum is stable regardless of input map order.
- `reportIncompleteDictionary()` logs an INFO line when complete, or an ERROR naming the missing error codes — handy at startup.
- Optional `ObjectFactory<HttpServletRequest>` (must be a request-scoped proxy) feeds `resolveLocalePriority()`; `null` is allowed for non-web applications.

## Quick Start

```java
import guru.nicks.commons.exception.impl.ErrorDictionaryServiceImpl;
import guru.nicks.commons.exception.provider.MyErrorCode;
import org.springframework.stereotype.Component;

import java.util.Locale;
import java.util.Map;

@Component
public class MyErrorDictionaryService extends ErrorDictionaryServiceImpl<MyErrorCode> {

    public MyErrorDictionaryService() {
        super(Map.of(
                MyErrorCode.ORDER_NOT_FOUND, Map.of(
                        Locale.ENGLISH, "Order not found",
                        Locale.forLanguageTag("de"), "Bestellung nicht gefunden"),
                MyErrorCode.INTERNAL_ERROR, Map.of(
                        Locale.ENGLISH, "Something went wrong")),
                Locale.ENGLISH, // default / fallback locale
                null);          // or a request-scoped ObjectFactory<HttpServletRequest>
    }
}
```

## Examples

### Translation lookup with fallback

```java
import guru.nicks.commons.exception.provider.MyErrorCode;

import java.util.List;
import java.util.Locale;
import java.util.Optional;

var service = new MyErrorDictionaryService();

Optional<String> de = service.findTranslation(MyErrorCode.ORDER_NOT_FOUND,
        List.of(Locale.CHINESE)); // no zh translation -> falls back to Locale.ENGLISH -> "Order not found"

Optional<String> auto = service.findTranslationWithLocalePriority(MyErrorCode.ORDER_NOT_FOUND);
// locale list resolved from OIDC profile + Accept-Language of the current request
```

### Version & completeness at startup

```java
import guru.nicks.commons.exception.provider.MyErrorCode;

import java.util.EnumSet;

var service = new MyErrorDictionaryService();

String version = service.getDictionaryVersion(); // changes iff any translation changed
EnumSet<MyErrorCode> missing = service.getMissingErrorCodes();
// constructor already logged: "Incomplete error dictionary: 1/3 error codes of class [...] present, ..."
```

### Resolving the current user's locale priority

```java
import guru.nicks.commons.exception.provider.MyErrorCode;

import java.util.List;

List<Locale> priority = service.resolveLocalePriority();
// uses SecurityContextHolder authentication + the request from httpRequestFactory (when provided)
```

## Notes

- The `ObjectFactory<HttpServletRequest>` argument must be a **request-scoped proxy** when provided — holding a raw request beyond its lifecycle is explicitly warned against in the source.
- Dictionary sanitization also runs from the constructor, so subclass constructors must not rely on instance state being available during `super(...)`.
- `sortLocales(Map)` replaces `Locale` keys with `toLanguageTag()` because `Locale` is not `Comparable`; if two locales collapse into the same tag, the *latest* one wins — harmless since the result only feeds the checksum.
- `getMissingErrorCodes()` handles an empty dictionary with `EnumSet.noneOf(...)` because `EnumSet.copyOf` fails on empty collections.

## See Also

- [ErrorDictionaryService](../service/ErrorDictionaryService.md) — the public API implemented here
- [Module README](../../../../../../README.md)
- Cucumber tests: [ErrorDictionaryService.feature](../../../../../../src/test/resources/cucumber/ErrorDictionaryService.feature)
