# Manual Verification Protocol & Illustrative Examples

This document summarizes the manual verification protocol applied during the evaluation of the 60 Java source files and provides representative code-level examples showing how Semgrep matches were reviewed and confirmed as secure coding violations.

## 1. Verification Protocol Summary
- **Reviewers:** Single reviewer (manual inspection across all 60 files).
- **Criteria:** Category-specific keyword and API checklists (e.g., `printStackTrace`, `getMessage`, `DriverManager.getConnection`, `ObjectInputStream`/`readObject`, `catch(Exception)`, `RequestMapping`, resource `close()` / `try-with-resources`) combined with surrounding execution context.
- **Classification Labels:** `Followed practice`, `Violated practice`, `Partial compliance`, `Not applicable`.
- **Deduplication:** Potential cross-category overlaps (e.g., Rules 2 vs. 10 and Rules 7 vs. 11) were manually resolved during verification to prevent double counting.
- **Note / Limitation:** Because verification was conducted by a single reviewer, inter-rater agreement (e.g., Cohen's kappa) was not computed. Raw pre-verification match counts per rule were not separately logged during the initial run.

---

## 2. Representative Confirmed Violations

### Example 1: Exception Handling & Information Disclosure
- **File:** `Server.java`
- **Category:** Exception Handling / Information Disclosure Prevention
- **Rule ID(s):** `info-disclosure-secure` / `exception-message-disclosure`
- **Status:** Confirmed Violation

```java
} catch (Exception e) {
    e.printStackTrace();       // [VIOLATION] Exposes internal stack trace
    warnUser(e.getMessage());  // [VIOLATION] Leaks raw exception details to the user
}
```
- **Manual Verification Note:** Confirmed as a violation because raw stack trace and exception message details are exposed directly instead of being handled safely with generic user-facing output and controlled logging.

---

### Example 2: Database & Credential Security
- **File:** `ProjectDisplay.java`
- **Category:** Database and Credential Security
- **Rule ID:** `db-credential-security-secure`
- **Status:** Confirmed Violation

```java
conn = DriverManager.getConnection(
    "jdbc:postgresql://localhost/postgres", "postgres", "dsk" // [VIOLATION] Hardcoded credentials
);
```
- **Manual Verification Note:** Confirmed as a violation because database username and password are hardcoded directly inside source code instead of being loaded from secure external configuration or environment variables.

---

### Example 3: Trust Boundary Enforcement
- **File:** `Server.java`
- **Category:** Trust Boundary Enforcement
- **Rule ID:** `trust-boundary-secure`
- **Status:** Confirmed Violation

```java
input = new ObjectInputStream(connection.getInputStream());
message = (String) input.readObject(); // [VIOLATION] Unfiltered deserialization from network stream
```
- **Manual Verification Note:** Confirmed as a violation because an untrusted external stream is deserialized via `readObject()` without validation or filtering.

---

### Example 4: Resource Management
- **File:** `Quiz.java`
- **Category:** Resource Management
- **Rule ID:** `resource-not-closed`
- **Status:** Confirmed Violation

```java
connection = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/quiz_application", "root", "root"
);
// [VIOLATION] No try-with-resources or explicit .close() for Connection, PreparedStatement, or ResultSet
```
- **Manual Verification Note:** Confirmed as a violation because database resources are opened without `try-with-resources` or explicit `.close()` calls.