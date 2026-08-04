# Repository Architecture

This document maps the structural architecture of the repository to the knowledge lifecycle.

## Architecture Map

```mermaid
graph TD
    subgraph Learning
        M[meta/]
        P[playbooks/]
    end
    
    subgraph Input
        J[journals/]
        R[reading-queue/]
    end
    
    subgraph Processing
        PP[papers/]
        C[concepts/]
        Q[questions/]
        RH[rabbit-holes/]
        MAP[maps/]
    end
    
    subgraph Output
        G[gaps/]
        I[ideas/]
        PRJ[projects/]
        PUB[publications/]
    end
    
    Input --> Processing
    Processing --> Output
    Learning -.-> Input
```

## Directory Mapping

| Directory | Lifecycle Position | Purpose |
|---|---|---|
| `meta/` | N/A (Meta) | Documentation on how to conduct research |
| `playbooks/` | N/A (Meta) | Actionable step-by-step guides |
| `journals/` | Input | Chronological capture of raw thought |
| `papers/` | Processing | Deep reviews of individual literature |
| `concepts/` | Processing | Canonical definitions of terminology |
| `questions/` | Processing | Unresolved inquiries demanding investigation |
| `rabbit-holes/` | Processing | Exploratory tangents and deep dives |
| `maps/` | Processing | Visual and thematic groupings of literature |
| `gaps/` | Output | Identified missing links in current literature |
| `ideas/` | Output | Proposed solutions to specific gaps |
| `projects/` | Output | Active execution of ideas |
| `publications/` | Output | Finalized outputs sent to venues |
