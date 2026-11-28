---
name: java-unit-tests
description: Rules every Java unit test must follow — JUnit 5, Mockito, AssertJ, self-describing method_should_when names, no @DisplayName, and no comments (no Given/When/Then). Use when writing, editing or reviewing any test; java-test-generator builds on it to produce a whole test class.
---

# Java Unit Tests

## Naming is the documentation — never use `@DisplayName`

**Do not annotate tests with `@DisplayName`.** The method name is the description. A
`@DisplayName` string sitting next to a vague method name means the name has failed at its job,
and the two drift apart the moment someone edits one and not the other.

Wrong, the annotation carries meaning the name should have:

```java
@Test
@DisplayName("should refuse approval and queue nothing when the gate-in EDI is missing")
void approve_shouldRefuse() { }
```

Right, the name carries it, and survives into stack traces, IDE runners, CI output, `--tests`
filters, and grep:

```java
@Test
void approve_shouldRefuseAndQueueNothing_whenGateInEdiIsBlank() { }
```

This applies equally to `@Nested` classes: name the class `ApproveTests`, not a vague class with
`@DisplayName("approve()")`.

If a name would be unbearably long, the test is asserting too much. Split it.

### Existing `@DisplayName` is legacy — remove it when you touch the file

Older tests may still carry `@DisplayName`. Do not copy that style from neighbouring tests: the
ban overrides existing code. When you edit a test class, delete every `@DisplayName` in it, and if
the annotation held meaning the method name lacks, move that meaning into the name first.

## Test body layout — no comments

Separate arrange, act and assert with one blank line each. **Never write comments in tests**: no
`// Given` / `// When` / `// Then`, no `// Arrange`, no explanation of a stub or an assertion. If
the phases aren't obvious without them, the setup is too long: move it into a well-named helper
(`invoiceDueYesterday()`) or `@BeforeEach`. Existing Given/When/Then comments are legacy; remove
them from any test you edit, the same as `@DisplayName`.

```java
@Test
void release_shouldFailTheRow_whenReleaseLimitIsReached() {
    var row = rowReleasedTimes(2);

    var released = service.release(row, 3);

    assertThat(released.getStatus()).isEqualTo(QueueStatus.FAILED);
}
```

## Access modifiers

Test classes and `@Test`, `@ParameterizedTest`, `@BeforeEach`, `@AfterEach`, `@BeforeAll` and
`@AfterAll` methods have **no** modifier: JUnit 5 doesn't need `public`. Everything else is
`private`: fields, constants, `@MethodSource` providers and helper methods. Nothing else in a test
is package-private (see `java-spring-conventions` §2).

## Name shape

`methodUnderTest_shouldExpectedOutcome_whenCondition`

- The `_when` clause is optional when there is only one path.
- State the **outcome**, not the mechanic: `shouldRollBackTheApproval`, not `shouldThrow`.
- Never number tests (`approve_test1`) or restate the class (`testApproveService`).