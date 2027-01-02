# DeckyHub umbrella skills

Use these project skills when working in this repository. Each lives in `.agents/skills/<name>/SKILL.md`.

| Skill | Use it when |
| --- | --- |
| [`user-choice`](.agents/skills/user-choice/SKILL.md) | Changing anything a user reads or confirms before installing or updating: badges, warnings, checks, confirmations, update sources. |
| [`stay-current`](.agents/skills/stay-current/SKILL.md) | Starting any work here, before reviewing or reading code in a submodule, right after a submodule pull request merges to `main`, or when asked to update or sync: checks the pins and checkouts against each repository's `main`, bumps what's behind, clears out merged worktrees and branches. |
| [`submodules`](.agents/skills/submodules/SKILL.md) | Cloning or initializing the submodules, bumping the pinned commits, working inside a submodule, or fixing a broken or detached submodule checkout. |
| [`release-notes`](.agents/skills/release-notes/SKILL.md) | Pinning new submodule commits, or asked for release notes across the repositories: each repository's own notes are the source. |
| [`cross-repo-change`](.agents/skills/cross-repo-change/SKILL.md) | A change spans repositories, including registry data consumed by the plugin, browser extension or website. |

## Skills in the submodules

Also follow the relevant skills provided by each submodule:

- `deckyhub-plugin/.agents/skills/`: `branches`, `code-quality`, `compatibility`, `deck-test`, `deckyhub-registry`, `localization`, `no-duplication`, `plan-then-implement`, `readable-code`, `refresh-screenshots`, `regression-guard`, `release-notes`, `remote-install`, `safe-edits`, `test-hygiene`, `token-efficiency`, `ui-style-parity`, `update-dependencies`, `user-choice` (overview in `deckyhub-plugin/SKILLS.md`).
- `deckyhub-registry/.agents/skills/`: `audit-warnings`, `branches`, `compatibility`, `deckyhub-registry`, `plan-then-implement`, `regression-guard`, `release-notes`, `review-plugin-submission`, `safe-edits`, `same-name-plugins`, `ship-registry`, `user-choice`.
- `deckyhub-ext/.agents/skills/`: `badge-parity`, `extension-development`, `manual-testing`, `registry-data`, `regression-guard`, `release-extension`, `release-notes`, `safe-edits`, `update-dependencies`, `user-choice` (overview in `deckyhub-ext/SKILLS.md`).
- `deckyhub-site/.agents/skills/`: `branches`, `localization`, `release-notes`, `remote-install`, `seo-and-ai`, `user-choice`.
- `deckyhub-plugin-template/.agents/skills/`: `deck-test`, `readable-code`, `release`, `test-hygiene`, `update-dependencies`.
