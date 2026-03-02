# MCP Log Retrieval Guide

Complete guide for retrieving system logs through MCP (Model Context Protocol) for exception analysis.

## Overview

MCP provides access to log data stored in databases. Use these tools to query logs during exception analysis.

## Available Log Query Tools

### 1. query_logs_by_trace_id (Most Precise)

Query all logs associated with a distributed trace.

**When to use:**
- User provides a traceId
- Need complete request flow across services
- Most precise query method

**Parameters:**
- `trace_id` (string): The trace ID to query

**Example:**
```
query_logs_by_trace_id("trace-001-abc123")
```

**Returns:**
```json
[
  {
    "timestamp": "2024-01-15 10:30:45",
    "level": "ERROR",
    "message": "NullPointerException at UserService.getUserById",
    "stack_trace": "java.lang.NullPointerException\n\tat com.example.UserService.getUserById(UserService.java:125)\n...",
    "service_name": "user-service",
    "trace_id": "trace-001-abc123"
  }
]
```

**Analysis focus:**
- Complete call chain across services
- Order of events (ascending by timestamp)
- Error propagation path

---

### 2. query_logs_by_error_code

Query logs containing a specific error code or pattern.

**When to use:**
- User provides error code (e.g., "ERROR_500", "NULL_POINTER")
- Need to find all occurrences of specific error
- Pattern analysis across time

**Parameters:**
- `error_code` (string): Error code or pattern to search
- `limit` (number, optional): Max results (default: 100)

**Example:**
```
query_logs_by_error_code("NULL_POINTER", limit=50)
```

**Returns:**
```json
[
  {
    "timestamp": "2024-01-15 10:30:45",
    "level": "ERROR",
    "message": "NullPointerException...",
    "stack_trace": "...",
    "service_name": "user-service",
    "trace_id": "trace-001-abc123"
  }
]
```

**Analysis focus:**
- Frequency of occurrence
- Affected services
- Common patterns

---

### 3. query_logs_by_time_range

Query logs within a specific time range.

**When to use:**
- User provides time range
- Incident investigation during specific period
- Correlating with deployment times

**Parameters:**
- `start_time` (string): Start time "YYYY-MM-DD HH:MM:SS"
- `end_time` (string): End time "YYYY-MM-DD HH:MM:SS"
- `level` (string, optional): Filter by level ("ERROR", "WARN", "INFO")
- `limit` (number, optional): Max results (default: 100)

**Example:**
```
query_logs_by_time_range(
    "2024-01-15 10:00:00",
    "2024-01-15 11:00:00",
    level="ERROR",
    limit=200
)
```

**Returns:**
```json
[
  {
    "timestamp": "2024-01-15 10:30:45",
    "level": "ERROR",
    "message": "...",
    "stack_trace": "...",
    "service_name": "user-service",
    "trace_id": "trace-001-abc123"
  }
]
```

**Analysis focus:**
- Error spike during incident
- Sequence of events
- Related errors in time window

---

### 4. query_logs_by_service

Query logs from a specific service.

**When to use:**
- User identifies problematic service
- Service-specific troubleshooting
- Monitoring specific microservice

**Parameters:**
- `service_name` (string): Service name (e.g., "order-service")
- `level` (string, optional): Filter by level
- `limit` (number, optional): Max results (default: 100)

**Example:**
```
query_logs_by_service("payment-service", level="ERROR")
```

**Returns:**
```json
[
  {
    "timestamp": "2024-01-15 10:30:45",
    "level": "ERROR",
    "message": "...",
    "stack_trace": "...",
    "service_name": "payment-service",
    "trace_id": "trace-001-abc123"
  }
]
```

**Analysis focus:**
- Service-specific errors
- Error patterns in service
- Service health

---

### 5. query_logs_by_keyword

Search logs by keyword.

**When to use:**
- Flexible text-based search
- Searching for specific error messages
- Finding custom log markers

**Parameters:**
- `keyword` (string): Search keyword
- `limit` (number, optional): Max results (default: 100)

**Example:**
```
query_logs_by_keyword("timeout", limit=50)
```

**Returns:**
```json
[
  {
    "timestamp": "2024-01-15 10:30:45",
    "level": "ERROR",
    "message": "Connection timeout...",
    "stack_trace": "...",
    "service_name": "order-service",
    "trace_id": "trace-002-def456"
  }
]
```

**Analysis focus:**
- Specific error patterns
- Custom markers
- Text-based correlation

---

### 6. get_error_statistics

Get error statistics grouped by service.

**When to use:**
- Overview of error distribution
- Identifying error hotspots
- Prioritizing investigation

**Parameters:**
- `hours` (number, optional): Hours to look back (default: 24)

**Example:**
```
get_error_statistics(hours=1)
```

**Returns:**
```json
[
  {"service_name": "payment-service", "count": 45},
  {"service_name": "order-service", "count": 12},
  {"service_name": "user-service", "count": 8}
]
```

**Analysis focus:**
- Error distribution
- Most affected services
- Trend analysis

---

## Query Strategy

### Priority Order

1. **traceId** (if available) → Most precise
2. **error code** → Pattern matching
3. **time range + service** → Incident window
4. **keyword** → Flexible search
5. **statistics** → Overview

### Iterative Query Pattern

```
Iteration 1: Initial Query
├── If traceId: query_logs_by_trace_id
├── If error code: query_logs_by_error_code
└── If time range: query_logs_by_time_range

Iteration 2: Expand Context
├── Get more logs (different traceIds, same error)
├── Query related services
└── Expand time range

Iteration 3: Deep Analysis
├── Get statistics for overview
├── Search for patterns
└── Correlate multiple queries
```

## Stack Trace Parsing

### Java Stack Trace

```
java.lang.NullPointerException
    at com.example.service.UserService.getUserById(UserService.java:125)
    at com.example.controller.UserController.getUser(UserController.java:45)
    at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
```

**Extract:**
- Exception type: `NullPointerException`
- File: `com/example/service/UserService.java`
- Line: `125`
- Method: `getUserById`
- Class: `UserService`

### Python Stack Trace

```
Traceback (most recent call last):
  File "/app/services/user_service.py", line 125, in get_user_by_id
    return user.name
AttributeError: 'NoneType' object has no attribute 'name'
```

**Extract:**
- Exception type: `AttributeError`
- File: `/app/services/user_service.py`
- Line: `125`
- Method: `get_user_by_id`
- Error: `'NoneType' object has no attribute 'name'`

### JavaScript Stack Trace

```
TypeError: Cannot read property 'id' of null
    at UserService.getUserById (UserService.js:125:15)
    at UserController.getUser (UserController.js:45:10)
```

**Extract:**
- Exception type: `TypeError`
- File: `UserService.js`
- Line: `125`
- Method: `getUserById`
- Error: `Cannot read property 'id' of null`

## Log Analysis Patterns

### Pattern 1: Single Error Investigation

```
1. query_logs_by_trace_id(traceId)
2. Parse stack trace → file:line
3. Get code from Git
4. Analyze root cause
```

### Pattern 2: Error Pattern Analysis

```
1. query_logs_by_error_code(errorCode, limit=100)
2. Group by service_name
3. Identify common stack traces
4. Find most frequent failure points
```

### Pattern 3: Incident Investigation

```
1. get_error_statistics(hours=1)
2. Identify most affected service
3. query_logs_by_service(service, level="ERROR")
4. Parse errors and correlate
```

### Pattern 4: Cross-Service Analysis

```
1. query_logs_by_trace_id(traceId)
2. Identify all services in trace
3. Query each service for related errors
4. Build complete error picture
```

## Common Scenarios

### Scenario 1: User Provides TraceId

```
User: "trace-001-abc123 报错了"

Step 1: query_logs_by_trace_id("trace-001-abc123")
Step 2: Parse stack trace → UserService.java:125
Step 3: Get code from Git
Step 4: Analyze and provide solution
```

### Scenario 2: User Provides Error Code

```
User: "系统报 ERROR_500 错误"

Step 1: query_logs_by_error_code("ERROR_500", limit=50)
Step 2: Analyze patterns
Step 3: Identify most common stack trace
Step 4: Get code and analyze
```

### Scenario 3: User Provides Time Range

```
User: "今天上午10点到11点订单服务报错"

Step 1: query_logs_by_time_range(
    "2024-01-15 10:00:00",
    "2024-01-15 11:00:00",
    level="ERROR"
)
Step 2: Filter by order-service
Step 3: Parse errors
Step 4: Get code and analyze
```

### Scenario 4: User Provides Service Name

```
User: "payment-service 最近频繁报错"

Step 1: get_error_statistics(hours=24)
Step 2: Confirm payment-service has high error count
Step 3: query_logs_by_service("payment-service", level="ERROR")
Step 4: Analyze error patterns
```

## Best Practices

### 1. Start with Most Precise Query

```
✓ traceId → Most precise
✗ Broad time range → Too many results
```

### 2. Use Appropriate Limits

```
✓ limit=50-100 for initial analysis
✓ limit=200+ for pattern analysis
✗ No limit → Performance issues
```

### 3. Filter by Level When Appropriate

```
✓ level="ERROR" for error investigation
✓ level="WARN" for warning analysis
✗ No level filter → Too much noise
```

### 4. Combine Multiple Queries

```
✓ Get traceId logs → Then get service logs for context
✓ Get error statistics → Then drill down to specific errors
✗ Single query → May miss context
```

### 5. Parse Stack Traces Carefully

```
✓ Extract file:line precisely
✓ Note the exception type
✓ Check the error message
✗ Skip stack trace → Miss root cause location
```

## Error Handling

### No Results Found

```
If query returns empty:
1. Check parameters (traceId spelling, time format)
2. Expand search criteria
3. Try different query type
4. Ask user for more information
```

### Too Many Results

```
If query returns too many results:
1. Add more filters (level, service)
2. Narrow time range
3. Use more specific keywords
4. Increase limit and analyze patterns
```

### Incomplete Stack Trace

```
If stack trace is incomplete:
1. Query related logs (same traceId)
2. Search for similar errors
3. Check service logs for context
4. Ask user for more details
```

## Quick Reference

| Query Type | Function | Best For |
|------------|----------|----------|
| TraceId | `query_logs_by_trace_id` | Complete request flow |
| Error Code | `query_logs_by_error_code` | Pattern analysis |
| Time Range | `query_logs_by_time_range` | Incident window |
| Service | `query_logs_by_service` | Service-specific |
| Keyword | `query_logs_by_keyword` | Flexible search |
| Statistics | `get_error_statistics` | Overview |

## Integration with Git Analysis

After getting logs:

1. **Parse stack trace** → Get file:line
2. **Clone/update Git repo** → Get latest code
3. **View file at line** → See actual code
4. **Check history** → Find recent changes
5. **Correlate** → Match log time with code changes

```
Log: UserService.java:125 → NullPointerException
  ↓
Git: cat UserService.java | sed -n '115,135p'
  ↓
Code: user.getName() where user could be null
  ↓
Analysis: findById returns null, no check
  ↓
Solution: Add null check
```
