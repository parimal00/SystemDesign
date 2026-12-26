# 13. Monitoring and Observability

## 13.1 Overview

Monitoring and observability help us understand the health, performance, and reliability of Shortly.

As the system scales, problems may arise from different components:

- Application servers.
- PHP-FPM workers.
- Redis.
- MySQL.
- Queue workers.
- External threat intelligence providers.

Without proper monitoring, identifying the root cause of performance degradation becomes difficult.

Shortly should use metrics, logs, and distributed tracing to identify bottlenecks, investigate failures, and maintain its performance targets.

## 13.2 The Three Pillars of Observability

### Metrics

Metrics provide numerical measurements of system performance over time.

Examples include:

- Request latency.
- Requests per second.
- Error rate.
- CPU and memory utilization.
- Database query latency.
- Redis hit ratio.
- Queue depth.
- Queue processing time.

Metrics help identify abnormal system behaviour and trigger alerts.

### Logs

Logs provide detailed records of application events.

Shortly should record important events such as:

- URL creation failures.
- Failed URL scans.
- External provider timeouts.
- Queue job failures.
- Database errors.
- Authentication and authorization failures.

Logs should include useful contextual information such as:

- Request ID.
- Job ID.
- URL ID.
- Provider name.
- Error category.
- Timestamp.

Sensitive information, credentials, authentication tokens, and unnecessary personal data should never be logged.

### Distributed Tracing

Distributed tracing helps identify where time is being spent across multiple services.

For example, a redirect request might involve:

1. Load balancer.
2. Laravel application.
3. Redis lookup.
4. MySQL query on cache miss.
5. HTTP redirect response.

A distributed trace allows us to inspect the duration of individual operations and identify which component contributes most to the total request latency.

## 13.3 Key Metrics to Monitor

### Application Metrics

| Metric | Purpose |
|---|---|
| Request rate | Measures incoming traffic. |
| Average latency | Tracks average request processing time. |
| P95/P99 latency | Identifies slow requests affecting users. |
| Error rate | Measures failed requests. |
| HTTP 5xx responses | Identifies server-side failures. |
| CPU utilization | Identifies CPU saturation. |
| Memory utilization | Detects excessive memory consumption. |

Average latency alone is insufficient because a small percentage of requests may be significantly slower than the average.

P95 and P99 latency provide better visibility into these slow requests.

### Database Metrics

MySQL should be monitored for:

- Query execution time.
- Slow query count.
- Active connections.
- Connection pool saturation.
- Lock waits.
- Deadlocks.
- Replication lag.
- CPU and memory utilization.

Slow queries may indicate missing indexes, inefficient queries, excessive data retrieval, or other database bottlenecks.

### Redis Metrics

Important Redis metrics include:

- Cache hit ratio.
- Cache miss ratio.
- Command latency.
- Memory utilization.
- Eviction count.
- Connection count.
- Error rate.

A sudden decrease in cache hit ratio can increase database traffic because more redirect requests require database lookups.

### Queue Metrics

Shortly uses background jobs for operations such as threat intelligence scanning and click analytics.

Important queue metrics include:

| Metric | Purpose |
|---|---|
| Queue depth | Number of jobs waiting for processing. |
| Oldest job age | Measures how long the oldest job has been waiting. |
| Job processing time | Measures how long workers take to process jobs. |
| Job throughput | Number of jobs processed per unit of time. |
| Failed jobs | Tracks jobs that failed processing. |
| Retry count | Identifies jobs repeatedly failing. |
| Active workers | Measures available processing capacity. |

Queue depth alone does not tell us whether the system is healthy.

For example, a queue may contain many jobs but still be healthy if workers are processing them faster than new jobs arrive.

The trend of queue depth and oldest job age is more useful for identifying growing backlogs.

### External Provider Metrics

Shortly depends on external threat intelligence providers.

We should monitor:

- API response latency.
- P95/P99 API latency.
- Timeout rate.
- HTTP 429 responses.
- HTTP 5xx responses.
- Provider availability.
- Current request rate.
- Concurrent requests.
- Provider-specific failure rates.

These metrics help distinguish internal application problems from external dependency failures.

## 13.4 Investigating Performance Degradation

Consider a production incident where redirect latency increases from approximately 100ms to 3 seconds.

The application still responds, and there are no obvious errors.

We should not immediately assume that MySQL is the bottleneck.

Instead, investigate the complete request path:

```text
Client
  |
Load Balancer
  |
Laravel Application
  |
Redis
  |
MySQL (cache miss)
  |
Redirect Response
```

Check the latency of each component.

For example:

| Component | Previous latency | Current latency |
|---|---:|---:|
| Redis | 2ms | 3ms |
| MySQL | 15ms | 18ms |
| Laravel processing | 20ms | 2500ms |

This indicates that the application processing time has increased significantly.

Distributed tracing can then identify which operation inside the Laravel application is responsible.

The key principle is to measure the complete request path before making assumptions about the bottleneck.

## 13.5 PHP-FPM Worker Saturation

PHP-FPM manages application request processing through a pool of workers.

Suppose Shortly runs 50 PHP-FPM workers, and all 50 are busy processing requests.

New requests must wait until a worker becomes available.

This can increase response latency even when the application has no obvious errors.

Important metrics include:

- Active workers.
- Idle workers.
- Maximum worker utilization.
- Requests waiting for workers.
- Request processing duration.
- Worker memory consumption.

### Why Increasing Workers Is Not Always the Solution

Suppose we increase PHP-FPM workers from 50 to 200.

This may increase concurrency, but it also increases resource consumption.

If the server has insufficient CPU or memory, additional workers can cause:

- CPU contention.
- Memory exhaustion.
- Increased context switching.
- Database connection pressure.
- Higher overall latency.

We should first investigate why workers remain occupied.

For example, synchronous external API calls can keep workers busy while waiting for responses.

Noncritical external operations should be moved to background jobs where possible.

Other improvements include:

- Configuring appropriate timeouts.
- Caching external responses.
- Using circuit breakers.
- Applying concurrency limits.
- Avoiding unnecessary synchronous operations.

## 13.6 Background Processing and Queue Backlogs

Shortly performs URL security scanning using external threat intelligence providers.

Calling these providers synchronously during redirects would introduce unnecessary latency.

Instead, scanning should happen asynchronously.

However, asynchronous processing introduces another challenge: queue backlogs.

A queue backlog occurs when jobs arrive faster than workers can process them.

The queue depth continuously increases when:

\[
\text{Arrival Rate} > \text{Processing Rate}
\]

For example:

- Incoming jobs: 1,000 per minute.
- Processed jobs: 700 per minute.
- Backlog growth: 300 jobs per minute.

Adding more workers may help, but only if the workers are the actual bottleneck.

### Investigating Queue Backlogs

When queue depth increases, investigate:

1. Average job processing time.
2. External API latency.
3. Database query latency.
4. Worker CPU and memory utilization.
5. Number of active workers.
6. Jobs processed per minute.
7. Provider rate limits.
8. Job retries and failures.

This helps identify whether the bottleneck is internal worker capacity or an external dependency.

## 13.7 Worker CPU Utilization and Horizontal Scaling

Suppose worker CPU utilization increases from 45% to 95%, while external API and database latency remain stable.

This suggests that CPU-intensive processing inside the workers may be responsible.

We should investigate:

- Expensive application functions.
- Inefficient algorithms.
- Repeated computations.
- Complex regular expressions.
- Excessive serialization and deserialization.
- Unnecessary object creation.

Profiling tools can identify which functions consume the most CPU time.

### Tuning Worker Concurrency

Increasing worker concurrency does not always increase throughput.

For example:

| Workers | CPU utilization | Average job duration |
|---:|---:|---:|
| 30 | 60% | 1 second |
| 100 | 95% | 3 seconds |

The higher concurrency causes resource contention.

We should identify the optimal concurrency level for the available CPU and memory resources.

### Horizontal Scaling

If worker code is already optimized and the machine is operating efficiently, additional worker machines can increase processing capacity.

Instead of running all workers on one machine, distribute them across multiple machines.

```text
                  Shared Queue
                       |
          +------------+------------+
          |            |            |
      Worker 1      Worker 2     Worker 3
      Machine       Machine      Machine
```

Each machine processes jobs independently while consuming from the shared queue.

Horizontal scaling increases available processing resources without forcing all workers to compete for the same CPU.

However, adding workers does not solve an external provider rate limit.

## 13.8 External API Rate Limiting

Threat intelligence providers usually impose request limits.

Suppose Provider A allows 100 requests per minute.

Its maximum theoretical capacity is:

\[
100 \times 60 \times 24 = 144,000
\]

requests per day.

If Shortly receives 1 million URLs requiring separate scans daily, one provider cannot handle the workload.

Adding workers will not increase the provider's quota.

### Multiple Providers

Shortly can integrate multiple independent threat intelligence providers.

For example:

| Provider | Rate limit |
|---|---:|
| Provider A | 100 requests/min |
| Provider B | 100 requests/min |
| Combined | 200 requests/min |

The system can route requests to healthy providers while respecting each provider's individual limits.

A global rate limiter should be shared across all worker machines.

Otherwise, each machine might independently consume the entire provider quota.

### Rate Limiting vs Concurrency Limiting

These are different controls.

**Rate limiting**

Controls how many requests can be sent within a time window.

Example: 100 requests per minute.

**Concurrency limiting**

Controls how many requests can be in progress simultaneously.

Example: No more than 10 requests at a time.

Both controls help protect external providers and prevent excessive resource consumption.

### Additional Optimization Strategies

Shortly can reduce unnecessary provider requests through:

- Deduplicating identical normalized URLs.
- Reusing recent scan results.
- Caching domain reputation separately from URL-specific results.
- Periodically rescanning URLs.
- Applying appropriate cache expiration policies.

A domain-level reputation result should not automatically be treated as proof that every URL path on that domain is safe.

## 13.9 Circuit Breaker Pattern

External providers can become unavailable or experience increased latency.

Repeatedly sending requests to an unhealthy provider wastes worker resources and increases processing delays.

The Circuit Breaker Pattern prevents repeated requests to an unhealthy dependency.

It has three states.

### CLOSED

The provider is considered healthy.

Requests are allowed normally.

### OPEN

The provider has exceeded its configured failure threshold.

Requests are rejected or routed to an alternative provider.

The circuit remains open for a configured recovery interval.

### HALF-OPEN

After the recovery interval expires, the circuit allows a limited number of test requests.

This helps determine whether the provider has recovered.

- If the test requests succeed according to the configured success threshold, the circuit transitions to CLOSED.
- If failures continue, the circuit transitions back to OPEN.

### Gradual Traffic Recovery

When a provider recovers, immediately sending all traffic back can overwhelm it.

Shortly should gradually increase traffic while monitoring provider latency and failure rates.

For example:

| Recovery stage | Traffic allocation |
|---|---:|
| Initial recovery | 10% |
| Further successful checks | 25% |
| Stable recovery | 50% |
| Fully recovered | 100% |

The exact thresholds should be configurable.

### Distributed Circuit Breaker State

Since Shortly runs multiple worker machines, circuit breaker state should be shared.

Redis can store:

- Provider state.
- Failure count.
- Recovery timestamp.
- Half-open test request count.
- Successful test request count.
- Failed test request count.

Half-open test slots must be reserved atomically to prevent multiple workers from exceeding the allowed number of test requests.

A Redis Lua script or another atomic coordination mechanism can enforce this limit.

## 13.10 Transactional Outbox and Idempotent Processing

Shortly needs to update URL scan status in MySQL and publish scan jobs to a message queue.

Performing these operations independently creates a dual-write problem.

For example:

1. MySQL commits the URL status as `scan_queued`.
2. The application crashes before publishing the job.
3. The URL is marked as queued, but no job exists in the queue.

### Transactional Outbox Pattern

The Outbox Pattern solves this by storing an event in the same database transaction as the business update.

For example:

```php
DB::transaction(function () use ($url) {
    $url->update([
        'scan_status' => 'scan_queued',
    ]);

    OutboxEvent::create([
        'event_type' => 'URL_SCAN_REQUESTED',
        'payload' => json_encode([
            'url_id' => $url->id,
        ]),
    ]);
});
```

Both changes commit together.

If the transaction fails, neither change is committed.

A separate publisher periodically reads unpublished outbox events and publishes them to the message queue.

After successful publication, it marks the event as published.

### Handling Publisher Failures

Suppose the publisher:

1. Successfully publishes an event to Redis.
2. Crashes before updating `published_at` in MySQL.

When it restarts, it sees the event as unpublished and publishes it again.

This can create duplicate messages.

The Outbox Pattern generally provides at-least-once delivery rather than exactly-once delivery.

### Idempotent Consumers

Queue workers must be idempotent.

Processing the same event multiple times should not cause duplicate business effects.

For example, an outbox event can have a unique event ID.

The worker can maintain a `processed_events` table with a unique constraint on `event_id`.

Processing the event and recording its completion should happen in the same database transaction.

This ensures that duplicate deliveries can be safely recognized and discarded.

The important distinction is:

- The Outbox Pattern helps ensure events are eventually published.
- Idempotent consumers make duplicate deliveries safe.

## 13.11 Queue Recovery and Job Reliability

Background jobs can fail because of:

- External provider timeouts.
- Temporary network failures.
- Database unavailability.
- Provider rate limits.
- Unexpected application errors.

Shortly should implement:

- Configurable retry policies.
- Exponential backoff.
- Maximum retry attempts.
- Dead-letter or failed-job handling.
- Monitoring for repeatedly failing jobs.
- Idempotent job processing.

Transient failures should be retried.

Permanent failures should not be retried indefinitely.

For example, an HTTP 429 response should respect the provider's retry instructions where available.

## 13.12 Alerting

Monitoring is useful only when abnormal behaviour leads to timely investigation.

Shortly should configure alerts for important production conditions.

Examples:

| Alert | Condition |
|---|---|
| High redirect latency | P95 exceeds the configured target. |
| High error rate | HTTP 5xx rate increases significantly. |
| Database saturation | Connection utilization approaches capacity. |
| Redis degradation | Cache latency or error rate increases. |
| Queue backlog | Queue depth or oldest job age grows continuously. |
| Worker saturation | CPU utilization remains consistently high. |
| Provider failure | External provider timeout or failure rate increases. |
| Replication lag | Replica lag exceeds the acceptable threshold. |

Alerts should be based on meaningful thresholds and sustained conditions rather than every temporary fluctuation.

## 13.13 Summary

Monitoring and observability allow Shortly to identify performance bottlenecks, investigate failures, and maintain reliable operation as traffic grows.

The key principles include:

- Monitor application, database, cache, queue, and provider metrics.
- Use logs for detailed event investigation.
- Use distributed tracing to identify latency across request paths.
- Monitor PHP-FPM worker saturation.
- Investigate CPU and memory utilization before increasing concurrency.
- Scale background workers horizontally when processing capacity is the bottleneck.
- Use global rate limiting and concurrency limits for external providers.
- Apply circuit breakers to prevent repeated requests to unhealthy dependencies.
- Use the Transactional Outbox Pattern to reliably publish events.
- Make queue consumers idempotent to handle duplicate delivery.
- Monitor queue depth, processing time, throughput, and oldest job age.
- Configure alerts for sustained production degradation.

The goal is not simply to collect metrics. It is to make the system observable enough that engineers can identify the root cause of an incident and take the appropriate corrective action.