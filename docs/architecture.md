# Architecture

## Description

The framework models a belief system as a layered architecture. Each layer has a focused responsibility and well-defined interfaces to adjacent layers. This keeps a system coherent while allowing variation in emphasis, implementation, and community form. For terminology, see `docs/core-concepts.md`.

## Structure

Layers (from foundational to operational):

1. Core worldview
2. Ethical layer
3. Ritual layer
4. Narrative layer
5. Community layer
6. Governance layer
7. Psychological layer

Layering does not imply hierarchy of importance; it describes dependency flow. A system can evolve any layer, but changes to lower layers should be validated against all higher layers.

### Layer Diagram

```mermaid
flowchart TD
  A[Core Worldview] --> B[Ethical Layer]
  A --> C[Narrative Layer]
  B --> D[Ritual Layer]
  C --> D
  D --> E[Community Layer]
  E --> F[Governance Layer]
  A --> G[Psychological Layer]
  B --> G
  C --> G
  D --> G
  E --> G
  F --> G
```

### Module Relationship Diagram

```mermaid
flowchart LR
  CW[Cosmology] --> ETH[Ethics]
  CW --> NAR[Narratives]
  ETH --> RIT[Rituals]
  NAR --> RIT
  RIT --> COM[Community]
  COM --> GOV[Governance]
  CW --> PSY[Psychological Purpose]
  ETH --> PSY
  NAR --> PSY
  RIT --> PSY
  COM --> PSY
  GOV --> PSY
```

## Fields

A layered architecture description should include:

- Layer name
- Responsibility statement
- Inputs and outputs
- Constraints or invariants
- Validation rules and dependencies
- Known trade-offs

## Examples

- A contemplative system might keep Rituals minimal and place most identity in Ethics and Psychology.
- A civic system might treat Governance and Community as primary, while keeping Narratives sparse.

## Common Pitfalls

- Treating layers as silos with no interaction.
- Making Governance conflict with Ethics (see `docs/governance-model.md`).
- Adding Rituals that contradict the Core worldview or Narratives.
- Overloading a single layer to solve all social or psychological needs.
