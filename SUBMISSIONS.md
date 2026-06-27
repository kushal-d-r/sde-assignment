1. Overview
# SDE Assignment Submission

## Overview

I focused on improving the post-call processing pipeline by reducing latency,
improving retry reliability, and increasing operational visibility while
keeping the existing architecture intact.
2. Changes Made
## Changes Implemented

### 1. Recording Polling
- Replaced fixed 45-second wait with polling every 5 seconds.
- Reduced average recording wait time.
- Preserved existing timeout behaviour.

### 2. Parallel Processing
- Recording upload and transcript analysis now execute concurrently.
- Reduced overall processing latency.

### 3. Retry Queue
- Added exponential backoff.
- Prevents retry storms during failures.

### 4. Metrics
- Added Redis-based processing counters.
- Added token usage aggregation.
- Improved observability.
3. Assumptions
## Assumptions

- Exotel API allows safe polling.
- Recording upload is independent of transcript analysis.
- Redis remains available for metrics.
- Existing downstream services are unchanged.
4. Trade-offs
## Trade-offs

- Polling increases API requests slightly but significantly reduces latency.
- Parallel execution increases concurrency but reduces overall wall-clock time.
- Exponential backoff increases recovery time for repeated failures but protects external systems.
5. Future Improvements
## Future Improvements

- Customer-level token budgets.
- Durable message queue.
- Dead-letter queue.
- Dashboard for metrics.
- Dynamic worker scaling.
6. Testing
## Testing

- Project compiles successfully.
- Existing tests were executed.
- Changes were validated through incremental commits.