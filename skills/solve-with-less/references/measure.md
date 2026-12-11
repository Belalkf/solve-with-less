# Measure an improvement fairly

## Find the actual cost

Describe what the user sees and what the app has to do. Separate CPU work, memory, disk access, network access, and waiting. Use an existing profiler or focused timing when it can answer the question. Do not replace an algorithm before checking that its cost matters.

Keep a correct baseline and the same required output. Define input size, distribution, updates, query count, hardware, runtime, and relevant settings. Avoid private datasets when a small synthetic case can answer the question.

## Compare the same work

1. Verify output equality or the agreed quality target before timing.
2. Measure setup, updates, lookups, and saving or sending results on their own when they matter. Report the total cost for the real job too.
3. Use repeated runs and an appropriate clock. Warm up a runtime that needs it. Say whether a cache is warm or cold; do not silently compare different states.
4. Keep data and runtime conditions comparable. Alternate the order of methods when timing noise could bias a result.
5. Check typical and difficult inputs. Include a range of sizes large enough to show whether the claimed scaling matters.
6. Report units, run count, median or another suitable summary, and spread. Treat a change within measurement noise as uncertain.
7. Measure peak memory when memory is part of the claim. Count actual bytes or a supported profiler result; object counts alone are not byte measurements.

Keep work bounded. Reuse installed tools. Do not start a heavy benchmark, install a large SDK, or download a large model for a small choice. If execution is unavailable, give a cost analysis and a small proposed check, and label both honestly.

## Count the whole job

Suppose a scan takes 12 ms per query. An index takes 800 ms to build and 2 ms per query. These are made-up teaching numbers, not measurements.

For 20 queries, scanning takes 240 ms; the index takes 840 ms. For 100 queries, scanning takes 1,200 ms; the index takes 1,000 ms. They take the same time at 80 queries per build.

Use `scan_total = q * scan_cost` and `index_total = build_cost + q * query_cost`. Count every rebuild. Add updates and memory limits when they matter. If the indexed query is not cheaper, build cost cannot be recovered through more queries alone.

Apply the same caution to parallel work. If only 20% of a job is improved, making that part twice as fast reduces total time from 100 units to 90 units. Do not describe that as a 2x overall speedup.

## Match the strength of the claim

| Evidence | Safe wording |
| --- | --- |
| A complexity argument | State the bound and its assumptions. Do not promise a device speedup. |
| One small timing | Describe that one observation and its limited scope. |
| Repeated comparable timings | Report measured results, input range, setup, and variation. |
| Approximate search | Report how many true matches it finds, or use another agreed quality measure. Include response time and memory. |
| No measured bottleneck | Call the change a candidate and explain what evidence would justify it. |

Avoid tuning to one tiny case. Prefer a simpler solution when the gain is too small to measure or the added complexity brings no useful benefit.
