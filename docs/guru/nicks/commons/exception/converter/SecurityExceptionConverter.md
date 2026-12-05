# SecurityExceptionConverter

`guru.nicks.commons.exception.converter.SecurityExceptionConverter` — module `commons-exception-converter`.

Converts `java.lang.SecurityException` — raised by the JDK and libraries on security-policy violations, e.g. invalid keys or forbidden system operations — into `guru.nicks.commons.exception.http.UnauthorizedException` (HTTP 401).

## Overview

- Mapping: `SecurityException` → `UnauthorizedException` — `@RootHttpStatus(HttpStatus.UNAUTHORIZED)`, i.e. HTTP **401**.
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception becomes the cause, its message is not copied.
- Covers all subclasses (registry superclass scan).
- Registered automatically as a bean `securityExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.SecurityExceptionConverter;
import guru.nicks.commons.exception.http.UnauthorizedException;

BusinessException e = new SecurityExceptionConverter()
        .convert(new java.security.SecurityException("invalid signature"));
// -> UnauthorizedException (HTTP 401) with the SecurityException as cause
```

## Examples

### Cryptographic verification guard

```java
import guru.nicks.commons.exception.http.UnauthorizedException;

public void verify(java.security.Signature signature, byte[] data) throws java.security.SignatureException {
    if (!signature.verify(data)) {
        throw new SecurityExceptionConverter()
                .convert(new java.security.SecurityException("signature verification failed"));
        // -> HTTP 401 to the caller
    }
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

    public Optional<BusinessException> translate(Throwable t) {
        return exceptionConverterFinderVisitor.visit(t);
    }
}
```

## Notes

- Spring Security's own `AccessDeniedException` is a different exception with its own converter (`AccessDeniedExceptionConverter`, also targeting HTTP 401); this one covers JDK-level `SecurityException`s such as those from key/signature operations.
- Override by declaring your own `SecurityExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [AccessDeniedExceptionConverter](AccessDeniedExceptionConverter.md) — Spring Security sibling (same HTTP status)
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
