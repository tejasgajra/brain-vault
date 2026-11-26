---
id: nc-860
type: problem
track: neetcode
topic: nc-greedy
order: 1
lc_number: 860
difficulty: easy
status: solved
solved_on: 2026-11-19
attempts: 1
hints_used: false
time_min: 12
url: https://leetcode.com/problems/lemonade-change/
---

## Approach
Keep a count of $5 and $10 bills. For each customer:

- **$5** → just keep it.
- **$10** → need one $5 back.
- **$20** → give **$10 + $5** if possible (keeps more $5s, which are the most useful), otherwise **3 × $5**.

```python
def lemonadeChange(bills):
    five = ten = 0
    for b in bills:
        if b == 5:
            five += 1
        elif b == 10:
            if five == 0: return False
            five, ten = five - 1, ten + 1
        else:  # 20
            if ten and five:
                ten, five = ten - 1, five - 1
            elif five >= 3:
                five -= 3
            else:
                return False
    return True
```

Time $O(n)$, space $O(1)$.

## Mistakes / gotchas
- First try I gave 3 × $5 before trying $10 + $5. That wastes $5s, which you need later for $10 customers. **Always give the bigger note first.**
- No need to track $20s, they're never given as change.
