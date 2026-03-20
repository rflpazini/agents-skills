# Refactor Standards

The refactor phase is not cosmetic cleanup. It's where code becomes production-grade.

## Hierarchy of Concerns

Apply in this order. Stop when the next level adds complexity without measurable benefit.

### 1. Correctness
- Does it handle all edge cases?
- Are error paths explicit, not swallowed?
- Are nulls/nils eliminated or handled at boundaries?

### 2. Readability
- Can someone understand the intent in 10 seconds?
- Are names precise? (`publishAccountUpdate` > `doUpdate` > `handle`)
- Is the control flow linear? Eliminate nested conditionals with early returns.
- Does each method do one thing?

```java
// Before: nested, hard to scan
private void process(UserAccount user) {
    if (user != null) {
        if (!isAnonymous(user.getEmail())) {
            String mongoId = resolveMongoUserId(user.getId());
            if (mongoId != null) {
                publish(user, mongoId);
            }
        }
    }
}

// After: flat, each exit point is obvious
private void process(UserAccount user) {
    if (user == null) return;
    if (isAnonymous(user.getEmail())) return;
    var mongoId = resolveMongoUserId(user.getId());
    if (mongoId == null) return;
    publish(user, mongoId);
}
```

### 3. Simplicity
- Remove every abstraction that isn't pulling its weight
- One concrete implementation? Delete the interface.
- Wrapper that just delegates? Inline it.
- Config object with one field? Use the field directly.
- If you can delete code and tests still pass, delete it.

### 4. Performance
- Zero-cost first: avoid unnecessary allocations, copies, conversions
- Measure before optimizing: benchmarks in Go (`-bench -benchmem`), JMH in Java
- Hot path only: don't optimize code that runs once per request
- Prefer data-oriented design: batch operations, avoid N+1 patterns, use bulk APIs

```go
// Before: grows dynamically
func keys(m map[string]int) []string {
    result := []string{}
    for k := range m {
        result = append(result, k)
    }
    return result
}

// After: pre-allocate
func keys(m map[string]int) []string {
    result := make([]string, 0, len(m))
    for k := range m {
        result = append(result, k)
    }
    return result
}
```

```java
// Before: unnecessary boxing and intermediate list
List<String> emails = users.stream()
        .map(u -> u.getEmail())
        .collect(Collectors.toList());

// After: method reference, toList() (Java 17)
var emails = users.stream()
        .map(User::getEmail)
        .toList();
```

### 5. Testability
- Dependencies injected, never constructed internally
- Side effects at the edges, pure logic in the core
- If something is hard to test, the design is wrong — fix the design, not the test

---

## SOLID Principles

Apply pragmatically. These are design heuristics, not laws — use them when they reduce complexity, ignore them when they add it.

### S — Single Responsibility

A class changes for one reason. If you describe what it does using "and", split it.

```java
// Violation: publishes AND resolves connections AND syncs to Braze
class PlutoSyncManager {
    void publish(event) { ... }
    String resolveConnection(userId) { ... }
    void syncBraze(event) { ... }
}

// Fixed: each class owns one concern
class PlutoKafkaPublisher { void publish(message) { ... } }
class PlutoConnectionResolver { String resolve(userId) { ... } }
class BrazeUserDataSyncing { void sync(event, mongoId) { ... } }
```

### O — Open/Closed

Extend behavior without modifying existing code. Strategy and Factory patterns serve this naturally.

```java
// Open for extension via new Strategy implementations
interface CollectionItemsFetchStrategy {
    List<Item> fetch(CollectionRequestContext context);
}

// Each new data source = new class, zero changes to existing code
class PersonalizedFetchStrategy implements CollectionItemsFetchStrategy { ... }
class CachedFetchStrategy implements CollectionItemsFetchStrategy { ... }
```

### L — Liskov Substitution

Subtypes must behave like their parent. If you override a method and change its contract, the hierarchy is wrong.

**Test for it**: if removing the subclass and using the parent breaks behavior, the substitution is broken.

### I — Interface Segregation

Clients should not depend on methods they don't use. Prefer small, focused interfaces.

```java
// Too broad — forces implementors to handle unrelated concerns
interface UserService {
    UserAccount findById(Long id);
    void updateAccount(UserAccount user);
    void sendWelcomeEmail(UserAccount user);
    void syncToPluto(UserAccount user);
}

// Segregated — each client depends only on what it needs
interface UserAccountFinder { UserAccount findById(Long id); }
interface UserAccountUpdateNotifier { void notifyAccountUpdate(UserAccount user); }
```

### D — Dependency Inversion

Depend on abstractions at module boundaries. Concrete classes are fine within a module.

```java
// This project's pattern: constructor injection via Lombok
@Service
@RequiredArgsConstructor
@FieldDefaults(makeFinal = true, level = AccessLevel.PRIVATE)
class PlutoBiSyncService {
    UserConnectionService userConnectionService;        // interface
    RegistrationFacade registrationFacade;              // facade abstracts subsystem
    Optional<PlutoPublishingDependencies> publishingDeps; // Optional for conditional wiring
}
```

**When NOT to add an interface**: If there's one implementation and no test/deployment reason to swap it, skip the interface. Add it when the second consumer or implementation arrives.

---

## Design Patterns — When They Earn Their Keep

Use patterns when they solve a real problem. Never introduce a pattern "for architecture."

### Strategy (this project uses extensively)

**When**: Multiple algorithms/behaviors selected at runtime.

```java
@Service
@RequiredArgsConstructor
class CacheStrategyResolver {
    final FeatureConfigProvider configProvider;
    final VarnishCacheStrategy varnishStrategy;
    final FastlyCacheStrategy fastlyStrategy;

    CacheStrategy resolve(RequestContext context) {
        if (context.isMarquee() && configProvider.isNonPersonalizedMarqueeEnabled()) {
            return varnishStrategy;
        }
        return fastlyStrategy;
    }
}
```

### Factory (this project uses extensively)

**When**: Object creation logic is complex or varies by type.

```java
@RequiredArgsConstructor
class ConfigEndpointFactory {
    final Map<String, ConfigEndpointCreator> creators;

    ConfigEndpoint create(String type) {
        var creator = creators.get(type);
        if (creator == null) throw new IllegalArgumentException("Unknown type: " + type);
        return creator.create();
    }
}
```

### Facade (this project uses extensively)

**When**: A subsystem has many moving parts and callers shouldn't know the internals.

```java
@Service
@RequiredArgsConstructor
class RegistrationFacade {
    final UserAccountService userAccountService;
    final EmailVerificationService emailService;
    final PlutoSyncService plutoSync;

    RegistrationResult registerUserAccount(RegistrationRequest request) {
        // orchestrates the subsystem — callers see one method
    }
}
```

### Builder (via Lombok `@Builder`)

**When**: Constructing objects with many optional fields.

```java
@Builder
public class ApiErrorResponse {
    private final String errorCode;
    private final String message;
    private final HttpStatus status;
}

// Usage
var error = ApiErrorResponse.builder()
        .errorCode("USER_NOT_FOUND")
        .message("No user with id " + userId)
        .status(HttpStatus.NOT_FOUND)
        .build();
```

### Patterns to Avoid

| Pattern | When It's Over-Engineering |
|---------|--------------------------|
| **Abstract Factory** | You have one family of objects. Use a simple factory method. |
| **Decorator chains** | You have one decorator. Just call the method. |
| **Observer/Event bus** | Two subscribers. Direct calls are clearer. |
| **Visitor** | Almost always. Sealed classes + pattern matching replace it in Java 17. |
| **Singleton** | Spring beans are already singletons. Don't roll your own. |

---

## Anti-Patterns to Eliminate During Refactor

| Anti-Pattern | Remedy |
|-------------|--------|
| **Premature abstraction** — interface with one impl, factory for one type | Delete it. Add abstraction when the second use case arrives. |
| **Speculative generality** — params, configs, or options nobody uses | YAGNI. Remove unused flexibility. |
| **Deep inheritance** — > 2 levels | Flatten with composition. |
| **God method** — > 30 lines or > 3 levels of indentation | Extract. Each method should fit on one screen. |
| **Stringly typed** — using strings where enums/types belong | Introduce enums or sealed types. Compiler catches what strings don't. |
| **Comment explaining what** — `// increment counter` above `counter++` | Delete the comment. If code needs explanation, rename or restructure. |
| **Dead code** — commented-out blocks, unreachable branches | Delete. Git remembers. |
| **Shotgun surgery** — changing one behavior requires editing 5 files | Consolidate. If it changes together, it lives together. |
| **Primitive obsession** — passing 6 strings instead of a value object | Introduce a record or DTO. |
| **Feature envy** — method uses another class's data more than its own | Move the method to where the data lives. |
| **Temporal coupling** — methods must be called in a specific order | Make invalid states unrepresentable. Use builders or state machines. |

---

## The Litmus Test

After refactoring, the code should pass:

1. **The new-hire test**: Could someone joining the team understand this in their first week?
2. **The 2 AM test**: Could you debug this at 2 AM during an incident without context?
3. **The deletion test**: If you deleted this abstraction layer, would anyone notice or care?

If the answer to #3 is "no", delete it.
