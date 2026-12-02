# 11. Reliability and Fault Tolerance

Reliability and fault tolerance ensure that Shortly continues providing its core functionality even when individual components fail.

Since Shortly uses multiple components — Laravel application servers, MySQL primary and replicas, Redis, queues, and a load balancer — any of these components can become unavailable.

Our goal is to prevent individual failures from bringing down the entire system, recover from failures safely, and preserve the most important functionality.

## 11.1 Reliability, Availability, and Fault Tolerance

These three concepts are related but have different meanings.

- **Reliability:** The ability of a system to consistently perform its expected functions without failure over time.
- **Availability:** The percentage of time a system remains operational and accessible.
- **Fault tolerance:** The ability of a system to continue operating when one or more components fail.

For example, Shortly has four Laravel application servers behind a load balancer.

If one application server crashes, the load balancer can stop routing traffic to that server and distribute requests across the remaining three servers.

This allows the application to remain available even though one component has failed.

However, this requires application servers to be stateless and share application state through external services such as Redis, MySQL, and shared storage.

## 11.2 Single Points of Failure (SPOF)

A Single Point of Failure (SPOF) is a component whose failure can cause the entire system, or a critical part of it, to become unavailable.

Potential SPOFs in Shortly include:

- Load balancer
- MySQL primary
- Single Redis instance
- Queue broker

For example, if we have only one load balancer and it crashes, users cannot reach any of our healthy Laravel application servers.

Similarly, if our MySQL primary crashes, database writes become unavailable until we recover or promote another database instance.

### Handling Single Points of Failure

We can reduce SPOFs by introducing redundancy and automatic failover.

For example:

- Use highly available load balancing instead of relying on a single load balancer.
- Configure MySQL replication with an automated or controlled failover mechanism.
- Use Redis high availability with a primary and replica.
- Deploy queue infrastructure with appropriate redundancy.

### MySQL Primary Failure

Our architecture uses:

- One MySQL primary.
- Two MySQL read replicas.

If the primary crashes, the replicas can potentially take over as the new primary.

A failover process involves:

1. Detecting that the primary is unavailable.
2. Selecting a healthy replica.
3. Promoting the replica to the new primary.
4. Redirecting database connections to the new primary.
5. Resuming normal write operations.

However, replication lag introduces a potential data-loss risk.

For example:

Suppose the primary has committed transactions A, B, C, and D, but the replica has only replicated A, B, and C.

If we promote that replica, transaction D might be lost.

We also need to prevent split-brain situations where the old primary and new primary both accept writes.

### Recovering the Old Primary

When the old primary becomes available again:

1. Prevent it from accepting writes.
2. Reconcile or rebuild its data based on the new primary.
3. Configure it as a replica of the new primary.
4. Allow it to serve read traffic again when healthy.

We cannot always simply reconnect it as a replica because it might contain transactions that conflict with the new primary's history.

### Redis Failure

Our current architecture has a single Redis instance.

If Redis becomes unavailable, Laravel cannot retrieve cached URLs and must fall back to MySQL read replicas.

This can create a sudden increase in database traffic.

For example:

- Normal redirect traffic: 5,000 RPS.
- Redis cache hit ratio: 95%.
- Normal database reads: approximately 250 RPS.

If Redis crashes, potentially all 5,000 requests per second could reach MySQL.

That is a 20x increase in database read traffic.

This can overload the replicas, increase query latency, exhaust database connections, and eventually make the redirect service unavailable.

Possible protections include:

- Redis high availability using a primary and replica.
- Redis Sentinel or a managed Redis failover solution.
- Circuit breakers to avoid repeatedly waiting for a failed Redis instance.
- Admission control and load shedding to protect database capacity.
- Rate limiting to control abusive traffic.
- CDN or edge caching for popular redirects, where appropriate.

A circuit breaker reduces repeated calls to an unhealthy dependency, but it does not automatically reduce database fallback traffic. We still need capacity controls.

## 11.3 Redundancy and Failover

**Redundancy** means having additional components available so that the system can continue operating when one component fails.

**Failover** means switching operations from a failed component to a healthy backup.

For example:

- Having two MySQL replicas provides database redundancy.
- Promoting one of those replicas after the primary fails is failover.

### Application Server Redundancy

We should deploy application servers across separate machines and preferably separate availability zones.

For example:

- Laravel Server 1 in Availability Zone A.
- Laravel Server 2 in Availability Zone B.

If Availability Zone A becomes unavailable, the load balancer can route traffic to Server 2.

However, proper redundancy requires more than simply having multiple application servers.

The remaining servers must also have access to shared dependencies such as:

- MySQL.
- Redis.
- Queue infrastructure.
- Shared file storage.
- Session storage.

They must also have sufficient capacity to handle the additional traffic.

Running two application servers on the same physical machine does not provide proper redundancy because a machine failure could bring down both servers.

## 11.4 Backup and Disaster Recovery

Database replication and database backups solve different problems.

**Replication** helps maintain database availability by keeping copies of database changes on other database instances.

**Backups** allow us to recover historical database states after accidental deletion, corruption, or other disasters.

For example, suppose someone accidentally executes:

```sql
DELETE FROM urls;
```

The deletion will also be replicated to our read replicas.

Therefore, replication alone cannot protect us from accidental data deletion.

### Backup Strategy

We can use:

- Periodic full database backups.
- Incremental backups where supported.
- MySQL binary logs.
- Off-site or separate storage for backup files.

### Point-in-Time Recovery (PITR)

Point-in-Time Recovery allows us to restore a database to a specific point in time.

For example:

- 2:00 AM: Full database backup.
- 10:30 AM: An accidental deletion occurs.

We can:

1. Restore the full backup from 2:00 AM.
2. Replay the MySQL binary logs.
3. Stop replaying immediately before the accidental deletion.
4. Verify the recovered database.
5. Restore the application connection to the recovered database.

Binary logs should be stored safely outside the primary database infrastructure so that a database failure does not also destroy our recovery data.

## 11.5 RPO and RTO

RPO and RTO are two important disaster recovery objectives.

### Recovery Point Objective (RPO)

RPO defines the maximum acceptable amount of data loss, measured in time.

For example:

If our RPO is 15 minutes and a disaster occurs at 2:00 PM, we should be able to recover data up to at least 1:45 PM.

This means we can tolerate losing up to 15 minutes of data.

### Recovery Time Objective (RTO)

RTO defines the maximum acceptable time required to restore the service after a failure.

For example:

If our RTO is 30 minutes and a disaster occurs at 2:00 PM, we aim to restore the service by 2:30 PM.

RPO focuses on acceptable data loss, while RTO focuses on acceptable recovery time.

Both targets should be determined by business requirements.

## 11.6 Graceful Degradation

Graceful degradation means preserving the most important functionality while reducing or temporarily disabling less important functionality during failures or periods of high load.

For Shortly, URL redirects are our most important operation.

Consider a situation where Redis becomes unavailable.

We can prioritize functionality as follows:

| Functionality | Priority | Behavior |
|---|---|---|
| URL redirects | High | Controlled database fallback |
| URL creation | Medium | Continue if database capacity allows |
| Click analytics | Medium | Buffer events in a durable queue |
| Analytics dashboard | Low | Temporarily disable or defer |
| Analytics reports | Low | Defer processing |

### Queue Worker Failure

Suppose our queue workers crash, but the queue broker remains healthy.

We can:

1. Continue accepting redirect requests.
2. Continue accepting URL creation requests.
3. Keep click events in the queue.
4. Delay analytics processing.
5. Restart workers when the issue is resolved.
6. Process the accumulated backlog.

However, the queue must have sufficient storage and retention capacity.

If workers remain unavailable for too long, the queue can fill up. We therefore need monitoring and a fallback policy for queue capacity exhaustion.

Graceful degradation helps preserve core functionality instead of allowing an entire system to fail because a secondary feature is unavailable.

## 11.7 Retry Mechanisms and Dead Letter Queues

Distributed systems experience temporary failures such as database outages, network interruptions, and service timeouts.

Instead of immediately dropping failed jobs, we can retry them.

For example, Shortly processes click analytics asynchronously using queue workers.

If a worker cannot insert an analytics event into MySQL because the database is temporarily unavailable, it can retry the job.

### Exponential Backoff

We should avoid retrying immediately and continuously because this can increase pressure on an already unhealthy service.

Instead, we can use exponential backoff.

For example:

| Attempt | Retry delay |
|---|---|
| 1 | 5 seconds |
| 2 | 10 seconds |
| 3 | 20 seconds |
| 4 | 40 seconds |

The delay increases after each failed attempt.

### Dead Letter Queue (DLQ)

If a job continues failing after the maximum number of attempts, we can move it into a Dead Letter Queue.

A DLQ allows us to:

- Inspect failed jobs.
- Investigate the underlying problem.
- Fix the issue.
- Replay jobs when appropriate.

### Transient vs Permanent Failures

Not every failure should be retried.

- **Transient failures:** Temporary database unavailability, network timeouts, and temporary service outages. These are good candidates for retries.
- **Permanent failures:** Invalid payloads, unsupported event formats, and malformed data. Repeated retries are unlikely to fix these problems.

### Idempotency

Retries can result in duplicate processing.

For example, a worker might successfully insert an analytics event into MySQL but crash before acknowledging the queue message.

The queue may deliver the same event again.

We should use idempotent processing with a unique event identifier so that processing the same event multiple times does not create duplicate records.

## 11.8 Health Checks and Automatic Recovery

Health checks allow us to continuously monitor the health of individual system components.

### Application Health Checks

Our Laravel application can expose a health endpoint:

```http
GET /up
```

The load balancer periodically sends requests to this endpoint.

If an application server becomes unhealthy, the load balancer stops routing new requests to it until it recovers.

### Liveness vs Readiness

These checks have different purposes:

- **Liveness check:** Determines whether the application process is alive.
- **Readiness check:** Determines whether the application is ready to receive traffic.

For example, Laravel might be running, but its MySQL connection could be broken.

The application is alive, but it might not be ready to serve operations that require MySQL.

We should also avoid making every dependency mandatory for readiness. If Redis is unavailable but the application supports a controlled MySQL fallback, it might still be ready to serve redirects.

### Database Health Checks

We should monitor:

- Database connectivity.
- Query response time.
- CPU and memory usage.
- Active connections.
- Replication lag.
- Disk space.

If a read replica becomes unhealthy, we should stop routing reads to it and use another healthy replica or the primary, depending on available capacity.

### Redis Health Checks

We should monitor:

- Redis connectivity.
- Response latency.
- Memory usage.
- Eviction rate.
- Connection count.
- Replication and failover status, if configured.

If Redis becomes unavailable, the application should activate its fallback strategy.

### Queue Worker Health Checks

We should monitor:

- Number of active workers.
- Failed jobs.
- Queue backlog.
- Age of the oldest pending message.
- Job processing rate.
- Worker crashes and restarts.

A continuously increasing queue backlog can indicate that workers cannot process jobs as quickly as they arrive.

### Automatic Recovery

We can use process managers and orchestration tools to restart failed processes.

Examples:

| Component | Recovery mechanism |
|---|---|
| Laravel application | Load balancer removes unhealthy server |
| Queue workers | Supervisor or container orchestrator restarts workers |
| MySQL | Failover system promotes a replica |
| Redis | Sentinel or managed service performs failover |

For our Laravel queue workers, Supervisor can automatically restart a worker process if it exits unexpectedly.

## 11.9 Putting It All Together — Failure Scenario

Consider a production incident where Redis suddenly becomes unavailable.

Our system normally receives 5,000 redirect requests per second.

Redis has a 95% cache hit ratio, so MySQL normally handles approximately 250 redirect lookups per second.

When Redis crashes, potentially all 5,000 requests per second could reach MySQL.

However, our two read replicas can safely handle only 1,000 RPS combined.

We need to protect the database and preserve the highest-priority functionality.

### Incident Response

**1. Detect the failure**

Redis health checks detect connectivity failures or excessive response latency.

**2. Open the circuit breaker**

The application stops repeatedly calling the unhealthy Redis instance and avoids waiting for repeated timeouts.

**3. Activate controlled fallback**

Uncached redirect requests can fall back to MySQL, but we must not allow unlimited traffic to reach the database.

**4. Apply admission control and load shedding**

We prioritize URL redirects and reject or defer lower-priority operations such as analytics reports and dashboard queries.

We also control how many uncached redirect requests reach MySQL.

If the database can safely handle only 1,000 RPS, we cannot send all 5,000 requests to it.

Some requests may need to receive a temporary `503 Service Unavailable` response.

**5. Monitor database capacity**

Monitor database CPU, connections, query latency, and throughput to ensure that the replicas remain healthy.

**6. Recover Redis**

Once Redis becomes healthy, gradually resume cache requests and monitor its response latency and cache hit ratio.

**7. Restore normal operations**

After Redis and the database return to normal operating conditions, restore deferred functionality and allow queued analytics jobs to be processed.

### Key Takeaways

- Redundancy reduces single points of failure.
- Failover switches operations to healthy backup components.
- Replication improves availability but does not replace backups.
- RPO defines acceptable data loss; RTO defines acceptable recovery time.
- Graceful degradation preserves critical functionality during failures.
- Retries help recover from transient failures.
- Dead Letter Queues isolate jobs that repeatedly fail.
- Idempotency prevents duplicate processing during retries.
- Health checks detect unhealthy components.
- Circuit breakers prevent repeated calls to failing dependencies.
- Admission control and load shedding protect services from overload.

The overall goal is to ensure that a failure in one component does not unnecessarily bring down the entire Shortly system.