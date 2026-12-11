# Choose a method from the constraints

Use this map as a shortlist. Check the actual data and operations before choosing. Let `n` be the input size, `q` the number of queries, `k` the output or selection size, and `V` and `E` the graph sizes. State more precise meanings for the task.

## Data structures

| Need | Useful first choice | Cost and condition to check |
| --- | --- | --- |
| Read by position, scan compact data | Array or dynamic array | Index reads are O(1). Append is often amortized O(1); inserts in the middle shift items. |
| Check membership or count keys | Hash set or hash map | Expected O(1) lookup needs a suitable hash model. Hashing and equality can depend on key length. Worst-case behavior differs by implementation. |
| Keep keys ordered with updates | Balanced search tree | O(log n) search and update. Confirm that the library provides balancing. |
| Read sorted data many times | Sorted array and binary search | O(log n) search after sorting; insertion can cost O(n). Binary search needs random access or a suitable index. |
| Process items in arrival order | Queue or deque | Use a real queue. Removing the first item from an array may shift the rest. |
| Undo work or explore nested state | Stack | Push and pop at one end. For linked lists, include traversal to find a node before claiming O(1) insertion. |
| Read the next best item often | Heap / priority queue | Push and pop cost O(log n). A binary heap can be built in O(n); it does not keep all items sorted. |
| Keep the best k stream items | Heap of size k | Usually O(n log k), plus O(k log k) for sorted output. A full sort can be simpler when k is close to n. |
| Answer many fixed range sums | Prefix sums | O(n) setup and O(1) query. Updates can make the saved sums stale. |
| Mix point updates and range sums | Fenwick tree or segment tree | Usually O(log n) per operation. Choose only when update/query volume justifies it. |
| Search by key prefix | Trie or sorted keys | Count total key length and node memory. A trie can cost far more memory than sorted keys. |
| Merge groups and test membership | Disjoint set union | Near-constant amortized operations need suitable balancing and path compression. General deletions need another plan. |

## Algorithm patterns

| Signal | Candidate | Required check |
| --- | --- | --- |
| A true/false condition changes once across an ordered range | Binary search on the answer | Prove monotonicity. Define inclusive bounds and no-answer behavior. |
| Two sorted sequences must be joined or compared | Two pointers | Establish which pointer can move without losing a valid answer. |
| Nearby items share repeated work | Sliding window | Explain why adding or removing an item changes validity in the required direction. Negative values can break sum-based rules. |
| Intervals or events overlap | Sort and sweep | Define equal-time order and whether endpoints are included. Count sorting first. |
| Nested choices repeat the same remaining problem | Dynamic programming | Define all state needed by future choices. Count reachable states and work per state. A bound based on the numeric budget can be pseudo-polynomial. |
| A local best choice seems enough | Greedy method | Give an exchange or cut argument. If it fails, seek a counterexample before using DP or search. |
| Small input needs a reference answer | Exhaustive search or backtracking | Set a size bound. Use it to check small cases, not as evidence of large-input performance. |
| Many operations repeat the same query | Cache or index | Count build and update work, when saved data becomes stale, and how many lookups happen per rebuild. Include memory. |

## Graph choice

| Required result | Candidate | Common trap |
| --- | --- | --- |
| Reachability or connected regions | DFS or BFS | Avoid recursion overflow on deep graphs. Directed reachability differs from undirected components. |
| Fewest edges from a source | BFS | Edge costs must be equal and nonnegative for this to solve the weighted shortest-path problem. |
| Shortest paths with weights 0 or 1 | 0-1 BFS | Other weights need another method. |
| Shortest paths with nonnegative weights | Dijkstra | Negative edges break its usual guarantee. State heap and graph assumptions for the cost. |
| Shortest paths with negative edges | Bellman-Ford or a suitable graph-specific method | Detect relevant negative cycles; shortest paths may have no finite answer. |
| Earliest finish with unlimited workers and dependencies | Topological order and longest-path DP | Detect cycles. Use the maximum finish time of prerequisites. Finite worker counts change the problem. |
| Cheapest way to connect all vertices | Minimum spanning tree | A spanning tree does not solve all shortest paths. State what disconnected input means. |

## Similarity and large data

Define the distance and whether every match is required. A BK-tree needs a distance with the triangle inequality for its pruning rule; it has no general logarithmic query guarantee. Spatial trees can lose their advantage in high dimensions. LSH and many nearest-neighbor indexes trade recall for speed; name and measure that trade-off.

For all-pairs matching, first count the possible output. Exact search can still be quadratic in dense data. Equal signatures can mean different files. Also, if A is near B and B is near C, A need not be near C. Choose pair lists, connected groups, or groups where every pair matches according to the product rule.

If the input does not fit memory, consider chunked scans, external sorting, or an existing database index. Check temporary disk use and data ordering. Do not call a method O(1) memory while keeping a cache or result list that can keep growing.
