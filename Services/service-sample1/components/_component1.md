---
title: component1
type: component
parent: service-sample1
tags: [component]
---

<details>
<summary>Claude Metadata</summary>

summary: "One sentence — what this component does (e.g. publishes X to Y, consumes Z from W)."

links:
  - target: "[[Services/service-sample1/_service-sample1]]"
    type: contained-by
    reason: "Belongs to service-sample1"
  - target: "[[Services/service-sample1/components/_component2]]"
    type: flows-to
    reason: "Passes processed data to component2"

</details>

## Links

- [_service-sample1](../_service-sample1.md) — parent service
- [_component2](_component2.md) — downstream component
- [Detail](component1.md) — full component documentation
