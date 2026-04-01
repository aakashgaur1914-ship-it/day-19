# FastAPI Redis Caching & Advanced Integration

This project demonstrates how to integrate Redis with FastAPI for high-performance caching, rate limiting, and real-time features.

## 🚀 Key Features

- **Custom Caching Decorator**: A robust `@cached` decorator implemented from scratch using `redis.asyncio`.
- **Cache-Aside Pattern**: Implemented for product listings and user profiles.
- **Dynamic Invalidation**: Intelligent cache clearing when data is updated.
- **Rate Limiting**: Redis-backed middleware to protect the API from abuse (IP-based).
- **Real-Time Pub/Sub**: Demonstration of Redis as a message broker.
- **Monitoring**: Admin endpoints to track Redis memory usage and cache stats.
- **Dockerized**: Fully orchestrated with Docker Compose for easy setup.

## 🛠 Tech Stack

- **Framework**: FastAPI
- **Cache/Broker**: Redis (v7.0)
- **Client**: `redis-py` (async)
- **Containerization**: Docker & Docker Compose

## 🏃 Getting Started

### Prerequisites
- Docker & Docker Compose installed on your machine.

### Installation
1. Clone the repository/Copy the files.
2. Run the application using Docker Compose:
   ```bash
   docker-compose up --build
   ```
3. Access the API at `http://localhost:8000`.
4. Open the interactive documentation at `http://localhost:8000/docs`.

## 📈 Caching Strategy

### 1. Custom Decorator (`@cached`)
The `@cached` decorator (found in `app/core/cache.py`) automatically:
- Generates a unique key based on the function name and arguments.
- Handles JSON serialization/deserialization.
- Implements graceful degradation (if Redis is down, it falls back to the database).

### 2. Invalidation
When an update occurs (e.g., `PUT /api/v1/products/{id}`), we use a pattern-based invalidation:
```python
await invalidate_cache_pattern("*list_products*")
```
This ensures users always see consistent data after changes.

### 3. Performance Difference
- **Cache Miss / No Cache**: ~1.0s (Simulated DB Latency)
- **Cache Hit**: ~0.005s - 0.01s (Redis Response Time)
- **Result**: ~100x improvement in response time.

## 🛡 Rate Limiting
The API includes a rate-limiting middleware (`app/core/middleware.py`). By default, it's set to **5 requests per minute** for demonstration purposes. Exceeding this will return a `429 Too Many Requests` status.

## 📊 Monitoring
Visit `http://localhost:8000/api/v1/admin/stats` to see live Redis memory stats and key counts.
