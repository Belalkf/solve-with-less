# Solve With Less

This Codex skill helps an agent find work your app repeats, choose a simpler method, and check that users still get the right results.

## Install in Codex

Add this GitHub repository as a Codex marketplace, then install the plugin.

```sh
codex plugin marketplace add Belalkf/solve-with-less
codex plugin add solve-with-less@solve-with-less-tools
```

Open a new Codex chat and choose **Solve With Less** from the plugin picker. Try this request on a batch job in your own project.

```text
Use Solve With Less to improve this batch job. Count the work it repeats and check that the results, errors, and Stop button still work the same way.
```

To install from a local copy, run `codex plugin marketplace add .` from the package folder, then run the same install command.

## Use the skill on its own

If your agent can load standalone skills, install [this skill folder](skills/solve-with-less) using that agent's setup steps. The plugin and the standalone install use the same skill files.

The package uses the [MIT NON-AI license](skills/solve-with-less/LICENSE). Earlier releases keep their original MIT terms. The plugin manifest calls the current license `LicenseRef-MIT-NON-AI`. Keep the license and copyright notice when you share it. The [license template](skills/solve-with-less/LICENSE-TEMPLATE) keeps its author's notice.
