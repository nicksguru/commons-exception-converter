# MissingRequestHeaderExceptionConverter

`guru.nicks.commons.exception.converter.MissingRequestHeaderExceptionConverter` — module `commons-exception-converter`.

Converts Spring MVC's `org.springframework.web.bind.MissingRequestHeaderException` (a `@RequestHeader`-annotated parameter is absent) into `guru.nicks.commons.exception.http.BadRequestException` (HTTP 400) with a clean, fixed message. Reach for it whenever required headers like `X-API-Key` are missing.

## Overview

- Mapping: `MissingRequestHeaderException` → `BadRequestException` — `@RootHttpStatus(HttpStatus.BAD_REQUEST)`, i.e. HTTP **400**.
- Overrides `convert(...)`: returns `new BadRequestException("Missing request header", cause)` — replacing the original message (`Required request header 'X-API-Key' for method parameter type String is not present`) which reveals too much technical detail, e.g. the Java class of the header value.
- Registered automatically as a bean `missingRequestHeaderExceptionConverter()`.

## Quick Start

```java
import guru.nicks.commons.exception.http.BadRequestException;
import guru.nicks.commons.exception.converter.MissingRequestHeaderExceptionConverter;

import org.springframework.web.bind.MissingRequestHeaderException;

BadRequestException e = new MissingRequestHeaderExceptionConverter().convert(missingHeaderException);
// missingHeaderException: raised by Spring MVC for a missing @RequestHeader
// -> BadRequestException (HTTP 400), message "Missing request header", original exception as cause
```

## Examples

### Raised and converted in a controller

```java
import guru.nicks.commons.exception.http.BadRequestException;
import org.springframework.web.bind.MissingRequestHeaderException;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ApiController {

    public void requireApiKey(String xApiKey) {
        if (xApiKey == null) {
            throw new MissingRequestHeaderException("X-API-Key", null, false);
        }
    }

    public BadRequestException translate(MissingRequestHeaderException cause) {
        return new MissingRequestHeaderExceptionConverter().convert(cause);
    }
}
```

Or, typically, via the auto-configured visitor in a controller advice (see [ExceptionConverterFinderVisitor](../visitor/ExceptionConverterFinderVisitor.md)).

## Notes

- The client-facing message is the constant `"Missing request header"`; the missing header's name is only in the cause, not in the converted exception's message.
- Related converter: `MissingRequestValueExceptionConverter` produces the analogous `"Missing request value"` for missing parameters/parts.
- Override by declaring your own `MissingRequestHeaderExceptionConverter` bean (the auto-configured one is `@ConditionalOnMissingBean`).

## See Also

- [ExceptionConverter](../ExceptionConverter.md) — the SPI; this converter is an example of the custom-`convert(...)` style
- [MissingRequestValueExceptionConverter](MissingRequestValueExceptionConverter.md) — missing-parameter sibling
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
