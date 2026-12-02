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
	count = 0
	# assuming coins is sorted
	i = len(coins) - 1
	while amt > 0:
		# find the largest denomination that does not exceed the remaining amount
		while i > 0 and coins[i] > amt:
			i = -1
		amt  -= coins[i]
		count += 1
	return count if amt == 0 else -1
```

- Greedy algorithms are not always useful, in the above question for the denominations [1, 20, 50] and amt = 60 it fails

#### Properties of Greedy

- **Greedy choice property** - a locally optimal choice always leads to globally optimal solution ( how to verify, prove or deduce this?)
- **Optimal Substructure** - an optimal solution to the original problem contains optimal solution to its subproblems

how to recognize the greedy-choice property. The property is simple to state, **but for many problems it is difficult to prove**.


#### Steps for solving a problem with a greedy algorithm

- **Analyze the problem**
	- Identify the states
	- the objective to optimize
	- the constraints
	- Same as in backtracking and dynamic programming
- **Choose a greedy strategy**
	- Decide how to make the greedy choice at each step
	- Each step should reduce the size of the remaining problem until the problem is solved
- **Prove correctness**
	- Prove the problem has greedy properties mentioned above, may require rigorous proof
