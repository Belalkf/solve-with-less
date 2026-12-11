# Answer notes for the practice tasks

Use these notes after an attempt, for a requested hint, or for a requested solution. Do not copy all notes into a practice prompt. Check the learner's own valid approach before offering another.

## P1: Recent sensor repeats

Hint: keep only events that can affect the next answer. A deque of recent events and a map of ID counts is a simple choice. Before answering at time `t`, remove events with time strictly less than `t - 30`. Decrease their counts and remove keys whose count reaches zero. Check the current ID, then add its record.

The saved events are exactly the earlier records in the inclusive live window. The answers are `[False, False, True, True, False]`. Each event enters and leaves once; total processing is expected O(n) with constant-cost IDs and suitable hash maps. Extra memory is O(w), where `w` is the maximum number of events in a live window. A fixed number of seconds does not imply a fixed event count.

Out-of-order arrival breaks front-only expiry. First define whether answers concern arrival order or event time and whether late records may change earlier answers. Then choose buffering, a time index, or a late-data rule.

## P2: The shortest work block

Hint: nonnegative values make the effect of moving a boundary predictable. Extend the right side, then remove left items while the total still meets the target. Record each valid candidate before shrinking. Prefer a shorter block, then an earlier start.

The example returns `(2, 4)`. Both pointers move only forward, so time is O(n) and extra space O(1). The empty and impossible cases return `None`.

With negative values, removing a left item can increase the total. For `[1, -1, 5]` and target `5`, a usual nonnegative window can stop shrinking too soon and miss the last item alone. A prefix-sum and monotonic-deque method is one exact option; derive its invariant before using it.

## P3: A preview budget

The example's best choice is A and B, with value `11`. For few items, enumerate subsets as a simple reference. For a useful integer budget `B`, let `dp[b]` be the best value within capacity `b` after the items processed so far.

For each item with cost `c` and value `v`, update capacities from `B` down to `c` using `dp[b] = max(dp[b], dp[b-c] + v)`. Descending order prevents using that item twice. Initialization to zero allows choosing no items.

Value-only computation costs O(nB) time and O(B) extra space. The task also asks for the chosen subset: use a decision table or another proven reconstruction method and count its extra storage. A simple O(nB) table is fine for small budgets. Do not reconstruct from mutable one-dimensional parent pointers without proving that they retain the right item history.

The cost grows with the budget number itself, so this is called pseudo-polynomial time. A huge budget can make this method impractical. Value/cost greedy can fail: budget `4`, items `(cost 3, value 5)`, `(2, 3)`, `(2, 3)`; choosing the best ratio first gives `5`, while the two smaller items give `6`.

## P4: Shared prerequisites

Use a topological order. Set each finish time to its duration plus the maximum finish time of its prerequisites, or just its duration if none exist. The result is the maximum finish time over tasks. A queue of zero-indegree tasks also detects a cycle when fewer than all tasks can be processed.

The example finish times are ingest `2`, scan `7`, decode `5`, and compose `11`. The invariant is that all prerequisites have their final finish time before a task is processed. Time is O(V + E); extra state is O(V), besides the stored graph.

With one worker and no overhead, a valid plan takes the sum of durations: `14` here. With a fixed number of workers above one, the unlimited-worker answer is only a lower bound; a scheduling problem remains.

## P5: Nearby signatures

The example pairs are `(0, 1)` and `(1, 2)`. Compare each pair with XOR and a bit count as a simple exact reference. Count signature width in the cost; a machine-word operation is not constant time for arbitrarily large signatures.

For small fixed width `b`, one exact index can store positions by signature and inspect the same signature plus its `b` one-bit changes. Emit only pairs with the earlier position first, and prevent duplicates. Expected work can be O(nb + z) under a fixed-width word/hash model, where `z` is the number of output pairs; spell out that model. When signatures are wide, count their construction and hashing too.

If all signatures match, there are `n(n-1)/2` pairs. No index avoids the cost of emitting them. Streaming saves stored output only. A connected group containing positions 0, 1, and 2 would include a nonmatching pair, 0 with 2. A matching signature also does not prove equal image content.

## P6: Is the index worth it?

At 20 queries, A costs `240 ms` and B costs `840 ms`. At 100, A costs `1,200 ms` and B costs `1,000 ms`. They tie at 80 queries per rebuild, at `960 ms`. B becomes cheaper above 80 under these made-up fixed costs.

Ask how often the data changes, how many lookups happen per rebuild, how much memory is available, how quickly results are needed, and what the input looks like. Separate setup and query timings, compare equal outputs, repeat runs, and report variation. Do not present these teaching numbers as a measured speedup.

## P7: A bounded event feed

Keep a size-k heap whose root is the worst retained event. A lower score is worse; at an equal score, a larger ID is worse. Replace the root only when the incoming event is better under the complete rule. Sort the retained events for the final output.

The result is `[(a, 9), (b, 9)]`. Handle `k = 0` before reading the heap root. For `k >= 2`, time is O(n log k + k log k) and extra space O(k), assuming constant-cost key comparison and `k <= n`. For `k = 1`, use an O(n) scan. When `k > n`, replace k by n in storage and output bounds. Long ID comparisons add a key-length cost.

## P8: The first fit

Search an inclusive interval `[lo, hi]`, starting with zero and `maximum + 1`. Treat the upper endpoint as a marker for no valid answer, not as a real capacity to check. While `lo < hi`, use the lower midpoint. If it is enough, keep it as `hi`; otherwise set `lo` to midpoint plus one. Return `None` if the final value is the marker.

The invariant is that the first valid capacity, or the no-answer marker, stays in the interval. A midpoint is always below `hi`, so the marker is never checked. Each step reduces the interval. The example returns `7`. There are `maximum + 2` possible results, so at most `ceil(log2(maximum + 2))` calls are needed. Multiply by the check's cost. Extra space is O(1) for fixed-width integers.

Use integer arithmetic and a midpoint form that avoids overflow. The marker must also fit; use a wider type when needed. If no wider type exists, handle the maximum separately and account for that extra check. Noise or a false monotonicity assumption breaks the guarantee. Define repeat/error rules for noisy checks, or choose another search when larger capacities may fail again.
