
Linkly — Scalable URL Shortener

A high-performance URL shortening platform built using Java 21, Spring Boot, PostgreSQL, Redis and Redpanda.

Linkly demonstrates how to design a read-heavy backend system where URL redirects are optimized for low latency while click analytics are processed asynchronously.

Architecture

flowchart TD
    Client --> Caddy
    Caddy --> Frontend[React Frontend]
    Caddy --> Backend[Spring Boot Backend]

    Backend --> Redis[(Redis Cache)]
    Backend --> PostgreSQL[(PostgreSQL)]
    Backend --> Redpanda[Redpanda Event Broker]

    Redpanda --> Consumer[Click Event Consumer]
    Consumer --> PostgreSQL

How it works

URL Shortening: A unique short code is generated using a PostgreSQL sequence and Base62 encoding.

Fast Redirects: Redis is checked first to retrieve the original URL. PostgreSQL acts as the fallback when the cache misses.

Asynchronous Analytics: Click events are published to Redpanda without blocking the redirect response.

Background Processing: A separate consumer processes click events and updates analytics.

Hourly Aggregation: Pre-aggregated hourly statistics make analytics queries more efficient.

Tech Stack

Component

Technology

Backend

Java 21, Spring Boot 3.5

Frontend

React 19, Vite

Database

PostgreSQL 16

Caching

Redis 7

Event Streaming

Redpanda

Build Tool

Gradle

Database Migrations

Flyway

Testing

JUnit 5, Testcontainers, Awaitility

Deployment

Docker Compose, AWS EC2

CI/CD

GitHub Actions, GitHub Container Registry

Key Engineering Concepts

1. Cache-Aside Pattern

Redis serves frequently accessed URLs.

PostgreSQL is queried only when the cache misses.

Negative caching prevents repeated database queries for invalid short codes.

Cache failures gracefully fall back to PostgreSQL.

2. Asynchronous Event Processing

Redirect requests publish click events to Redpanda.

Analytics processing happens independently through consumers.

Consumer lag does not directly block URL redirects.

Event delivery follows an at-least-once model.

3. Efficient Identifier Generation

PostgreSQL sequences generate unique numeric identifiers.

Base62 encoding converts these identifiers into compact short codes.

Avoids random-code collision checks.

4. Database Optimization

Atomic counter updates prevent read-modify-write race conditions.

Hourly rollups reduce the cost of analytics queries.

PostgreSQL upserts maintain aggregated statistics.

5. Reliability and Performance

Redis timeout configuration prevents long cache stalls.

Docker-based infrastructure simplifies local deployment.

Automated tests use real infrastructure through Testcontainers.

Performance Benchmarks

The original project documents the following k6 load-test results under a power-law traffic pattern, using 50 virtual users on a single node:

Metric

Reported Result

Throughput

~12,300 redirects/sec

P99 Latency

9.3 ms

Median Latency

~3 ms

Success Rate

100%

Cache Hit Rate

~100%

These are reported results from the upstream implementation, not independently verified benchmarks of this repository.

API Endpoints

Method

Endpoint

Description

POST

/api/shorten

Create a shortened URL

GET

/r/{shortCode}

Redirect to original URL

GET

/api/urls

List recent URLs

GET

/api/analytics/{shortCode}

Retrieve click analytics

GET

/api/analytics/{shortCode}/hourly

Retrieve hourly statistics

GET

/api/analytics/{shortCode}/referrers

Referrer breakdown

GET

/api/analytics/top

Most-clicked URLs

Getting Started

Prerequisites

Java 21

Docker and Docker Compose

Node.js and npm

Backend Setup

Start the dependencies:

docker compose up -d postgres redis kafka

Run the Spring Boot application:

./gradlew bootRun

Run tests:

./gradlew test

Frontend Setup

cd frontend
npm install
npm run dev

Run the Complete Stack

docker compose -f docker-compose.prod.yml up --build -d

Known Limitations

Sequential Base62 short codes are enumerable.

Click analytics use at-least-once event delivery, so duplicate events are possible.

The documented deployment uses a single application node.

Authentication and rate limiting are not implemented.

Referrer values are not normalized.

These limitations provide opportunities for further improvements.

Further Improvements

Potential extensions:

Add JWT-based authentication.

Implement API rate limiting.

Introduce idempotency keys for click events.

Add distributed application instances.

Improve monitoring with Prometheus and Grafana.

Implement URL expiration and custom aliases.
