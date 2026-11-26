---
id: nc-918
type: problem
track: neetcode
topic: nc-greedy
order: 3
lc_number: 918
difficulty: medium
status: solved
solved_on: 2026-11-19
attempts: 2
hints_used: true
time_min: 30
url: https://leetcode.com/problems/maximum-sum-circular-subarray/
---

## Approach
Two cases:

1. The best subarray **doesn't wrap** → plain Kadane (see [[02 Maximum Subarray]]).
2. It **wraps around** → it's the total minus the *minimum* subarray in the middle.

$$
\text{answer} = \max(\text{maxKadane},\; \text{total} - \text{minKadane})
$$

```python
def maxSubarraySumCircular(nums):
    total = 0
    cur_max = cur_min = 0
    best_max, best_min = nums[0], nums[0]
    for x in nums:
        cur_max = max(x, cur_max + x)
        best_max = max(best_max, cur_max)
        cur_min = min(x, cur_min + x)
        best_min = min(best_min, cur_min)
        total += x
    return best_max if best_max < 0 else max(best_max, total - best_min)
```

## Mistakes / gotchas
- If **every number is negative**, `total - best_min` = 0 (empty array) — not allowed. That's why the
  `best_max < 0` check exists. Took me 2 failed submissions to see it.
- Needed a hint for the "total minus minimum" idea.
