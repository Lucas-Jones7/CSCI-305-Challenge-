# Rationale

# prereqs.brg
- Solutions: two relations, requires(String, String) for directional requirements and before(String, String) for the closure. One rule copies each direct requirement into before, and one recursive rule extends it. If x requires y and z must come before y, then z comes before x.

- Alternatives: Using arrays and iterative depth first search: number the courses by linear search of a names arrary and store adj as Array<[Int]>, then run a DFS per query with a seen array marking a course when it is pushed so each is visited once.

- Comparisons: I chose the relational solution because it avoids the name to number problem, and is also the shortest and easiest approach for me to understand. The relational rules would stay the same if the problem were changed to the planner proplem, only new relations would be added. The rules can be checked against the problem statement by reading them, and the engine handles termination.
Step Counts:
- Small Input(10 courses, 15 requirements): 609 steps
- Medium Input(100 courses, 200 requirements): 31652 steps
- Large Input(400 courses, 1200 requirements): 1112090 steps

# scheduler.brg
- Solution: The queue is a ring buffer in an array of size n, with head and size kept in refs. A popped job that still has work goes into slot (head + size - 1) % n, just after the remaining jobs. A finished job is printed and size shrinks. Total Work is one step per turn, at most about 20n turns.

- Alternatives: The relational approach could be done by storing balance(account, amount) facts. Facts can only be added so each update means clear balance and re adding all n facts, then reading a balance is a query that scans the relation.

- Comparisons: I chose the ring buffer because every operation is a constant number of array reads and writes, so cost is proportional to size of the job. If the problem changed priorities would break both the ring buffer and the sweep and would call for a different structure. The sweep is the simplest to reason about. 
Step Counts:
- Small Input(10 jobs): 1794 steps
- Medium Input(300 jobs): 40987 steps
- Large Input(3000 jobs): 1568877 steps 

# ledger.brg 
- Solution: A single pass over the transfers with an array of balances. first starts at -1 and is set only the first time a transfer is rejected

- Alternatives: fold over the transfers carrying a state tuple of balances and first rejection. Its pure but an update to  a list of balances costs O(n) per transfer, where the array update is one step.

- Comparisons: I chose the array version because each transfer is a constant number of steps, which the mesurments show. If a batch of transfers had to be applied atomically or undone, the pure fold would help, since the old state is just kept. The array version is short and direct, and a rejected transfer visibly changes nothing because the else branch never writes.
Step Count: 
- Small Input(5 accounts, 10 transfers): 422 steps
- Medium Input(100 accounts, 500 transfers): 18082 steps
- Large Input(500 accounts, 3000 transfers): 105624 steps

# simplify.brg
- Solution: An Expr type with pattern matching and recursion. parse() reads the prefix tokens recursively and builds each Add/Mul through mk_add or mk_mul, which apply the rule table once. Since the children are already simplified and every rule returns a literal or an operand, one pass gives the final result.

- Alternatives: Rewriting one rule at a time until nothing changes, which is roughly quadratic. Parsing first and simplifying in a second pass walks the tree twice.

- Comparison: Each match arm is one row of the rule table, so it's easy to check. Linear steps: 188 on the example, TODO on larger inputs.

# planner.brg
- Solution: Prerequisites' relations and rules, unchanged, plus arrays for names and credits. For each query, sum credit[index_of(names, y)] over solutions before(s, ?y).

- Alternatives: An array DFS with a visited mark per query. Summing direct requirements' totals was abandoned because it double-counts shared prerequisites.

- Comparison: Going from Prerequisites to Planner only replaced len(ys) with a sum; the rules didn't change. Shorter than the DFS, but index_of adds a linear search per result. 617 steps on the example, TODO on larger inputs.