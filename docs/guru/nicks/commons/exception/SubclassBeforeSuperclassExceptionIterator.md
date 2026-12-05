# SubclassBeforeSuperclassExceptionIterator

`guru.nicks.commons.exception.SubclassBeforeSuperclassExceptionIterator` — module `commons-exception-converter`.

Iterates over a `Throwable#getCause()` chain so that **subclasses come before their superclasses** — the right order for reacting to the most specific exception first, no matter where it sits in the chain. Use it whenever a handler must prefer, say, a 404 over the raw 500 `Exception` that wraps it.

## Overview

- Builds the iteration order by sorting the chain's exceptions into a `SubclassBeforeSuperclassMap` keyed by class; duplicate classes are deduplicated (the last occurrence wins).
- Implements `java.util.Iterator<Throwable>` and Spring Data's `Streamable<Throwable>`, so both `hasNext()`/`next()` and `stream()` work.
- `acceptUntilResult(Function)` / `acceptUntilResult(BiFunction, S)` apply a visitor to the chain until it returns a non-empty `Optional` or the chain ends — ideal with `ExceptionConverterFinderVisitor`.
- No thread safety.

## Quick Start

```java
import guru.nicks.commons.exception.SubclassBeforeSuperclassExceptionIterator;
import guru.nicks.commons.exception.http.NotFoundException;

var iterator = new SubclassBeforeSuperclassExceptionIterator(
        new Exception("raw failure", new NotFoundException("nothing here")));

iterator.forEachRemaining(t -> System.out.println(t.getClass().getSimpleName()));
// prints NotFoundException first, then Exception — despite the NotFoundException being the deeper cause
```

## Examples

### Subclass-first order

The physical chain order does not matter — more specific classes always come first:

```java
import guru.nicks.commons.exception.SubclassBeforeSuperclassExceptionIterator;
import guru.nicks.commons.exception.http.NotFoundException;
import guru.nicks.commons.exception.http.UnauthorizedException;

var iterator = new SubclassBeforeSuperclassExceptionIterator(
        new Exception("root", new UnauthorizedException("no token",
                new NotFoundException("user 42"))));

iterator.forEachRemaining(t -> System.out.println(t.getClass().getSimpleName()));
// -> UnauthorizedException, NotFoundException, Exception
```

This is exactly the scenario from the class Javadoc: a `NotFoundException` nested as the cause of a raw `Exception` must notify the caller about the missing entity (HTTP 404), not about a generic failure (HTTP 500).

### Visitor until first result (stateless)

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.exception.SubclassBeforeSuperclassExceptionIterator;
import guru.nicks.commons.exception.visitor.ExceptionConverterFinderVisitor;

import java.util.Optional;

Optional<BusinessException> converted = new SubclassBeforeSuperclassExceptionIterator(t)
        .acceptUntilResult(exceptionConverterFinderVisitor::visit);
// stops as soon as some exception in the chain was successfully converted
```

### Visitor with state

```java
import guru.nicks.commons.designpattern.visitor.StatefulReflectionVisitor;

import java.util.Optional;

var result = new SubclassBeforeSuperclassExceptionIterator(t)
        .acceptUntilResult(statefulVisitor, visitorState);
// the state is supplied by the caller and may be reused across (recursive) visits
```

### Streaming

```java
import guru.nicks.commons.exception.SubclassBeforeSuperclassExceptionIterator;

var classNames = new SubclassBeforeSuperclassExceptionIterator(t)
        .stream()
        .map(Throwable::getClass)
        .map(Class::getName)
        .toList();
```

## Notes

- Exceptions whose classes repeat in the chain appear only once — `collect(Collectors.toMap(..., (t1, t2) -> t2, SubclassBeforeSuperclassMap::new))` keeps the *last* occurrence of each class.
- Passing `null` fails fast with a validation error mentioning `exception chain`.
- The class itself is abstract only conceptually — the warning about ignoring instances of an abstract visitor class in `acceptUntilResult(BiFunction, S)` refers to the visitor, not to the iterator.

## See Also

- [ExceptionConverterFinderVisitor](visitor/ExceptionConverterFinderVisitor.md) — the typical visitor applied here
- [ExceptionConverter](ExceptionConverter.md) — what the visitor applies to each chain element
- [Module README](../../../../../README.md)
- Cucumber tests: [SubclassBeforeSuperclassExceptionIterator.feature](../../../../../src/test/resources/cucumber/SubclassBeforeSuperclassExceptionIterator.feature)
