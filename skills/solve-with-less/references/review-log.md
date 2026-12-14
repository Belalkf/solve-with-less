# Keep a record of reviewed code

Use the project's existing algorithm review log. If it has none, keep one short Markdown file with the project docs. Keep a log per repository so a later agent can find it.

| What to record | Example |
| --- | --- |
| Section and files | Workbook search, reader and review controller |
| Revision | Commit checked or the commit with the finished change |
| Evidence and decision | Checked 520 changes, kept the existing index |
| Remaining work | Mac bundle check pending, if applicable |

Read the log before starting a broad pass. Skip a section whose code, dependencies and workload still match the completed review. If something relevant changed, review just the affected part and update its row. Record work that is still open as pending until its evidence is available.

Use a [path-specific Git comparison](https://git-scm.com/docs/git-diff) to check which reviewed files changed. Keep private input values and customer data out of the log.
