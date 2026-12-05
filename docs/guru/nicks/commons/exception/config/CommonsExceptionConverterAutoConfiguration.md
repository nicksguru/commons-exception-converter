# CommonsExceptionConverterAutoConfiguration

`guru.nicks.commons.exception.config.CommonsExceptionConverterAutoConfiguration` — module `commons-exception-converter`.

Spring Boot auto-configuration that registers every built-in exception converter plus the supporting registry, mapper, and visitor beans — all guarded by `@ConditionalOnMissingBean`, so any of them can be overridden by declaring your own bean of the same type. Adding this module to the classpath is all that is needed to activate the framework.

## Overview

- **21 converter beans**, each `@ConditionalOnMissingBean`, one per supported 3rd-party/Spring exception (see the `converter` package docs).
- **`ExceptionConverterRegistry`** bean (`exceptionConverterRegistry(List<ExceptionConverter<?, ?>>)`) collecting all converter beans, verifying their order at startup, and powering lookups.
- **`FieldErrorMapper`** bean for `FieldError` → `FieldErrorDto` rendering.
- **`FieldErrorDiscovererVisitor`** bean (wired with the `FieldErrorMapper`) and **`ExceptionConverterFinderVisitor`** bean (wired with the registry).
- All bean methods log at DEBUG when they build a bean.

## Quick Start

```xml
<dependency>
    <groupId>guru.nicks.commons</groupId>
    <artifactId>exception-converter</artifactId>
</dependency>
```

No further setup: with the auto-configuration active, converting a caught exception is a matter of injecting the visitor:

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.visitor.ExceptionConverterFinderVisitor;
import lombok.RequiredArgsConstructor;

import java.util.Optional;

@RequiredArgsConstructor
public class MyControllerAdvice {

    private final ExceptionConverterFinderVisitor exceptionConverterFinderVisitor;

    public Optional<BusinessException> toBusinessException(Throwable t) {
        return exceptionConverterFinderVisitor.visit(t);
    }
}
```

## Examples

### Registered beans at a glance

| Bean method | Type | Purpose |
|---|---|---|
| `exceptionConverterRegistry(...)` | [ExceptionConverterRegistry](../mapper/ExceptionConverterRegistry.md) | Index of all converters, lookup + startup verification |
| `fieldErrorMapper()` | [FieldErrorMapper](../../rest/v1/mapper/FieldErrorMapper.md) | `FieldError` DTO rendering |
| `fieldErrorDiscovererVisitor(...)` | [FieldErrorDiscovererVisitor](../visitor/FieldErrorDiscovererVisitor.md) | Field-error extraction from validation exceptions |
| `exceptionConverterFinderVisitor(...)` | [ExceptionConverterFinderVisitor](../visitor/ExceptionConverterFinderVisitor.md) | Throwable → `BusinessException` via the registry |
| `bindExceptionConverter()`, `connectExceptionConverter()`, `businessExceptionConverter()`, `securityExceptionConverter()`, `multipartExceptionConverter()`, `validationExceptionConverter()`, `accessDeniedExceptionConverter()`, `illegalStateExceptionConverter()`, `dateTimeParseExceptionConverter()`, `illegalArgumentExceptionConverter()`, `noResourceFoundExceptionConverter()`, `conversionFailedExceptionConverter()`, `propertyReferenceExceptionConverter()`, `missingRequestValueExceptionConverter()`, `noFallbackAvailableExceptionConverter()`, `missingRequestHeaderExceptionConverter()`, `unsupportedOperationExceptionConverter()`, `httpMessageNotReadableExceptionConverter()`, `methodArgumentMismatchExceptionConverter()`, `httpMediaTypeNotSupportedExceptionConverter()`, `httpRequestMethodNotSupportedExceptionConverter()` | `guru.nicks.commons.exception.converter.*` | The built-in converters |

### Overriding a built-in converter

Because each bean is `@ConditionalOnMissingBean`, defining your own replaces the default:

```java
import guru.nicks.commons.exception.converter.MultipartExceptionConverter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MyConverterOverrides {

    @Bean
    public MultipartExceptionConverter multipartExceptionConverter() {
        return new MultipartExceptionConverter(); // or your subclass with custom convert(...)
    }
}
```

### Adding your own converter

Any extra `ExceptionConverter` bean joins the registry automatically (the registry bean takes `List<ExceptionConverter<?, ?>>` of *all* converter beans):

```java
import guru.nicks.commons.exception.ExceptionConverter;
import guru.nicks.commons.exception.http.ServiceTimeoutException;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.concurrent.TimeoutException;

@Configuration
public class MyExceptionConverters {

    @Bean
    public ExceptionConverter<TimeoutException, ServiceTimeoutException> timeoutExceptionConverter() {
        return new ExceptionConverter<>() { };
    }
}
```

## Notes

- Defining two beans of the same converter type makes both enter the registry and triggers its collision check (`IllegalStateException` from `ExceptionConverterMap.of(...)`) — override by replacement, not by addition.
- The registry bean itself is also `@ConditionalOnMissingBean`, so an application can supply a fully custom registry (e.g. with a different cache policy).
- Converter beans have no dependencies; the two visitor beans depend on `FieldErrorMapper` / `ExceptionConverterRegistry` respectively.

## See Also

- [ExceptionConverterRegistry](../mapper/ExceptionConverterRegistry.md) — the central bean built here
- [ExceptionConverter](../ExceptionConverter.md) — the converter SPI
- [ExceptionConverterFinderVisitor](../visitor/ExceptionConverterFinderVisitor.md), [FieldErrorDiscovererVisitor](../visitor/FieldErrorDiscovererVisitor.md), [FieldErrorMapper](../../rest/v1/mapper/FieldErrorMapper.md) — the supporting beans
- [Module README](../../../../../../README.md)
