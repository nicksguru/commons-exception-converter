# ErrorCodeRegistry

`guru.nicks.commons.exception.mapper.ErrorCodeRegistry` — module `commons-exception-converter`.

Abstract in-memory storage that registers an application's error codes (`T extends BusinessExceptionProvider`) together with their exception classes and HTTP statuses, and keeps all three directions consistent. Extend it once per error-code enum to power `ErrorCodeMapper` lookups.

## Overview

- `exceptionClassToErrorCode`: `SubclassBeforeSuperclassMap` from `BusinessException` classes to error codes, so subclasses inherit their parent's error code.
- `exceptionClassToHttpStatus`: exception classes annotated with `guru.nicks.commons.exception.RootHttpStatus` mapped to their `HttpStatus` (subclasses again inherit).
- `httpStatusToErrorCode`: reverse `EnumMap` from `HttpStatus` to the error code whose exception carries `@RootHttpStatus`.
- `errorCodeToExceptionClass`: the `Function<T, Class<? extends BusinessException>>` passed to the constructor, exposed as a getter.
- Detects conflicts eagerly: two error codes bound to the same exception class, or two exception classes declared as roots for the same HTTP status, both abort with `IllegalStateException`.
- During registration each exception class is instantiated once to prove its `Throwable`-argument constructor works (`BeanInstantiationException` on failure).

## Quick Start

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.mapper.ErrorCodeRegistry;
import guru.nicks.commons.exception.provider.MyErrorCode;

import java.util.Set;

public class MyErrorCodeRegistry extends ErrorCodeRegistry<MyErrorCode> {

    public MyErrorCodeRegistry() {
        super(MyErrorCode::getExceptionClass); // Function<T, Class<? extends BusinessException>>
    }

    @Override
    protected Set<MyErrorCode> getAllErrorCodes() {
        return Set.of(MyErrorCode.values()); // typically EnumSet.allOf(MyErrorCode.class)
    }
}
```

## Examples

### Registration side effects

Given an error code enum whose members point at exception classes:

```java
import guru.nicks.commons.exception.http.NotFoundException;
import org.springframework.http.HttpStatus;

var registry = new MyErrorCodeRegistry();

registry.getExceptionClassToErrorCode().get(NotFoundException.class);
// -> the error code bound to NotFoundException

registry.getHttpStatusToErrorCode().get(HttpStatus.NOT_FOUND);
// -> same error code, because NotFoundException is @RootHttpStatus(HttpStatus.NOT_FOUND)

registry.getExceptionClassToHttpStatus().get(NotFoundException.class);
// -> HttpStatus.NOT_FOUND

registry.getErrorCodeToExceptionClass().apply(code);
// -> NotFoundException.class
```

Subclasses of a registered exception resolve through `SubclassBeforeSuperclassMap` (used by `ErrorCodeMapper`), so a custom `UserNotFoundException extends NotFoundException` maps to the same error code and HTTP 404 without extra registration.

## Notes

- `getAllErrorCodes()` is called **from the constructor**: it cannot refer to instance fields (they are still `null`), only to static ones — the Javadoc warning in the source is explicit about this.
- Only *directly* annotated classes are registered as HTTP-status roots: `AnnotationUtils.getAnnotation(...)` is used without meta-annotation/inheritance merging, which is exactly what lets the registry detect conflicting subclass annotations.
- An empty `getAllErrorCodes()` result logs a warning (`No error codes registered: is getAllErrorCodes() correct?`) instead of failing.

## See Also

- [ErrorCodeMapper](ErrorCodeMapper.md) — the lookup facade built on top of this registry
- [ExceptionConverterRegistry](ExceptionConverterRegistry.md) — the analogous registry for exception converters
- [Module README](../../../../../../README.md)
