# AccessDeniedExceptionConverter

`guru.nicks.commons.exception.converter.AccessDeniedExceptionConverter` — module `commons-exception-converter`.

Converts Spring Security's `org.springframework.security.access.AccessDeniedException` into `guru.nicks.commons.exception.http.UnauthorizedException` (HTTP 401). Reach for it (or rather, enjoy it silently) whenever a request is rejected by the security layer.

## Overview

- Mapping: `AccessDeniedException` → `UnauthorizedException` — `@RootHttpStatus(HttpStatus.UNAUTHORIZED)`, i.e. HTTP **401**.
- Uses the default `ExceptionConverter.convert(...)`: the target is built through its public `(Throwable)` constructor, so the original exception becomes the cause and its message is not copied.
- Covers subclasses too: the registry matches by superclass (`isAssignableFrom` scan), so e.g. `org.springframework.security.web.csrf.CsrfException` is converted here as well.
- Registered automatically as a bean `accessDeniedExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.AccessDeniedExceptionConverter;
import guru.nicks.commons.exception.http.UnauthorizedException;

import org.springframework.security.access.AccessDeniedException;

BusinessException e = new AccessDeniedExceptionConverter()
        .convert(new AccessDeniedException("Access is denied"));
// -> UnauthorizedException (HTTP 401) with the AccessDeniedException as cause
```

## Examples

### Spring Security subclasses

The class Javadoc notes that `AccessDeniedException` subclasses such as `CsrfException` look like HTTP 403 material, but the underlying reason (missing/invalid credentials) is really more 401 than 403 — hence the mapping to `UnauthorizedException`:

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.http.UnauthorizedException;
import org.springframework.security.access.AccessDeniedException;

AccessDeniedException csrfFailure = new AccessDeniedException("Invalid CSRF token");
UnauthorizedException e = new AccessDeniedExceptionConverter().convert(csrfFailure);
// -> HTTP 401
```

### In a Spring application

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.visitor.ExceptionConverterFinderVisitor;
import lombok.RequiredArgsConstructor;

import java.util.Optional;

@RequiredArgsConstructor
public class SecurityAdvice {

    private final ExceptionConverterFinderVisitor exceptionConverterFinderVisitor;

    public Optional<BusinessException> translate(AccessDeniedException cause) {
        return exceptionConverterFinderVisitor.visit(cause);
    }
}
```

## Notes

- The status rendering (401 vs 403) is decided by `guru.nicks.commons.exception.http.UnauthorizedException`, whose `@RootHttpStatus` is `HttpStatus.UNAUTHORIZED`.
- Override by declaring your own `AccessDeniedExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [ExceptionConverterRegistry](../mapper/ExceptionConverterRegistry.md) — lookup incl. subclass matching
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
