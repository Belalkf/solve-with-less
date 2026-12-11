# Learn and practise

## Find the right starting point

Use the user's question and attempt to judge the starting level. Ask one small question if the level is unclear. Skip a broad quiz when the user names a specific topic.

For a concept, show a tiny concrete case first. Name the repeated work or missing information. Then introduce the data structure or algorithm that addresses it. Explain why the name fits when that helps.

For practice, read the task statements and pick one suitable problem. Show only that problem and its input/output rules. Let the user try before giving a hint or solution. Avoid revealing the pattern name when recognizing the pattern is part of the task.

Write a new original task when the bundled ones do not fit. Define its rules and edge cases, then check its examples with a simple solution before presenting it. Vary the data shape and constraints, not just the names and numbers. Do not copy a source's problem sequence.

## Give hints in steps

Use only as much help as the user needs:

1. Ask what information the next step needs.
2. Point to work that is being repeated.
3. Suggest what could be stored or what condition stays true.
4. Suggest a structure or outline.
5. Give a worked solution when requested or after agreeing to review one.

Do not make the user follow a hint sequence if they ask directly for the answer. For interview practice, agree on timing only if timing matters; do not invent a running timer.

## Build understanding

Show a small state table before a large formula. For example, when explaining a queue, show which item enters, which leaves, and the saved state. For DP, expand two or three state updates before writing the recurrence.

Separate the idea from language details. Use short pseudocode first when syntax is getting in the way. Use the user's language for implementation, or Python when no language is given and runnable code would help.

Cover foundations as needed: arrays, strings, linked lists, stacks, queues, hash maps, trees, heaps, sorting, binary search, graph traversal, recursion, greedy methods, DP, and backtracking. Add harder topics only when the current problem calls for them.

## Read Big-O by counting work

Big-O puts an upper bound on how a cost grows as the input gets larger. Start by naming the input size and the work you count. Here, `n` is the number of items and one check takes roughly the same work each time.

| Task | With 100 items | With 1,000 items | Growth |
| --- | ---: | ---: | --- |
| Find a value by checking each item in turn | At most 100 checks | At most 1,000 checks | O(n) |
| Find a value in a sorted array by checking the middle and keeping one half | At most 7 checks | At most 10 checks | O(log n) |
| Compare every pair of different positions once | 4,950 checks | 499,500 checks | O(n²) |

A scan may stop early when it finds the value. The table counts the worst case. Binary search needs sorted data and fast access by position. If you have to sort first, include that setup work. Big-O describes growth. Actual time also depends on the work behind each check and the machine running it.

Count extra memory on its own. A scan can keep just its current position and use O(1) extra memory. Saving every pair takes O(n²) extra memory. Sending each pair as soon as it is found can keep extra memory small while the same number of pairs still has to be produced.

When asked to teach complexity, walk through one row before naming its bound. Then change one thing, such as doubling the list or removing its sorted order, and ask what happens to the work.

## Review an attempt

| Part | What to check |
| --- | --- |
| Correctness | Does the method meet the input and output rules? Show the smallest useful failing case if it does not. |
| Reason | Can the learner explain why each step is safe and why the process ends? |
| Cost | Are time and extra memory correct under named assumptions? |
| Edges | Are empty input, ties, duplicates, limits, and changed assumptions handled when relevant? |
| Clarity | Could another developer follow the state and choices? |

Credit what is correct before fixing an error. Ask the learner to repair one important gap rather than replacing their whole answer at once. Do not mark an answer wrong just because it uses another valid algorithm.

After the solution, change one condition: sorted becomes unsorted, updates become frequent, weights become negative, or memory becomes tight. Ask which part of the reasoning survives.

Keep a short progress summary in the chat when useful: topic, what the learner solved, the main gap, and a suggested next task. Save progress to a file only when requested. Do not claim memory or a spaced-review schedule that has not been saved or set up.
