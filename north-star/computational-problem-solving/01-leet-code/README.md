# LeetCode — Computational Problem Solving

## Purpose

Develop transferable computational reasoning through deliberate exploration of algorithms, data structures, and problem-solving patterns. The objective is not to memorize solutions, accumulate completed problems, or prepare for interviews, but to become capable of reasoning about unfamiliar computational problems.

## Guiding Principles

- Prioritize depth of understanding over the number of problems completed.
- Reason independently before consulting existing solutions; use progressive hints when necessary.
- Derive solutions from first principles and challenge assumptions with counterexamples.
- Understand correctness, computational complexity, and trade-offs before pursuing optimization.
- Extract reusable patterns, including the conditions that make them applicable and their limitations.
- Select problems deliberately to develop or deepen specific capabilities.
- Remain curiosity-driven: no mandatory quotas, deadlines, or rigid progression.

## Problem Discussion Framework

Explore the following aspects where meaningful:

1. **Problem formulation** — What must be computed? What are the constraints and assumptions?
2. **Solution discovery** — How can a solution be derived independently?
3. **Correctness** — Why does it work? What invariants or arguments establish correctness?
4. **Complexity** — How do time and space requirements scale?
5. **Alternatives and trade-offs** — What other approaches are possible, and when are they preferable?
6. **Pattern extraction** — What generalizable principle can be applied to unfamiliar problems?

Progress from implementation (how), to mechanism (why), to abstraction (when and where else).

## Pattern Exploration Map

The following is an evolving map of computational techniques, data structures, and reasoning paradigms. Begin with hash maps and use the map to guide problem selection. The order is advisory, not mandatory.

| Family | Patterns and techniques | Central idea |
| --- | --- | --- |
| 01 — Lookup and indexing | Hash maps and hash sets; frequency counting; complement lookup; grouping | Replace repeated searches with indexed access. |
| 02 — Sequential reasoning | Two pointers; fast and slow pointers; sliding windows; running aggregates | Exploit relationships between positions and reuse state as traversal progresses. |
| 03 — Cumulative computation | Prefix and suffix aggregates; difference arrays; prefix sum with hashing | Reuse cumulative information to answer range queries or identify subarrays. |
| 04 — Ordering and search | Sorting; custom ordering; binary search; boundary search; binary search on the answer | Exploit order or monotonicity to reduce the search space. |
| 05 — Intervals and events | Merge intervals; interval scheduling; sweep line | Reason about overlap, boundaries, and ordered events. |
| 06 — Linear data structures | Linked-list manipulation; stacks; queues; deques; monotonic stacks and queues | Maintain state and candidates according to structural or ordering constraints. |
| 07 — Priority and selection | Heaps; top-k selection; quickselect; k-way merging | Retrieve or retain the most relevant candidates without fully sorting everything. |
| 08 — Recursive decomposition | Recursion; divide and conquer | Solve smaller subproblems and combine their results. |
| 09 — Combinatorial exploration | Backtracking; subsets; permutations; constraint search; pruning | Explore a decision space while eliminating invalid or unnecessary branches. |
| 10 — Trees and hierarchical structures | DFS; BFS; binary search trees; subtree aggregation; tries; lowest common ancestor | Exploit hierarchical relationships and propagate information through substructures. |
| 11 — Graph reasoning | Graph modeling; DFS/BFS; connected components; cycle detection; topological sorting; union-find; shortest paths; minimum spanning trees | Model relationships, dependencies, connectivity, and paths. |
| 12 — Greedy reasoning | Local choice; exchange arguments; greedy scheduling | Identify conditions under which locally optimal decisions yield a globally optimal result. |
| 13 — Dynamic programming | Memoization; tabulation; state transitions; sequence, grid, knapsack, interval, tree and bitmask DP | Reuse overlapping subproblems through a sufficient state representation. |
| 14 — Mathematical and bitwise reasoning | Bit manipulation; XOR; modular arithmetic; GCD; combinatorics; number theory | Exploit algebraic and discrete mathematical properties. |
| 15 — String algorithms | String matching; KMP; Z-algorithm; rolling hash | Exploit repeated structure in sequences and avoid redundant comparisons. |
| 16 — Advanced data structures | Fenwick trees; segment trees; sparse tables; ordered sets | Support efficient queries and updates over structured data. |
| 17 — Advanced optimization (optional) | Meet-in-the-middle; coordinate compression; amortized analysis; strongly connected components; network flow | Reduce combinatorial or structural complexity using deeper techniques. |

## Problem Selection

- **Discover:** Select a representative problem that exposes a new computational principle.
- **Deepen:** Explore variations that change assumptions, constraints, or trade-offs.
- **Transfer:** Solve unfamiliar problems without knowing the intended pattern in advance.
- **Combine:** Explore problems that require multiple patterns or competing approaches.

Use the pattern map to guide selection, not to reveal solutions prematurely. Revisit patterns when intellectually useful rather than treating them as completed checklist items.

## Documentation

```text
01-leetcode/
├── README.md
├── problems/
│   └── 0001-two-sum/
│       ├── solution.py
│       └── notes.md
└── patterns/
    └── hash-map.md
```

- `solution.py`: executable implementations.
- `notes.md`: problem-specific reasoning, correctness, complexity, and discoveries.
- `patterns/`: reusable principles, applicability conditions, limitations, and meaningful examples across problems.

Create or update pattern notes only when exploration produces a useful abstraction.

**Success is measured by the ability to reason about previously unseen problems, not by the number of solutions accumulated.**
