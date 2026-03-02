---
name: exception-analysis-workflow
description: Guide for analyzing and locating system exceptions through iterative log analysis and code investigation. Use when: (1) Analyzing system errors from logs, (2) Locating root cause through traceId or error codes, (3) Investigating code from GitLab repositories, (4) Performing iterative problem diagnosis, (5) Correlating log stack traces with source code, (6) Working with MCP for log retrieval and Git for code access
---

# Exception Analysis Workflow

Systematic approach to analyze and locate system exceptions by combining MCP log retrieval with GitLab code investigation.

## Core Workflow

```
┌─────────────────┐
│  User Problem   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Get Logs (MCP) │ ◄─── traceId / error code / time range
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Analyze Stack   │ ◄─── Extract file:line, class, method
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Get Code (Git)  │ ◄─── Clone/fetch from GitLab
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Analyze Code    │ ◄─── Find root cause
└────────┬────────┘
         │
         ▼
    ┌────┴────┐
    │ Enough? │
    └────┬────┘
         │
    No ──┤
         │    Yes
         │     │
         ▼     ▼
   More Logs   ┌─────────┐
   or Code     │ Solution│
               └─────────┘
```

## Step 1: Gather Initial Information

Ask the user for:
- **TraceId** (most precise): Use `query_logs_by_trace_id`
- **Error code**: Use `query_logs_by_error_code`
- **Time range + service**: Use `query_logs_by_time_range` or `query_logs_by_service`
- **Keywords**: Use `query_logs_by_keyword`

See [MCP_LOG_RETRIEVAL.md](references/MCP_LOG_RETRIEVAL.md) for complete MCP log query guide.

## Step 2: Analyze Log Stack Traces

From logs, extract:
1. **File path and line number**: `UserService.java:125`
2. **Class name**: `UserService`
3. **Method name**: `getUserById`
4. **Exception type**: `NullPointerException`
5. **Error message**: Details about the failure

Example stack trace parsing:
```
java.lang.NullPointerException
    at com.example.service.UserService.getUserById(UserService.java:125)
    at com.example.controller.UserController.getUser(UserController.java:45)
```

Extract:
- File: `src/main/java/com/example/service/UserService.java`
- Line: 125
- Method: `getUserById`

## Step 3: Get Code from GitLab

Use Git commands to retrieve relevant code:

```bash
# Clone repository (if not exists)
git clone https://gitlab.com/group/project.git

# Or update existing repository
cd project && git pull origin main

# View specific file
cat src/main/java/com/example/service/UserService.java

# View specific lines (around line 125)
sed -n '115,135p' src/main/java/com/example/service/UserService.java

# Search for method definition
grep -n "getUserById" src/main/java/com/example/service/UserService.java

# View file history
git log --oneline -10 -- src/main/java/com/example/service/UserService.java

# View recent changes
git diff HEAD~5 HEAD -- src/main/java/com/example/service/UserService.java
```

See [GIT_CODE_RETRIEVAL.md](references/GIT_CODE_RETRIEVAL.md) for complete Git command guide.

## Step 4: Analyze Code

Focus on:
1. **Variables at the failing line**: Which could be null?
2. **Method parameters**: Are they validated?
3. **Return values**: Could they be null?
4. **Call chain**: Where does data come from?
5. **Recent changes**: Check git history for modifications

See [ITERATIVE_ANALYSIS.md](references/ITERATIVE_ANALYSIS.md) for detailed analysis patterns.

## Step 5: Iterate If Needed

If root cause is not clear:

1. **Get more logs**:
   - Same traceId, different services
   - Same error, different occurrences
   - Related time range

2. **Get more code**:
   - Caller methods
   - Related classes
   - Configuration files
   - Test files

3. **Check dependencies**:
   - Library versions
   - Configuration changes
   - Environment differences

## Iteration Strategy

### Iteration 1: Initial Analysis
```
Logs (traceId) → Stack trace → File:line → Code snippet
```

### Iteration 2: Expand Context
```
More logs (same error) → Pattern recognition → Related code files
```

### Iteration 3: Deep Dive
```
Git history → Recent changes → Configuration → Dependencies
```

### Iteration 4: Cross-Reference
```
Multiple services → Call chain → Data flow → Root cause
```

## Common Analysis Patterns

### Pattern 1: Null Pointer Exception

1. Get logs with stack trace
2. Extract failing method and line
3. Get code from Git
4. Identify null variable
5. Trace data source
6. Find where null was introduced

### Pattern 2: Database Error

1. Get logs with SQL error
2. Extract SQL statement and error
3. Get DAO/Repository code
4. Check entity mappings
5. Verify data types
6. Check constraints

### Pattern 3: Network Timeout

1. Get logs with timeout error
2. Extract service and endpoint
3. Get client code
4. Check timeout configuration
5. Analyze retry logic
6. Check server-side logs

### Pattern 4: Business Logic Error

1. Get logs with business error
2. Extract business context
3. Get business logic code
4. Trace execution flow
5. Check validation rules
6. Verify state transitions

## Decision Points

### When to Get More Logs?
- Stack trace incomplete
- Multiple services involved
- Need to see request/response
- Pattern analysis needed

### When to Get More Code?
- Caller context needed
- Data flow unclear
- Configuration needed
- Related classes involved

### When Analysis is Complete?
- Root cause identified
- Reproduction steps clear
- Fix approach determined
- Prevention strategy defined

## Best Practices

1. **Start with traceId** if available (most precise)
2. **Extract exact file:line** from stack traces
3. **Use git history** to find recent changes
4. **Iterate systematically** - don't skip steps
5. **Document findings** at each iteration
6. **Correlate multiple sources** (logs + code + history)
7. **Verify assumptions** with additional data

## Tools Summary

| Task | Tool | Command/Method |
|------|------|----------------|
| Get logs by traceId | MCP | `query_logs_by_trace_id(trace_id)` |
| Get logs by error | MCP | `query_logs_by_error_code(error_code)` |
| Get logs by time | MCP | `query_logs_by_time_range(start, end)` |
| Clone repository | Git | `git clone <url>` |
| Update code | Git | `git pull` |
| View file | Git | `cat <file>` or `git show` |
| Search code | Git | `grep` or `git grep` |
| View history | Git | `git log` |
| View changes | Git | `git diff` |
| View blame | Git | `git blame` |

## Example Workflow

**User**: "订单服务报NullPointerException，traceId: trace-001"

**Iteration 1**:
1. MCP: `query_logs_by_trace_id("trace-001")`
2. Extract: `UserService.java:125` in method `getUserById`
3. Git: `cat src/.../UserService.java` and view lines 115-135
4. Identify: `user.getName()` where `user` could be null

**Iteration 2**:
1. Git: View `findById` method that returns `user`
2. Git: Check callers of `getUserById`
3. MCP: Get more logs with same error pattern
4. Identify: `findById` returns null when user not found

**Iteration 3**:
1. Git: `git log -- UserService.java` - recent changes
2. Git: `git diff HEAD~3 HEAD -- UserService.java`
3. Identify: New code path doesn't check null

**Solution**:
- Add null check after `findById`
- Or throw exception when user not found
- Add unit test for null case
