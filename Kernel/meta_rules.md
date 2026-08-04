# Nulliverse Kernel

## Meta-Rules (PERMANENT — these never change)

### 1. Genesis (Seed Rule)
- **Type**: PAIR (operates on connected node pairs)
- **Condition**: Always fires (all-ones condition vector)
- **Effect**: Combines states of interacting nodes via matrix transformation
- **Mutable**: false (eternal)

### 2. Novelty (Meta-Mechanism)
- **Not a Rule object** — built into the MetaRuleEngine
- **Effect**: When an interaction produces a never-before-seen state, 
  creates a new Rule with random transformation weights
- **Purpose**: Birth of new "physics" in the universe

### 3. Decay (Meta-Mechanism)
- **Not a Rule object** — built into the MetaRuleEngine
- **Effect**: Rules that haven't fired for a long time slowly degrade.
  When their transformation norm drops below threshold, they are deleted.
- **Purpose**: Death of unused "physics"

## Invariants (NEVER violated)

1. Time only moves forward (monotonically increasing tick counter)
2. History is append-only (events are never deleted or modified)
3. Every state is causally derived from previous states
4. Node/Rule/Event IDs are unique and monotonically increasing
5. Seed rules cannot be modified or deleted

## Configuration at Birth

- Initial Nodes: 1000
- State Dimensions: 8
- Born: 2026-08-04 23:39:52
