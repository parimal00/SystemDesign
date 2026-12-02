# System Design Portfolio

A collection of system design case studies exploring how to architect scalable, reliable, and distributed software systems.

This repository documents the design of real-world applications and platforms, focusing on architectural decisions, scalability challenges, data management, performance optimization, and reliability.

The goal is to develop a deeper understanding of how large-scale systems are designed, built, and operated.

## System Designs

### 1. URL Shortener — Shortly

<badge color="success">In Progress</badge>

A scalable URL shortening service designed to handle high-volume redirects, maintain reliable URL mappings, and process click analytics asynchronously.

**Key concepts explored:**
- Database design and indexing
- Base62 short-code generation
- Redis caching and cache invalidation
- MySQL primary-replica architecture
- Horizontal scaling and load balancing
- Asynchronous processing with queues
- Consistency, reliability, and fault tolerance

**Documentation:** [Explore Shortly](./url-shortener/README.md)

## Design Approach

Each system design follows a structured approach to understanding and solving architectural problems.

The exact chapters may vary depending on the system, but the general methodology includes:

1. **Requirements Analysis** — Identify functional and non-functional requirements.
2. **Capacity Estimation** — Estimate traffic, storage, and resource requirements.
3. **Database Design** — Define entities, relationships, indexes, and data access patterns.
4. **High-Level Architecture** — Identify services and how they communicate.
5. **Core Request Flows** — Understand the critical operations and data flow.
6. **Scalability and Performance** — Explore caching, replication, partitioning, and horizontal scaling.
7. **Consistency and Data Management** — Handle transactions, concurrency, and distributed data consistency.
8. **Reliability and Fault Tolerance** — Design for failures, recovery, and high availability.
9. **Security and Abuse Prevention** — Protect the system against malicious activity.
10. **Monitoring and Observability** — Understand system health and operational performance.
11. **Trade-offs and Future Improvements** — Evaluate architectural decisions and possible alternatives.

## Core Areas of Focus

Across these case studies, I aim to explore:

- Distributed systems
- Database architecture and optimization
- Caching strategies
- Message queues and asynchronous processing
- Horizontal and vertical scaling
- Load balancing
- Replication and partitioning
- Consistency and concurrency control
- Fault tolerance and disaster recovery
- API design and service communication
- Monitoring and observability

## Repository Structure

Each system design has its own directory containing its overview, requirements, architecture diagrams, and detailed technical documentation.

```text
system-design/
├── README.md
├── url-shortener/
├── youtube/
├── instagram/
└── e-commerce/
```

## Purpose

This repository serves as an ongoing learning and engineering portfolio.

Rather than focusing only on theoretical definitions, each case study explores practical architectural decisions, possible failure scenarios, scalability bottlenecks, and the trade-offs involved in designing real-world systems.

The designs will evolve as I explore more complex distributed systems concepts.

---

**Author:** [Your Name](https://github.com/yourusername)