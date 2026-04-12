---
title: overall-structure-diagram — sample-metrics-pipeline
type: diagram-detail
tags: [diagram, pipeline]
---

← [_overall-structure-diagram](_overall-structure-diagram.md)

## Table of Contents

- [Architecture Diagram](#architecture-diagram)
- [Notes](#notes)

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
