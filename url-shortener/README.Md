# Shortly — URL Shortener System Design

A scalable URL shortening service designed to handle high-volume redirects, maintain reliable URL mappings, and process click analytics asynchronously.

## Overview

Shortly is a URL shortening system that converts long URLs into short, shareable links.

Users can create shortened URLs, optionally choose custom short codes, manage their links, and track click statistics.

The system is designed around a read-heavy workload, where URL redirection requests significantly outnumber URL creation requests.

This project focuses on designing a scalable, reliable, and maintainable backend architecture while exploring real-world distributed systems concepts and engineering trade-offs.

## Design Goals

- Provide fast and reliable URL redirection.
- Support automatically generated and custom short codes.
- Handle high volumes of redirect traffic.
- Guarantee short-code uniqueness at the database level.
- Minimize database load through caching.
- Process click analytics asynchronously.
- Scale application servers horizontally.
- Maintain consistency across MySQL, Redis, and background workers.
- Handle component failures without unnecessarily interrupting core functionality.

## System Requirements

The system is designed around the following assumptions:

| Metric | Target |
|---|---:|
| Registered users | 1 million |
| Stored URLs | 10 million |
| New URLs per day | 1 million |
| Redirects per day | 100 million |
| Average redirect traffic | ~1,157 RPS |
| Estimated peak redirect traffic | ~5,785 RPS |
| Availability target | 99.9% |

These estimates guide architectural decisions around caching, database replication, horizontal scaling, and asynchronous processing.

## High-Level Architecture

Shortly uses a layered architecture consisting of application servers, caching, persistent storage, and background processing.

**Core components:**

- **Load Balancer:** Distributes incoming requests across application servers.
- **Laravel Application Servers:** Handle URL creation, redirection, authentication, and URL management.
- **MySQL Primary:** Handles database writes and authoritative reads.
- **MySQL Read Replicas:** Handle read-heavy workloads such as URL lookups.
- **Redis:** Caches frequently accessed URL mappings to reduce database load.
- **Queue Workers:** Process click analytics asynchronously.
- **Queue Broker:** Buffers analytics events for background processing.

### Architecture Diagram

<!-- Add your high-level architecture diagram here -->

<!-- Example: ![Shortly Architecture](diagrams/high-level-architecture.png) -->

## Core Technologies and Design Concepts

| Area | Technology / Concept |
|---|---|
| Backend | Laravel / PHP |
| Primary Database | MySQL |
| Caching | Redis |
| Asynchronous Processing | Queue Workers |
| Load Distribution | Load Balancer |
| Short Code Generation | Base62 |
| Database Scaling | Read Replicas |
| Reliability | Redundancy, Failover, Backups |
| Consistency | Transactions, Cache Invalidation, Outbox Pattern |

## System Design Documentation

The detailed design is organized into individual chapters.

| Chapter | Topic | Documentation |
|---|---|---|
| 01–05 | Design Goals, Requirements & Capacity Estimation | [01–05 Design Goals and Requirements](01-05-design-goals-and-requirements.Md) |
| 06 | Database Design | [06 Database Design](06-database-design.Md) |
| 07 | High-Level Architecture | [07 High-Level Architecture](07-high-level-architecture.Md) |
| 08 | Core Request Flows | [08 Core Request Flow](08-core-request-flow.Md) |
| 09 | Scalability and Performance | [09 Scalability and Performance](09-scability-and-performance.Md) |
| 10 | Consistency and Data Management | [10 Consistency and Data Management](10-consistency-and-data-management.Md) |
| 11 | Reliability and Fault Tolerance | [11 Reliability and Fault Tolerance](11-reliabiltiy-and-fault-tolerance.Md) |
| 12 | Security and Abuse Prevention | Coming soon |
| 13 | Monitoring and Observability | Coming soon |
| 14 | Trade-offs and Future Improvements | Coming soon |

## Key Engineering Decisions

Some of the main architectural decisions explored in this project include:

- Using MySQL as the source of truth for URL mappings.
- Using Redis cache-aside to accelerate frequently accessed redirects.
- Separating database reads and writes using a primary-replica architecture.
- Using database transactions to maintain data integrity.
- Applying cache invalidation after successful database commits.
- Using a transactional outbox to reliably propagate important changes.
- Processing click analytics asynchronously to keep redirect latency low.
- Using idempotency to prevent duplicate analytics processing.
- Applying graceful degradation and load shedding during infrastructure failures.

Each decision is explored in more detail in the corresponding documentation chapter.

## Future Improvements

Potential improvements to explore include:

- Multi-region deployment.
- CDN and edge caching for popular URLs.
- Database sharding as data volume grows.
- Redis high availability and clustering.
- Automated database failover.
- Advanced bot detection and abuse prevention.
- Distributed tracing and centralized observability.

## Project Status

<text>**Status:** System design documentation in progress.</text>

This repository focuses on the architectural design and engineering decisions behind a production-oriented URL shortening service. The design will continue to evolve as additional chapters are completed.

---

**Author:** [Your Name](https://github.com/parimal00)
