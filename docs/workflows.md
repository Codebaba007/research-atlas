# Workflows

This document visualizes the core research workflows using Mermaid diagrams.

## 1. Knowledge Lifecycle
The main pipeline from Curiosity to Publication.

```mermaid
flowchart LR
    Curiosity --> Queue[Reading Queue]
    Queue --> Workspace
    Workspace --> Journal
    Journal --> Review[Paper Review]
    Review --> Concept
    Review --> Question
    Question --> RabbitHole[Rabbit Hole]
    RabbitHole --> Gap[Research Gap]
    Gap --> Idea
    Idea --> Project[Research Project]
    Project --> Draft
    Draft --> Pub[Publication]
```

## 2. Paper Reading Workflow
How to process a single piece of literature.

```mermaid
flowchart TD
    Find[Find Paper] --> Queue[Add to Queue]
    Queue --> Read[Apply 3-Pass Method]
    Read --> Journal[Log in Journal]
    Journal --> Extract[Extract Knowledge]
    Extract --> Concepts
    Extract --> Questions
    Extract --> Gaps
```

## 3. Literature Review Workflow
How to map a domain.

```mermaid
flowchart TD
    Scope[Define Scope] --> Search[Systematic Search]
    Search --> Read[Read & Note]
    Read --> Group[Thematic Grouping]
    Group --> Map[Create Literature Map]
    Map --> Write[Synthesize & Write]
```

## 4. Research Project Workflow
From gap to submission.

```mermaid
flowchart LR
    Gap[Identify Gap] --> Idea[Generate Idea]
    Idea --> Proposal[Draft Proposal]
    Proposal --> Exp[Run Experiments]
    Exp --> Draft[Write Draft]
    Draft --> Submit[Conference Submission]
```

## 5. Weekend Session Workflow
A standard operational session.

```mermaid
flowchart TD
    Start[Open Workspace] --> Queue[Check Queue]
    Queue --> Read[Read 1 Paper]
    Read --> Journal[Write Journal Entry]
    Journal --> Extract[Extract 2 Concepts]
    Extract --> Done[Commit & Push]
```
