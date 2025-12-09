# USLBot Improvement Recommendations

This document outlines recommended improvements for the USLBot codebase, organized by priority.

---

## High Priority

### 1. Resource Management - Missing try-with-resources

**Problem:** JDBC resources (Statement, PreparedStatement, ResultSet) are manually closed, risking resource leaks if exceptions occur before the `.close()` call.

**Examples:**
- `src/me/timothy/bots/database/mysql/MysqlPersonMapping.java:47-74` - PreparedStatement not in try-with-resources
- `src/me/timothy/bots/database/mysql/MysqlPersonMapping.java:133-145` - Statement manually closed

**Current code:**
```java
protected void createTable() throws SQLException {
    Statement statement = connection.createStatement();
    statement.execute("CREATE TABLE " + table + " (...");
    statement.close();  // Won't close if execute() throws
}
```

**Recommended fix:**
```java
protected void createTable() throws SQLException {
    try (Statement statement = connection.createStatement()) {
        statement.execute("CREATE TABLE " + table + " (...");
    }
}
```

**Scope:** 50+ MySQL mapping classes need review.

---

### 2. Remove e.printStackTrace() Calls

**Problem:** Direct `printStackTrace()` calls bypass the logging framework and pollute stderr.

**Locations:**
- `src/me/timothy/bots/USLBotMain.java:38`
- `src/me/timothy/bots/USLBotMain.java:55`
- `src/me/timothy/bots/USLBotMain.java:88`

**Current code:**
```java
} catch (NullPointerException | IOException e) {
    e.printStackTrace();  // Bad practice
    return;
}
```

**Recommended fix:**
```java
} catch (NullPointerException | IOException e) {
    logger.fatal("Failed to load configuration", e);
    return;
}
```

---

### 3. Overly Broad Exception Handling

**Problem:** Catching `Exception` masks specific errors and makes debugging difficult.

**Location:** `src/me/timothy/bots/USLBotMain.java:87-93`

**Current code:**
```java
while(true) {
    try {
        driver.run();
    } catch(Exception e) {  // Too broad
        e.printStackTrace();
        logger.log(Level.FATAL, e.getMessage(), e);
        driver.sleepFor(2000);
    }
}
```

**Recommendation:** Catch specific exceptions that are expected and handle them appropriately. Let unexpected exceptions propagate or at minimum log them with full context.

---

### 4. Configuration Security

**Problem:** Credentials stored in plaintext configuration files with no environment variable fallback.

**Location:** `src/me/timothy/bots/USLBotMain.java:51-53`

**Recommended enhancement to USLFileConfiguration:**
```java
public String getProperty(String key) {
    // Check environment variable first (e.g., DATABASE_PASSWORD)
    String envKey = key.toUpperCase().replace(".", "_");
    String envValue = System.getenv(envKey);
    if (envValue != null) {
        return envValue;
    }
    return properties.getProperty(key);
}
```

---

## Medium Priority

### 5. Extract Magic Numbers to Constants

**Problem:** Hard-coded values scattered throughout the code.

**Examples:**
- `src/me/timothy/bots/USLBotDriver.java:79` - `BotDriver.BRIEF_PAUSE_MS = 2000`
- Various batch sizes of `10` used throughout

**Recommendation:** Create a constants class:
```java
public final class USLConstants {
    public static final int BRIEF_PAUSE_MS = 2000;
    public static final int DEFAULT_BATCH_SIZE = 10;
    public static final int MAX_REDDIT_INTERACTIONS_PER_LOOP = 3;

    private USLConstants() {}
}
```

---

### 6. Reduce God Class - USLBotDriver

**Problem:** USLBotDriver (768+ lines) handles too many responsibilities.

**Current responsibilities in doLoop():**
- Bot user ID management
- Login management
- Account request handling
- Subreddit tracking
- Reset password handling
- Moderator invite handling
- Personal message scanning
- Unban request handling
- Authorization requests
- Repropagation requests
- Traditional scammer handling
- Ban scanning
- Ban propagation
- Backup management

**Recommendation:** Extract into smaller, focused classes:
- `AccountManager` - Account requests, password resets, temp auth
- `MessageProcessor` - PM scanning and handling
- `BanCoordinator` - Ban/unban propagation logic
- `SubredditTracker` - Subreddit monitoring

---

### 7. Add Build Configuration File

**Problem:** No `pom.xml` or `build.gradle` means dependencies aren't versioned or easily auditable.

**Dependencies from README:**
- log4j-2.9.1 (has known CVEs - should upgrade)
- mysql-connector-5.1.19 (has known CVEs - should upgrade)
- json-simple-1.1.1
- JUnit 4
- JSch
- Apache Commons Net

**Recommendation:** Create a `pom.xml` with current secure versions:
```xml
<dependencies>
    <dependency>
        <groupId>org.apache.logging.log4j</groupId>
        <artifactId>log4j-core</artifactId>
        <version>2.23.1</version>
    </dependency>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>8.0.33</version>
    </dependency>
</dependencies>
```

---

### 8. Null Safety Improvements

**Problem:** Inconsistent null checking leads to potential NPEs.

**Example:** `src/me/timothy/bots/HardwareSwapManager.java:116`
```java
Listing revisions = RedditUtils.getWikiRevisions("hardwareswap", "banlist", 1, bot.getUser());
return revisions.getChild(0).getString("id");  // No null check
```

**Recommendation:** Add defensive null checks or use Optional:
```java
Listing revisions = RedditUtils.getWikiRevisions("hardwareswap", "banlist", 1, bot.getUser());
if (revisions == null || revisions.getChildren().isEmpty()) {
    throw new IllegalStateException("No wiki revisions found for banlist");
}
return revisions.getChild(0).getString("id");
```

---

### 9. Input Validation

**Problem:** Username validation is inconsistent and uses RuntimeException.

**Location:** `src/me/timothy/bots/DeletedPersonManager.java:41-44`

**Current code:**
```java
if(!user.equals(user.trim())) {
    throw new RuntimeException("bad username: '" + user + "'");
}
```

**Recommendation:** Create validation utility:
```java
public final class ValidationUtils {
    private static final Pattern REDDIT_USERNAME = Pattern.compile("^[a-zA-Z0-9_-]{3,20}$");

    public static void validateUsername(String username) {
        if (username == null || !REDDIT_USERNAME.matcher(username).matches()) {
            throw new IllegalArgumentException("Invalid Reddit username: " + username);
        }
    }
}
```

---

## Low Priority

### 10. Modernize to Java Streams

**Opportunity:** Replace manual loops with Streams API where it improves readability.

**Example transformation:**
```java
// Before
List<Hashtag> matching = new ArrayList<>();
for(int i = 0; i < attachedTags.size(); i++) {
    Hashtag tag = database.getHashtagMapping().fetchByID(attachedTags.get(i).hashtagID);
    matching.add(tag);
}

// After
List<Hashtag> matching = attachedTags.stream()
    .map(at -> database.getHashtagMapping().fetchByID(at.hashtagID))
    .collect(Collectors.toList());
```

---

### 11. Use Log4j2 Parameterized Messages

**Problem:** String concatenation in log statements.

**Current:**
```java
logger.trace("Scanning " + sub.subreddit + " for any new bans..");
```

**Better:**
```java
logger.trace("Scanning {} for any new bans..", sub.subreddit);
```

---

### 12. Integration Testing

**Gap:** Tests cover individual database mappings but lack end-to-end workflow tests.

**Recommendations:**
- Add integration tests for complete ban propagation workflow
- Test error recovery scenarios
- Add mock Reddit API layer for deterministic testing

---

## Summary Table

| Priority | Issue | Files Affected | Effort |
|----------|-------|----------------|--------|
| High | try-with-resources | 50+ MySQL mappings | Medium |
| High | Remove printStackTrace | 3 locations | Low |
| High | Broad exception handling | USLBotMain | Low |
| High | Credential security | USLFileConfiguration | Medium |
| Medium | Magic numbers | Multiple | Low |
| Medium | God class refactoring | USLBotDriver | High |
| Medium | Add pom.xml | New file | Medium |
| Medium | Null safety | Multiple | Medium |
| Medium | Input validation | Multiple | Low |
| Low | Streams API | Multiple | Low |
| Low | Log parameterization | Multiple | Low |
| Low | Integration tests | Test suite | High |

---

## Getting Started

For someone looking to contribute:

1. **Quick wins:** Remove `printStackTrace()` calls (3 locations, low risk)
2. **High impact:** Add try-with-resources to `MysqlPersonMapping.java` as a template for other mappings
3. **Foundation:** Create `pom.xml` to enable dependency management and security scanning
