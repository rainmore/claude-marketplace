---
name: java-spring-conventions
description: Java and Spring Boot coding conventions for enterprise applications — constructor injection, Lombok, validation, logging, exceptions, null safety, Temporal activities, package layout, naming, modern Java, configuration only through @ConfigurationProperties, and no comments in code. Apply when writing or reviewing any Java or Spring code; it points to the focused skills for tests, mappers, configuration and data access.
---

# Java & Spring Boot Coding Conventions

Apply these conventions when writing Java code for Spring Boot enterprise applications. Focused
skills in this plugin go deeper and win where they say more:

| Topic | Skill |
| --- | --- |
| Configuration, properties, time, records vs POJOs, migrations | `spring-boot-configuration` |
| Where static logic and constants go | `java-code-placement` |
| Unit test rules / generating a test class | `java-unit-tests` / `java-test-generator` |
| MapStruct mappers | `mapstruct-generator` |
| Repositories, QueryDSL, native SQL | `spring-data-querydsl` |
| Integration and controller tests | `spring-integration-tests` |
| Database-backed queues and workers | `db-job-queue` |

## 1. No comments

**Code explains itself. Never add comments**: no `//` line comments, no `/* */` blocks, no Javadoc,
no `// Given` / `// When` / `// Then`, no `TODO`, no commented-out code, and no comments in YAML,
properties or SQL files either.

When you feel a comment is needed, change the code instead:

| You want to say... | Do |
| --- | --- |
| what a block does | extract it into a method whose name says it |
| what a value means | name the variable, constant or record component after it |
| why a condition is there | name the condition: `isPastGracePeriod(invoice)`, `overlapsHalfOpenCondition(...)` |
| which of two approaches was chosen | make the choice visible in a name: `recordFailureInNewTransaction(...)` |
| what a parameter must be | a type (`Duration`, a record, an enum) or a validation annotation |
| what a property does | the README configuration table (see `spring-boot-configuration`) |

Existing comments are left alone unless your change makes one wrong; then delete it rather than
rewriting it. In tests, `java-unit-tests` goes further: remove Given/When/Then comments
from any test you edit.

## 2. Access modifiers — never package-private

**Every declaration states its access**: each top-level and nested class, record, enum and
interface, and each field, constructor (enum constructors included) and method is `public`,
`protected` or `private`. Leaving the modifier out makes it package-private, which leaks it to the
whole package, and that is never allowed.

- Start from `private`; widen to `protected` for a subclass hook, to `public` only for the type's
  real API.
- Spring-called methods are `public`: `@Bean`, `@ModelAttribute`, `@Scheduled`, `@EventListener`,
  handler methods.
- **Tests are the exception for classes and test methods:** a test class and its `@Test`,
  `@ParameterizedTest` and lifecycle methods (`@BeforeEach`, `@AfterAll`, ...) stay
  package-private, as JUnit 5 intends. Everything else in a test (fields, constants, helpers,
  `@MethodSource` providers) is `private`. See `java-unit-tests`.
- Members of an `interface` are already `public` and can't be package-private; don't add a
  redundant `public` to them. The interface itself still states `public`.
- A test never relies on sharing a package with production code to reach something. It goes
  through the public API, or reads the same resource file (native SQL, see `spring-data-querydsl`).

## 3. Class Structure & Annotations

### Constructors: always `@RequiredArgsConstructor`

**Every Spring-managed class gets `@RequiredArgsConstructor`**, and its dependencies are
`private final` fields. This covers every class annotated `@Component`, `@Service`, `@Repository`,
`@Controller`, `@RestController`, `@Configuration`, `@ControllerAdvice`, `@RestControllerAdvice`,
and any annotation meta-annotated with one of them (Temporal's `@ActivityImpl`, the project's own
stereotypes), as well as Spring Data `*RepositoryImpl` classes.

- **Never write the constructor by hand**, not even a one-line one. Adding a dependency is then a
  single `private final` field.
- Add it **even when the class has no dependencies yet** (a `@Configuration` with only `@Bean`
  methods, a `@Component` Specification). The generated constructor is then a no-arg one, and the
  first dependency needs no new code.
- **No `@Autowired`** anywhere: not on fields, setters or constructors. A single constructor is
  injected without it.
- **No field or setter injection**, including `@PersistenceContext` and `@Resource` on fields:
  inject `EntityManager` through the constructor as a `final` field like any other bean.
- **`@AllArgsConstructor` is not a substitute**: it also takes non-final fields, so state can
  become a constructor parameter by accident.
- When a parameter needs an annotation (`@Qualifier`, `@Lazy`), add it to the field and let
  Lombok copy it, by listing it once in the project's `lombok.config`:
  `lombok.copyableAnnotations += org.springframework.beans.factory.annotation.Qualifier`.
- **The only exception** is a class whose superclass constructor takes arguments, which Lombok
  can't call (`super(...)`). Write that one constructor by hand. A no-arg superclass, such as
  `AbstractMessageSource`, is not an exception.
- Tests construct the class through the generated constructor: `new InvoiceService(repository, properties)`.

### Component Annotations
- Use appropriate Spring stereotypes:
  - `@Component` for general Spring-managed beans
  - `@Service` for business logic services
  - `@RestController` or `@Controller` for web endpoints
  - `@Repository` for data access (if not using Spring Data)

### Lombok Annotations (Standard Pattern)
```java
@Slf4j
@Service
@RequiredArgsConstructor
public class InvoiceService {

    private final InvoiceRepository invoiceRepository;
    private final InvoiceDeliveryProperties invoiceDeliveryProperties;
}
```

**Never use:**
- `@Autowired` on fields (prefer constructor injection)
- `@Data` on entities or DTOs with complex logic (use specific annotations instead)

### MapStruct Mappers
`@Mapper(componentModel = ComponentModel.SPRING)`, injected as a bean, no `INSTANCE` field. The full
rules are in `mapstruct-generator`.

## 4. Configuration

- Read configuration **only** through an injected `@ConfigurationProperties` record. Never `@Value`,
  `Environment.getProperty`, `System.getenv` or `System.getProperty`.
- Environment variables appear only in `application.{yml,properties}`, never in Java or tests.
- Each record owns one prefix, and its keys form one grouped block in the YAML.

Details and examples: `spring-boot-configuration`.

## 5. Validation

### Parameter Validation
- Use Jakarta validation annotations on method parameters:
  - `@NotNull` for required parameters
  - `@Valid` for nested object validation
  - Consider: `@NotBlank`, `@NotEmpty`, `@Size`, `@Min`, `@Max`, `@Pattern`

```java
public PartyData processData(
        @NotNull final RequestHeaderData requestHeaderData,
        @NotNull final PartyData partyData,
        @Valid final CreateAccountReqType createAccountReqType
) {
    ...
}
```

### Field Immutability
- Use `final` for:
  - Injected dependencies (always)
  - Method parameters when appropriate for clarity
  - Local variables that won't be reassigned

## 6. Logging

### SLF4J with Lombok
```java
@Slf4j
@Service
@RequiredArgsConstructor
public class RequestService {

    public void processRequest(String requestId) {
        log.info("Processing request: {}", requestId);
        handle(requestId);
        log.debug("Request {} processed successfully", requestId);
    }
}
```

**Best practices:**
- Use parameterized logging: `log.info("Message: {}", value)` not string concatenation
- Log at appropriate levels:
  - `ERROR`: Exceptions, failures requiring attention
  - `WARN`: Unexpected but handled situations
  - `INFO`: Important business events, lifecycle events
  - `DEBUG`: Detailed diagnostic information
- Include exception as last parameter: `log.error("Message", exception)`
- Never log sensitive data (passwords, tokens, PII)

## 7. Exception Handling

### Specific Exceptions
- **Never catch generic `Exception`** unless at application boundary (controllers, workers)
- Create specific exception types for business errors
- Let Spring handle exception translation when possible

Catch the specific type and wrap it with context:

```java
try {
    repository.save(entity);
} catch (DataAccessException e) {
    throw new EntityPersistenceException("Could not save entity %d".formatted(entity.getId()), e);
}
```

Not `catch (Exception e)` around the same call: it also swallows programming errors.

### Exception Propagation
- Throw exceptions for exceptional conditions
- Use custom exceptions that extend `RuntimeException` for business errors
- Include context in exception messages
- Always include the cause when wrapping exceptions
- Either log or rethrow, never both

## 8. Null Safety

### Use Optional for Potential Absence
Return `Optional` when a value may not exist, and resolve it at the caller:

```java
public Optional<User> findOneUser(String id) {
    return userRepository.findById(id);
}

userService.findOneUser(id)
    .map(this::transform)
    .orElseThrow(() -> new UserNotFoundException(id));
```

**Conventions:**
- Always check for null when it's possible
- Use `Optional` for return values that may be absent
- Use `@NotNull` validation to prevent null parameters
- Consider using `Objects.requireNonNull()` for critical null checks
- MapStruct `default` methods return `null` for a `null` input; that is MapStruct's own convention

## 9. Temporal Workflow Activities

### Activity Implementation
```java
@Slf4j
@Component
@RequiredArgsConstructor
@ActivityImpl(taskQueues = "${account-origination.temporal.task-queue}")
public class CreateAccountActivityImpl implements CreateAccountActivity {

    private final AccountService accountService;

    @Override
    public AccountResult createAccount(@NotNull final AccountRequest request) {
        log.info("Starting activity for: {}", request.id());
        var result = accountService.create(request);
        log.info("Activity completed for: {}", request.id());
        return result;
    }
}
```

**Conventions:**
- Implement activity interfaces
- The task queue placeholder names a property key that a `@ConfigurationProperties` record binds
  (`AccountOriginationProperties.Temporal.taskQueue`), never an environment variable
- Log activity start/completion
- Keep activities idempotent when possible
- Use `@NotNull` validation on parameters

## 10. Testing

Follow `java-unit-tests` for every test: `methodName_shouldOutcome_whenCondition` names, no
`@DisplayName`, no comments (including `// Given` / `// When` / `// Then`), AssertJ assertions,
Mockito for dependencies. Use `java-test-generator` to produce a whole test class, and
`spring-integration-tests` for anything that needs a database or MockMvc.

## 11. Code Organization

**Project conventions win.** If the repo has a naming skill (e.g. `<project>-naming-conventions`)
or a naming section in `CLAUDE.md`, follow it over everything in this section. Otherwise, open the
nearest existing feature and copy its package layout and suffixes before inventing new ones.

### Package Structure
Prefer feature-first, with layers inside each feature. **Package names are a single singular
term**: `controller`, `service`, `dto`, `util`, never `controllers`, `services`, `utils`.
```
com.example.app
├── config/                  @Configuration, *Properties
└── <feature>/
    ├── controller/
    └── service/             *Service, *Repository (+Custom/Impl), *Specification
        └── dto/             DTOs, mappers, validators for this feature
```
Repositories live in the `service` package beside the services that use them, not in a separate
`repository` package.

### Naming Conventions
- **Classes:** one suffix per role, used consistently — `*Controller`, `*Service`, `*Repository`,
  `*Mapper`, `*Dto`, `*Config`, `*Properties`, `*Exception`. Entities and value `record`s take no suffix.

- **Methods:**
  - Lookups: `find*` returns a collection or page; `findOne*` returns a single item (throws
    not-found, or `Optional` when absence is normal)
  - `get*` / `set*` are **only** property accessors. A method that queries, loads or computes is
    never `get*`: use `findOne*`, `build*`, `count*`, `resolve*`
  - Other verb prefixes: `save*`, `create*`, `update*`, `archive*`, `build*`, `publish*`
  - Entity state changes: `mark<State>()` (`markCompleted`), never `markAs<State>`
  - Boolean methods: `is*`, `has*`, `can*`, `should*`
  - Converters/mappers: `to*`, `from*`, `map*`

- **Variables:**
  - Use descriptive names, avoid abbreviations unless common (e.g., `dto`, `id`, `aml`)
  - Use `var` for local variables when type is obvious from right-hand side
  - Collections: plural names (`users`, `accounts`, `details`)

## 12. Modern Java Patterns

### Records vs POJOs

Default to `record` for new types: `@ConfigurationProperties`, SQL row and projection results,
multi-value results, read-only view and REST DTOs, events, keys and value types. Use a Lombok POJO
only for JPA entities, form-backing DTOs, MapStruct `@MappingTarget` targets, step-built or
many-optional-field objects, and types that must extend a class. The full decision table is in
`spring-boot-configuration` §5.

### Use `var` for Local Variables
Use `var` when the type is obvious from the right-hand side: constructor calls, builders, and
methods whose name states the return type.

```java
var user = userRepository.findById(id);
var container = GateInGateOutContainerDto.builder()
    .containerNumber("ABC123")
    .containerType("40HQ")
    .build();
```

Write the type when the right-hand side hides it: `ContainerSummary data = loader.load();`, not
`var data = loader.load();`.

**When NOT to use `var`:**
- Fields (class/instance variables) - always use explicit type
- Method parameters - always use explicit type
- Return types - always use explicit type

### Stream API
```java
var activeUsers = users.stream()
    .filter(User::isActive)
    .map(this::toDto)
    .toList();
```

- Use `.toList()` (Java 16+), not `.collect(Collectors.toList())`
- Use method references when possible: `.map(User::getName)`, `.filter(Objects::nonNull)`

### Switch Expressions
```java
return switch (status) {
    case PENDING -> "Processing";
    case COMPLETED -> "Done";
    case FAILED -> "Error";
};
```

Over an enum, list every constant and leave out `default`, so the compiler reports a new constant
that isn't handled.

## 13. Common Pitfalls to Avoid

- **Don't** add comments of any kind (section 1)
- **Don't** use `@Value`, `Environment.getProperty` or `System.getenv`; inject a properties record
- **Don't** write a constructor in a Spring bean, or use `@Autowired`; use `@RequiredArgsConstructor` with `private final` fields
- **Don't** catch generic `Exception` unless at application boundary
- **Don't** return null - use `Optional` or empty collections
- **Don't** use `@Data` on entities (can cause issues with lazy loading, circular references)
- **Don't** log and rethrow exceptions (creates duplicate logs)
- **Don't** swallow exceptions without logging
- **Don't** use string concatenation for logging (`log.info("Value: " + value)`)
- **Don't** create utility classes (`*Util`, `*Helper`, `@UtilityClass`) or public constants. See `java-code-placement` for where the logic or value goes instead
- **Don't** leave out an access modifier; package-private is never used
- **Don't** use Hungarian notation or prefixes (`strName`, `mField`)

---

## Summary Checklist

When writing Java/Spring Boot code, ensure:

- [ ] **No comments or Javadoc added** — names carry the meaning
- [ ] **Every class, field, constructor and method has `public`, `protected` or `private`** (except test classes and test/lifecycle methods)
- [ ] Configuration read only through injected `@ConfigurationProperties` records; no `@Value`
- [ ] Environment variables only in `application.{yml,properties}`
- [ ] **Every Spring bean class has `@RequiredArgsConstructor`**, `private final` dependencies, no hand-written constructor and no `@Autowired`
- [ ] Applied appropriate Spring stereotype annotations
- [ ] Added `@Slf4j` for logging
- [ ] Using parameterized logging (not string concatenation)
- [ ] Validated method parameters with `@NotNull`/`@Valid`
- [ ] Handled null cases explicitly or used `Optional`
- [ ] Used specific exception types (not generic `Exception`)
- [ ] **Used `var` for all non-reassignable local variables** where the type is obvious
- [ ] Tests follow `java-unit-tests`
- [ ] Followed package and naming conventions
- [ ] Used MapStruct with `componentModel = SPRING` for mappings
- [ ] Made Temporal activities idempotent when possible

Apply these patterns consistently for maintainable, testable, and idiomatic Spring Boot code.
