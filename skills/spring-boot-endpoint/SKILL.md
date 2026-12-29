---
name: spring-boot-endpoint
description: Add or change a REST endpoint in a Spring Boot project, with validation, error handling and tests. Use when the user asks for a new API route, controller or CRUD operation in Java.
---

# Spring Boot endpoint

## Before writing

1. Read `pom.xml` or `build.gradle` for the Java and Spring Boot versions.
2. Open one existing controller, service and test. Follow their package layout and naming.

## Write

- Controller: HTTP concerns only. Put business rules in a service.
- Use separate request and response types (records if the Java version allows). Do not expose JPA entities.
- Validate input with `@Valid` and Bean Validation annotations. Check the validation starter is present.
- Use constructor injection.
- Handle errors in one `@RestControllerAdvice`, returning `ProblemDetail` on Spring Boot 3 or later. Never return stack traces to clients.
- Page any list that can grow without limit.
- Check that the caller may access the specific record, not just that they are logged in.

## Test

- `@WebMvcTest` for status codes, validation and JSON shape.
- Unit tests for service rules.
- Cover at least: success, invalid input, not found.

## Finish

Run the build and tests. Report what passed and give one example `curl` request.
