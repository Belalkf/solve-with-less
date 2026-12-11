# Solve With Less

Use this Codex skill to find work your app repeats, choose a simpler method, and check that the app still gives the same results. Ask for a short lesson when you want to understand the method.

## Install in Codex

Run these commands in a terminal.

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

The package uses the [MIT license](skills/solve-with-less/LICENSE). Keep the license and copyright notice when you share it.
