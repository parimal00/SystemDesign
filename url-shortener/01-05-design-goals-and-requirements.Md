# Shortly — URL Shortener System Design

## 1. Overview

Shortly is a URL shortening service that converts long URLs into short, shareable links.

Users can create shortened URLs, optionally choose custom short codes, and track how frequently their links are accessed.

The system is designed to handle a read-heavy workload, where URL redirection requests significantly outnumber URL creation requests.

## 2. Design Goals

- Provide fast and reliable URL redirection.
- Support custom and automatically generated short codes.
- Handle high volumes of redirect traffic.
- Maintain URL uniqueness.
- Provide click analytics through asynchronous processing.
- Scale application servers horizontally.
- Minimize database load through caching.

## 3. Functional Requirements

The system should support the following features:

### 3.1 URL Creation
- Users can submit a long URL and receive a shortened URL.
- The system automatically generates a unique short code.
- Users can optionally specify a custom short code.
- Each short code must be unique across the system.

### 3.2 URL Redirection
- When a user visits a shortened URL, the system redirects them to the original destination.
- Inactive or expired URLs must not redirect users.
- Frequently accessed URL mappings should be served through caching.

### 3.3 URL Management
- Authenticated users can view their shortened URLs.
- Users can deactivate or delete their shortened URLs.
- Users can set an expiration date for a shortened URL.

### 3.4 Click Analytics
- The system records click events for shortened URLs.
- Users can view click statistics for their URLs.
- Analytics processing should happen asynchronously to avoid slowing down redirects.

## 4. Non-Functional Requirements

### 4.1 Availability
The service should target 99.9% availability to ensure users can access shortened URLs reliably.

### 4.2 Performance
- URL creation should complete within 300 ms.
- URL redirection should complete within 100 ms.
- Analytics retrieval should complete within 500 ms.

### 4.3 Scalability
The system should support:
- 1 million registered users.
- 10 million stored URLs.
- 1 million new URLs per day.
- 100 million redirects per day.

Application servers should scale horizontally to handle increasing traffic.

### 4.4 Reliability
- Short codes must remain unique.
- URL mappings should be persisted reliably.
- Temporary application server failures should not make the entire service unavailable.
- Analytics events should be processed reliably through asynchronous workers.

### 4.5 Consistency
- Short-code uniqueness must be enforced at the database level.
- URL creation and updates should be reflected correctly in the system.
- Cache invalidation should occur when a URL is deactivated or modified.

## 5. Capacity Estimation

### 5.1 Traffic Estimates

Assumptions:

| Metric | Estimate |
|---|---:|
| New URLs per day | 1 million |
| Redirects per day | 100 million |
| Total stored URLs | 10 million |
| Registered users | 1 million |

### 5.2 Read-to-Write Ratio

URL creation represents write operations, while URL redirection represents read operations.

- Writes: 1 million per day
- Reads: 100 million per day

Read-to-write ratio:

100M / 1M = 100:1

The system is therefore heavily read-oriented.

### 5.3 Average Requests Per Second

Average redirect requests:

100,000,000 / 86,400 = approximately 1,157 requests/second.

Average URL creation requests:

1,000,000 / 86,400 = approximately 12 requests/second.

### 5.4 Peak Traffic Estimation

Assuming peak traffic is five times the average traffic:

1,157 × 5 = approximately 5,785 redirect requests/second.

This peak estimate helps us plan application server capacity and caching infrastructure.

### 5.5 Storage Estimation

Assuming each URL record consumes approximately 500 bytes:

10,000,000 × 500 bytes = 5 GB.

This is raw estimated storage for URL records only. Actual storage will be higher due to indexes, database overhead, backups, and replication.