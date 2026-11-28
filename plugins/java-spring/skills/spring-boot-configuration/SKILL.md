---
name: spring-boot-configuration
description: Spring Boot configuration, time handling and records — every property bound to a @ConfigurationProperties record (never @Value, Environment or System.getenv), environment variables only in application.yml, one grouped block per prefix, @DefaultValue and Duration fields, record vs Lombok POJO, an injected Clock in the application time zone, and rerunnable SQL migrations. Use when adding or reading a setting, a scheduled interval or timeout, a new DTO/value/result type, anything that reads the current time, or a schema change.
---

# Configuration, Time and Migrations

## 1. Rules for configuration

1. **Environment variables appear only in `application.{yml,properties}`.** Java code, annotations,
   tests and build scripts never name an environment variable. No `System.getenv`, no
   `System.getProperty`, no `Environment.getProperty`, no `${APP_...}` placeholders in annotations.
2. **Every application property is bound to a `@ConfigurationProperties` Java `record`** (never a
   class with setters). Code reads
   configuration only by injecting that record. `@Value` is never used, not even for one value.
3. **Each properties record owns one prefix, and all its keys sit together** under that prefix in
   the YAML, nested by group. One record per prefix, one prefix per record.

## 2. `@ConfigurationProperties`

**Properties are records.** One record per prefix, nested records for groups. Records bind through
their constructor, so the settings are immutable after startup and nothing can change them at
runtime by calling a setter.

```java
@Validated
@ConfigurationProperties(prefix = "invoice-delivery")
public record InvoiceDeliveryProperties(@DefaultValue @Valid Batch batch) {

    public record Batch(
        @DefaultValue("2m") Duration fixedDelay,
        @DefaultValue("5") @Positive int size,
        @DefaultValue("10m") Duration staleTimeout
    ) {
    }
}
```

Register them once, on the application class or a config class:

```java
@SpringBootApplication
@ConfigurationPropertiesScan
public class Application { ... }
```

- **No `@Component` on a properties record.** Register it with `@ConfigurationPropertiesScan` (or
  `@EnableConfigurationProperties(InvoiceDeliveryProperties.class)`). A `@Component` record is
  created as an ordinary bean, and its constructor is never bound to configuration.
- **Defaults go in `@DefaultValue`**, not in field initialisers (a record has none). Put a bare
  `@DefaultValue` on a nested record parameter, so the group is created with its own defaults even
  when the YAML leaves it out. Without that the nested record is `null`.
- Validate with `@Validated` on the record and constraints on its parameters (`@Positive`,
  `@NotBlank`), plus `@Valid` on nested groups. Invalid configuration then stops startup.
- Component names carry the meaning: `staleTimeout`, not `timeout2`. There is no Javadoc to explain
  them; the README configuration table (section 3) is the only description.
- Collections: a `List<String>` component binds as an immutable list; don't try to modify it.
- Tests build the record directly: `new InvoiceDeliveryProperties(new Batch(Duration.ofSeconds(1), 2, Duration.ofMinutes(1)))`.
  They never set environment variables or system properties.
- Use `Duration` for every interval and timeout (`2m`, `30s`, `10m` in YAML), never `long millis`.
- Include `spring-boot-configuration-processor` as an `annotationProcessor`.

### Where an annotation needs a value

Some annotation attributes can only take a string (`@Scheduled`, `@ActivityImpl(taskQueues = ...)`,
`@KafkaListener(topics = ...)`). Reference the **property key** of a component that a properties
record already binds, never an environment variable:

```java
@Scheduled(fixedDelayString = "${invoice-delivery.batch.fixed-delay}")
```

If no record binds that key yet, add the component to the record first. A key that exists only in a
placeholder has no type, no default in one place, and no validation.

### Never

| Instead of | Do |
| --- | --- |
| `@Value("${invoice-delivery.batch.size}") int size` | inject `InvoiceDeliveryProperties`, call `batch().size()` |
| `System.getenv("APP_MAIL_PASSWORD")` | `mail.password: ${APP_MAIL_PASSWORD}` in YAML, bound to a record |
| `environment.getProperty("app.base-url")` | a `baseUrl` component on the owning record |
| `@Scheduled(fixedDelayString = "${APP_DELAY:2m}")` | an env var in YAML, the property key in the annotation |
| `@SetEnvironmentVariable` / `System.setProperty` in a test | construct the record with the values the test needs |

## 3. `application.yml`

The YAML is the one place where environment variables meet configuration. Settings that differ per
deployment read an environment variable with a default:

```yaml
invoice-delivery:
  batch:
    fixed-delay: ${APP_INVOICE_DELIVERY_BATCH_DELAY:2m}
    size: ${APP_INVOICE_DELIVERY_BATCH_SIZE:5}
    stale-timeout: 10m
  mail:
    sender: ${APP_INVOICE_DELIVERY_MAIL_SENDER:invoices@example.com}
    password: ${APP_INVOICE_DELIVERY_MAIL_PASSWORD}
```

- **Grouping.** Every key under one prefix (`invoice-delivery`) forms a single block, and its
  nesting mirrors the record's nested groups (`batch`, `mail`). Never repeat a top-level key later in
  the file, never interleave keys of two prefixes, and never use flat dotted keys
  (`invoice-delivery.batch.size: 5`) beside a nested block. In `application.properties`, keep all
  lines of one prefix contiguous and ordered by group.
- **Declare every environment variable.** Each variable the application reads is written in the
  YAML as `${NAME:default}` (or `${NAME}` when there is no safe default). Don't rely on relaxed
  binding (`INVOICE_DELIVERY_BATCH_SIZE` overriding a key no one wrote down): the YAML must be the
  complete list of what a deployment can set.
- Name variables after the key: `APP_` + the property path in upper snake case.
- Profiles: `application.yml` (shared), `application-local.yml`, `application-dev.yml`, and the
  test profile set by the build (`spring.profiles.active=test`). A profile file keeps the same
  grouping and overrides only the keys that differ.
- Never commit real passwords, tokens or keys in any profile file. Use an environment variable
  with no default.
- No comments in YAML or properties files. When you add or change a property, update the project's
  configuration reference (README table: property, environment variable, default, meaning) in the
  same change. That table is where properties are documented.

## 4. Time

There is exactly one application time zone, from configuration, pinned at startup:

```java
@ConfigurationProperties(prefix = "app")
public record AppProperties(@DefaultValue("Australia/Sydney") ZoneId timeZone) {
}

@Configuration
@RequiredArgsConstructor
public class ClockConfig {

    @Bean
    public Clock clock(AppProperties appProperties) {
        return Clock.system(appProperties.timeZone());
    }
}
```

- Inject `Clock` and call `LocalDateTime.now(clock)` / `LocalDate.now(clock)`. Direct
  `LocalDateTime.now()` makes the code untestable for time even when the zone is right.
- Store wall-clock `LocalDateTime` in the application zone consistently; convert to another zone
  (`atZone(appZone).withZoneSameInstant(portZone)`) only at the edge that needs it.
- Measure elapsed time between two `LocalDateTime`s via `atZone(zone)` and `Duration.between`, so
  DST changes are counted correctly.
- Changing the application zone on an existing database shifts every stored time. Treat it as a
  data migration, not a config change.
- Tests: `Clock.fixed(instant, appZone)` — see `spring-integration-tests`.

## 5. Record or POJO

**Default to a record.** Use a POJO (a Lombok class) only when a framework or the object's
lifecycle needs mutation, a no-argument constructor, or inheritance.

### Use a `record` for

| Kind | Example |
| --- | --- |
| `@ConfigurationProperties` (section 2) | `InvoiceDeliveryProperties`, nested `Batch` |
| Rows from native SQL or projections | `ClaimedInvoice(long id, LocalDateTime dueAt)` |
| Method results carrying more than one value | `ResetResult(int reset, int skipped)`, `RerunResult` |
| Read-only view DTOs, built once and rendered | `UserAccountNameDto(long id, String name)`, label and summary DTOs |
| REST request and response bodies (Jackson binds records) | `InvoiceSummaryResponse` |
| Events, queue messages, channel payloads | `InvoiceDelivered(long invoiceId, Instant at)` |
| Identity objects: security principal, authority | `CurrentUser`, `GrantedAuthorityImpl` |
| Small value types with rules | `EmailAddressList`, `ReportDateRange(LocalDate from, LocalDate to)` |
| Map or cache keys, `Set` elements (needs value equality) | `ContainerBookingKey(String container, String booking)` |
| Test data in parameterized tests | `@MethodSource` argument holders |

### Use a POJO (Lombok class) for

| Kind | Why a record can't do it |
| --- | --- |
| JPA `@Entity` | Hibernate needs a no-arg constructor, mutable fields and subclass proxies for lazy loading; records are final and immutable |
| `@MappedSuperclass` / auditable base models | Records can't extend a class |
| Form-backing objects (`th:object`, `@ModelAttribute` + `BindingResult`) | The form is re-rendered with partial, invalid input; binding nested paths (`priceAmount.total`) and defaults from `buildEmpty()` rely on setters |
| MapStruct `@MappingTarget` update methods | MapStruct writes into the existing object through setters |
| Objects built up in steps or with many optional fields | Use `@Builder` (`toBuilder = true`). A record with 10+ components is hard to read at the call site |
| Objects whose state changes over their life | e.g. a queue row moving `PENDING → PROCESSING`; use `mark<State>()` methods |
| Framework types that require a superclass | `AbstractMessageSource`, Selenium page objects |

Lombok for POJOs: `@Getter`/`@Setter` on entities (never `@Data`); `@Data @NoArgsConstructor
@AllArgsConstructor @Builder(toBuilder = true)` on form DTOs.

### Writing records

```java
public record ReportDateRange(LocalDate from, LocalDate to) {

    public ReportDateRange {
        Objects.requireNonNull(from, "from");
        if (to != null && to.isBefore(from)) {
            throw new IllegalArgumentException("to %s is before from %s".formatted(to, from));
        }
    }

    public static ReportDateRange ofMonth(YearMonth month) {
        return new ReportDateRange(month.atDay(1), month.atEndOfMonth());
    }

    public boolean contains(LocalDate date) {
        return !date.isBefore(from) && (to == null || date.isBefore(to));
    }
}
```

- Check required components and invariants in the compact constructor, so an invalid value can
  never exist.
- Copy collection components defensively: `emails = List.copyOf(emails);`. A record is only as
  immutable as its components; avoid arrays.
- No Lombok on records. `@Builder` on a record is a sign it should be a POJO, or should be split.
- Behaviour that belongs to the value (`contains`) is a method on the record.
- Add `static of(...)` / `from(...)` factories for common ways to build it, e.g.
  `RobotHealthDto.of(health, now)`.
- MapStruct maps **into** records through their constructor; give it `to<Record>` methods as usual.
- Accessors are `name()`, not `getName()`. In Thymeleaf, `${dto.name}` works for both kinds.

### Changing an existing class

Don't convert existing POJOs to records as a side effect of other work. Callers that use setters
or `getX()` break. Use records for new types, and convert old ones only when asked.

## 6. SQL migrations

When the project manages schema with numbered scripts (no Flyway/Liquibase):

- Next number, descriptive name: `db/021_invoice_delivery_queue.sql`.
- Make every script **safe to run twice**: `CREATE TABLE IF NOT EXISTS`, `ADD COLUMN IF NOT
  EXISTS`, `CREATE INDEX IF NOT EXISTS`, `INSERT ... ON CONFLICT DO NOTHING`, data conversions
  guarded by a `WHERE` that only matches unconverted rows.
- Note in the change (and the README if operators run it) whether it must run **before** the new
  application version starts — e.g. when an entity's column mapping changes type.
- Cover non-trivial scripts with an integration test that runs the real file.

## Checklist

- [ ] New settings live in a `@ConfigurationProperties` **record**, registered by scan (no `@Component`), with `@DefaultValue`
- [ ] No `@Value`, `System.getenv`, `System.getProperty` or `Environment.getProperty` in code or tests
- [ ] Environment variables appear only in `application.{yml,properties}`, each declared explicitly
- [ ] Annotation placeholders name a property key bound by a record, never an environment variable
- [ ] Each prefix is one contiguous, nested block mirroring its record
- [ ] New value, result and read-only DTO types are records; entities, form DTOs and `@MappingTarget` types are POJOs
- [ ] Intervals and timeouts are `Duration`
- [ ] Deployment-specific values come from environment variables; no secrets committed
- [ ] README configuration reference updated; no comments in YAML or Java
- [ ] Current time comes from the injected `Clock`
- [ ] Migration is numbered, rerunnable, and its run-order requirement is stated
