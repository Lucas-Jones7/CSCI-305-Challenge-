# Rationale

# prereqs.brg
- Solutions: two relations, requires(String, String) for directional requirements and before(String, String) for the closure. One rule copies each direct requirement into before, and one recursive rule extends it. If x requires y and z must come before y, then z comes before x.

- Alternatives: Using arrays and iterative depth first search or a purely functional approach that keeps the requirements as a list of (String, String) pairs.

# scheduler.brg
- Solution: The queue is a ring buffer in an array of size n, with head and size kept in refs. A popped job that still has work goes into slot (head + size - 1) % n, just after the remaining jobs. A finished job is printed and size shrinks. Total Work is one step per turn, at most about 20n turns.

- Alternatives: two-list functional queue or sweeping rounds over all jobs and skipping finished ones.

# ledger.brg 
- Solution: A single pass over the transfers with an array of balances. first starts at -1 and is set only the first time a transfer is rejected

- Alternatives: fold over the transfers carrying a state tuple of balances and first rejection. Its pure but an update to  a list of balances costs O(n) per transfer, where the array update is one step.


# simplify.brg
- Solution: Uses an Expr type, pattern matching, and recursion. parse() reads the input one token at a time and builds the tree. Each time it combines two pieces, mk_add or mk_mul checks the rule table once. The pieces are already simplified, so one pass is enough.

- Alternatives: A loop that rewrites one rule at a time and repeats until nothing changes. It matches the problem's wording more literally, but it can take one pass per node, so it's much slower on big inputs. Parsing the whole tree first and then simplifying it would also work, but it walks the tree twice.

- Comparison: For my simplify implemenation each match arm in mk_add and mk_mul is checked against one row of the rule table so each step is straight forward to check. It is also efficent as each node of the tree is read and simplified once. On 7 nodes it took 188 steps, on 101 nodes it took 2866 steps, and on 1001 nodes it took 28245 stpes. An alternative solution to simplify would be rewrite the expression for each step that changes until there are no changes. In terms of steps this solution would grow in step count much fast. Additionally if a rule were added the order in which rules are simplified may change. 

# planner.brg
- Solution: Uses relations and rules, the same ones as prereqs.brg. The rules find every course that must come before a given course, and the engine lists each one only once. Two arrays hold the course names and their credit hours. For each query, the program adds up the credits of every course the rules return.

- Alternatives: An array version that numbers the courses and searches through their requirements by hand, marking each course as visited so it's counted once. It probably takes fewer steps but is about twice as long. We also tried adding up each requirement's total, but dropped it because it counts shared courses twice (pl reaches intro through both data_structures and algorithms).

- comparison: For my planner implemenation I chose the relational rules based implemenation because it short, easy to digest/parse when working through solutions. The two rules rule (before(x, y) :- requires(x, y); rule before(x, z) :- requires(x, y) and before(y, z);), explicitly state if a course comes before another and if it is required. Additionally, this solution was almost identical to prerequisites, the only change being credit hours which were read once and added up. A downside to this implemenation was speed, it took 617 steps on 5 courses, 157557 on 50 courses, and 1396306 on 200 courses. Another solution to this problem could have been using arrays that searched requirements for each class. This may have been faster, but the code would be harder to read/interpret. Ultimately readability was more important than step efficiency which justifies our decision to sacrifice step efficiency for program length. 