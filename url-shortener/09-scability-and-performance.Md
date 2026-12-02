# 9. Scalability and Performance

## 9.1 Understanding Scalability Requirements

Our URL shortener should be designed to handle increasing traffic as the number of users and redirects grows.

Initially, the system may handle a relatively small number of requests. However, as the application grows, we need to ensure that our infrastructure can scale without significantly affecting response times or availability.

Our assumed workload:

- 100 million redirects per day.
- Millions of stored URLs.
- Hundreds of millions of click events over time.
- Thousands of concurrent users.
- Read-heavy traffic, since URL redirection happens much more frequently than URL creation or updates.

Our architecture should support horizontal scaling, caching, asynchronous processing, and database optimization.

## 9.2 Understanding Traffic Volume

Before deciding how to scale our infrastructure, we need to estimate the expected traffic.

Assuming 100 million redirects per day:

```text
RPS = Total Requests / Seconds Per Day

RPS = 100,000,000 / 86,400

RPS ≈ 1,157
```

This means our system handles approximately 1,157 redirects per second on average.

However, traffic is not evenly distributed throughout the day. Popular links may generate sudden traffic spikes.

For capacity planning, we can assume a peak traffic level five times higher than the average:

```text
Peak RPS = Average RPS × 5

Peak RPS = 1,157 × 5

Peak RPS ≈ 5,785
```

This is an initial planning assumption, not a guaranteed peak traffic prediction.

We should monitor actual traffic patterns and adjust infrastructure capacity accordingly.

## 9.3 Horizontal vs Vertical Scaling

There are two primary approaches to scaling infrastructure.

### Vertical Scaling (Scale Up)

Vertical scaling means increasing the resources of an existing server.

For example:
- Increasing CPU cores.
- Increasing RAM.
- Using faster storage.
- Improving network capacity.

If our MySQL primary becomes CPU-bound, we could upgrade it from 4 CPU cores to 8 or 16 CPU cores.

Advantages:
- Relatively simple to implement.
- No need to introduce additional application instances.
- Can improve performance without significantly changing the architecture.

Disadvantages:
- Hardware upgrades have practical limits.
- More powerful machines become increasingly expensive.
- A single server can remain a single point of failure.

### Horizontal Scaling (Scale Out)

Horizontal scaling means adding more servers to distribute the workload.

For example, instead of running one Laravel application server, we could run multiple application servers behind a load balancer.

```text
                 Load Balancer
                       |
          +------------+------------+
          |            |            |
      Laravel 1    Laravel 2    Laravel 3
          |            |            |
          +------------+------------+
                       |
                 Shared Services
```

Advantages:
- Distributes traffic across multiple servers.
- Allows infrastructure to grow incrementally.
- Improves availability when configured with redundancy.
- Provides more flexibility for handling traffic spikes.

Disadvantages:
- Introduces additional infrastructure complexity.
- Requires shared storage and centralized session management.
- Requires proper load balancing and health checks.

For our URL shortener, we will primarily use horizontal scaling for Laravel application servers.

## 9.4 Scaling Laravel Application Servers

As traffic increases, a single Laravel application server may become insufficient.

We can deploy multiple Laravel instances behind a load balancer.

The load balancer distributes incoming requests across available application servers.

For example:

```text
                  Load Balancer
                        |
          +-------------+-------------+
          |             |             |
      Laravel 1     Laravel 2     Laravel 3
          |             |             |
       PHP-FPM       PHP-FPM       PHP-FPM
```

Each application server processes requests independently.

### Shared Application State

When running multiple application servers, we should avoid storing important application state locally.

Otherwise, requests routed to different servers may not have access to the same data.

We can solve this using centralized services.

**User Sessions**

Instead of storing sessions locally, we can use Redis as a centralized session store.

All Laravel application servers access the same session data.

**Uploaded Files**

Instead of storing uploaded files on individual application servers, we can use shared object storage such as Amazon S3.

All application servers can access the same uploaded files.

This allows application servers to remain stateless and makes horizontal scaling easier.

### PHP-FPM Worker Capacity

Laravel applications commonly run through PHP-FPM workers behind Nginx.

Each PHP-FPM worker processes requests.

If all workers are busy, additional requests may wait until a worker becomes available.

Important configuration and monitoring considerations include:

- `pm.max_children`
- `pm.start_servers`
- `pm.min_spare_servers`
- `pm.max_spare_servers`
- Worker utilization
- Request execution time

We should tune PHP-FPM based on available memory, CPU resources, and actual request workload.

Adding more application servers can increase total request-processing capacity.

For example:

```text
4 Laravel Servers × 2,000 RPS

Total Theoretical Capacity = 8,000 RPS
```

These values are illustrative and should be validated through load testing.

If incoming traffic exceeds available capacity, requests may experience increased latency, wait in connection or worker queues, or eventually time out.

We should use autoscaling, load shedding, and appropriate timeouts to handle this situation.

## 9.5 Redis Scaling and Caching Strategies

Redis plays an important role in reducing database load.

Our URL redirection flow uses cache-aside:

1. Laravel extracts the short code.
2. Laravel checks Redis for the original URL.
3. If the cache contains the URL, Laravel returns the redirect.
4. If the cache misses, Laravel queries MySQL.
5. Laravel caches the result for subsequent requests.

This allows frequently accessed URLs to be served directly from Redis.

### Cache Hit Ratio

We should monitor the cache hit ratio.

```text
Cache Hit Ratio = Cache Hits / Total Cache Requests × 100
```

A higher cache hit ratio generally means fewer requests reach MySQL.

However, a high hit ratio does not automatically guarantee good performance. Redis latency, network throughput, and connection capacity must also be monitored.

### Cache Stampede

A cache stampede occurs when a frequently accessed cache entry expires and many requests simultaneously attempt to retrieve the same data from the database.

For example, if a popular URL receives thousands of requests per second and its cache entry expires, many requests may experience cache misses simultaneously.

This can overload MySQL.

We can prevent this using cache locking or request coalescing.

The general approach:

1. A request experiences a cache miss.
2. It attempts to acquire a distributed lock.
3. The request that acquires the lock queries MySQL.
4. Other requests wait briefly or use a safe fallback.
5. The first request populates Redis and releases the lock.
6. Waiting requests retry the cache lookup.

Laravel provides atomic cache locks that can be backed by Redis.

### Additional Caching Strategies

- **TTL Jitter:** Add random variation to cache expiration times to avoid many entries expiring simultaneously.
- **Cache Warming:** Preload frequently accessed URLs into Redis.
- **Stale-While-Revalidate:** Serve an existing slightly stale value while refreshing it in the background, where stale data is safe to serve.
- **Redis Monitoring:** Monitor memory usage, CPU utilization, network throughput, connections, and latency.

Redis itself can become a bottleneck, so we should scale and monitor it independently.

## 9.6 Database Read Scaling

Our URL shortener is a read-heavy system.

Redirect requests and analytics queries generate significantly more reads than URL creation and update operations.

To distribute read traffic, we can use MySQL primary-replica replication.

### Database Architecture

We will initially use:

- One MySQL primary database.
- Two MySQL read replicas.

The primary handles write operations, while read replicas handle ordinary read operations.

```text
              Laravel Application
                       |
             +---------+---------+
             |                   |
         Write Queries       Read Queries
             |                   |
        MySQL Primary       Read Replica 1
             |              Read Replica 2
             |
       Replication
             |
       Read Replicas
```

### Write Operations

The following operations are handled by the primary database:

- Creating URLs.
- Updating URLs.
- Deactivating URLs.
- Updating URL expiration settings.
- Inserting analytics events.

### Read Operations

Read replicas can handle:

- URL lookups on ordinary cache misses.
- Retrieving a user's URL list.
- Analytics dashboard queries.
- Other non-critical read operations.

Most URL redirects should be served directly from Redis rather than MySQL.

### Vertical Scaling of the Primary

Read replicas distribute read traffic, but they do not distribute writes.

All writes still go to the primary.

If write traffic becomes too high, we can initially improve the primary through vertical scaling by increasing CPU, RAM, and storage performance.

If a single primary eventually becomes insufficient, we can consider more advanced approaches such as database sharding.

## 9.7 Database Indexing, Partitioning and Connection Management

### Database Indexing

Indexes help MySQL locate records without scanning the entire table.

For example, our `urls` table has a unique index on `short_code`.

```sql
SELECT *
FROM urls
WHERE short_code = 'abc123';
```

The index allows MySQL to efficiently locate the corresponding URL.

For analytics queries, we have a composite index:

```sql
INDEX (url_id, clicked_at)
```

This supports queries that retrieve click events for a particular URL within a time range.

Indexes improve read performance, but they also introduce overhead during INSERT, UPDATE, and DELETE operations.

We should create indexes based on actual query patterns rather than indexing every column.

### Database Partitioning

As our `url_clicks` table grows, managing historical analytics data becomes increasingly expensive.

Partitioning allows us to divide a large logical table into smaller physical partitions.

For example, we could partition click events by month using `clicked_at`.

```text
url_clicks
    |
    +-- p2026_10
    +-- p2026_11
    +-- p2026_12
    +-- p2027_01
```

Benefits:

- Partition pruning can improve queries that filter by the partition key.
- Historical data can be managed more easily.
- Retention becomes simpler.
- Old partitions can be dropped instead of deleting millions of individual rows.

For example:

```sql
ALTER TABLE url_clicks
DROP PARTITION p2026_10;
```

This is generally much faster than deleting a large number of individual rows.

Partitioning is not automatically necessary just because a table contains millions of rows. We should evaluate table size, query patterns, retention requirements, and operational complexity first.

**Important MySQL consideration:** When using partitioning, every unique key must include the partitioning column. This affects how we enforce event uniqueness when partitioning analytics data by time.

### Database Connection Management

As we add more Laravel application servers and queue workers, the number of database connections can grow significantly.

For example:

```text
5 Laravel Servers × 50 Connections = 250 Connections

10 Queue Workers × 10 Connections = 100 Connections

Total = 350 Potential Connections
```

If MySQL has a connection limit below this number, new connections may be rejected.

We should:

- Configure appropriate connection limits.
- Avoid unnecessarily long-lived connections.
- Monitor active and idle connections.
- Tune Laravel worker and PHP-FPM concurrency.
- Consider connection pooling or a database proxy when appropriate.

Connection pooling can reduce connection overhead and help manage database connection limits.

## 9.8 Queue and Worker Scaling

Our URL shortener uses asynchronous processing for click analytics.

We do not want redirect requests to wait for analytics database writes.

Instead, Laravel publishes click events to a queue, and background workers process them.

### Asynchronous Processing Flow

1. A user requests a shortened URL.
2. Laravel retrieves the original URL from Redis.
3. Laravel publishes a click event to the queue.
4. Laravel immediately returns the HTTP redirect response.
5. Background workers consume click events.
6. Workers batch events and insert them into MySQL.

### Batch Inserts

Instead of inserting every click event individually, workers can collect events and insert them in batches.

For example:

```text
10,000 Click Events

Without Batching:
10,000 Individual Insert Operations

With Batching:
10 Bulk Insert Operations
(1,000 Rows Per Batch)
```

This reduces database operation overhead.

The actual batch size should be determined through performance testing.

### Horizontal Worker Scaling

If incoming queue traffic exceeds worker processing capacity, the queue backlog grows.

We can add more workers to increase processing capacity.

For example:

```text
Incoming Events = 10,000/sec

Worker 1 = 5,000/sec
Worker 2 = 5,000/sec

Total Processing Capacity = 10,000/sec
```

These numbers are illustrative.

Laravel Horizon can help manage and monitor Redis-backed queue workers.

We should monitor:

- Queue depth.
- Oldest job age.
- Job processing throughput.
- Failed jobs.
- Worker utilization.
- Database write capacity.

### Avoiding Database Overload

Adding more workers does not always improve performance.

If MySQL is already CPU-bound, adding more workers can increase concurrent database writes and make the bottleneck worse.

We should optimize batch inserts, reduce unnecessary indexes, and improve database capacity before increasing worker concurrency further.

For analytics events, we should also use at-least-once delivery with idempotent processing to prevent duplicate records during retries.

## 9.9 Handling Traffic Spikes

Traffic is not always predictable.

A popular shortened URL may suddenly receive significantly more traffic than usual.

We need to protect our infrastructure during these spikes.

### Horizontal Autoscaling

We can configure application servers to scale automatically based on demand.

For example:

| Traffic | Laravel Servers |
|---|---:|
| 1,000 RPS | 2 |
| 5,000 RPS | 4 |
| 10,000 RPS | 6 |
| 20,000 RPS | 12 |

These are illustrative capacity assumptions.

Autoscaling can use metrics such as:

- CPU utilization.
- Memory utilization.
- Request latency.
- Active requests.
- PHP-FPM worker utilization.

### Rate Limiting

Rate limiting controls how many requests a client can make within a specified time window.

For example, we may allow a client to make 100 requests per minute.

After reaching the limit, additional requests receive:

```http
HTTP/1.1 429 Too Many Requests
```

Laravel's rate limiter can use Redis as a centralized backend.

Rate limiting helps control abusive or excessive traffic. We should avoid blindly limiting legitimate visitors to a popular URL.

### Load Shedding and Graceful Degradation

Load shedding means temporarily rejecting lower-priority operations when the system is overloaded.

For our URL shortener, we can prioritize operations based on business importance.

| Operation | Priority | Strategy |
|---|---|---|
| URL Redirection | Critical | Preserve capacity |
| URL Creation | Normal | Apply stricter limits or temporarily reject |
| Analytics Dashboard | Low | Restrict expensive queries |
| Detailed Analytics Reports | Low | Temporarily disable if necessary |

This allows the core functionality of our service to remain available even when some non-critical functionality is degraded.

### Caching Popular URLs

Our Redis caching layer already protects MySQL from repeated lookups.

We can improve it through:

- Cache warming.
- Appropriate TTLs.
- Cache stampede protection.
- CDN caching where redirect behavior and invalidation requirements permit it.

### Queue Buffering

Click analytics events are published to a queue instead of being written directly to MySQL during the redirect request.

During traffic spikes, the queue can absorb temporary bursts.

Workers process events at a rate the database can sustain.

However, if incoming events continuously exceed processing capacity, the queue will keep growing. We need monitoring and sufficient worker and database capacity.

## 9.10 Performance Optimization and Bottleneck Analysis

Before adding more infrastructure, we should identify the actual bottleneck.

Adding more servers does not necessarily improve performance if the underlying problem is an inefficient database query or another shared dependency.

### Monitoring Important Metrics

| Component | Metrics |
|---|---|
| Laravel | Request latency, RPS, error rate |
| PHP-FPM | Active workers, max children reached |
| Redis | CPU, memory, cache hit ratio, latency |
| MySQL | CPU, slow queries, connections, locks |
| Queue | Queue depth, processing rate, failed jobs |
| Infrastructure | CPU, RAM, network, disk I/O |

### Identifying Slow Queries

Suppose a redirect request takes 800 ms because a database query is inefficient.

We should investigate the query before adding more Laravel application servers.

We can use:

```sql
EXPLAIN ANALYZE
SELECT *
FROM urls
WHERE short_code = 'abc123'
  AND is_active = TRUE;
```

This helps us understand:

- Whether indexes are being used.
- How many rows are examined.
- Whether MySQL performs a table scan.
- How much time is spent executing different parts of the query.

We should also inspect the slow query log.

### Performance Optimization Strategies

- Add indexes for frequently queried columns.
- Avoid N+1 queries.
- Avoid unnecessary joins.
- Retrieve only required columns when possible.
- Cache frequently accessed data.
- Use asynchronous processing for non-critical operations.
- Batch database writes.
- Optimize expensive SQL queries.
- Profile application code before optimizing blindly.

### Final Scalability Strategy

For our URL shortener, our scalability approach will be:

1. Use multiple Laravel application servers behind a load balancer.
2. Store sessions centrally in Redis.
3. Store uploaded files in shared object storage such as AWS S3.
4. Use Redis caching to reduce database reads.
5. Use one MySQL primary and multiple read replicas.
6. Use indexes and partitioning where query patterns and retention requirements justify them.
7. Use queues and batch inserts for click analytics.
8. Scale queue workers according to backlog and database capacity.
9. Use autoscaling, rate limiting, and graceful degradation during traffic spikes.
10. Monitor system metrics and optimize actual bottlenecks before introducing additional infrastructure.

The goal is to scale each component independently while maintaining low redirect latency, reliable analytics processing, and acceptable system availability.