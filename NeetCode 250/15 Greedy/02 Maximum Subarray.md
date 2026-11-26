---
id: nc-53
type: problem
track: neetcode
topic: nc-greedy
order: 2
lc_number: 53
difficulty: medium
status: solved
solved_on: 2026-11-19
attempts: 1
hints_used: false
time_min: 20
url: https://leetcode.com/problems/maximum-subarray/
---

## Approach — Kadane's algorithm
Walk left to right keeping `cur` = best sum of a subarray **ending here**.
If `cur` goes negative, it can only hurt what comes next, so reset it to 0.

$$
\text{cur}_i = \max(\text{nums}_i,\; \text{cur}_{i-1} + \text{nums}_i)
$$

```python
def maxSubArray(nums):
    best = nums[0]
    cur = 0
    for x in nums:
        cur = max(x, cur + x)
        best = max(best, cur)
    return best
```

Time $O(n)$, space $O(1)$.

> [!tip] Learning
> This is the "running total you reset when it goes bad" pattern. It shows up again in
> [[03 Maximum Sum Circular Subarray]] and Gas Station.

## Mistakes / gotchas
- Initialised `best = 0` → wrong when **all numbers are negative** (answer is the largest single number). Use `nums[0]`.
