# Rationale

# prereqs.brg
- Solutions: two relations, requires(String, String) for directional requirements and before(String, String) for the closure. One rule copies each direct requirement into before, and one recursive rule extends it. If x requires y and z must come before y, then z comes before x.

- Alternatives: Using arrays and iterative depth first search or a purely functional approach that keeps the requirements as a list of (String, String) pairs.

- Comparisons: 

# scheduler.brg
- Solution: The queue is a ring buffer in an array of size n, with head and size kept in refs. A popped job that still has work goes into slot (head + size - 1) % n, just after the remaining jobs. A finished job is printed and size shrinks. Total Work is one step per turn, at most about 20n turns.

- Alternatives: two-list functional queue or sweeping rounds over all jobs and skipping finished ones.

- Comparisons: 

# ledger.brg 
- Solution: A single pass over the transfers with an array of balances. first starts at -1 and is set only the first time a transfer is rejected

- Alternatives: fold over the transfers carrying a state tuple of balances and first rejection. Its pure but an update to  a list of balances costs O(n) per transfer, where the array update is one step.

- Comparisons: 

# simplify.brg
- Solution: An Expr type with pattern matching and recursion. parse() reads the prefix tokens recursively and builds each Add/Mul through mk_add or mk_mul, which apply the rule table once. Since the children are already simplified and every rule returns a literal or an operand, one pass gives the final result.

- Alternatives: Rewriting one rule at a time until nothing changes, which is roughly quadratic. Parsing first and simplifying in a second pass walks the tree twice.

- Comparison: Each match arm is one row of the rule table, so it's easy to check. Linear steps: 188 on the example, TODO on larger inputs.

# planner.brg
- Solution: Prerequisites' relations and rules, unchanged, plus arrays for names and credits. For each query, sum credit[index_of(names, y)] over solutions before(s, ?y).

- Alternatives: An array DFS with a visited mark per query. Summing direct requirements' totals was abandoned because it double-counts shared prerequisites.

- Comparison: Going from Prerequisites to Planner only replaced len(ys) with a sum; the rules didn't change. Shorter than the DFS, but index_of adds a linear search per result. 617 steps on the example, TODO on larger inputs.