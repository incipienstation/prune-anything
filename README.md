# prune-anything

An [Agent Plugin](https://agent-plugins.org/) for maintaining test suites.
Its first skill, `prune-tests`, looks for tests that repeat existing coverage,
assert on implementation details, or pass even when the behavior breaks.

## Install

In Codex CLI, register the Git marketplace and install the plugin for your user:

```sh
codex plugin marketplace add incipienstation/prune-anything --ref main
codex plugin add prune-anything@prune-anything
```

Codex checks the tracked branch during startup and refreshes the installed plugin
when the marketplace changes.

In GitHub Copilot CLI, run:

```sh
copilot plugin install incipienstation/prune-anything
```

In VS Code, run **Chat: Install Plugin from Source** and enter
`https://github.com/incipienstation/prune-anything`. Other
[compatible clients](https://agent-plugins.org/compatible-clients) can load the
repository root as an Agent Plugin.

## Use

Give the agent a path and say whether you want a review or edits. For example:

> Use prune-tests to review tests/cart. Report redundant cases and identify
> what still covers each behavior. Leave the files untouched.

> Use prune-tests to remove redundant tests in tests/cart and run the remaining
> cart tests.

## License and origin

This project uses the [MIT License](LICENSE). The independently maintained
[prune-tests skill](skills/prune-tests/SKILL.md) originated in
[caldoai/skills at d5b68da](https://github.com/caldoai/skills/tree/d5b68dace378219890d821adb3685538e2c69b04/skills/prune-tests).
Its [original MIT notice](skills/prune-tests/LICENSE) accompanies the skill.
