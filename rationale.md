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