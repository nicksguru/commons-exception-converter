# [Nicks.Guru](https://nicks.guru) Commons Exception Converter

![Latest version](https://img.shields.io/maven-central/v/guru.nicks.commons/exception-converter?filter=!25.*&label=Latest%20version:&cacheSeconds=10800)
:rocket:
![Release date](https://img.shields.io/maven-central/last-update/guru.nicks.commons/exception-converter?label=&color=orange&cacheSeconds=10800)

Framework for converting exceptions.

## Versioning

The version format is inspired by [Scalver](https://scalver.org) and looks like `M.yymmdd.N` (in UTC timezone), where:

* `M`  - major version, same as in [SemVer](https://semver.org): starts from 0, increments in case of backwards
  incompatibility
* `yy` - year minus 2000: 25 for 2025, 100 for 2100
* `mm` - month (zero-padded): 01 = Jan, 02 = Feb, 12 = Dec
* `dd` - day of month (zero-padded): 01 to 31
* `N`  - incremental build number, starts from 0 every day

## Usage

See full version history on
[Maven Central](https://central.sonatype.com/namespace/guru.nicks.commons), use as follows:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>guru.nicks.commons</groupId>
            <artifactId>bom</artifactId>
            <!-- 400.* for Sprint Boot 4; 300.* for Spring Boot 3 -->
            <version>400.261119.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
      <groupId>guru.nicks.commons</groupId>
      <artifactId>exception-converter</artifactId>
  </dependency>
</dependencies>
```

## Documentation

To browse the API documentation, click [here](https://nicks.guru/commons/commons-exception-converter/apidocs).

This software adheres to the BDD (Behavior-Driven Development) approach. See module usage examples in Cucumber
test [scenarios](src/test/resources/cucumber/) and [steps](src/test/java/guru/nicks/cucumber/).

### Usage Examples

Copy-paste-ready boilerplate for the classes of this module, one page per class (docs mirror the package structure).

#### `guru.nicks.commons.exception` — core contracts

| Class                                                                                                                       | Purpose                                                                                                             |
|-----------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| [ExceptionConverter](docs/guru/nicks/commons/exception/ExceptionConverter.md)                                               | SPI mapping any exception to a `BusinessException` subclass (wrap-as-cause by default, custom `convert()` optional) |
| [SubclassBeforeSuperclassExceptionIterator](docs/guru/nicks/commons/exception/SubclassBeforeSuperclassExceptionIterator.md) | Cause-chain iterator visiting subclasses before superclasses, with `acceptUntilResult(visitor)` helpers             |

#### `guru.nicks.commons.exception.config` — auto-configuration

| Class                                                                                                                                | Purpose                                                                                                                          |
|--------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| [CommonsExceptionConverterAutoConfiguration](docs/guru/nicks/commons/exception/config/CommonsExceptionConverterAutoConfiguration.md) | Registers all built-in converters plus registry / mapper / visitor beans, every bean overridable via `@ConditionalOnMissingBean` |

#### `guru.nicks.commons.exception.converter` — built-in exception converters

| Class                                                                                                                                             | Purpose                                                                                                                          |
|---------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| [AccessDeniedExceptionConverter](docs/guru/nicks/commons/exception/converter/AccessDeniedExceptionConverter.md)                                   | `AccessDeniedException` (incl. `CsrfException`) to `UnauthorizedException` (HTTP 401)                                            |
| [BindExceptionConverter](docs/guru/nicks/commons/exception/converter/BindExceptionConverter.md)                                                   | `BindException` to `BadRequestException` (HTTP 400), field errors kept as cause                                                  |
| [BusinessExceptionConverter](docs/guru/nicks/commons/exception/converter/BusinessExceptionConverter.md)                                           | Identity converter — passes any `BusinessException` through untouched                                                            |
| [ConnectExceptionConverter](docs/guru/nicks/commons/exception/converter/ConnectExceptionConverter.md)                                             | `ConnectException` (host/port refusing connections) to `ServiceTimeoutException` (HTTP 504)                                      |
| [ConversionFailedExceptionConverter](docs/guru/nicks/commons/exception/converter/ConversionFailedExceptionConverter.md)                           | `ConversionFailedException` (wrong request field type) to `BadRequestException` (HTTP 400)                                       |
| [DateTimeParseExceptionConverter](docs/guru/nicks/commons/exception/converter/DateTimeParseExceptionConverter.md)                                 | `DateTimeParseException` to `BadRequestException` (HTTP 400)                                                                     |
| [HttpMediaTypeNotSupportedExceptionConverter](docs/guru/nicks/commons/exception/converter/HttpMediaTypeNotSupportedExceptionConverter.md)         | `HttpMediaTypeNotSupportedException` to `UnsupportedMediaTypeException` (HTTP 415)                                               |
| [HttpMessageNotReadableExceptionConverter](docs/guru/nicks/commons/exception/converter/HttpMessageNotReadableExceptionConverter.md)               | `HttpMessageNotReadableException` (malformed request body) to `BadRequestException` (HTTP 400)                                   |
| [HttpRequestMethodNotSupportedExceptionConverter](docs/guru/nicks/commons/exception/converter/HttpRequestMethodNotSupportedExceptionConverter.md) | `HttpRequestMethodNotSupportedException` to `MethodNotAllowedException` (HTTP 405)                                               |
| [IllegalArgumentExceptionConverter](docs/guru/nicks/commons/exception/converter/IllegalArgumentExceptionConverter.md)                             | `IllegalArgumentException` (incl. `NumberFormatException`) to `BadRequestException` (HTTP 400)                                   |
| [IllegalStateExceptionConverter](docs/guru/nicks/commons/exception/converter/IllegalStateExceptionConverter.md)                                   | `IllegalStateException` to `ConflictException` (HTTP 409)                                                                        |
| [MethodArgumentMismatchExceptionConverter](docs/guru/nicks/commons/exception/converter/MethodArgumentMismatchExceptionConverter.md)               | `MethodArgumentTypeMismatchException` (e.g. unconvertible enum value) to `BadRequestException` (HTTP 400)                        |
| [MissingRequestHeaderExceptionConverter](docs/guru/nicks/commons/exception/converter/MissingRequestHeaderExceptionConverter.md)                   | `MissingRequestHeaderException` to `BadRequestException` (HTTP 400) with fixed "Missing request header" message                  |
| [MissingRequestValueExceptionConverter](docs/guru/nicks/commons/exception/converter/MissingRequestValueExceptionConverter.md)                     | `MissingRequestValueException` to `BadRequestException` (HTTP 400) with fixed "Missing request value" message                    |
| [MultipartExceptionConverter](docs/guru/nicks/commons/exception/converter/MultipartExceptionConverter.md)                                         | `MultipartException` (multipart size limits exceeded) to `ContentTooLargeException` (HTTP 413)                                   |
| [NoFallbackAvailableExceptionConverter](docs/guru/nicks/commons/exception/converter/NoFallbackAvailableExceptionConverter.md)                     | `NoFallbackAvailableException` (open circuit breaker, no fallback) to `ServiceTimeoutException` (HTTP 504)                       |
| [NoResourceFoundExceptionConverter](docs/guru/nicks/commons/exception/converter/NoResourceFoundExceptionConverter.md)                             | `NoResourceFoundException` (unknown URL) to `NotFoundException` (HTTP 404)                                                       |
| [PropertyReferenceExceptionConverter](docs/guru/nicks/commons/exception/converter/PropertyReferenceExceptionConverter.md)                         | `PropertyReferenceException` (bad sort property) to `BadRequestException` (HTTP 400) plus synthetic `NoSuchProperty` field error |
| [SecurityExceptionConverter](docs/guru/nicks/commons/exception/converter/SecurityExceptionConverter.md)                                           | `SecurityException` to `UnauthorizedException` (HTTP 401)                                                                        |
| [UnsupportedOperationExceptionConverter](docs/guru/nicks/commons/exception/converter/UnsupportedOperationExceptionConverter.md)                   | `UnsupportedOperationException` (incl. commons-lang3 `NotImplementedException`) to `NotImplementedException` (HTTP 501)          |
| [ValidationExceptionConverter](docs/guru/nicks/commons/exception/converter/ValidationExceptionConverter.md)                                       | `jakarta.validation.ValidationException` (incl. `ConstraintViolationException`) to `BadRequestException` (HTTP 400)              |

#### `guru.nicks.commons.exception.impl` — error dictionary implementation

| Class                                                                                              | Purpose                                                                                                       |
|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| [ErrorDictionaryServiceImpl](docs/guru/nicks/commons/exception/impl/ErrorDictionaryServiceImpl.md) | Abstract base that sanitizes, sorts, and checksums an error dictionary and resolves locale-aware translations |

#### `guru.nicks.commons.exception.mapper` — registries & mapping

| Class                                                                                                    | Purpose                                                                                                                 |
|----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| [ErrorCodeMapper](docs/guru/nicks/commons/exception/mapper/ErrorCodeMapper.md)                           | Error-code enum ↔ `BusinessException` ↔ `HttpStatus` bidirectional mapping facade                                       |
| [ErrorCodeRegistry](docs/guru/nicks/commons/exception/mapper/ErrorCodeRegistry.md)                       | Registers error codes with their exception classes and `@RootHttpStatus` statuses; eager collision checks               |
| [ExceptionConverterMap](docs/guru/nicks/commons/exception/mapper/ExceptionConverterMap.md)               | Subclass-before-superclass ordered map of exception classes to converters, built via `of(...)` with collision detection |
| [ExceptionConverterRegistry](docs/guru/nicks/commons/exception/mapper/ExceptionConverterRegistry.md)     | Bean indexing all converters; cached inheritance-aware `findConverter(Throwable)` plus startup verification             |
| [ExceptionConverterWrapperMap](docs/guru/nicks/commons/exception/mapper/ExceptionConverterWrapperMap.md) | Throwable-generalized converter wrappers for unchecked registry-side invocation                                         |

#### `guru.nicks.commons.exception.service` — error dictionary API

| Class                                                                                         | Purpose                                                                                            |
|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| [ErrorDictionaryService](docs/guru/nicks/commons/exception/service/ErrorDictionaryService.md) | Maps error codes to localized messages; dictionary introspection, missing-code report, and version |

#### `guru.nicks.commons.exception.visitor` — reflection visitors

| Class                                                                                                           | Purpose                                                                                 |
|-----------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| [ExceptionConverterFinderVisitor](docs/guru/nicks/commons/exception/visitor/ExceptionConverterFinderVisitor.md) | Reflection visitor converting any `Throwable` to a `BusinessException` via the registry |
| [FieldErrorDiscovererVisitor](docs/guru/nicks/commons/exception/visitor/FieldErrorDiscovererVisitor.md)         | Extracts `FieldErrorDto` lists from known validation exceptions                         |

#### `guru.nicks.commons.rest.v1.mapper` — REST field-error mapping

| Class                                                                          | Purpose                                                                  |
|--------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| [FieldErrorMapper](docs/guru/nicks/commons/rest/v1/mapper/FieldErrorMapper.md) | `FieldError` to `FieldErrorDto` rendering with dotted field-name masking |

## AI Tip

Grab a 10% discount on **GLM Coding Plan**.

🚀 Full support for 10+ top coding tools such as Claude Code, Cursor, Cline, Kilo Code, Roo Code.
**[Subscribe now](https://z.ai/subscribe?ic=FQFBJRY7RM)** and take advantage of the limited-time offer.

![score](assets/glm47-score.png)

## Disclaimer

THIS CODE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING BUT NOT LIMITED
TO THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. USE AT YOUR OWN RISK.

Copyright © 2025-2026 [nicks.guru](https://nicks.guru). All rights reserved.
