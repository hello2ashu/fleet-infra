<!-- git-diagrams:dea1e83fb582ab0d -->
# Architecture

This repository contains DevOps training infrastructure and GitOps configurations managed by Flux CD. The runtime workflow involves Flux bootstrap components reconciling cluster state defined in the manifests.

```mermaid
flowchart TD
  subgraph G1["GitOps Source"]
    n0["Git Repository"]:::k_external
  end
  subgraph G2["Flux CD"]
    n1["Flux Sync Controller<br/>[gotk-sync.yaml]"]:::k_service
    n2["Flux Gotk Components<br/>[gotk-components.yaml]"]:::k_service
    n3["Kustomize Engine<br/>[kustomization.yaml]"]:::k_service
  end
  subgraph G3["Target Infrastructure"]
    n4[("Kubernetes Cluster")]:::k_datastore
  end
  n0 -->|"syncs manifests from"| n1
  n1 -->|"builds configuration with"| n3
  n2 -->|"reconciles cluster state"| n4
  classDef k_client fill:#2e1065,stroke:#a78bfa,color:#ede9fe
  classDef k_service fill:#1e1b4b,stroke:#818cf8,color:#e0e7ff,stroke-width:2px
  classDef k_provider fill:#422006,stroke:#d4a72c,color:#fef3c7
  classDef k_external fill:#0c4a6e,stroke:#38bdf8,color:#e0f2fe
  classDef k_datastore fill:#431407,stroke:#f59e0b,color:#fde68a
  classDef k_sync fill:#052e16,stroke:#22c55e,color:#dcfce7
  classDef k_job fill:#450a0a,stroke:#f87171,color:#fee2e2
  classDef k_config fill:#1c2028,stroke:#64748b,color:#e2e8f0
  classDef k_other fill:#1c2028,stroke:#475569,color:#cbd5e1
```
