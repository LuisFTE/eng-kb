---
title: overall-structure-diagram — sample-metrics-pipeline
type: diagram
tags: [diagram, pipeline]
---

<details>
<summary>Claude Metadata</summary>

summary: "Architecture diagram for sample-metrics-pipeline — top-level nodes only."

links:
  - target: "[[Pipelines/sample-metrics-pipeline/sample-metrics-pipeline]]"
    type: depicts
    reason: "This diagram belongs to sample-metrics-pipeline"
  - target: "[[Services/service-sample1/service-sample1]]"
    type: depicts
    reason: "service-sample1 is a node in this pipeline"

</details>

## Table of Contents

- [Links](#links)
- [Architecture Diagram](#architecture-diagram)
- [Notes](#notes)

---

## Links

- [sample-metrics-pipeline](sample-metrics-pipeline.md) — parent pipeline
- [service-sample1](../../Services/service-sample1/service-sample1.md)

---

## Architecture Diagram

```mermaid
flowchart LR
    service-sample1 --> kafka-topic1
    kafka-topic1 --> service-sample2
    service-sample2 --> Sample-DB1
```

---

## Notes

Diagram shows top-level nodes only. For component-level detail navigate into each service note.
