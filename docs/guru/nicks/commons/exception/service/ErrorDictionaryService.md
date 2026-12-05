# ErrorDictionaryService

`guru.nicks.commons.exception.service.ErrorDictionaryService` — module `commons-exception-converter`.

Read-only API over the application's error dictionary: maps error codes to locale-dependent message strings. Client apps are expected to download the whole dictionary (and cache it with an ETag) so they can render localized error texts even for error codes invented after the app was released — mobile apps cannot be force-updated.

## Overview

- `findTranslation(T, Collection<Locale>)` — first non-blank translation trying the given locales in order; `getDefaultLocale()` is always consulted last, even when absent from (or `null` instead of) the collection.
- `findTranslationWithLocalePriority(T)` — same, but the locale list is inferred from the current user's OIDC profile (`OpenIdConnectData#getLanguageCode()`) and the `Accept-Language` header.
- `resolveLocalePriority()` — delegates to `LocaleUtils.resolveLocalePriority(Authentication, HttpServletRequest, Collection)`; never `null`, possibly empty.
- `getDictionary()` — all translations; `getMissingErrorCodes()` — error codes absent from the dictionary; `getSupportedLocales()` — dictionary locales sorted by language, then country.
- `getDictionaryVersion()` — an opaque checksum-like string (no semver inside), stable as long as dictionary content is stable; `getErrorCodeClass()` — the enum class.

## Quick Start

```java
import guru.nicks.commons.exception.service.ErrorDictionaryService;
import guru.nicks.commons.exception.provider.MyErrorCode;
import lombok.RequiredArgsConstructor;

import java.util.Locale;
import java.util.Optional;

@RequiredArgsConstructor
public class ErrorMessenger {

    private final ErrorDictionaryService<MyErrorCode> errorDictionaryService;

    public String messageFor(MyErrorCode code) {
        return errorDictionaryService.findTranslation(code, java.util.List.of(Locale.FRENCH))
                .orElse("Something went wrong"); // your own last-resort text
    }
}
```

## Examples

### Explicit locale priority

```java
import guru.nicks.commons.exception.provider.MyErrorCode;

import java.util.List;
import java.util.Locale;
import java.util.Optional;

Optional<String> de = errorDictionaryService.findTranslation(MyErrorCode.ORDER_NOT_FOUND,
        List.of(Locale.GERMANY, Locale.GERMAN));
// first non-blank hit wins; falls back to getDefaultLocale() if neither locale has a translation
```

### Locale priority from the current request

```java
import guru.nicks.commons.exception.provider.MyErrorCode;

import java.util.List;
import java.util.Optional;

Optional<String> text = errorDictionaryService.findTranslationWithLocalePriority(MyErrorCode.ORDER_NOT_FOUND);

List<Locale> priority = errorDictionaryService.resolveLocalePriority();
// inside a web request: OIDC language first, then Accept-Language; outside: empty/shorter list
```

### Dictionary introspection

```java
import guru.nicks.commons.exception.provider.MyErrorCode;

import java.util.EnumSet;
import java.util.List;
import java.util.Locale;
import java.util.Map;

Map<MyErrorCode, Map<Locale, String>> all = errorDictionaryService.getDictionary();
List<Locale> supported = errorDictionaryService.getSupportedLocales(); // sorted by language, then country
EnumSet<MyErrorCode> missing = errorDictionaryService.getMissingErrorCodes();
String version = errorDictionaryService.getDictionaryVersion();        // e.g. for ETag computation
```

## Notes

- The interface is generic over `T extends Enum<T>`: error codes are enum members, which is what makes `getMissingErrorCodes()` return an `EnumSet`.
- Implementations are expected to be immutable/thread-safe after construction — see `ErrorDictionaryServiceImpl` for the reference behavior (sanitized, sorted, checksummed dictionary).
- `findTranslation(...)` requires a non-null error code; `locales` may be `null` — then only the default locale is tried.

## See Also

- [ErrorDictionaryServiceImpl](../impl/ErrorDictionaryServiceImpl.md) — abstract base implementation
- [ErrorCodeMapper](../mapper/ErrorCodeMapper.md) — error-code ↔ exception ↔ HTTP-status mapping
- [Module README](../../../../../../README.md)
- Cucumber tests: [ErrorDictionaryService.feature](../../../../../../src/test/resources/cucumber/ErrorDictionaryService.feature)
