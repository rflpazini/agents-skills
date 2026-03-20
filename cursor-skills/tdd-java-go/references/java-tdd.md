# Java TDD Reference

## Project Standards

This project uses **Java 17** (Adoptium), **Spring Boot 2.5**, **Gradle**, **Lombok**, and **JUnit 5 + Mockito**.

### Conventions from the Codebase

- **Constructor injection** via `@RequiredArgsConstructor` on `final` fields — never `@Autowired` on fields
- **`@Slf4j`** on every service/component
- **`@FieldDefaults(makeFinal = true, level = AccessLevel.PRIVATE)`** with Lombok on services
- **Configuration classes** named `*ConfigurationBeans` with `@Configuration` + `@Bean` methods
- **`var`** for locals where the type is obvious from the right side (`final var` preferred)
- **Records** for small immutable bundles (not every DTO — use where it fits)
- **Custom exceptions** extend `ApiException` (which extends `RuntimeException` with `HttpStatus` + error code)

## Java 17 Features — Use Them

### Records for Value Types

```java
// Prefer records for immutable data carriers
public record KafkaMessageKey(String oid) {}

public record PublishResult(boolean success, String messageId) {}

// Use inline records for method-local bundles
private record ResolvedUser(Long userId, String mongoId) {}
```

### Pattern Matching for instanceof

```java
// Before
if (exception instanceof ApiException) {
    ApiException apiEx = (ApiException) exception;
    return buildResponse(apiEx.getHttpStatus(), apiEx.getErrorCode());
}

// After
if (exception instanceof ApiException apiEx) {
    return buildResponse(apiEx.getHttpStatus(), apiEx.getErrorCode());
}
```

### Switch Expressions

```java
// Arrow labels, exhaustive
String label = switch (status) {
    case ACTIVE -> "active";
    case BLOCKED -> "blocked";
    case DELETED -> "removed";
};
```

### Text Blocks in Tests

```java
@Test
void deserialize_parsesJsonPayload() {
    var json = """
            {
                "userId": "12345",
                "email": "user@example.com",
                "action": "REGISTRATION"
            }
            """;
    var result = objectMapper.readValue(json, SyncMessage.class);
    assertThat(result.getUserId()).isEqualTo("12345");
}
```

### Sealed Classes for Domain Hierarchies

```java
public sealed interface SyncResult permits SyncSuccess, SyncFailure, SyncSkipped {}
public record SyncSuccess(String userId) implements SyncResult {}
public record SyncFailure(String userId, Exception cause) implements SyncResult {}
public record SyncSkipped(String userId, String reason) implements SyncResult {}
```

## Test Framework: JUnit 5 + Mockito

### Test Structure — Given / When / Then

Every test body uses `// given`, `// when`, `// then` comments to separate the three phases.
This follows the [Given-When-Then](https://martinfowler.com/bliki/GivenWhenThen.html) convention
(also known as Arrange-Act-Assert) to make intent obvious at a glance.

- **given** — set up preconditions (state, mocks, test data)
- **when** — execute the behavior under test
- **then** — assert the expected outcome

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock UserRepository repository;
    @InjectMocks UserService service;

    @Test
    void findById_returnsUser_whenExists() {
        // given
        var expected = new User(1L, "alice@test.com");
        when(repository.findById(1L)).thenReturn(Optional.of(expected));

        // when
        var result = service.findById(1L);

        // then
        assertThat(result).isEqualTo(expected);
    }

    @Test
    void findById_throwsNotFound_whenMissing() {
        // given
        when(repository.findById(99L)).thenReturn(Optional.empty());

        // when / then
        assertThatThrownBy(() -> service.findById(99L))
                .isInstanceOf(NotFoundException.class)
                .hasMessageContaining("99");
    }
}
```

Use `// when / then` on a single block when the action and assertion are inseparable (e.g. `assertThatThrownBy`).

### Naming Convention

`methodUnderTest_expectedBehavior_condition`

Good: `publish_skipsKafka_whenAnonymousEmail`
Bad: `testPublish`, `publishTest1`, `shouldPublish`

### Assertions: Prefer AssertJ

```java
assertThat(result).isEqualTo(expected);
assertThat(list).hasSize(3).contains("a", "b");
assertThat(account.getEmail()).startsWith("user@");
assertThatThrownBy(() -> service.call()).isInstanceOf(IllegalStateException.class);

// Avoid JUnit assertEquals — arg order confusion, worse failure messages
```

### Mocking Rules

1. Mock external boundaries (DB, Kafka, HTTP clients) — never domain logic
2. Prefer `verify(mock).method(arg)` over `verify(mock, times(1))` — shorter, same semantics
3. Use `verify(mock, never())` to assert something did NOT happen
4. Use `@Spy` only when you need partial mocking (rare — rethink design if frequent)
5. Never mock value objects, DTOs, records, or POJOs — use real instances

### Spring Boot Integration Tests

```java
@SpringBootTest
@ActiveProfiles("test")
class PlutoBiSyncServiceIT {

    @Autowired PlutoBiSyncService service;
    @MockBean PlutoUserRegistrationKafkaPublisher kafkaPublisher;

    @Test
    void publish_sendsKafkaMessage_forRealUser() {
        // given
        // ... set up test user

        // when
        // ... call the service method

        // then
        // ... verify kafka interaction
    }
}
```

Use `@SpringBootTest` sparingly — only when testing real wiring matters. Prefer unit tests with `@ExtendWith(MockitoExtension.class)` for speed.

### Parameterized Tests

```java
@ParameterizedTest
@CsvSource({
    "'', false",
    "'valid@email.com', true",
    "'no-at-sign', false",
    "'anonymous_x@anonymous.com', false"
})
void isValidEmail_classifiesCorrectly(String email, boolean expected) {
    assertThat(validator.isValid(email)).isEqualTo(expected);
}
```

### Run Commands (Gradle)

```bash
# Single test class
./gradlew test --tests "com.paramount.api.service.useraccount.UserAccountServiceTest"

# Single test method
./gradlew test --tests "*.UserAccountServiceTest.findById_returnsUser_whenExists"

# All tests
./gradlew test

# With console output
./gradlew test --info
```

### Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Mocking the class under test | Test is worthless. Mock dependencies, not the subject. |
| `@SpringBootTest` for unit tests | Slow. Use `@ExtendWith(MockitoExtension.class)`. |
| Testing private methods | Test through public API. If hard, extract a class. |
| `Thread.sleep` in tests | Use `Awaitility` or `CountDownLatch`. |
| Shared mutable state between tests | Use `@BeforeEach` for setup. Never rely on test order. |
| Ignoring `var` for readability | Use `var` when the type is obvious from the RHS. |
| Class where record fits | If it's immutable data with no behavior, use a record. |
