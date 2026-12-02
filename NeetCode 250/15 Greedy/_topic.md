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

#### What is a greedy algorithm?
- Reach to a globally optimal solution using locally optimal solutions
- take the option that looks best at the moment

#### DP vs Greedy
- DP 
	- Cares about the past
	- builds the solution to the current subproblem from solutions to earlier subproblems
- Greedy
	- moves forward without reconsidering earlier decisions


#### Example problem
![[Pasted image 20261202185304.png]]


```python
def coin_change_greedy(coins: list[int], amt: int) -> int:
	"""Greedy coin change"""
	n = 0
		while amt > 0:
		
		
```