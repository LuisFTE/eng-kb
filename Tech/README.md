# Tech

Technology the team's services depend on — organized into three categories.

```
Tech/
  Infrastructure/     ← Kafka, Postgres, Flink, Redis, Kubernetes, etc.
  Languages/          ← Kotlin, Python, Java, etc.
  Build-Tools/        ← Gradle, Maven, etc.
```

---

## Infrastructure Convention

Instances of infrastructure the team runs or depends on.

```
Tech/Infrastructure/
  <Technology>/
    <instance-name>/
      <instance-name>.md    ← overview, connection details, who uses it
      <sub-components>/     ← Tables/, Topics/, Consumer-Groups/, etc.
        <item>.md
```

Links bidirectionally into services and pipelines that use it.

---

## Languages Convention

Reference notes for programming languages used across the team's services.

```
Tech/Languages/
  <language>/
    <language>.md    ← pros, cons, where useful, tooling
```

Links unidirectionally to services written in that language. Services do not link back.

---

## Build-Tools Convention

Reference notes for build systems and tooling used across the team's services.

```
Tech/Build-Tools/
  <tool>/
    <tool>.md    ← pros, cons, where useful, plugins/ecosystem
```

Links unidirectionally to services that use it. Services do not link back.

---

All notes follow the standard file template — Claude metadata block, TOC, then content.
