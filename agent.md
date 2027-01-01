# Mr Wolf — agent SOP and rollback

Applies to `unclehowell/cedwyn-mr-wolf`, production branch `mr-wolf`. Rigid SOP; bypass only on the owner's express instruction. Current staged version: 4.2.2 (draft PR #31).

## Rules

1. **PR only.** Make changes on a feature branch and open one pull request into `mr-wolf`. Never push directly to `mr-wolf`.
2. **Update the pending PR.** If a draft or open PR already covers the work, add commits to it. Do not open a parallel PR and do not trigger a second preview for the same change.
3. **Preview before deploy.** Cloudflare Pages builds the PR branch. Show the preview URL to the owner before any deploy. Do not claim a URL is live until the page is rendered on the apex and on the mirror.
4. **Same-PR documents.** `CHANGELOG.md`, `README.md` and `agent.md` must be updated in the same PR as the code change.
5. **Version.** Stage one patch bump (`+0.0.1`). After merge, release that version with a tag, a GitHub release and the CHANGELOG entry. Do not add another bump unless the scope changes. Do not bump again for review fixes inside the same PR.
6. **Squash merge.** Keep `mr-wolf` history to one commit per PR. Record the squash note in the PR.
7. **Auto-merge.** Allowed only after 4 hours idle on the PR. Any activity (commit, comment, review, label change) resets the 4-hour clock. Auto-merge must never run while any HOLD item is open.
8. **HOLD items.** A HOLD item is any uncited factual claim, missing required link, open owner question, failed required check, or unverified preview render. List HOLD items in the PR body and clear each one before merge.
9. **Rollback in the PR.** Every PR states its rollback plan. Use the rollback steps below; never force-push and never rewrite history.
10. **Evidence wording.** Write "suspected, not alleged". Keep Parcel A and Parcel B separate. Cite a catalogue record for every factual claim and date. Do not publish Proton material. Never use the Tab interface.
11. **Muse relay.** The Muse Chats API is unpublished and has no endpoint. Use the Muse messenger. When the API is published, adopt it and add a WebMCP manifest in the Muse Chats API space.

## Merge checklist

- PR diff matches the declared file scope and commit history; no temp workflow files remain.
- Preview renders on the PR branch: current version in footer, `VERSION`, `lang.json` and `CHANGELOG.md`.
- Proof-position panel checked: SUSPECTED headings, owner-theory panel, Parcel A/B labels, every listed claim and date carries a link or an explicit qualifier.
- Tree view, gauge view, a lead modal and a record modal load; no relative catalogue or estate links.
- `python3 tools/test_tree.py`, `node --check mw.js`, `node --check tree.js` and JSON parse checks pass.
- HOLD items list is empty and every owner question is answered.
- `CHANGELOG.md`, `README.md` and `agent.md` are in the PR.
- Preview shown to the owner. Estate build guard (`build-cedwyn` step 22, Q&A completeness) must pass before any deploy is claimed.
- No ICO material in Mr Wolf unless the owner approves it explicitly.

## Release steps (after merge)

1. Confirm the squash merge commit on `mr-wolf` and that the staged version (currently 4.2.2) is in `VERSION`, `lang.json`, cache keys and footer.
2. Publish release `v4.2.2` with the CHANGELOG section.
3. Run `build-cedwyn` (`workflow_dispatch` in `unclehowell/cedwyn`) and watch the publish step. A failure at the Q&A guard leaves production on the previous version; report it as a blocker.
4. Render the apex `https://bucklerfamily.estate/mr-wolf/` and the mirror; claim live only after both render the new version.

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
2. Run `build-cedwyn` to rebuild the estate from the reverted `mr-wolf` head.
3. Render-check the apex and mirror. The previous release (`v4.2.1`, base `af63ab1`) is the fallback state; the standalone preview alias returns to the previous commit when the revert PR merges.
4. Do not force-push, do not delete branches, do not edit the legacy `section/mr-wolf` branch.

**4.2.2 rollback note:** the 4.2.2 diff changes only `index.html`, `mw.js`, `tree.js`, `tree.css`, `VERSION`, `lang.json`, `CHANGELOG.md`, `README.md` and `agent.md`. It does not change the evidence dataset, scores or legal analysis, so a revert returns the UI and links to v4.2.1 (`af63ab1`) with no data loss.
