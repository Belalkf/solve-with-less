# Choose and build for a real task

## Read the contract

Read the relevant code, caller, tests, and project rules before editing. Find the input sizes and output rules. Use existing data or measurements when available; label guesses as guesses.

Check whether work runs once, per item, per query, or after every update. Identify hard limits such as exact matches, stable order, response time, memory, or offline use. Ask only about a limit that could change the design.

## Count the work the app repeats

Follow one real action from input to output. Count costly steps such as reading a file, parsing text, sorting, or querying a database. Check which work repeats for each item and which work can last for the whole job. Count calls in a focused test when that can show the change directly.

Suppose a batch reads the same label file for each row. If the labels must stay fixed for the job, load them the first time a row needs them and reuse them for that batch. A batch of 100 rows can then use one read. An empty batch can still skip the file. Check the same results, order, errors, and Stop behavior. If the app must see label changes during the batch, include that rule in the design.

## Compare useful options

Keep the simplest correct baseline. Compare it with one or two realistic choices. Include:

- Setup and update cost, as well as query time.
- Extra memory, temporary files, and output size.
- Common and difficult input shapes.
- Existing library support and maintenance cost.
- Conditions that make a method correct.

Recommend the simplest option that meets the limits. A one-time scan over a small list may beat building and maintaining an index. A standard library implementation may be faster and safer than custom code with the same bound.

## Implement within the project

When asked to implement a change, make it in the app's normal path and check that path. Reuse shared helpers and interfaces. Preserve output order, tie rules, errors, cancellation, and saved data unless the user asked to change them. Keep approximate search behind an explicit quality choice when missed matches matter.

Make the smallest change that fully handles the real task and its important failures. Avoid a new dependency unless it adds a clear benefit; check its current license and project fit first. This skill itself needs no extra package.

## Check the result

Use the current tests where they cover the contract. Add a focused regression for a reproduced defect. For a new algorithm, compare against a simple reference method on small inputs when useful. Select only tests that address real uncertainty.

Useful checks include empty and single-item input, ties, duplicate-heavy data, sorted and reverse order, cycles, disconnected graphs, large values, and deep input. Choose the ones that fit the method.

Explain why the code gives the required result. A set of passing examples is evidence, not a proof for all inputs. Read the measurement guide before claiming a practical speedup.

Report the behavior, chosen method, checked cases, time and memory costs, and remaining limits. Include the point where a different method becomes worthwhile when it can be estimated honestly.
