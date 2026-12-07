---
title: 'Prometheus Deep Dive: Pull Model, TSDB, and PromQL'
description: >-
  Master Prometheus internals from the scraper and WAL to TSDB blocks and PromQL
  cardinality traps. Written for engineers scaling observability.
pubDate: '2026-12-07'
tags:
  - prometheus
  - observability
  - golang
  - sre
  - architecture
category: observability
draft: false
aiAssisted: true
readingTime: 5
linkedinHook: >-
  Most production Prometheus setups are quietly burning money on memory because
  nobody understands how the TSDB actually writes blocks.
linkedinBody: >-
  I broke down the exact architecture of the scrape loop, write-ahead logs, and
  PromQL cardinality explosions so your metrics pipeline stops paging you at 3
  AM.
---
## Introduction & Hook

Your cluster hits a traffic spike and your metrics system goes completely dark right when you need it most. You log into Grafana and see flat lines, or worse, an out of memory panic in the Prometheus container logs. The culprit is almost never the application code. It is a fundamental mismatch between how metrics engines store time-series data and how your microservices generate labels. 

Observability tools break down when engineers treat them as black boxes. Prometheus is popular because its design is brutally simple on the surface, but that simplicity hides complex mechanics underneath. You send plain text metrics over HTTP and query them with a functional language. Underneath that HTTP handler lies a custom time-series database engineered around immutable disk blocks, memory-mapped files, and append-only logs. Understanding this architecture transforms you from someone who restarts crashed monitoring pods into an engineer who designs systems that never drop a data point.

## How it Works (The Visual Example)

Imagine a security guard walking down a hallway every fifteen seconds, checking clipboards on every office door. That guard is the **pull model**. Your application code exposes an HTTP endpoint on port eighty-eight-eighty, serving an ASCII text payload of current values. Prometheus does not wait for applications to push data into a collector. It reaches out, grabs the snapshot, and brings it home. 

Once the scraper ingests those metrics, they enter the **write-ahead log** or WAL. This is a sequential append-only file sitting on disk. Before any data goes into long-term storage, it gets written here to survive a sudden kernel panic or power loss. Every two hours, Prometheus takes everything in memory, compresses it, and flushes it to disk as an immutable **block**. 

Think of a block as a self-contained mini-database. Inside that block, you find a **chunk** directory holding the actual floating-point metric values, an index file mapping label strings to internal series IDs, and a metadata file. Because these blocks are immutable, Prometheus never has to lock a table or worry about write contention. It just opens the files, reads the compressed chunks, and evaluates your queries.

## Real-world Use Cases

Prometheus shines brightest in dynamic cloud-native environments where infrastructure scales up and down constantly. 

* Ephemeral container tracking in Kubernetes clusters where target discovery happens via service discovery integrations.
* High-frequency operational alerting where failure detection must happen within seconds of a threshold breach.
* Aggregating multi-dimensional resource utilization across thousands of stateless microservices.

It becomes an anti-pattern the moment you point it at high-cardinality payloads, like tracking individual user sessions, UUIDs, or raw database primary keys. 

## Implementation & Code

Here is how a naive metrics endpoint breaks down under scale, contrasted with a production-ready pattern. When writing custom exporters or instrumenting code, developers often include dynamic fields in label values. 

```go
// NAIVE APPROACH: This creates thousands of unique series per minute,
// leading to memory exhaustion in the Prometheus TSDB index.
func handleMetricsNaive(w http.ResponseWriter, r *http.Request) {
    userID := r.URL.Query().Get("user_id")
    // DANGER: Passing a high-cardinality parameter directly into a metric label
    fmt.Fprintf(w, "http_requests_total{user_id=\"%s\",method=\"GET\"} 1\n", userID)
}

// PRODUCTION-READY APPROACH: Bound your label space tightly. 
// Use static categories, HTTP status classes, and route names instead of user IDs.
var requestCounter = prometheus.NewCounterVec(
    prometheus.CounterOpts{
        Name: "http_requests_total",
        Help: "Total HTTP requests partitioned by status and route.",
    },
    []string{"handler", "status_class"},
)

func init() {
    prometheus.MustRegister(requestCounter)
}

func handleMetricsProduction(w http.ResponseWriter, r *http.Request) {
    // We normalize the path to prevent route variations from creating new series
    route := normalizeRoute(r.URL.Path)
    statusClass := getStatusClass(r.Response.StatusCode)
    
    requestCounter.WithLabelValues(route, statusClass).Inc()
}
```

The naive implementation destroys the Prometheus index because every new user ID creates a brand-new time series. The production approach keeps the label combinations finite, ensuring the TSDB index remains small and index lookups stay fast.

## Senior-Level Insights & Gotchas

The most common failure mode in mature systems is the **cardinality explosion**. New engineers love adding labels for granular debugging, such as email addresses, client IP addresses, or fine-grained timestamps. Every unique combination of label keys and values creates a distinct time series. If you multiply ten endpoints by five methods, three status codes, and ten thousand user IDs, you suddenly force Prometheus to track one and a half million active series in memory. The index grows, compaction slows down, and memory consumption spikes until the Linux out-of-memory killer terminates the process.

Another silent killer is **head chunk fragmentation**. Prometheus keeps the active two-hour block in memory inside the head block. If your scrape interval is too aggressive or your retention settings are misconfigured for your disk I/O capabilities, the head block spends more time flushing chunks than serving queries. 

To combat expensive queries across raw series, use **recording rules**. Instead of evaluating a complex aggregation like `sum(rate(http_requests_total[5m])) by (app, namespace)` on every dashboard refresh, a recording rule pre-calculates that expression during every scrape interval and saves it as a new metric. Your dashboards then read the pre-computed series instantly, keeping database CPU utilization low.

## Summary & Production Checklist

* Audit your metric labels and remove any field with a high cardinality, such as user IDs, request bodies, or raw timestamps.
* Verify your scrape intervals and retention settings match your underlying disk IOPS and available RAM.
* Implement recording rules for expensive queries that power your core team dashboards.
* Monitor `prometheus_tsdb_head_series` and `prometheus_tsdb_head_chunks` to catch memory leaks before they crash your pods.
* Ensure your Alertmanager configuration includes proper grouping and inhibition rules to prevent alert fatigue during cascading outages.
