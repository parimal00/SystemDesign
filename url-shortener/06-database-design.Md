# 6. Database Design

Shortly uses a relational database to store shortened URLs and their click events. The initial design contains two main tables: `urls` and `url_clicks`.

## 6.1 Entity Relationship Overview

- `urls`: Stores shortened URLs, their destinations, ownership, and status.
- `url_clicks`: Stores individual click events associated with shortened URLs.

A URL can have many click events. Each click event belongs to one URL.

### Relationship

```text
+---------------------------+
|           urls            |
+---------------------------+
| id             BIGINT PK  |
| user_id        BIGINT FK  |
| short_code     VARCHAR    |
| is_custom      BOOLEAN    |
| original_url   TEXT       |
| expires_at     TIMESTAMP  |
| is_active      BOOLEAN    |
| created_at     TIMESTAMP  |
| updated_at     TIMESTAMP  |
+---------------------------+
              |
              | 1
              |
              | *
+---------------------------+
|        url_clicks         |
+---------------------------+
| id             BIGINT PK  |
| url_id         BIGINT FK  |
| clicked_at     TIMESTAMP  |
| created_at     TIMESTAMP  |
+---------------------------+
```

## 6.2 Database Schema

### URLs Table

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | BIGINT | Primary key, auto-increment | Internal URL ID |
| `user_id` | BIGINT | Foreign key, nullable | Owner of the shortened URL |
| `short_code` | VARCHAR(20) | Unique, not null | Public short code |
| `is_custom` | BOOLEAN | Default `false` | Indicates whether the code was supplied by the user |
| `original_url` | TEXT | Not null | Destination URL |
| `expires_at` | TIMESTAMP | Nullable | Optional expiration time |
| `is_active` | BOOLEAN | Default `true` | Whether the shortened URL is active |
| `created_at` | TIMESTAMP | Nullable | Record creation time |
| `updated_at` | TIMESTAMP | Nullable | Last update time |

#### Laravel Migration

```php
Schema::create('urls', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->nullable()->constrained();

    $table->string('short_code', 20)->unique();
    $table->boolean('is_custom')->default(false);

    $table->text('original_url');
    $table->timestamp('expires_at')->nullable();
    $table->boolean('is_active')->default(true);

    $table->timestamps();
});
```

### URL Clicks Table

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | BIGINT | Primary key, auto-increment | Click event ID |
| `url_id` | BIGINT | Foreign key, not null | References `urls.id` |
| `clicked_at` | TIMESTAMP | Not null | Time the click occurred |
| `created_at` | TIMESTAMP | Default current timestamp | Time the event was recorded |

#### Laravel Migration

```php
Schema::create('url_clicks', function (Blueprint $table) {
    $table->id();
    $table->foreignId('url_id')->constrained('urls');
    $table->timestamp('clicked_at');
    $table->timestamp('created_at')->useCurrent();

    $table->index(['url_id', 'clicked_at']);
});
```

## 6.3 Indexing Strategy

| Table | Column(s) | Index | Reason |
|---|---|---|---|
| `urls` | `id` | Primary key | Identifies URL records |
| `urls` | `short_code` | Unique index | Fast lookup and prevents duplicate codes |
| `urls` | `user_id` | Foreign key index | Retrieves URLs belonging to a user |
| `url_clicks` | `url_id`, `clicked_at` | Composite index | Retrieves click events for a URL within a time range |

The composite index on `(url_id, clicked_at)` supports queries such as:

```sql
SELECT COUNT(*)
FROM url_clicks
WHERE url_id = 10
  AND clicked_at >= '2026-11-01';
```

The index is ordered by `url_id` first and then `clicked_at`, making it useful for filtering by a specific URL and a time range.

## 6.4 Design Decisions

### 1. Separate Internal ID and Public Short Code

Each URL has an internal primary key (`id`) and a separate public identifier (`short_code`).

The public code can be generated using Base62 encoding or random string generation without exposing the internal URL ID directly.

### 2. Unique Short Codes

A unique constraint on `short_code` ensures that two URL records cannot use the same code.

This constraint is essential when multiple application servers process URL creation requests concurrently.

For custom codes, the application attempts to insert the requested code. If another request has already claimed it, the database rejects the insert and the application returns an "already taken" response.

### 3. Custom and Automatically Generated Codes

Both types of short codes are stored in the same `short_code` column.

The `is_custom` boolean indicates whether the code was supplied by the user or generated automatically by the system.

### 4. Separate Click Events

Click events are stored in a separate table rather than updating a click counter on the `urls` row for every redirect.

This keeps the main URL record focused on URL metadata and allows analytics to be processed independently.

### 5. Composite Index for Analytics

The `(url_id, clicked_at)` index supports queries that retrieve click events for a particular URL within a time range.

## 6.5 Analytics Storage Consideration

The initial logical model stores each click as an individual event in `url_clicks`.

At the assumed traffic of 100 million redirects per day, this could produce:

- 100 million click records per day.
- 3 billion click records over 30 days.

This creates a substantial storage and database workload.

The design therefore treats click collection as asynchronous work. A production implementation should evaluate:

- Batch insertion of click events.
- Time-based table partitioning.
- Data retention policies.
- Aggregated analytics tables.
- Dedicated analytics storage systems.

The two-table schema is our starting logical data model. The high-volume analytics storage strategy will be refined in the scalability section.