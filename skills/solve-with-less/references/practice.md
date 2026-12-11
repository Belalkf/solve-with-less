# Original practice tasks

Choose one task. Show its statement without the topic labels or answer notes. Ask the learner to explain their approach before writing code unless they prefer another format. The numbers below are teaching inputs, not product measurements.

## P1: Recent sensor repeats

A device sends records with a sensor ID and an integer timestamp in seconds. Timestamps never decrease. For each new record, report whether the same ID appeared in the previous 30 seconds. A record exactly 30 seconds old counts. Earlier records with the same timestamp also count. Check before adding the new record.

Use memory tied to the live time window rather than all past records. Process `[(0, "a"), (12, "b"), (30, "a"), (31, "b"), (61, "a")]`. Then consider a long gap with no records and many repeats of one ID.

After the attempt, ask what changes if records arrive out of timestamp order.

## P2: The shortest work block

An app records nonnegative integer work units for each minute. Find the shortest consecutive block whose total is at least a positive target. Return its inclusive start and end indexes, starting at zero. If several shortest blocks exist, return the earliest one. Return `None` when no block qualifies.

Try `[2, 0, 3, 1, 4]` with target `6`. Handle an empty list and a target larger than the total. After the attempt, allow negative values and ask which part of the method changes.

## P3: A preview budget

An app can build optional previews. Each preview has a positive integer cost and a nonnegative integer value. Each can be built once. Choose a subset with the greatest total value within a nonnegative integer budget. Any subset with the best value is valid.

Try A with cost `2` and value `5`, B with cost `3` and value `6`, and C with cost `4` and value `8`, with budget `5`. Explain how the choice of method changes when there are few previews or a very large budget.

## P4: Shared prerequisites

A file pipeline has tasks with nonnegative durations and directed prerequisite links. A task starts only when all its prerequisites finish. Any number of ready tasks may run at once. Find the earliest time when all tasks finish, or report a cycle if the plan cannot run. An empty plan takes zero time.

Task ingest takes `2`. Task scan takes `5` and waits for ingest. Task decode takes `3` and waits for ingest. Task compose takes `4` and waits for both scan and decode. Include independent tasks and a cycle in your checks. After the attempt, limit the pipeline to one worker.

## P5: Nearby signatures

A photo tool stores a fixed-width binary signature for each image. Return every unordered pair of distinct input positions whose signatures differ in at most one bit. Equal signatures count, and duplicate entries remain separate positions. Each pair must appear once. Output order does not matter. Missed pairs are not allowed.

Try `0000`, `0001`, `0011`, and `1111`. Compare a simple full search with a possible index. Account for duplicate-heavy input. Explain whether these pairs can be replaced by groups without changing what the result means.

## P6: Is the index worth it?

Method A takes `12 ms` per query. Method B needs `800 ms` to build an index, then takes `2 ms` per query. The index must be rebuilt whenever the source changes. Treat these numbers as fixed costs for the calculation only.

Compare 20 and 100 queries between rebuilds. Find the break-even point. Then describe a fair real measurement and the extra facts needed to choose a method in a product.

## P7: A bounded event feed

A service receives a stream of events. Each event has a unique string ID and an integer score. Keep at most `k` events with the highest scores. On equal scores, keep the ID that comes first in text order. Compare IDs one character at a time. Return the final result sorted by score descending, then ID ascending. Let `k` be a nonnegative integer.

Try `(p, 7), (b, 9), (a, 9), (z, 4)` with `k = 2`. The full stream cannot stay in memory. Handle zero and a `k` larger than the stream. Count the cost of the final sorted output.

## P8: The first fit

A planner accepts a whole-number capacity from zero to a given maximum. It can check whether a capacity is enough. The same capacity always gives the same answer. If one capacity is enough, every larger one is enough. The check is expensive; minimize calls to it.

Return the smallest enough capacity or `None` if the maximum is still too small. Try a maximum of `12` where capacities of `7` or more are enough. Handle zero, an always-true check, and an always-false check. Explain what happens if the check is noisy or the rule about larger capacities fails.
