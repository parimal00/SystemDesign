# 10. Consistency and Data Management

As Shortly scales, multiple components handle the same data: MySQL primary, read replicas, Redis, and background workers.

These components must work together while maintaining data correctness.

This section explains how Shortly handles data consistency, database replication, cache invalidation, concurrent transactions, and duplicate processing.

## 10.1 Strong vs Eventual Consistency

Consistency describes how different components of a distributed system observe changes to the same data.

### Strong Consistency

Strong consistency guarantees that once a write has successfully completed, subsequent reads return the latest committed value.

For example:

1. A user updates a shortened URL from destination A to destination B.
2. MySQL primary successfully commits the update.
3. The next read returns destination B.

The application must ensure that reads use an authoritative, sufficiently up-to-date source.

### Eventual Consistency

Eventual consistency allows different components to temporarily contain different versions of the same data.

However, if no new updates occur and synchronization succeeds, all components eventually converge to the latest value.

For example:

1. A user updates a shortened URL from A to B.
2. MySQL primary commits the update.
3. Redis still contains A, or a read replica has not received the update.
4. A subsequent request may return A.
5. Redis is refreshed and replication catches up.
6. Subsequent reads return B.

### Consistency in Shortly

| Component | Consistency consideration |
|---|---|
| MySQL Primary | Authoritative source for committed writes |
| MySQL Read Replicas | May temporarily contain stale data due to replication lag |
| Redis | May contain stale data until invalidated or refreshed |
| Queue Workers | Process asynchronous events, potentially with delays or retries |

For Shortly, MySQL remains the source of truth. Redis and read replicas improve performance and scalability, but their synchronization must be managed carefully.

---

## 10.2 Database Replication and Lag

Shortly uses a MySQL primary with multiple read replicas.

- Primary handles INSERT, UPDATE, and DELETE operations.
- Read replicas handle ordinary read operations.
- Replication keeps replicas synchronized with the primary.

### How MySQL Replication Works

When Laravel updates the primary database:

1. MySQL executes and commits the transaction.
2. The primary records the changes in its binary log (binlog).
3. A replication receiver process on the replica retrieves the changes.
4. The replica's applier process applies those changes to its own database.
5. The replica eventually reflects the primary's committed changes.

Replication runs continuously in the background. It is not a scheduled cron job.

### What Is Replication Lag?

Replication lag is the delay between a change being committed on the primary and that change becoming available on a replica.

For example:

| Time | Primary | Read Replica |
|---|---|---|
| 10:00:00 | Destination = A | Destination = A |
| 10:00:01 | Updated to B | Destination = A |
| 10:00:02 | Destination = B | Destination = A |
| 10:00:03 | Destination = B | Destination = B |

During this period, a read from the replica may return stale data.

### Why Does Replication Lag Happen?

Common reasons include:

- Heavy write traffic on the primary.
- Insufficient CPU, memory, or disk performance on replicas.
- Network latency between primary and replicas.
- Replicas receiving changes faster than they can apply them.
- Large transactions that take time to apply.

### Understanding Replication Backlog

Suppose:

- Primary generates 2,000 changes per second.
- Replica applies 1,000 changes per second.

The replica falls behind by approximately 1,000 changes per second.

The backlog behaves differently depending on the relative processing rates:

| Condition | Result |
|---|---|
| Production rate > Application rate | Replication lag increases |
| Production rate = Application rate | Existing backlog remains approximately stable |
| Production rate < Application rate | Replication lag decreases |
| No new writes | Replica can eventually catch up |

MySQL can also use parallel replication workers to apply transactions concurrently, depending on configuration.

---

## 10.3 Read-After-Write Consistency

Read-after-write consistency ensures that a user can immediately read their own successful changes.

Consider this scenario:

1. A user creates a shortened URL.
2. Laravel inserts the record into MySQL primary.
3. MySQL confirms the transaction.
4. The application redirects the user to a page displaying the newly created URL.
5. That page queries a read replica.
6. The replica has not received the new record yet.

The user may see that the URL does not exist, even though creation succeeded.

### Solution: Route Recent Reads to the Primary

After a successful write, subsequent reads that require the updated data should use the primary rather than a potentially lagging replica.

Laravel supports this using `useWritePdo()`:

```php
$url = DB::connection('mysql')
    ->table('urls')
    ->useWritePdo()
    ->where('short_code', $shortCode)
    ->first();
```

Laravel also supports the `sticky` database connection option.

However, sticky connections apply to subsequent reads within the same request cycle after a write. They do not automatically guarantee read-after-write consistency across separate HTTP requests.

### Using Redis

We can also populate Redis after the database transaction commits.

For example:

1. Create the URL in MySQL primary.
2. Commit the transaction.
3. Populate Redis with the URL mapping.
4. Subsequent requests retrieve the mapping directly from Redis.

If Redis misses, the application must select an appropriate database source.

For recently created or updated URLs, the primary should be used until replica consistency is established.

### Read Strategy

| Situation | Read source |
|---|---|
| Redis cache hit | Redis |
| Redis miss for an ordinary URL | Read replica |
| Redis miss for a recently created or updated URL | MySQL primary |
| Redis unavailable | MySQL, using the required consistency guarantees |

The goal is to preserve read-after-write consistency without unnecessarily sending every read to the primary.

---

## 10.4 Cache Consistency and Invalidation

Redis improves redirect performance by storing frequently accessed URL mappings.

However, cached data can become stale when the underlying database record changes.

For example:

| Storage | Destination |
|---|---|
| MySQL Primary | `https://example.com/old` |
| Redis | `https://example.com/old` |

A user updates the destination to:

`https://example.com/new`

If Redis is not updated or invalidated, subsequent requests may continue returning the old destination.

### Cache Invalidation Strategies

There are two common approaches.

### A. Cache Deletion (Cache-Aside)

After successfully updating MySQL, delete the corresponding Redis key.

```php
DB::transaction(function () use ($url, $destination) {
    $url->update([
        'destination_url' => $destination,
    ]);
});

Cache::forget("url:{$url->short_code}");
```

The next request:

1. Checks Redis.
2. Finds a cache miss.
3. Queries the database.
4. Retrieves the updated destination.
5. Populates Redis with the updated mapping.

**Advantages:**

- Simple cache management.
- No need to construct an updated cache representation during every database write.
- Infrequently accessed URLs do not need to be immediately repopulated.

**Disadvantages:**

- The next request incurs a database read.
- If the read goes to a lagging replica, stale data could be cached again.
- Redis deletion can fail independently of the database update.

### B. Cache Update (Write-Through Style)

Instead of deleting the Redis key, update it with the new destination after the database transaction commits.

```php
DB::transaction(function () use ($url, $destination) {
    $url->update([
        'destination_url' => $destination,
    ]);
});

Cache::put(
    "url:{$url->short_code}",
    $destination,
    now()->addHours(24)
);
```

**Advantages:**

- Avoids a cache miss after the update.
- Avoids an additional database read to repopulate Redis.
- Frequently accessed URLs immediately have the new destination cached.

**Disadvantages:**

- MySQL and Redis can fail independently.
- Concurrent updates can cause out-of-order cache writes.
- The application must correctly construct and synchronize the cached representation.

### Comparison

| Consideration | Cache Deletion | Cache Update |
|---|---|---|
| Database read after update | Usually required on next miss | Usually avoided |
| Cache management | Simpler | More involved |
| Redis failure | Can leave stale data | Can leave stale data |
| Concurrent updates | Requires protection | Requires protection |
| Rarely accessed URLs | More efficient | May do unnecessary work |

For Shortly, cache deletion is a good initial strategy because it is simple and keeps MySQL as the source of truth. Cache updates can be considered later as an optimization if measurements justify them.

Neither strategy automatically guarantees consistency when Redis is unavailable.

### Handling Redis Failures

Redis is a performance optimization, not the source of truth.

If Redis becomes unavailable during a redirect:

1. Laravel attempts to read the URL mapping from Redis.
2. The Redis operation fails.
3. Laravel falls back to MySQL.
4. The application retrieves the destination and redirects the user.

This preserves functionality but increases MySQL read traffic.

If Redis becomes unavailable during cache invalidation:

1. MySQL successfully updates the URL.
2. Redis deletion or update fails.
3. Redis may still contain the old destination.
4. The application must retry synchronization and prevent known-stale cache entries from being served.

### Transactional Outbox Pattern

We can use the Transactional Outbox Pattern to reliably record cache synchronization events.

Within the same MySQL transaction:

1. Update the URL record.
2. Insert a corresponding event into `outbox_events`.
3. Commit the transaction.

A background worker then:

1. Retrieves pending events.
2. Attempts to update or invalidate the Redis key.
3. Retries if Redis is unavailable.
4. Marks the event as processed after successful synchronization.

This ensures that the synchronization event is not lost when Redis is temporarily unavailable.

**Important:** The Outbox Pattern guarantees reliable event persistence and retry attempts. It does not automatically prevent stale reads while an event is waiting to be processed.

We need an additional stale-read protection mechanism, such as tracking pending invalidations and bypassing Redis for affected URLs until synchronization succeeds.

---

## 10.5 Transaction Isolation Levels

Transaction isolation determines how concurrent database transactions interact with each other and which changes they can observe.

MySQL InnoDB supports four standard isolation levels:

| Isolation Level | Behavior |
|---|---|
| READ UNCOMMITTED | Allows reading uncommitted changes |
| READ COMMITTED | Reads only committed changes |
| REPEATABLE READ | Maintains a consistent snapshot for ordinary reads within a transaction |
| SERIALIZABLE | Provides the strictest isolation by making transactions behave as though executed sequentially |

MySQL InnoDB uses REPEATABLE READ by default.

### 10.5.1 Dirty Reads

A dirty read happens when a transaction reads changes made by another transaction before those changes are committed.

Example:

| Time | Transaction A | Transaction B |
|---|---|---|
| 1 | Updates destination to B | |
| 2 | Has not committed | |
| 3 | | Reads destination B |
| 4 | Rolls back | |
| 5 | | Has already used B |

Transaction B has read a value that was never committed.

This is allowed under READ UNCOMMITTED.

READ COMMITTED prevents dirty reads by allowing transactions to read only committed data.

### 10.5.2 Non-Repeatable Reads

A non-repeatable read happens when a transaction reads the same row twice and receives different values.

Example:

| Time | Transaction A | Transaction B |
|---|---|---|
| 1 | | Reads destination A |
| 2 | Updates destination to B | |
| 3 | Commits | |
| 4 | | Reads destination B |

Transaction B sees different values during the same transaction.

Under READ COMMITTED, this is possible because each statement can see a newer committed version.

Under MySQL InnoDB REPEATABLE READ, ordinary consistent reads use the same transaction snapshot, so Transaction B continues seeing A.

### 10.5.3 Phantom Reads

A phantom read happens when the same query returns a different set of rows within a transaction.

For example:

Transaction B executes:

```sql
SELECT *
FROM urls
WHERE is_active = TRUE;
```

It receives 10 rows.

Meanwhile, Transaction A inserts another active URL and commits.

Transaction B executes the same query again.

Under isolation levels that permit phantom reads, it may now receive 11 rows.

MySQL InnoDB REPEATABLE READ prevents this for ordinary consistent reads through snapshot isolation.

For locking range queries, InnoDB also uses next-key locks to prevent conflicting inserts into protected ranges.

### Why Not Use SERIALIZABLE by Default?

SERIALIZABLE provides stricter isolation but can reduce concurrency.

It may introduce:

- More lock contention.
- Increased transaction waiting.
- Lower throughput.
- Higher response times.
- More deadlock and retry scenarios.

REPEATABLE READ provides a useful balance between consistency and concurrency.

For Shortly, REPEATABLE READ is a sensible default. Specific operations can use row-level locks and constraints when stronger coordination is required.

---

## 10.6 Database Transactions and Concurrent Updates

Multiple requests may attempt to modify the same database record simultaneously.

We need to prevent conflicting updates from causing inconsistent data.

There are two common locking strategies:

1. Pessimistic locking.
2. Optimistic locking.

We also need to understand deadlocks and transaction retries.

### 10.6.1 Pessimistic Locking

Pessimistic locking assumes conflicts are possible and locks the database row before modifying it.

MySQL provides `SELECT ... FOR UPDATE` for this purpose.

Example:

```sql
START TRANSACTION;

SELECT *
FROM urls
WHERE id = 10
FOR UPDATE;

UPDATE urls
SET destination_url = 'https://example.com/new'
WHERE id = 10;

COMMIT;
```

If another transaction attempts to acquire a conflicting lock on the same row, it must wait until the current transaction commits or rolls back.

**Advantages:**

- Prevents simultaneous conflicting modifications.
- Useful when conflicts are likely.
- Useful when an operation requires reading a value and modifying it safely.

**Disadvantages:**

- Transactions may have to wait.
- Lock contention can reduce concurrency.
- Long-running transactions can negatively affect performance.

### 10.6.2 Optimistic Locking

Optimistic locking assumes conflicts are relatively uncommon.

Instead of locking the row before reading it, we use a version column to detect whether another transaction modified the record.

Add a `version` column to the URLs table.

Example:

| id | destination_url | version |
|---|---|---|
| 10 | example.com/old | 1 |

Suppose Request A and Request B both read version 1.

Request A executes:

```sql
UPDATE urls
SET destination_url = 'https://example.com/A',
    version = version + 1
WHERE id = 10
AND version = 1;
```

The update succeeds, and the version becomes 2.

Request B then executes:

```sql
UPDATE urls
SET destination_url = 'https://example.com/B',
    version = version + 1
WHERE id = 10
AND version = 1;
```

The update affects zero rows because the current version is now 2.

Request B knows that another request modified the record.

The application can reload the latest record and either retry or return a `409 Conflict`.

**Advantages:**

- Avoids holding locks while reading.
- Good for workloads with infrequent conflicts.
- Detects conflicting updates.

**Disadvantages:**

- Conflicting operations must be retried or rejected.
- Requires a version column and additional application logic.

### Pessimistic vs Optimistic Locking

| Pessimistic Locking | Optimistic Locking |
|---|---|
| Locks before modification | Checks version during modification |
| Other transactions may wait | Conflicting updates are rejected |
| Good when conflicts are frequent | Good when conflicts are rare |
| Uses `SELECT ... FOR UPDATE` | Uses a version column |

### 10.6.3 Deadlocks

A deadlock happens when two transactions hold locks that the other transaction needs, creating a circular dependency.

Example:

- Transaction A locks Row 1.
- Transaction B locks Row 2.
- Transaction A attempts to lock Row 2 and waits.
- Transaction B attempts to lock Row 1 and waits.

Neither transaction can proceed.

MySQL detects the deadlock and automatically chooses one transaction as the victim, rolling it back so the other can continue.

### Preventing Deadlocks

We can reduce deadlocks by:

- Acquiring locks in a consistent order.
- Keeping transactions short.
- Avoiding unnecessary locks.
- Adding appropriate indexes.
- Avoiding unnecessary operations inside transactions.

For example, always lock rows in ascending ID order:

```sql
SELECT *
FROM products
WHERE id IN (10, 20)
ORDER BY id
FOR UPDATE;
```

This reduces the possibility of transactions acquiring the same locks in opposite orders.

### Retrying Deadlocked Transactions

Applications should retry transactions when MySQL reports a deadlock.

Laravel supports transaction retries:

```php
DB::transaction(function () use ($productId) {
    $product = Product::where('id', $productId)
        ->lockForUpdate()
        ->firstOrFail();

    // Perform database operations.
}, attempts: 3);
```

Laravel can retry the transaction when it detects a deadlock.

External side effects, such as sending emails or calling payment APIs, should not execute directly inside a retryable transaction. Use after-commit jobs or an Outbox Pattern instead.

---

## 10.7 Idempotency and Duplicate Processing

Shortly processes click analytics asynchronously using queue workers.

Queue systems commonly provide at-least-once delivery.

This means a message may be delivered more than once, even though the system attempts to deliver it reliably.

### The Duplicate Processing Problem

Suppose a user clicks a shortened URL.

Laravel publishes this event:

```json
{
    "event_id": "evt_123",
    "url_id": 10,
    "clicked_at": "2026-11-30T09:00:00Z"
}
```

A worker processes the event:

1. Worker receives the event.
2. Worker successfully inserts the click into MySQL.
3. Before acknowledging the queue message, the worker crashes.
4. The queue does not receive an acknowledgment.
5. The message becomes available for processing again.
6. Another worker receives the same event.
7. The worker attempts to insert the same click again.

Without protection, our analytics table could contain duplicate click records.

### What Is Idempotency?

An operation is idempotent if executing it multiple times produces the same final result as executing it once.

For click analytics, we want each unique click event to be processed only once, even if the queue delivers it multiple times.

### Implementing Idempotency

Each click event receives a unique `event_id`.

Our `click_events` table contains:

| Column | Purpose |
|---|---|
| id | Primary key |
| event_id | Unique click event identifier |
| url_id | Shortened URL reference |
| clicked_at | Click timestamp |

We can enforce uniqueness:

```sql
ALTER TABLE click_events
ADD UNIQUE KEY unique_event_id (event_id);
```

Then insert using:

```sql
INSERT IGNORE INTO click_events (
    event_id,
    url_id,
    clicked_at
)
VALUES (
    'evt_123',
    10,
    UTC_TIMESTAMP()
);
```

If the same event is delivered again, MySQL ignores the duplicate because the `event_id` already exists.

The distinction is important:

- `url_id` identifies which shortened URL was clicked.
- `event_id` identifies a particular click event.

The same URL can receive millions of legitimate clicks, so `url_id` must not be unique in the click analytics table.

### Important: Partitioning Consideration

If we partition `click_events` by `clicked_at`, MySQL requires every unique key to include the partitioning column.

Therefore, a globally unique constraint on `event_id` alone cannot be enforced directly on that partitioned table.

Possible solutions include:

- Use a separate deduplication table with a unique event ID.
- Include the partitioning column in the unique key and ensure duplicate events always use the same timestamp.
- Use another deduplication mechanism before inserting into the partitioned analytics table.

The partitioning strategy and idempotency strategy must be designed together.

### Benefits of Idempotency

- Prevents duplicate analytics events.
- Keeps click counts accurate.
- Makes queue retries safer.
- Improves reliability when workers crash.
- Allows at-least-once message delivery without blindly duplicating business operations.

The same concept can also be applied to URL creation using an idempotency key to prevent duplicate URL creation when clients retry requests.

---

## 10.8 Consistency and Data Management Summary

Shortly uses several techniques to maintain data correctness while scaling.

| Challenge | Solution |
|---|---|
| Read replica returns stale data | Route consistency-sensitive reads to primary |
| Read-after-write inconsistency | Primary reads or populate Redis after commit |
| Stale Redis cache | Cache invalidation or cache update |
| Redis unavailable | Fall back to MySQL |
| Failed cache synchronization | Transactional Outbox with retries and stale-read protection |
| Concurrent database updates | Pessimistic or optimistic locking |
| Dirty reads | Use READ COMMITTED or stronger isolation |
| Non-repeatable reads | Use REPEATABLE READ or stronger isolation |
| Deadlocks | Consistent lock ordering and transaction retries |
| Duplicate queue processing | Idempotency using unique event IDs |

**Final Design Principles:**

1. MySQL remains the authoritative source of truth.
2. Read replicas improve read scalability but may introduce replication lag.
3. Redis improves redirect performance but must not be treated as authoritative storage.
4. Consistency-sensitive reads should use the primary when necessary.
5. Cache synchronization failures must be handled through reliable retries and stale-read protection.
6. Database transactions and locking protect concurrent modifications.
7. Background workers must support retries without duplicating business operations.

These strategies allow Shortly to scale while maintaining data correctness and reliability.