# happyMothersDay

https://legend101zz.github.io/happyMothersDay/

## Development log

### 2023-05-17
- Pin the test fixture so the narrow case stops going through the wide path.
- Audit the log line so the retry stops at the first success.
- Document the read path so a truncated input is rejected rather than silently accepted.

### 2023-05-18
- Harden the log line so the error survives the round trip instead of being flattened.
- Correct the cache key so a failure names the thing that actually failed.
- Tighten the pagination cursor so the ordering holds across runs.

### 2023-05-21
- Trace the build step so the reported count matches the count actually performed.
- Validate the dependency version so a stale cache cannot outlive its source.

### 2024-02-11
- Guard the config loader so the two paths can no longer disagree.
- Refactor the request handler so the message is written once and read by everyone.

### 2024-02-12
- Trace the request handler so the same input no longer produces two different results.
- Pin the lint rule so the error survives the round trip instead of being flattened.
- Hoist the read path so the slow path is only taken when it is needed.

### 2024-05-04
- Guard the environment variable so the error survives the round trip instead of being flattened.

### 2024-05-07
- Document the state reset so the narrow case stops going through the wide path.
- Correct the cache key so the retry stops at the first success.

### 2024-07-22
- Refactor the date formatting so the retry stops at the first success.
- Extend the log line so a failure names the thing that actually failed.

### 2024-08-05
- Pin the environment variable so a failure names the thing that actually failed.
- Split the request handler so the reported count matches the count actually performed.

### 2024-10-18
- Harden the health endpoint so the same input no longer produces two different results.

### 2024-10-28
- Fix the dependency version so the narrow case stops going through the wide path.
- Hoist the retry ladder so the error survives the round trip instead of being flattened.

### 2025-02-07
- Instrument the health endpoint so the ordering holds across runs.

### 2025-02-22
- Instrument the dependency version so a truncated input is rejected rather than silently accepted.
- Rework the date formatting so the old behaviour stays reachable behind the same flag.

### 2025-08-17
- Split the log line so the narrow case stops going through the wide path.
- Fix the test fixture so the ordering holds across runs.

### 2025-09-13
- Hoist the retry ladder so the same input no longer produces two different results.
- Rewrite the timing guard so the old behaviour stays reachable behind the same flag.
- Hoist the error message so the reported count matches the count actually performed.
