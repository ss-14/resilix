# Resilix

Resilix is a planned **self-healing HTTP reverse proxy and container controller** written in Go. It will give developers running multiple copies of a service one HTTP entry point. When a replica fails, Resilix will route traffic to the remaining healthy replicas, restore capacity, and record why it made each routing and restart decision.

> **Status — v1.0 in development.** The flows and targets below describe the planned release.

## Getting started

The first milestone is a local demo with three echo replicas behind one proxy. The release will include a single setup command and an example request that identifies the replica that served it. There is no runnable setup command yet.

## Request flow

```mermaid
flowchart TD
    A[Client request] --> B{Valid route?}
    B -->|No| C[Reject request]
    B -->|Yes| D{Within client limit?}
    D -->|No| E[Rate limit response]
    D -->|Yes| F{Public cache hit?}
    F -->|Yes| G[Serve cached response]
    F -->|Miss or ineligible| H{Ready replica with circuit permitting traffic?}
    H -->|No| I[Return HTTP 503]
    H -->|Yes| J[Select replica and forward once]
    J --> K[Update counters and stream outcome]
    L[Background health probes] --> M[Registry snapshot]
    M --> H
```

Each upstream request has a **five-second deadline** and a single attempt. If a replica fails while handling a request, that request may fail. Resilix will use updated readiness and circuit state to guide subsequent requests. Health probes and container restarts run independently of request handling.

## How recovery works

Consider three replicas, A, B, and C, serving traffic. If B stops responding, the expected sequence is as follows.

1. Background probes detect the failure. Once B crosses the failure threshold, the registry marks it unready.
2. The balancer excludes B. A and C continue serving requests while their circuits permit traffic.
3. The recovery controller asks Docker to restart B, applying backoff if repeated attempts are needed.
4. B becomes eligible for traffic again after it passes the readiness checks and its circuit allows traffic.

The event history should let an operator reconstruct when B stopped receiving traffic, why a restart occurred, and when B returned to service. The release demo will pair a short recording of this sequence with a healthy baseline run.

## Architecture and scope

Resilix v1 targets **one Linux host or a local Docker environment**. The host and proxy are each a single point of failure. Multi-host consensus, public deployment, and general-purpose scheduling are outside v1 scope.

| Component | Planned responsibility |
| --- | --- |
| Go proxy | Validate routes, enforce traffic policies, select replicas, and forward HTTP requests |
| Go controller | Probe replicas, maintain readiness, and manage recovery, scaling, and rolling updates through Docker |
| React console | Display replica state, traffic, and recovery events through the management API |
| Prometheus | Collect traffic, latency, and recovery metrics |
| Redis | Share cached public responses |
| PostgreSQL | Preserve event history for reviewing routing and restart decisions |

### Operating rules

- **Access.** Bind management endpoints to loopback and allow only configured upstream destinations. Keep Docker access in the controller, outside the proxy handler and web client.
- **Configuration.** Read configuration at startup. Reject invalid durations, empty addresses, and contradictory scaling bounds. Keep credentials outside the repository.
- **Logging.** Record the request ID, replica ID when applicable, elapsed time, and outcome in structured logs. Exclude credentials, query strings, and payloads.
- **Shutdown.** Stop accepting new requests, drain in-flight requests for up to 30 seconds, cancel workers, and close idle connections. Test shutdown while a slow request is in progress.

## Build milestones

| Milestone | Work | Demonstration |
| --- | --- | --- |
| 01 · Working proxy | RX-01–06 · Go concurrency, HTTP networking, Docker basics, service registry, reverse proxy, container control | Reach three echo replicas through one entry point |
| 02 · Self-healing core | RX-07–12 · Health checks, load balancing, auto-recovery, observability, live dashboard, failure simulation | Compare a healthy run with a recorded outage and recovery |
| 03 · Traffic policies | RX-13–15, RX-18 · Circuit breaker, rate limiting, adaptive routing, shared cache | Measure latency and availability with each policy enabled independently |
| 04 · Lifecycle and release | RX-16–17, RX-19–20 · Auto-scaling, rolling updates, event history, release checks | Reproduce a failed update, verify rollback, and publish the benchmark suite |

## Release targets

These are proposed acceptance targets. Measurements are pending and will be published separately.

| Metric | Target | Test condition |
| --- | ---: | --- |
| Successful responses | ≥ 99% | During a single-replica outage |
| Failure detection time | ≤ 4 s | From failure to detection |
| Recovery time | ≤ 15 s | From failure to restored capacity |
| Added p99 latency | < 10 ms | Proxied p99 minus direct echo p99 at 100 requests/s |

### Evidence to publish

- [ ] One-command setup, example echo request, and short recovery recording
- [ ] Decision records for snapshot locking, readiness thresholds, and restart backoff, each explaining a rejected alternative and its trade-offs
- [ ] Raw k6 results, host specifications, and reproducible benchmark commands
- [ ] Failure report covering outage behavior, rollback, and the limits of the single-host design

## Repository layout

| Path | Purpose |
| --- | --- |
| `cmd/resilix/` | Go application entry point |
| `internal/` | Proxy, registry, traffic policies, health, recovery, runtime, scaling, metrics, and management API |
| `services/echo/` | Echo service for local demos and benchmarks |
| `configs/` and `deploy/` | Configuration examples and deployment files |
| `web/` | React operator console |
| `tests/` | Integration, failure, shutdown, and performance tests |
| `docs/` | Decision records, recovery recordings, and release evidence |
