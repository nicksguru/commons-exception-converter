# ConnectExceptionConverter

`guru.nicks.commons.exception.converter.ConnectExceptionConverter` — module `commons-exception-converter`.

Converts `java.net.ConnectException` — thrown when the given host and port do not accept connections — into `guru.nicks.commons.exception.http.ServiceTimeoutException` (HTTP 504). Use it to report unreachable downstream services as gateway timeouts instead of raw 500s.

## Overview

- Mapping: `ConnectException` → `ServiceTimeoutException` — `@RootHttpStatus(HttpStatus.GATEWAY_TIMEOUT)`, i.e. HTTP **504**.
- Default conversion: the target is built via its public `(Throwable)` constructor; the original exception becomes the cause, its message is not copied.
- Registered automatically as a bean `connectExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.converter.ConnectExceptionConverter;
import guru.nicks.commons.exception.http.ServiceTimeoutException;

import java.net.ConnectException;

BusinessException e = new ConnectExceptionConverter()
        .convert(new ConnectException("Connection refused: db.internal:5432"));
// -> ServiceTimeoutException (HTTP 504) with the ConnectException as cause
```

## Examples

### Outbound call guard

```java
import guru.nicks.commons.exception.http.ServiceTimeoutException;
import lombok.RequiredArgsConstructor;

import java.net.Socket;

@RequiredArgsConstructor
public class PaymentClient {

    public BusinessException lastError;

    public void connect(String host, int port) {
        try {
            new Socket(host, port);
        } catch (java.io.IOException ioError) {
            if (ioError instanceof java.net.ConnectException refused) {
                throw new ConnectExceptionConverter().convert(refused);
            }
            throw new IllegalStateException(ioError);
        }
    }
}
```

## Notes

- Connection issues that already crossed the wire but timed out usually surface as other exception types; this converter covers only `ConnectException` (and its subclasses).
- Related mapping: `NoFallbackAvailableExceptionConverter` also targets `ServiceTimeoutException`, for the circuit-breaker case.

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI and default conversion semantics
- [NoFallbackAvailableExceptionConverter](NoFallbackAvailableExceptionConverter.md) — sibling converter with the same target
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
