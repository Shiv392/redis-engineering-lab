# Redis Engineering Lab

A hands-on backend engineering project focused on understanding, reproducing, and solving real-world Redis production problems using Java, Spring Boot, Docker, PostgreSQL, and Grafana k6.

## 🎯 Project Objective

Redis is widely used in backend systems for caching, distributed coordination, and asynchronous processing. However, using Redis in production introduces challenges related to performance, reliability, memory management, concurrency, and failure handling.

The objective of this project is to:

- Understand common Redis production problems.
- Reproduce these problems through practical implementations.
- Implement suitable solutions and engineering patterns.
- Measure performance before and after optimization.
- Understand trade-offs behind different solutions.
- Perform load testing using Grafana k6.

This is not just a Redis implementation project. It is an engineering lab for exploring how Redis behaves under real-world workloads.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Java 21 | Backend development |
| Spring Boot | Application framework |
| Spring Data Redis | Redis integration |
| Redis | Caching and distributed coordination |
| PostgreSQL | Persistent database |
| Docker & Docker Compose | Local infrastructure |
| Grafana k6 | Load testing |
| Spring Boot Actuator | Application metrics |

## 🏗️ Architecture

```text
                 Grafana k6
                     |
                     | HTTP Requests
                     v
              Spring Boot API
                     |
              +------+------+
              |             |
              v             v
            Redis       PostgreSQL
          (Docker)       (Docker)
```

The application will initially run locally, while Redis and PostgreSQL will run using Docker Compose.

## 📚 Production Scenarios

The following scenarios are planned for implementation:

### 1. Caching Problems

- [ ] Cache Stampede
- [ ] Cache Penetration
- [ ] Cache Avalanche
- [ ] Stale Cache
- [ ] Cache Invalidation
- [ ] Hot Keys

### 2. Redis Performance & Memory

- [ ] Big Keys
- [ ] Memory Eviction Policies
- [ ] Slow Commands
- [ ] Connection Pool Exhaustion

### 3. Reliability & Failure Handling

- [ ] Redis Connection Failure
- [ ] Redis Restart and Recovery
- [ ] Cache Fallback Strategies
- [ ] Redis Persistence and Data Recovery

### 4. Distributed Coordination

- [ ] Distributed Locking
- [ ] Lock Expiration and Ownership
- [ ] Concurrent Request Handling

*Scenarios may be expanded as the project evolves.*

## 🧪 Implementation Strategy

Every production scenario will follow the same workflow:

1. **Understand the Problem** – Identify why the issue occurs and how it affects a real-world application.
2. **Reproduce the Problem** – Implement a scenario that demonstrates the issue.
3. **Measure Baseline Performance** – Run load tests using Grafana k6.
4. **Implement the Solution** – Apply an appropriate Redis pattern or optimization.
5. **Measure Optimized Performance** – Run the same workload again.
6. **Compare Results** – Analyze latency, throughput, error rate, and database load.
7. **Document Findings** – Explain the solution, trade-offs, and limitations.

## 📊 Load Testing

Grafana k6 will be used to simulate concurrent traffic and evaluate application performance.

Metrics to observe:

- Requests per second (RPS)
- Average response time
- P95 and P99 latency
- Failed request percentage
- Database query count
- Redis cache hit/miss behaviour

The objective is to compare application behaviour before and after implementing each solution using the same test conditions.

## 📁 Project Structure

```text
redis-engineering-lab/
│
├── src/main/java/
│   └── com/redisengineering/redisengineeringlab/
│       ├── config/
│       ├── common/
│       └── features/
│           ├── stampede/
│           ├── penetration/
│           ├── avalanche/
│           ├── stale_cache/
│           ├── cache_invalidation/
│           ├── hot_key/
│           ├── big_key/
│           ├── memory_eviction/
│           ├── connection_exhaustion/
│           ├── distributed_lock/
│           └── redis_failure/
│
├── load-tests/
│   ├── stampede.js
│   ├── penetration.js
│   ├── avalanche.js
│   └── hot-key.js
│
├── monitoring/
│
├── docker-compose.yml
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Java 21
- Maven
- Docker
- Docker Compose
- Grafana k6

### Run Infrastructure

```bash
docker compose up -d
```

### Run Spring Boot Application

```bash
./mvnw spring-boot:run
```

### Run Load Tests

```bash
k6 run load-tests/stampede.js
```

## 📈 Expected Outcomes

By completing this project, the goal is to gain practical experience in:

- Redis caching strategies and failure scenarios.
- Distributed locking and concurrent request management.
- Cache reliability and fallback mechanisms.
- Redis performance and memory optimization.
- Backend load testing and performance analysis.
- Engineering trade-offs in production systems.

## 💡 Project Philosophy

**Don't just use Redis. Understand what can go wrong when Redis is used in production, reproduce it, solve it, and measure the difference.**

---

**Status:** 🚧 In Progress

**Focus:** Practical Redis Production Engineering
