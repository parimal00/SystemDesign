# 7. High-Level Architecture

## 7.1 Overview

Shortly uses a horizontally scalable architecture consisting of multiple Laravel application servers, Redis caching, MySQL primary and read replicas, and asynchronous background processing.

A load balancer distributes incoming requests across Laravel application servers. Redis reduces database reads by caching frequently accessed URL mappings, while MySQL provides persistent storage.

Click analytics are processed asynchronously through a message queue and background workers to prevent analytics operations from increasing URL redirection latency.

![Shortly High-Level Architecture](./diagrams/high-level-architecture.png)

## 7.2 Component Responsibilities

### Load Balancer
- Distributes incoming requests across available Laravel application servers.
- Prevents requests from depending on a single application server.
- Supports horizontal scaling.

### Laravel Application Servers
- Handle URL creation and management.
- Process short URL redirection requests.
- Communicate with Redis and MySQL.
- Publish click events to the message queue.
- Coordinate cache invalidation after URL updates.

### Redis
- Stores frequently accessed short-code-to-original-URL mappings.
- Reduces repeated database queries.
- Uses a cache-aside strategy.
- Supports cache invalidation when URL records are updated or deactivated.

### MySQL Primary
- Handles URL creation and update operations.
- Enforces database constraints, including unique short codes.
- Acts as the primary source of persistent URL data.

### MySQL Read Replicas
- Handle read queries to reduce load on the primary database.
- Receive data from the primary through replication.
- Support read-heavy workloads.

### Message Queue
- Receives click events from Laravel application servers.
- Decouples analytics processing from URL redirection.
- Buffers events for asynchronous processing.

### Queue Workers
- Consume click events from the message queue.
- Persist click events into analytics storage.
- Perform background analytics processing.

## 7.3 Key Architectural Decisions

### Horizontal Scaling

Multiple Laravel application servers run behind a load balancer. This allows the application layer to scale independently as traffic increases.

### Caching Strategy

Redis uses a cache-aside strategy. Laravel checks Redis first and queries MySQL when the requested URL mapping is not cached.

### Database Read Scaling

MySQL uses a primary-replica architecture. Writes are directed to the primary database, while eligible read queries are distributed across read replicas.

### Asynchronous Analytics

Click events are published to a message queue and processed by background workers. This prevents analytics database writes from becoming part of the redirect response's critical path.

### Cache Invalidation

When a URL is updated or deactivated, Laravel invalidates its corresponding Redis cache entry after the database transaction commits successfully.

## 7.4 Reliability Considerations

- Multiple application servers reduce dependence on a single application instance.
- Redis cache misses fall back to persistent database storage.
- Database replication provides additional read capacity.
- Queue retries and monitoring help handle temporary analytics processing failures.
- Replication lag must be considered when reading recently created or updated URLs.