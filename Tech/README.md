# Tech

Technology instances the team's services depend on — databases, message brokers, stream processors, infrastructure, etc.

## Convention

Structure emerges as notes are added. General pattern:

```
Tech/
  <Technology>/           ← e.g. Postgres, Kafka, Flink, Redis, Kubernetes
    <instance-name>/
      <instance-name>.md  ← overview, connection details, who uses it
      <sub-components>/   ← e.g. Tables/, Topics/, Consumer-Groups/
        <item>.md
```

Each note follows the standard file template (Claude metadata block, human links, content).

Link tech notes into the services and pipelines that use them.
