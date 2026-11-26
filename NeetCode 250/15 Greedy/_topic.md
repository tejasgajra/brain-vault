---
id: nc-greedy
type: topic
track: neetcode
order: 15
theory:
  - "15.1 Greedy algorithms"
  - "15.2 Fractional knapsack problem"
  - "15.3 Maximum capacity problem"
  - "15.4 Maximum product cutting problem"
theory_done:
  - "15.1 Greedy algorithms"
  - "15.2 Fractional knapsack problem"
  - "15.3 Maximum capacity problem"
  - "15.4 Maximum product cutting problem"
quiz_best:
status: in-progress
started: 2026-11-17
---

## Theory notes (Hello Algo ch. 15)

![[greedy-vs-dp.svg]]

### 15.1 Greedy algorithms
At every step take the choice that looks best **right now** and never undo it.
It only works when the problesasasasm has both:

- **Greedy choice property**: a locally best choice is part of some globally best answer.
- **Optimal substructure**: after making the choice, what's left is a smaller copy of the same problem.

> [!warning] Greedy is not always right
> Coin change with coins `[1, 20, 50]` and target 60: greedy takes 50 + 1×10 = **11 coins**,
> but 20 × 3 = **3 coins**. When a counterexample is easy to find, reach for DP instead.

### 15.2 Fractional knapsack
You can take a *fraction* of an item, so sort by value per unit weight $v_i / w_i$ and fill greedily.

$$
\text{max value} = \sum_{i \in \text{taken}} v_i \;+\; \frac{c_{\text{left}}}{w_k}\, v_k
$$

Time: $O(n \log n)$ for the sort. Proof idea: swapping any weight for a higher-$v/w$ weight never lowers the value.

### 15.3 Maximum capacity
Two pointers at both ends; capacity $= \min(h_i, h_j) \times (j - i)$.
Always move the **shorter** side inwards — moving the taller one can never give a bigger area. $O(n)$.

### 15.4 Maximum product cutting
Cut $n$ into parts with the largest product: use as many **3s** as possible.
If the remainder is 1, turn one $3 + 1$ into $2 + 2$ (because $2 \times 2 > 3 \times 1$).

## Patterns
- "Running total that you reset when it goes bad" → [[02 Maximum Subarray]]
- "Pay with the biggest note you can" → [[01 Lemonade Change]]
