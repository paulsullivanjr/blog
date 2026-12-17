---
title: "Distributed Queue"
summary: "A job queue that runs as one service across a three-node Elixir cluster, with RabbitMQ ingestion, backpressure and telemetry."
weight: 6
---

A job queue that behaves as a single logical service across a three-node BEAM cluster. Jobs arrive over HTTP or RabbitMQ, land in one cluster-wide queue, and run on whichever node the cluster chooses. Any node can answer any request.

- **Clustering:** libcluster connects the nodes; Horde keeps the queue a cluster-wide singleton and places workers
- **Ingestion:** Broadway consumes RabbitMQ with backpressure, so demand sets the rate, not publishing speed
- **Observability:** every job state change emits a telemetry event, broadcast across nodes with `:pg`
- **Stack:** Elixir, Phoenix, Horde, Broadway, RabbitMQ, Docker Compose
- **Code:** [github.com/paulsullivanjr/distributed_queue](https://github.com/paulsullivanjr/distributed_queue)
