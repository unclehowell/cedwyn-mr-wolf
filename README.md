# Mr Wolf

The Mr Wolf webapp at [bucklerfamily.estate](https://bucklerfamily.estate/mr-wolf/), in its own repository
(webapp migration 59+1, issue #188 on unclehowell/cedwyn).

Split out of `unclehowell/cedwyn` branch `section/mr-wolf` on 5 Nov 2026. `SPLIT.json` records the source commit from that split; it is historical provenance, not a live sync indicator.

## App facts

- **Source of truth:** branch `mr-wolf` in this repository. `main` is the default branch. The retained `section/mr-wolf` branch in `unclehowell/cedwyn` is a legacy copy only. Never force-push and never delete the old branch.
- **Changes:** feature branch → one pull request into `mr-wolf`. Update an open pull request; do not open a parallel pull request or a second preview. `CHANGELOG.md`, `README.md` and `agent.md` travel in the same pull request. Show the preview before deploy.
- **Preview:** Cloudflare Pages project `cedwyn-mr-wolf` builds every branch and pull request: https://cedwyn-mr-wolf.pages.dev/ (preview only; PR #31 alias https://fix-muse-preview-defects.cedwyn-mr-wolf.pages.dev/).
- **Production build:** `unclehowell/bucklerfamily-estate` (migrated from `unclehowell/cedwyn`). `split-repos.json` lists Mr Wolf as `mode: split-repo`, `deploy: repo`; `themes.json` sets `repo_branch: mr-wolf`. The workflow `build-cedwyn` publishes branch `site`; Cloudflare project `cedwyn` serves the apex. `/mr-wolf/VERSION` on the apex shows the live version. The older `unclehowell/cedwyn` `build-cedwyn` runs fail at the Q&A completeness guard and do not publish.
- **Live claim:** claim a URL live only after the apex and the mirror both render it.

## Change rules and rollback

Prerequisite version: 4.2.1. Staged version: 4.2.2 (draft PR #31). Merge only when no HOLD item is open in the pull request; auto-merge waits for 4 hours idle and any activity resets it. After merge, release 4.2.2 (`+0.0.1`). See [`agent.md`](agent.md) for the release steps and the rollback procedure.
