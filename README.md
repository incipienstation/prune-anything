# prune-anything

An [Agent Plugin](https://agent-plugins.org/) for pruning redundant tests and tests that miss regressions.

## Install

**Codex CLI** · Updates automatically on startup.

```sh
codex plugin marketplace add incipienstation/prune-anything --ref main
codex plugin add prune-anything@prune-anything
```

**GitHub Copilot CLI**

```sh
copilot plugin install incipienstation/prune-anything
```

**VS Code** — Run **Chat: Install Plugin from Source** and paste `https://github.com/incipienstation/prune-anything`.

## Use

> Use prune-tests to review tests/cart and show which tests cover the same behavior.

[MIT License](LICENSE) · [prune-tests source](https://github.com/caldoai/skills/tree/d5b68dace378219890d821adb3685538e2c69b04/skills/prune-tests) · [Upstream MIT notice](skills/prune-tests/LICENSE)
