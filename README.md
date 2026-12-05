# .github
Organization profile and shared configuration for Adventure Outdoors Productions.

## What is here

| Path | What it is | How it is used |
|---|---|---|
| [`profile/README.md`](profile/README.md) | Org profile page | Shown on the org's GitHub page |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | Issue forms: Idea, Bug, Task | Offered automatically by every org repo that has no issue templates of its own |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | PR description with checklist | Filled in automatically on new PRs in every org repo without its own PR template |
| [`templates/idea-brief.md`](templates/idea-brief.md) | One-page idea brief | Copy to `docs/idea-brief.md` in a new project |
| [`templates/decision-record.md`](templates/decision-record.md) | Decision record (ADR) | Copy to `decisions/ADR-NNNN-kebab-title.md` |
| [`templates/test-plan.md`](templates/test-plan.md) | Test plan with checkpoints (Expect / Fail / Recover) | Copy to `docs/test-plan.md` |
| [`templates/readme-template.md`](templates/readme-template.md) | Project README with Local setup, How to build, How to test | Copy to `README.md` in a new repo |

## How the defaults work

GitHub uses the issue and PR templates here for any repo in the org that has no
templates of its own. A repo that adds its own `.github/ISSUE_TEMPLATE/` folder
replaces all of these issue forms, not just one. This repo must stay public for the
defaults to apply.

The issue forms apply the labels `idea`, `bug` and `task`. GitHub only applies a
label that exists in the repo, so create `idea` and `task` in each repo
(`bug` exists by default).

Files in `templates/` are not used automatically. Copy them into the project repo.
