---
title: component2
type: component
parent: service-sample1
tags: [component]
---

<details>
<summary>Claude Metadata</summary>

summary: "One sentence — what this component does."

links:
  - target: "[[Services/service-sample1/service-sample1]]"
    type: contained-by
    reason: "Belongs to service-sample1"
  - target: "[[Services/service-sample1/components/component1]]"
    type: flows-from
    reason: "Receives processed data from component1"

</details>

## Table of Contents

- [Links](#links)
- [Overview](#overview)
- [Implementation](#implementation)
- [Data Flow](#data-flow)

---

## Links

- [service-sample1](../service-sample1.md) — parent service
- [component1](component1.md) — upstream component

---

## Overview

What this component is — class name, role, and what it does.

---

## Implementation

- **File:** `src/path/to/Component2.java`
- **Class:** `Component2`
- **Key method:** `handle()` — L10–L55 — describe what it does

---

## Data Flow

What comes in, what goes out, and where.
