# FieldErrorDiscovererVisitor

`guru.nicks.commons.exception.visitor.FieldErrorDiscovererVisitor` — module `commons-exception-converter`.

Reflection visitor that extracts field-level validation errors (`FieldErrorDto` list) out of known Spring / Jakarta validation exception classes. Unknown exception classes yield `Optional.empty()`; known ones always yield a non-empty `Optional`, possibly wrapping an empty list. Field names are masked with `FieldErrorMapper#maskFieldName(String)`.

## Overview

- `visit(ConstraintViolationException)` — one DTO per constraint violation; the field name is the **last node** of the property path (`user.email` → `email`, `products[0].productId` → `productId`), or `<unknown>` for an empty path; code is `Constraint`; the raw message (`must not be blank`) is capitalized.
- `visit(MissingServletRequestParameterException)` — single DTO with code `NotNull` and message `Missing mandatory parameter`; parameter name masked.
- `visit(MethodArgumentTypeMismatchException)` — DTO with the capitalized error code (e.g. `typeMismatch` → `TypeMismatch`); when the message mentions an enum (case-insensitive), the expected-type slot becomes `Enumeration`.
- `visit(MethodArgumentNotValidException)` / `visit(BindException)` — delegates every binding `FieldError` to `FieldErrorMapper#toDto(FieldError)`.
- `visit(ValidationException)` — unwraps the cause; only produces errors when the cause is a `BindException`, otherwise `Optional.empty()`.

## Quick Start

```java
import guru.nicks.commons.rest.dto.FieldErrorDto;
import guru.nicks.commons.rest.v1.mapper.FieldErrorMapper;
import guru.nicks.commons.exception.visitor.FieldErrorDiscovererVisitor;
import lombok.RequiredArgsConstructor;

import java.util.List;
import java.util.Optional;

@RequiredArgsConstructor
public class ValidationErrorsReporter {

    private final FieldErrorDiscovererVisitor fieldErrorDiscovererVisitor;

    public Optional<List<FieldErrorDto>> describe(Exception e) {
        return fieldErrorDiscovererVisitor.visit(e);
    }
}
```

## Examples

### Constraint violations

```java
import guru.nicks.commons.exception.visitor.FieldErrorDiscovererVisitor;
import guru.nicks.commons.rest.dto.FieldErrorDto;
import guru.nicks.commons.rest.v1.mapper.FieldErrorMapper;

import jakarta.validation.ConstraintViolationException;
import java.util.List;
import java.util.Optional;

var visitor = new FieldErrorDiscovererVisitor(new FieldErrorMapper());

Optional<List<FieldErrorDto>> errors = visitor.visit(
        new ConstraintViolationException(java.util.Set.of())); // empty violations -> Optional[[]]
```

For a violation with property path `user.email` and message `must be a well-formed email address` the visitor produces `FieldErrorDto(fieldName="email", errorCode="Constraint", errorMessage="Must be a well-formed email address", arguments=null)` — the last path node is used and the message is capitalized.

### Missing request parameter / type mismatch

```java
import guru.nicks.commons.exception.visitor.FieldErrorDiscovererVisitor;
import guru.nicks.commons.rest.dto.FieldErrorDto;
import org.springframework.web.bind.MissingServletRequestParameterException;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;

import java.util.List;
import java.util.Optional;

Optional<List<FieldErrorDto>> missing = visitor.visit(
        new MissingServletRequestParameterException("page.size", "String"));
// -> field "size" (masked from "page.size"), code "NotNull", message "Missing mandatory parameter"

Optional<List<FieldErrorDto>> mismatch = visitor.visit(typeMismatchException); // raised by Spring MVC
// -> code "TypeMismatch"; "Enumeration" when the target type was an enum
```

### Spring MVC binding errors

```java
import guru.nicks.commons.exception.visitor.FieldErrorDiscovererVisitor;
import guru.nicks.commons.rest.dto.FieldErrorDto;
import org.springframework.validation.BindException;
import org.springframework.web.bind.MethodArgumentNotValidException;

import java.util.List;
import java.util.Optional;

Optional<List<FieldErrorDto>> invalid = visitor.visit(methodArgumentNotValidException);
Optional<List<FieldErrorDto>> bound = visitor.visit(new BindException(bindingResult));
// both: every FieldError mapped through FieldErrorMapper#toDto(FieldError)
```

### Jakarta `ValidationException` unwrapping

```java
import guru.nicks.commons.exception.visitor.FieldErrorDiscovererVisitor;
import guru.nicks.commons.rest.dto.FieldErrorDto;
import jakarta.validation.ValidationException;

import java.util.List;
import java.util.Optional;

Optional<List<FieldErrorDto>> errors = visitor.visit(
        new ValidationException("Handler dispatch failed", bindExceptionCause));
// -> errors of the BindException cause

Optional<List<FieldErrorDto>> nothing = visitor.visit(new ValidationException("other"));
// -> Optional.empty() — cause is not a BindException
```

## Notes

- The empty `Optional` vs. empty-list distinction matters for chain traversal: an empty `Optional` tells `SubclassBeforeSuperclassExceptionIterator#acceptUntilResult(...)` to keep looking at other exceptions in the chain, while an empty list means "known exception, simply no field errors".
- Constraint-violation field names take the last `Path` node because the path shape differs between bean validation (`ObjectClassOrMethodName.nested.field`) and method-argument validation; an empty path degrades to the literal `<unknown>`.
- Constructed in the auto-configuration with the `FieldErrorMapper` bean; override the whole visitor by declaring your own `FieldErrorDiscovererVisitor` bean.

## See Also

- [FieldErrorMapper](../../rest/v1/mapper/FieldErrorMapper.md) — masking + `FieldError` to `FieldErrorDto` conversion
- [SubclassBeforeSuperclassExceptionIterator](../SubclassBeforeSuperclassExceptionIterator.md) — typical traversal driver
- [CommonsExceptionConverterAutoConfiguration](../config/CommonsExceptionConverterAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
- Cucumber tests: [FieldErrorDiscovererVisitor.feature](../../../../../../src/test/resources/cucumber/FieldErrorDiscovererVisitor.feature)
