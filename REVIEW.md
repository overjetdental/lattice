# Review instructions

First version for this repo. The org defaults that come with the AI PR gate already apply: security,
auth, secrets, PHI, tenant isolation, migrations, CI, infrastructure, dependencies, release pins and
production rollouts need a human; docs and tests are safe for AI review. This file adds the repo's own
layer, and the next round fills it in from this repo's recent PRs:

- **Human review required**: paths where every change needs a human.
- **Use cases that need a human**: risky behaviour, with the paths where it lives.
- **Safe for AI review**: the `yaml ai-pr-gate` allowlist below.

Keep it current: when a PR adds a feature or changes a feature's scope (new data it reads, writes or
sends, a new integration, new access rules, a new folder), update this file in the same PR.

```yaml ai-pr-gate
version: 1
```
