# ErrorCodeMapper

`guru.nicks.commons.exception.mapper.ErrorCodeMapper` — module `commons-exception-converter`.

Bidirectional mapping helpers between an application's error-code enum (`T extends BusinessExceptionProvider`), `guru.nicks.commons.exception.BusinessException`, and `org.springframework.http.HttpStatus`. Implement it (typically by an enum) to translate in every direction: exception → error code, error code → HTTP status, HTTP status → business exception.

## Overview

- `toErrorCode(BusinessException)` finds the error code whose exception class equals (or is the closest parent of) the given exception; `null` or unknown exceptions fall back to `getDefaultErrorCode()`.
- `toErrorCode(HttpStatus)` / `toErrorCode(int)` resolve the error code registered for a status via `@RootHttpStatus`-annotated exception classes (see `guru.nicks.commons.exception.RootHttpStatus`); unknown statuses fall back to the default error code.
- `toHttpStatus(BusinessException)` / `toHttpStatus(T)` return the status declared by the closest `@RootHttpStatus`-annotated parent of the exception class; unknown cases fall back to `getDefaultHttpStatus()`.
- `toException(HttpStatus, Throwable)` / `toException(int, Throwable)` build a `BusinessException` via `BusinessExceptionProvider#toException(Throwable)`.
- `getCurrentHttpRequestUri()` reads the current request URI from `RequestContextHolder`, returning `Optional.empty()` outside servlet request contexts (e.g. JMS listeners).

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.mapper.ErrorCodeMapper;
import org.springframework.http.HttpStatus;

public class MyErrorCodeMapper implements ErrorCodeMapper<MyErrorCode> {

    @Override
    public ErrorCodeRegistry<MyErrorCode> getErrorCodeRegistry() {
        return new MyErrorCodeRegistry(); // your ErrorCodeRegistry subclass
    }

    @Override
    public HttpStatus getDefaultHttpStatus() {
        return HttpStatus.INTERNAL_SERVER_ERROR;
    }

    @Override
    public MyErrorCode getDefaultErrorCode() {
        return MyErrorCode.INTERNAL_ERROR;
    }
}
```

## Examples

### Exception to error code and back to HTTP status

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.http.NotFoundException;
import org.springframework.http.HttpStatus;

MyErrorCodeMapper mapper = new MyErrorCodeMapper();

BusinessException e = new NotFoundException("user 42");

MyErrorCode code = mapper.toErrorCode(e);       // error code of NotFoundException (or closest parent)
HttpStatus status = mapper.toHttpStatus(e);     // HttpStatus.NOT_FOUND
HttpStatus status2 = mapper.toHttpStatus(code); // same, resolved through the registry
```

### HTTP status to exception

```java
import guru.nicks.commons.exception.BusinessException;
import org.springframework.http.HttpStatus;

BusinessException e = mapper.toException(HttpStatus.GATEWAY_TIMEOUT, timeoutCause);
// instance of the exception class registered for 504, wrapping timeoutCause as its cause

BusinessException e2 = mapper.toException(404, notFoundCause); // int overload works the same
```

### Unknown / null inputs fall back to defaults

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.http.NotFoundException;
import org.springframework.http.HttpStatus;

MyErrorCode fallbackCode = mapper.toErrorCode(null);                        // getDefaultErrorCode()
HttpStatus fallbackStatus = mapper.toHttpStatus(new NotFoundException("")); // status of NotFoundException,
                                                                            // not the default, because a
                                                                            // @RootHttpStatus parent exists
BusinessException fallback = mapper.toException(HttpStatus.I_AM_A_TEAPOT, cause);
// no registration for this status -> built from getDefaultErrorCode()
```

### Current request URI (web context only)

```java
import java.util.Optional;

Optional<String> uri = mapper.getCurrentHttpRequestUri();
// e.g. Optional["/api/v1/orders/42"] inside a servlet request; Optional.empty() in JMS/scheduled jobs
```

## Notes

- Lookups deliberately avoid `Map#getOrDefault()` because some map implementations throw on `null` keys — that is why every method handles `null` arguments via `Optional.ofNullable(...)` explicitly.
- The default error code is not cached in a static field on purpose: an enum implementing this interface is initialized *while* its members are being created, so class-level references to enum members would be `null`.
- `toErrorCode(int)` resolves the raw status code through `HttpRequestUtils.resolveHttpStatus(int)` first; unknown numbers degrade to the default error code.

## See Also

- [ErrorCodeRegistry](ErrorCodeRegistry.md) — the underlying storage for all mappings
- [ExceptionConverterRegistry](ExceptionConverterRegistry.md) — converter (not error-code) lookup
- [Module README](../../../../../../README.md)
