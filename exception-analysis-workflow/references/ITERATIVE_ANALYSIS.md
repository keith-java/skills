# Iterative Analysis Workflow

Detailed guide for iterative problem diagnosis through multiple rounds of log analysis and code investigation.

## Iteration Philosophy

Exception analysis is rarely complete in a single pass. Each iteration reveals new information that guides the next step.

```
Iteration 1: Initial Discovery
    ↓ (Need more context?)
Iteration 2: Expand Context
    ↓ (Need deeper analysis?)
Iteration 3: Deep Dive
    ↓ (Need cross-reference?)
Iteration 4: Root Cause
    ↓
Solution
```

## Iteration 1: Initial Discovery

### Goal
Get first glimpse of the problem from logs.

### Steps

1. **Get Initial Logs**
   ```
   If user provides traceId:
   → query_logs_by_trace_id(traceId)
   
   If user provides error code:
   → query_logs_by_error_code(error_code, limit=50)
   
   If user provides time range:
   → query_logs_by_time_range(start, end, level="ERROR")
   ```

2. **Parse Stack Trace**
   ```
   From log entry, extract:
   - Exception type: NullPointerException
   - File path: com/example/service/UserService.java
   - Line number: 125
   - Method name: getUserById
   - Error message: details
   ```

3. **Get Initial Code**
   ```bash
   # Update repository
   git pull origin main
   
   # View the failing method
   sed -n '115,135p' path/to/UserService.java
   ```

4. **Initial Assessment**
   ```
   Questions to answer:
   - What exception occurred?
   - Where did it occur (file:line)?
   - What was the code doing?
   - What variables are involved?
   ```

### Decision Point

```
Is root cause clear?
├── Yes → Proceed to solution
└── No → Continue to Iteration 2
```

### Example

```
User: "trace-001 报NullPointerException"

Iteration 1:
1. query_logs_by_trace_id("trace-001")
   → UserService.java:125, getUserById method
   
2. git pull && sed -n '115,135p' UserService.java
   → Code: return user.getName();
   
3. Initial assessment:
   → user could be null
   → Need to find where user is assigned
   
Decision: Not clear why user is null → Continue
```

---

## Iteration 2: Expand Context

### Goal
Understand the data flow and find where the problem originates.

### Steps

1. **Get More Code Context**
   ```bash
   # View entire method
   sed -n '100,150p' UserService.java
   
   # View caller methods
   grep -rn "getUserById" src/
   
   # View related methods
   grep -n "findById" UserService.java
   ```

2. **Get More Logs**
   ```
   # Same error, different occurrences
   query_logs_by_error_code("NullPointerException", limit=20)
   
   # Same service errors
   query_logs_by_service("user-service", level="ERROR")
   
   # Related time range
   query_logs_by_time_range(start, end, level="ERROR")
   ```

3. **Trace Data Flow**
   ```
   Questions:
   - Where does the data come from?
   - What method calls this method?
   - What conditions affect the data?
   - Are there validation steps?
   ```

4. **Check Related Files**
   ```bash
   # Repository/DAO layer
   cat UserRepository.java
   
   # Controller layer
   cat UserController.java
   
   # Configuration
   cat application.yml
   ```

### Decision Point

```
Is data flow clear?
├── Yes → Identify root cause
└── No → Continue to Iteration 3
```

### Example

```
Iteration 2:
1. View findById method:
   → Returns null when user not found
   
2. View callers:
   → Multiple places call getUserById
   → Some check for null, some don't
   
3. Get more logs:
   → Pattern: always fails for non-existent user IDs
   
4. Data flow:
   → Controller receives userId
   → Calls getUserById without validation
   → findById returns null
   → NullPointerException
   
Decision: Root cause identified → findById returns null
```

---

## Iteration 3: Deep Dive

### Goal
Understand why the problem occurs now and find contributing factors.

### Steps

1. **Check Git History**
   ```bash
   # Recent changes to file
   git log --oneline -10 -- UserService.java
   
   # View specific commit
   git show abc123 -- UserService.java
   
   # Compare with previous version
   git diff HEAD~3 HEAD -- UserService.java
   ```

2. **Check Related Changes**
   ```bash
   # Changes in same time period
   git log --oneline --since="2024-01-01" --until="2024-01-15"
   
   # Changes to related files
   git log --oneline -- UserRepository.java
   ```

3. **Analyze Patterns**
   ```
   From multiple log queries:
   - When did the error start?
   - What changed around that time?
   - Is it environment-specific?
   - Is it load-related?
   ```

4. **Check Configuration**
   ```bash
   # View configuration files
   cat application.yml
   cat application-prod.yml
   
   # View environment-specific settings
   git diff application-dev.yml application-prod.yml
   ```

### Decision Point

```
Is timeline clear?
├── Yes → Understand contributing factors
└── No → Continue to Iteration 4
```

### Example

```
Iteration 3:
1. git log -- UserService.java
   → Recent commit: "Optimize user query"
   
2. git show abc123
   → Removed null check for performance
   
3. git diff HEAD~1 HEAD
   → Before: if (user != null) return user.getName();
   → After: return user.getName();
   
4. Pattern analysis:
   → Error started after this commit
   → Only affects non-existent user IDs
   
Decision: Root cause confirmed → Removed null check
```

---

## Iteration 4: Cross-Reference

### Goal
Verify understanding and check for related issues.

### Steps

1. **Cross-Service Analysis**
   ```
   If traceId available:
   → Query all services in the trace
   → Check for cascading failures
   → Identify upstream/downstream issues
   ```

2. **Similar Code Patterns**
   ```bash
   # Find similar patterns in codebase
   git grep "findById"
   git grep "\.getName()"
   
   # Check for same issue elsewhere
   grep -rn "return.*\.getName()" src/
   ```

3. **Test Coverage**
   ```bash
   # View test files
   cat test/UserServiceTest.java
   
   # Check if edge case is tested
   grep -n "null" test/UserServiceTest.java
   ```

4. **Documentation**
   ```bash
   # Check API documentation
   cat README.md
   cat API.md
   
   # Check for known issues
   git log --grep="null" --oneline
   ```

### Decision Point

```
Is analysis complete?
├── Yes → Provide solution
└── No → Continue iterating
```

### Example

```
Iteration 4:
1. Cross-service:
   → Only user-service affected
   → No cascading failures
   
2. Similar patterns:
   → Found 5 similar usages
   → 3 have null checks, 2 don't
   
3. Test coverage:
   → No test for non-existent user ID
   
4. Documentation:
   → API expects 404 for non-existent user
   
Decision: Analysis complete → Provide solution
```

---

## Solution Formulation

### After Analysis Complete

1. **Immediate Fix**
   ```
   - Add null check
   - Throw appropriate exception
   - Return error response
   ```

2. **Root Cause Fix**
   ```
   - Fix data validation
   - Update business logic
   - Add proper error handling
   ```

3. **Prevention**
   ```
   - Add unit tests
   - Update code review checklist
   - Add monitoring
   - Document the pattern
   ```

4. **Related Issues**
   ```
   - Fix similar patterns elsewhere
   - Update shared libraries
   - Add linting rules
   ```

### Example Solution

```
Immediate Fix:
```java
public String getUserById(Long id) {
    User user = userRepository.findById(id);
    if (user == null) {
        throw new UserNotFoundException("User not found: " + id);
    }
    return user.getName();
}
```

Root Cause Fix:
- Add validation in controller
- Return 404 for non-existent users

Prevention:
- Add unit test for null case
- Add integration test for 404 response
- Update coding guidelines

Related Issues:
- Fix similar patterns in OrderService
- Add null check in 2 other locations
```

---

## Iteration Decision Tree

```
Start
  │
  ▼
Get Initial Logs (traceId/error/time)
  │
  ▼
Parse Stack Trace → file:line
  │
  ▼
Get Code at file:line
  │
  ├─── Root cause clear? ───Yes──→ Solution
  │
  No
  │
  ▼
Get More Code Context (method, callers)
  │
  ├─── Data flow clear? ───Yes──→ Solution
  │
  No
  │
  ▼
Get More Logs (patterns, related errors)
  │
  ├─── Pattern clear? ───Yes──→ Solution
  │
  No
  │
  ▼
Check Git History (recent changes)
  │
  ├─── Timeline clear? ───Yes──→ Solution
  │
  No
  │
  ▼
Cross-Reference (services, similar code)
  │
  ▼
Solution
```

---

## Common Iteration Patterns

### Pattern A: Quick Resolution (1-2 iterations)

```
Iteration 1:
- Get logs with traceId
- Parse stack trace
- View code
- Identify obvious null pointer

Iteration 2:
- Verify with git history
- Confirm recent change
- Provide solution
```

### Pattern B: Medium Complexity (2-3 iterations)

```
Iteration 1:
- Get logs by error code
- Multiple stack traces
- Identify common pattern

Iteration 2:
- Get code for each location
- Find shared code path
- Identify root cause

Iteration 3:
- Check git history
- Find when introduced
- Provide solution
```

### Pattern C: High Complexity (3-4 iterations)

```
Iteration 1:
- Get logs by time range
- Multiple error types
- Multiple services

Iteration 2:
- Get service-specific logs
- Parse each error type
- Identify correlations

Iteration 3:
- Get code for each service
- Trace cross-service calls
- Find failure point

Iteration 4:
- Check configuration
- Check git history
- Identify root cause
```

---

## Iteration Best Practices

### 1. Don't Skip Steps

```
✓ Follow iteration order
✓ Complete each step
✗ Jump to conclusions
```

### 2. Document Findings

```
✓ Note what you found in each iteration
✓ Track questions and answers
✗ Rely on memory
```

### 3. Ask Questions

```
✓ Ask user for clarification
✓ Request more information if needed
✗ Assume missing details
```

### 4. Verify Assumptions

```
✓ Confirm with additional data
✓ Cross-reference multiple sources
✗ Trust single source
```

### 5. Know When to Stop

```
✓ Stop when root cause is clear
✓ Stop when solution is actionable
✗ Keep iterating indefinitely
```

---

## Iteration Checklist

### Iteration 1
- [ ] Got initial logs
- [ ] Parsed stack trace
- [ ] Extracted file:line
- [ ] Viewed code at location
- [ ] Identified variables involved

### Iteration 2
- [ ] Got more code context
- [ ] Traced data flow
- [ ] Found caller methods
- [ ] Checked related files
- [ ] Got more logs for patterns

### Iteration 3
- [ ] Checked git history
- [ ] Found recent changes
- [ ] Compared versions
- [ ] Checked configuration
- [ ] Analyzed timeline

### Iteration 4
- [ ] Cross-referenced services
- [ ] Found similar patterns
- [ ] Checked test coverage
- [ ] Reviewed documentation
- [ ] Verified understanding

### Solution
- [ ] Provided immediate fix
- [ ] Addressed root cause
- [ ] Suggested prevention
- [ ] Noted related issues
- [ ] Clear and actionable
