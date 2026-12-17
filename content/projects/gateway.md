---
title: "API Gateway"
summary: "An API gateway in Elixir and Phoenix with dynamic routing, circuit breakers, rate limiting and live monitoring dashboards."
weight: 7
---

An API gateway that routes and proxies requests to backend services, built to explore OTP design and resilience patterns.

- **Routing:** backend services registered in PostgreSQL, with path-based routing and wildcards
- **Resilience:** a three-state circuit breaker (closed, open, half-open) with automatic recovery, health checks every 10 seconds, and per-IP token-bucket rate limiting in ETS
- **Observability:** request logs with correlation IDs, and live metrics (requests per second, P50/P95/P99 latency, error rates)
- **Dashboards:** Phoenix LiveView pages for services, circuits, logs and metrics, updated in real time over PubSub
- **Stack:** Elixir, Phoenix LiveView, PostgreSQL, ETS
- **Code:** [github.com/paulsullivanjr/gateway](https://github.com/paulsullivanjr/gateway)
