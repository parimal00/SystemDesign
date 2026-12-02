# 8. Core Request Flows

## 8.1 URL Creation Flow

When a user submits a long URL, the system validates the request, generates a unique short code, stores the URL mapping, and returns the shortened URL.

#### Processing Steps

1. The user submits the original URL through the application.
2. The load balancer forwards the request to an available Laravel application server.
3. Laravel validates the URL and checks whether the user requested a custom short code.
4. For automatically generated codes, Laravel inserts the URL record into MySQL and retrieves its generated URL ID.
5. The URL ID is converted into a Base62 short code.
6. Laravel updates the URL record with the generated short code.
7. For custom codes, Laravel attempts to insert the requested code directly. The unique database constraint prevents duplicate codes.
8. Laravel optionally caches the short-code-to-original-URL mapping in Redis.
9. The application returns the shortened URL to the user.

#### Important Considerations

- Short-code uniqueness is enforced at the database level.
- Automatically generated codes are derived from unique URL IDs.
- Custom code collisions are handled by returning an appropriate validation error.
- URL creation and short-code assignment should be handled transactionally.
- Redis caching is optional during creation; a cache miss can be handled during the first redirect.

## 8.2 URL Redirection Flow

When a user accesses a shortened URL, the system retrieves the corresponding original URL and redirects the user to the destination.

Since URL redirection is the primary operation of a URL shortener, this flow is optimized for low latency and high throughput.

### Processing Steps

1. The user requests a shortened URL, for example:

   `https://short.ly/aB91x`

2. The load balancer forwards the request to an available Laravel application server.

3. Laravel extracts the short code (`aB91x`) from the request URL.

4. Laravel checks Redis for the corresponding short-code-to-original-URL mapping.

5. **Cache Hit:** If Redis contains the mapping, Laravel retrieves the original URL without querying MySQL.

6. **Cache Miss:** If Redis does not contain the mapping, Laravel queries MySQL to retrieve the URL record using the `short_code`.

   ```sql
   SELECT id, original_url, is_active, expires_at
   FROM urls
   WHERE short_code = 'aB91x'
   LIMIT 1;
   ```

   Since URL mappings are read-heavy, this query can be directed to a MySQL read replica.

7. Laravel validates the URL record:
   - The URL must exist.
   - `is_active` must be `true`.
   - `expires_at` must be `NULL` or greater than the current timestamp.

   These conditions can be included directly in the SQL query:

   ```sql
   SELECT id, original_url
   FROM urls
   WHERE short_code = 'aB91x'
     AND is_active = TRUE
     AND (expires_at IS NULL OR expires_at > NOW())
   LIMIT 1;
   ```

   If no valid record is found, the application returns an appropriate response, such as `404 Not Found` or `410 Gone`, depending on the reason.

8. If a valid mapping is retrieved from MySQL, Laravel stores the short-code-to-original-URL mapping in Redis with a configured TTL.

9. Laravel publishes a click event to the message queue. The event contains the URL ID and click timestamp.

10. The application returns an HTTP redirect response containing the original URL in the `Location` header.

### Cache Strategy

Redis uses a cache-aside strategy to reduce repeated database queries.

The cache key follows this format:

```text
url:{short_code}
```

The cached value contains the corresponding original URL and any additional metadata required by the redirect flow.

Example:

```text
Key: url:aB91x
Value: {
    "id": 123,
    "original_url": "https://example.com/article",
    "is_active": true,
    "expires_at": null
}
```

When a requested mapping is not available in Redis, Laravel retrieves it from MySQL and populates the cache.

Frequently accessed URLs are therefore served directly from Redis, reducing database load and redirect latency.

### Read Replica Consideration

URL redirection is a read-heavy operation, so MySQL read replicas can handle cache-miss queries.

However, replication lag introduces a consistency concern.

For example:

1. A user creates a shortened URL.
2. Laravel successfully writes the URL record to the MySQL primary.
3. The user immediately accesses the shortened URL.
4. Redis does not contain the mapping yet.
5. The read replica has not received the latest write.
6. The query returns no matching record.

This could incorrectly return a `404 Not Found` response even though the URL exists on the primary database.

To address this, the application can use the following strategies:

- Route cache-miss queries to the primary database when read-after-write consistency is required.
- Populate Redis immediately after successful URL creation.
- Use the primary database as a fallback when a replica returns no matching record and the request requires stronger consistency.

The application should balance read scalability with consistency requirements.

### Click Analytics Processing

Click analytics must not introduce significant latency into the redirect response.

Instead of inserting a click record directly into MySQL during the redirect request, Laravel publishes a click event to the message queue.

An example event payload:

```json
{
    "url_id": 123,
    "clicked_at": "2026-11-24T10:30:00Z"
}
```

Queue workers consume these events and persist them into analytics storage asynchronously.

This keeps analytics processing outside the main redirect database workload.

### HTTP Redirect Response

After resolving the original URL, Laravel returns an HTTP redirect response.

The response contains:

```http
HTTP/1.1 302 Found
Location: https://example.com/article
```

A `302 Found` redirect is used initially because it avoids permanent redirect caching by browsers and intermediate caches.

This provides flexibility when the destination URL changes.

A `301 Moved Permanently` redirect can be considered for cases where permanent caching is desirable, but it makes subsequent destination updates less predictable because browsers and intermediaries may cache the redirect.

### Important Considerations

- Redis handles frequently accessed URL mappings to reduce database load.
- MySQL remains the persistent source of truth.
- Read replicas handle eligible cache-miss queries.
- Replication lag must be considered for recently created or updated URLs.
- Expiration and active status are validated before redirecting.
- Negative caching can be considered for nonexistent short codes to reduce repeated database lookups.
- Negative cache entries should have a short TTL to avoid temporarily hiding newly created URLs.
- Click analytics are processed asynchronously through a message queue.
- Queue publishing and Redis failures should not unnecessarily prevent valid URL redirections.
- Cache entries must be invalidated or updated when the destination URL changes or the shortened URL is deactivated.

## 8.3 Click Analytics Flow

The system records click events whenever a shortened URL is accessed.

Since the URL shortener is expected to handle approximately 100 million redirects per day, click analytics must be processed asynchronously to avoid increasing redirect latency or overwhelming the primary database.

Instead of inserting click records directly into MySQL during the redirect request, Laravel publishes click events to a message queue. Background workers consume these events and persist them into analytics storage.

### Processing Steps

1. A user accesses a shortened URL.

2. Laravel resolves the short code through Redis or MySQL and retrieves the corresponding URL record.

3. After successfully resolving the URL, Laravel creates a click event containing the URL ID and click timestamp.

4. Laravel publishes the click event to the message queue without waiting for analytics database processing to complete.

5. The redirect response is returned to the user independently of analytics processing.

6. Queue workers continuously consume click events from the message queue.

7. Workers accumulate events into batches instead of inserting each event individually.

8. Once a batch reaches a configured size or a maximum waiting time, the worker inserts the events into analytics storage using a bulk insert operation.

9. After successful persistence, the worker acknowledges the processed messages.

10. If processing fails, the queue retries the messages according to the configured retry policy. Events that repeatedly fail can eventually be moved to a dead-letter queue for investigation.

### Example Click Event

Each click event initially contains the following information:

```json
{
    "url_id": 123,
    "clicked_at": "2026-11-24T10:30:00Z"
}
```

The `url_id` identifies the shortened URL, while `clicked_at` records when the redirect occurred.

Additional information, such as country, device type, browser, and referrer, can be introduced later if more detailed analytics are required.

### Message Queue

The message queue acts as an intermediary between Laravel application servers and analytics workers.

Its responsibilities include:

- Buffering click events during traffic spikes.
- Decoupling redirect requests from analytics database operations.
- Distributing events across multiple workers.
- Retaining unprocessed events until they are successfully consumed or reach their retry limit.

A durable message queue should be used so that events are not lost simply because an application server or worker becomes unavailable.

### Batch Insertion

Inserting every click event individually would generate approximately 100 million database insert operations per day.

To reduce database overhead, workers accumulate multiple events and insert them together.

For example, instead of executing 1,000 individual insert statements, a worker can execute one bulk insert containing 1,000 records.

Example:

```sql
INSERT INTO url_clicks (url_id, clicked_at, created_at)
VALUES
    (123, '2026-11-24 10:30:00', NOW()),
    (124, '2026-11-24 10:30:01', NOW()),
    (125, '2026-11-24 10:30:02', NOW());
```

The batch size and maximum waiting time should be configurable based on queue throughput, database capacity, and acceptable analytics delay.

### Queue Reliability and Duplicate Events

Message queues generally provide at-least-once delivery when configured with appropriate acknowledgments and retries.

This means an event might be delivered more than once.

For example:

1. A worker consumes a batch of click events.
2. The worker successfully inserts the records into the database.
3. The worker crashes before acknowledging the messages.
4. The queue delivers those events again.
5. Another worker processes and inserts the same events.

This can result in duplicate analytics records.

To prevent this, each click event should have a unique event identifier generated when the event is created.

The analytics table can enforce uniqueness on this identifier:

```sql
ALTER TABLE url_clicks
ADD COLUMN event_id CHAR(36) NOT NULL,
ADD UNIQUE INDEX unique_event_id (event_id);
```

When inserting a batch, duplicate event IDs should be handled using an appropriate database conflict-handling strategy.

This makes event persistence idempotent, ensuring that processing the same event multiple times does not create multiple click records.

### Analytics Storage Considerations

At the expected traffic level, the initial `url_clicks` table would grow rapidly.

Assuming 100 million redirects per day:

- 100 million click records per day.
- 3 billion click records over 30 days.
- Approximately 36.5 billion click records per year.

Storing all events indefinitely in a single MySQL table would create significant storage, indexing, and maintenance overhead.

The production analytics architecture should therefore consider:

- Time-based table partitioning.
- Retention policies for raw click events.
- Batch insertion to reduce database overhead.
- Aggregated analytics tables for reporting.
- Dedicated analytics storage systems when MySQL is no longer sufficient.

The initial MySQL implementation provides a straightforward starting point, while the analytics storage layer can evolve independently as traffic increases.

### Important Considerations

- Click events are published asynchronously to keep redirect latency low.
- The message queue buffers events during traffic spikes.
- Queue workers process events independently of Laravel application servers.
- Batch insertion reduces database write overhead.
- At-least-once delivery requires idempotent event processing.
- Failed events should be retried with a configured retry policy.
- Repeatedly failing events should be moved to a dead-letter queue.
- Queue depth and processing latency should be monitored.
- Raw click event retention and aggregation strategies should be considered as data volume increases.
- Analytics processing should not become a dependency for successful URL redirection.

## 8.4 URL Update and Deactivation Flow

### 1. Expected Behavior

Users should be able to update the destination URL or deactivate an existing shortened URL.

For example, suppose a user has created:

```text
https://short.ly/abc123
    ↓
https://example.com/old-page
```

They can update the destination to:

```text
https://short.ly/abc123
    ↓
https://example.com/new-page
```

Alternatively, they can deactivate the shortened URL so that future redirect requests no longer work.

The system must ensure:

- Only the URL owner can update or deactivate it.
- Database updates are performed safely.
- Redis does not continue serving stale cached data.
- Redirect requests respect the updated URL state.

### 2. High-Level Flow

1. Client sends an update or deactivation request.
2. Load balancer forwards the request to a Laravel application server.
3. Laravel authenticates the user and verifies URL ownership.
4. Laravel updates the URL record in the MySQL primary database.
5. An invalidation event is recorded in the same database transaction.
6. After the transaction commits, a background worker processes the invalidation event.
7. The worker deletes the corresponding Redis cache entry.
8. The next redirect request fetches the updated URL information from MySQL and caches it in Redis.

### 3. Database Operations

**Updating the destination:**

```sql
UPDATE urls
SET original_url = 'https://example.com/new-page'
WHERE id = 10
AND user_id = 5;
```

**Deactivating the URL:**

```sql
UPDATE urls
SET is_active = FALSE
WHERE id = 10
AND user_id = 5;
```

We include `user_id` in the conditions to enforce ownership at the database query level as well.

### 4. Redis Cache Invalidation

Suppose Redis currently contains:

```text
Key: url:abc123

Value:
{
    "original_url": "https://example.com/old-page",
    "is_active": true
}
```

After the database update, we need to invalidate the corresponding cache entry.

```php
Redis::del("url:{$url->short_code}");
```

The next redirect request will experience a cache miss, fetch the latest record from MySQL, and populate Redis with the updated information.

**Important:** Cache invalidation must happen after the database transaction commits.

Otherwise, another request could fetch the old database value and repopulate Redis before the update transaction commits.

### 5. Handling Cache Invalidation Failures

Simply invalidating Redis after the database transaction commits introduces a potential reliability issue.

Consider this sequence:

1. MySQL transaction commits successfully.
2. Laravel application crashes.
3. Redis invalidation never happens.

Redis may continue serving the old destination.

To make invalidation more reliable, we can introduce the **Transactional Outbox Pattern**.

#### How it works

Instead of relying entirely on the application to invalidate Redis after committing, we store an invalidation event in an outbox table within the same MySQL transaction.

```text
MySQL Transaction
    |
    |-- UPDATE urls
    |
    |-- INSERT INTO outbox_events
    |
    COMMIT
```

A background worker processes the outbox event:

```text
Outbox Worker
    |
    |-- Read pending event
    |
    |-- Delete Redis cache key
    |
    |-- Mark event as processed
```

Because the URL update and outbox event are committed together, the invalidation event won't be lost if the application crashes immediately after the transaction commits.

The worker should retry failed invalidations. Processing must also be idempotent so that retrying an event is safe.

### 6. Handling Concurrent Requests

There can still be a short period between the database transaction committing and the background worker invalidating Redis.

During this period, a redirect request might retrieve the old destination from Redis.

For our initial architecture, we'll accept this small eventual-consistency window.

If stricter consistency becomes necessary, we can explore cache versioning or stronger coordination between updates and redirect requests.

### 7. Design Decisions

| Decision | Reason |
|---|---|
| Update MySQL primary | Ensures writes go to the authoritative database |
| Verify URL ownership | Prevents unauthorized modifications |
| Invalidate Redis after commit | Prevents cache invalidation before successful database updates |
| Transactional Outbox | Ensures cache invalidation events are reliably recorded |
| Background worker | Keeps cache invalidation processing outside the main request flow |
| Idempotent event processing | Makes retries safe |
| Eventual consistency initially | Avoids unnecessary complexity in the initial architecture |

**Final takeaway:** MySQL remains the source of truth, while Redis serves cached URL information. We use cache invalidation to keep Redis reasonably synchronized with database changes, and the Transactional Outbox Pattern provides a reliable mechanism for processing invalidation events.

## 8.5 URL Expiration Flow

### 1. Expected Behavior

Users should be able to create shortened URLs with an optional expiration date and time.

For example:

```text
https://short.ly/abc123
    ↓
https://example.com/special-offer
```

Expiration time:

```text
2026-12-01 23:59:59 UTC
```

Before expiration, the shortened URL works normally. After expiration, redirect requests should no longer redirect users to the original destination.

We already have the following column in our `urls` table:

```sql
expires_at TIMESTAMP NULL
```

- `NULL` means the URL never expires.
- A timestamp means the URL expires at that date and time.

### 2. Redis Cache Expiration

We can use Redis TTL (Time To Live) to automatically remove cached URLs when they expire.

When caching a URL, we calculate its remaining lifetime and use that value as the Redis TTL.

For example, if a URL expires in 2 hours, we set its Redis TTL to 2 hours.

```php
$ttl = now()->diffInSeconds($url->expires_at, false);

if ($ttl > 0) {
    Redis::setex(
        "url:{$url->short_code}",
        $ttl,
        json_encode($url)
    );
}
```

For URLs without an expiration date, we use our normal cache TTL.

This ensures that Redis does not keep an expired URL cached beyond its expiration time.

### 3. Redirect Flow After Cache Expiration

Once Redis automatically removes the expired cache entry, the next redirect request results in a cache miss.

The redirect service queries MySQL and checks whether the URL is still active and has not expired.

```sql
SELECT *
FROM urls
WHERE short_code = ?
AND is_active = TRUE
AND (
    expires_at IS NULL
    OR expires_at > UTC_TIMESTAMP()
);
```

If the URL has expired, the query returns no matching record, and Laravel rejects the redirect.

### 4. Read Replica and Primary Database Strategy

We continue using our existing database routing strategy.

| Situation | Database |
|---|---|
| Normal Redis cache miss | MySQL Read Replica |
| Cache miss during recent-update consistency window | MySQL Primary |
| Expired URL | Query returns no matching record |

We use the primary database during the recent-update consistency window to avoid reading stale data caused by replication lag.

Expiration itself does not require a database update or cache invalidation. Redis TTL automatically handles cache expiration.

### 5. Application-Level Expiration Validation

Although Redis TTL handles cache expiration, we should also validate expiration when serving cached URLs.

This protects against timing differences and stale-cache edge cases.

The application should verify:

```php
if (
    $url->expires_at !== null &&
    $url->expires_at->isPast()
) {
    // Reject the redirect.
}
```

We should use consistent UTC timestamp handling across the application and database.

### 6. Design Decisions

| Decision | Reason |
|---|---|
| Redis TTL based on remaining URL lifetime | Automatically removes expired cache entries |
| Normal cache TTL for URLs without expiration | Prevents unlimited cache retention |
| Expiration condition in SQL queries | Ensures expired URLs are not returned from MySQL |
| Application-level expiration validation | Protects against stale or incorrectly timed cache entries |
| Read replica for normal cache misses | Distributes database read traffic |
| Primary for recent-update cache misses | Provides read-after-write consistency |
| No scheduled expiration worker required | Redis TTL and redirect validation handle expiration |

**Final takeaway:** We use Redis TTL to automatically remove expired cached URLs, while MySQL remains the source of truth. Every database lookup checks the URL's expiration and active status, and the application also validates expiration on cache hits. This avoids introducing an unnecessary scheduled job just to enforce URL expiration.