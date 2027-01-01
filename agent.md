# Mr Wolf — app facts and rollback

Applies to `unclehowell/cedwyn-mr-wolf`. Current staged version: 4.2.2 (draft PR #31). Production is 4.2.1 (`af63ab1`).

## App facts

- **Branches:** `mr-wolf` is the production source of truth; `main` is the default branch. Make changes on a feature branch and open one pull request into `mr-wolf`. Never push directly to `mr-wolf`.
- **Update the open PR:** add commits to the pending PR. Do not open a parallel PR and do not trigger a second preview for the same change.
- **Same-PR documents:** `CHANGELOG.md`, `README.md` and `agent.md` travel in the same PR as the code change.
- **Preview:** Cloudflare Pages project `cedwyn-mr-wolf` builds every branch and pull request: https://cedwyn-mr-wolf.pages.dev/. PR #31 alias: https://fix-muse-preview-defects.cedwyn-mr-wolf.pages.dev/. The standalone `.pages.dev` project is preview-only. Show the preview before any deploy.
- **Publish path:** the live estate build is `unclehowell/bucklerfamily-estate` (migrated from `unclehowell/cedwyn`). `split-repos.json` lists Mr Wolf as `mode: split-repo`, `deploy: repo`; `themes.json` sets `repo_branch: mr-wolf`. The workflow `build-cedwyn` (`.github/workflows/build.yml`, `workflow_dispatch` on `main`) assembles the site, and its `publish` job pushes branch `site`. Cloudflare project `cedwyn` serves branch `site` at the apex `https://bucklerfamily.estate/mr-wolf/`. The build writes `_cedwyn/reports/build.json` (`commit`, `built_at`); the apex and branch `site` `VERSION` show the live version.
- **Old estate repo:** `unclehowell/cedwyn` `build-cedwyn` runs fail at the Q&A completeness guard (step 22) and do not publish. They are not the live publish path.
- **Live claim:** claim a URL live only after the apex and the mirror both render it.
- **Content rules:** write "suspected, not alleged". Keep Parcel A and Parcel B separate. Cite a catalogue record for every factual claim and date. Do not publish Proton material. Never use the Tab interface. No ICO material in Mr Wolf unless the owner approves it explicitly.
- **Version:** one patch bump (`+0.0.1`) per change set. 4.2.2 is staged; do not bump again for review fixes in the same PR. After merge, release 4.2.2 with a tag, a GitHub release and the CHANGELOG entry.
- **Merge:** squash merge. Merge only when no HOLD item is open in the PR body. Auto-merge runs only after 4 hours idle; any activity (commit, comment, review, label change) resets the wait. Auto-merge must never run while a HOLD item is open. Bypass only on the owner's express instruction.
- **Muse relay:** the Muse Chats API is unpublished and has no endpoint. Use the Muse messenger. When the API is published, adopt it and add a WebMCP manifest in the Muse Chats API space.

## Release steps (after merge, HOLD items clear)

1. Confirm the squash merge commit on `mr-wolf` and that 4.2.2 is in `VERSION`, `lang.json`, cache keys and the footer.
2. Publish release `v4.2.2` with the CHANGELOG section.
3. Run `build-cedwyn` in `unclehowell/bucklerfamily-estate`: Actions → `build-cedwyn` → Run workflow on `main`. Watch the `publish` job push branch `site`. A skipped publish leaves production on the previous version; report it as a blocker.
4. Render-check the apex `https://bucklerfamily.estate/mr-wolf/` and the mirror. Claim live only after both render 4.2.2.

## Rollback

**Before merge:** close the PR, or add a revert commit to the same branch. Nothing is deployed.

**After merge, before deploy:** open a new PR into `mr-wolf` that reverts the merge commit:

```
git revert -m 1 <squash-merge-sha>
git push origin rollback/<name>
```

Merge the revert PR after the same preview check (no parallel preview alias; use the PR's own preview). Tag a patch release only if a release was already published; if `v4.2.2` was published, publish `v4.2.3` with the revert entry.

**After deploy:**

1. Revert the merge commit in a new PR as above, with the incident reason in the PR body and CHANGELOG.
2. Run `build-cedwyn` in `unclehowell/bucklerfamily-estate` to rebuild branch `site` from the reverted `mr-wolf` head.
3. Render-check the apex and mirror. The previous release (`v4.2.1`, base `af63ab1`) is the fallback state.
4. Do not force-push, do not delete branches, do not edit the legacy `section/mr-wolf` branch.

**4.2.2 rollback note:** the 4.2.2 diff changes only `index.html`, `mw.js`, `tree.js`, `tree.css`, `VERSION`, `lang.json`, `CHANGELOG.md`, `README.md` and `agent.md`. It does not change the evidence dataset, scores or legal analysis, so a revert returns the UI and links to v4.2.1 (`af63ab1`) with no data loss.
