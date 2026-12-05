# FieldErrorMapper

`guru.nicks.commons.rest.v1.mapper.FieldErrorMapper` — module `commons-exception-converter`.

Converts Spring `FieldError` objects into `guru.nicks.commons.rest.dto.FieldErrorDto` for REST responses, and masks dotted field names so clients see the failing property only. Used by `FieldErrorDiscovererVisitor` for binding/validation exceptions.

## Overview

- `maskFieldName(String)` (static) strips the `outer.field.` prefix: `user.profile.firstName` → `firstName`; names without dots (or with a trailing dot) pass through unchanged; `null` → `null`.
- `toDto(FieldError)` builds `FieldErrorDto(masked field name, error code, null, null)`.
- Error arguments (e.g. min/max of `@Size(min=3)`) are intentionally **not** rendered: the `RETRIEVE_ERROR_ARGUMENTS` constant is `false`, so `arguments` stays `null`.
- The original message is intentionally **not** copied either — default messages like `Failed to convert property value of type ...` could leak implementation details.
- Auto-registered as a bean by `CommonsExceptionConverterAutoConfiguration` (`@ConditionalOnMissingBean`).

## Quick Start

```java
import guru.nicks.commons.rest.dto.FieldErrorDto;
import guru.nicks.commons.rest.v1.mapper.FieldErrorMapper;
import org.springframework.validation.BindException;
import org.springframework.validation.BeanPropertyBindingResult;

var mapper = new FieldErrorMapper();

var bindingResult = new BeanPropertyBindingResult(new Object(), "request");
bindingResult.rejectValue("user.email", "NotBlank");

FieldErrorDto dto = mapper.toDto(new BindException(bindingResult).getFieldError("user.email"));
// -> field name "email", code "NotBlank", message null, arguments null
```

## Examples

### Field-name masking

```java
import guru.nicks.commons.rest.v1.mapper.FieldErrorMapper;

FieldErrorMapper.maskFieldName("user.profile.firstName"); // "firstName"
FieldErrorMapper.maskFieldName("username");               // "username" (no dot)
FieldErrorMapper.maskFieldName("user.profile.");          // "user.profile." (trailing dot kept)
FieldErrorMapper.maskFieldName(null);                     // null
```

Without masking, REST clients would see messages like `Missing products[0].productId` instead of just `Missing productId`.

### Mapping binding results in bulk

```java
import guru.nicks.commons.exception.visitor.FieldErrorDiscovererVisitor;
import guru.nicks.commons.rest.dto.FieldErrorDto;
import guru.nicks.commons.rest.v1.mapper.FieldErrorMapper;
import org.springframework.validation.BindException;
import org.springframework.validation.FieldError;

import java.util.List;

var mapper = new FieldErrorMapper();
var visitor = new FieldErrorDiscovererVisitor(mapper);

List<FieldErrorDto> dtos = new BindException(bindingResult).getFieldErrors()
        .stream()
        .map(mapper::toDto)
        .toList();
```

## Notes

- `toDto(FieldError)` is an instance method, while `maskFieldName(String)` is static — the visitor holds the mapper bean but calls the static method directly for mask-only cases.
- The DTO's message slot is deliberately left `null`: enabling raw default messages was tried and commented out in the source because conversion messages reveal Java types. Keep custom messages in your own exception handling if needed.

## See Also

- [FieldErrorDiscovererVisitor](../../../exception/visitor/FieldErrorDiscovererVisitor.md) — the consumer of this mapper
- [CommonsExceptionConverterAutoConfiguration](../../../exception/config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../../README.md)
- Cucumber tests: [FieldErrorMapper.feature](../../../../../../../src/test/resources/cucumber/FieldErrorMapper.feature)
