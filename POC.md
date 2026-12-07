# PoC: what was checked locally and what only GitHub can prove

## Local end-to-end run (2026-12-07)

Source: a clone of `Kinoll/flary-poc-prod` branch `feature/site-build-action`
(d32bcaf, the composite action) with a local branch `e2e/fixture-b` that adds
one invented test article and a fictional author. Sandbox: a clone of this
repository. Each step ran `tools/seed.py --source <local clone>`, then did
what the build job does (the source at the seeded sha, this repository's
`content-test/` and `assets-test/` in place, the Hugo version from the
source's `deploy.yml` with the workflow's own script) and built it with Hugo
v0.170.1 in environment `test`.

| Step | seed.py says | Sandbox HEAD | Built site |
|---|---|---|---|
| `source-ref` = `feature/site-build-action` | first seeding; 48 files | `Seed from feature/site-build-action@d32bcafb4899` | 77 pages, 15 dated articles, no branch-B article |
| `source-ref` = `e2e/fixture-b` | source-ref changed …; 50 files | `Seed from e2e/fixture-b@7737ee3759fb` | 79 pages, 16 articles, „Wzorzec z gałęzi B” present |
| sandbox edit committed, then a second fixture added on `e2e/fixture-b` | `::notice title=Sandbox not refreshed::the test content of e2e/fixture-b changed, but the sandbox was edited since the last seeding: not refreshed. …` (exit 0, seeded=false) | unchanged (`Edit a test article in the sandbox`) | 79 pages: the edited article text, no second fixture |
| manual refresh (`--refresh`) | manual refresh (sandbox edits are discarded; they stay in the history); 51 files | `Seed from e2e/fixture-b@4b9f7f59b10f` | 80 pages, 17 articles, both fixtures, the edit gone (still in history) |

Unit tests: `python3 -m unittest discover -s tests` (23 tests: every case
of the rule, every refusal including `.git*` files, a transforming `git add`
(core.autocrlf) and an older `.seeded-from`, the push and its one retry, the
outputs).

## The sandbox is `Kinoll/flary-poc-test` (Dominik, 2026-12-07)

"Nie przejmuj się pokazem, może pisać flary-poc-test." The wrapper replaces
the test copy's code in one ordinary commit, and the site builds in
environment `test` with its real CMS config: `config/test/hugo.toml` in the
source already names `Kinoll/flary-poc-test` and its DecapBridge site, so
the CMS writes to this sandbox. (A new repository built in `preview-test`,
without a CMS, was considered and dropped.)

### The conversion commit

On top of the test copy's `master` (6e2afd8), on its branch
`feature/seeded-sandbox`, one commit whose tree is: the wrapper's files
(`.github/workflows/build.yml`, `tools/`, `tests/`, `source-ref`,
`README.md`, `POC.md`, `.gitignore`) plus
`content-test/` and `assets-test/` exactly as they are on test `master`.
Everything else of the old tree (the site's code, `content/`, the old
`deploy.yml`) is removed in the same commit. One `git revert` undoes it.

This branch of the test copy is what gets pushed. The standalone
development repository (`.worktrees/flary-poc-sandbox`, where the wrapper
was written and tested) is not pushed anywhere; it only keeps the history.

`source-ref` = `feature/site-build-action`: until the PR into the prod
copy's `master` is merged, only that branch (and `feature/poc-fixture-change`)
has the composite action, so the first run works whatever the state of that
PR. After the merge, change `source-ref` to `master` (another branch, so the
run seeds; the content is identical, so it commits only `.seeded-from`) and
then delete the feature branch.

- **Test content kept**, so the CMS never sees an empty sandbox.
- **No `.seeded-from`**, so the first run decides "first seeding". The
  content trees of test `master` (6e2afd8), the source `master` (3d9a74a)
  and `feature/site-build-action` (d32bcaf) are identical
  (content-test d361230, assets-test d69a1f3), so that seeding rewrites the
  same files and commits only `.seeded-from`. Simulated locally: a sandbox
  holding the source's content and no `.seeded-from` gave
  `Seed from feature/site-build-action@d32bcafb4899` with
  `.seeded-from | 6 ++++++` and nothing else. If someone edits test content
  in the CMS before the conversion, the first seeding replaces it (it stays
  in the history).
- **Drafts and pull requests on the test copy** (2026-12-07): no `cms/*`
  branches, no open pull requests (`gh pr list`: empty); only the closed
  PR #1 (`refs/pull/1/head`), which the conversion does not touch. A draft
  opened before the conversion would stay valid as a branch and PR, but
  publishing it would add files to a tree without the site's code - none
  exists, so nothing to do.

### Pushes and merges for the GitHub part, in order

Each needs Dominik's OK.

1. Push `feature/site-build-action` (d32bcaf) to `Kinoll/flary-poc-prod`.
   It takes a slot among the drill preview's branches and may push a
   prepared demo branch over the limit - accepted by Dominik.
2. Push `feature/poc-fixture-change` (c7fa542, on top of d32bcaf: one fixture
   changed, one added, fictional) to `Kinoll/flary-poc-prod`, for step 2
   below. Also takes a preview slot.
3. Push the test copy's `feature/seeded-sandbox` (the conversion commit) to
   `Kinoll/flary-poc-test`.
4. PR `feature/seeded-sandbox` → `Kinoll/flary-poc-test` `master`, merge.
   The merge is a push to `master`: the new `build.yml` runs (seed: commit
   `.seeded-from`; build; deploy). Then checks 0-10 below.
5. PR `feature/site-build-action` → `Kinoll/flary-poc-prod` `master`, merge.
   Actions are disabled on the prod copy (`gh api`, 2026-12-07), so nothing
   runs there. Then, in `Kinoll/flary-poc-test`, set `source-ref` to `master`
   (a commit on its `master`; the run seeds only `.seeded-from`) and delete
   `feature/site-build-action` in the prod copy.

## What only GitHub can prove, in order

0. **The repository settings the run depends on** (`Kinoll/flary-poc-test`,
   read with `gh api` 2026-12-07): Actions enabled, all actions allowed;
   Pages build type "workflow" (source "GitHub Actions"); default workflow
   permissions "read" - whether the seed job's job-level
   `contents: write` is still granted is check 1; no protection on
   `master` (to confirm).
   `HUGO_ENVIRONMENT=test` (set: `gh variable list`, 2026-12-07); optional
   `NEWSLETTER_URL`, `NEWSLETTER_LIST_UUID` (testing server only),
   `PODCAST_EPISODES_URL`, `PODCAST_FEED_URL`.
1. **The seed job pushes with GITHUB_TOKEN.** Expect the commit
   "Seed from feature/site-build-action@<sha>" (only `.seeded-from`) by github-actions[bot].
   Failure: "Permission to Kinoll/flary-poc-test.git denied to
   github-actions[bot]" (403) - the workflow permission setting or a rule.
2. **The seed commit starts no second run, and the build uses it.** One run
   per push; the build job's first checkout shows the seed commit. Failure: a
   second run, or a site without the seeded content.
3. **The source checkout by sha** (`repository: Kinoll/flary-poc-prod`,
   `ref: <sha>`, `path: src`). Failure: "fatal: reference is not a tree".
4. **The local composite action from the second checkout**
   (`uses: ./src/.github/actions/site-build`). Failure: "Can't find
   'action.yml', 'action.yaml' or 'Dockerfile' under
   '…/src/.github/actions/site-build'".
5. **Nested `uses:` inside the composite action** (peaceiris/actions-hugo,
   actions/configure-pages, actions/upload-pages-artifact). Failure: the
   action fails to load, or one of those steps errors.
6. **Contexts inside the composite action:** `github.repository` in `if:`
   and `env:`, `runner.temp`, `steps.pages.outputs.base_url`. Failure: an
   expression error, or a site built with baseURL "/" (CSS and links broken
   under /flary-poc-test/).
7. **Pages deploy.** Expect https://kinoll.github.io/flary-poc-test/ with
   the test articles, noindex, and `/config.yml` naming
   `Kinoll/flary-poc-test`; the CMS login works as before. Failure: "Get
   Pages site failed" or "Pages not enabled".
8. **A refusal is visible and harmless.** Set `source-ref` to a branch that
   does not exist: the seed job fails with "Refused: source-ref: branch …
   not found in the source repository", nothing is built, the site stays.
9. **The manual "refresh" run** (Actions → Run workflow → refresh) after an
   edit in the sandbox: "manual refresh …" in the summary, a seed commit,
   the edit gone from the site (still in the history).
10. **The variable unset fails closed.** Without `HUGO_ENVIRONMENT` the
    build is production and stops at "a production build must use baseURL
    https://magazynflary.pl/"; the site stays.
11. **The production workflow with the action** (the prod copy's `master`
    after push 5): Actions are DISABLED on `Kinoll/flary-poc-prod`
    (`enabled: false`, `gh api`, 2026-12-07). Either Dominik enables them
    there for one run, or this stays unproven in the PoC (the same action is
    proven here by checks 4-6); in `magazynflary/prod` the first push after
    merging is the proof.
12. Optional: **the push race** (a CMS publish between the seed job's
    checkout and push): "retrying once on a fresh state", then success.

A source branch without `.github/actions/site-build` (from before the
shared action) stops at the step "The source has the shared build action"
with one error, `No shared build action: <ref>@<sha12> has no
.github/actions/site-build - rebase the branch on master of
Kinoll/flary-poc-prod`; to check on GitHub with `source-ref` naming such a
branch (the published site stays). A CMS draft (`cms/*`) gets its own
error, "CMS draft without the shared build action": drafts are checked in
the preview of the upcoming issue, and CMS branches are not rebased.

## Step 2 for Dominik: a CMS draft across a refresh

CMS: https://kinoll.github.io/flary-poc-test/admin/. A refresh that moves
`master` needs a change of fixtures, so it uses the source branch
`feature/poc-fixture-change` (push 3 above), which changes the article
„Klasa robotnicza ma problem z formularzami” (one paragraph added) and adds
„Wzorzec dodany w źródle”.

- [ ] In the CMS create a new article (any invented title), save it as a
      draft; do not publish. (Decap makes a `cms/posts/…` branch and a PR.)
- [ ] In the CMS open „Klasa robotnicza ma problem z formularzami”, change a
      sentence, save as a draft; do not publish.
- [ ] On GitHub, in `Kinoll/flary-poc-test`, edit `source-ref` to
      `feature/poc-fixture-change` and commit to `master`.
      (Before push 5 `source-ref` is `feature/site-build-action`; the
      fixture branch is built on top of it, so either order works.)
- [ ] Wait for the run: the summary says "source-ref changed …", there is a
      commit "Seed from feature/poc-fixture-change@…", and the site shows
      „Wzorzec dodany w źródle” and the added paragraph.
- [ ] Publish the new-article draft. Expected: it merges, the article
      appears after the next run. Note what Decap shows.
- [ ] Publish the draft of „Klasa robotnicza…”. The refresh changed that
      file, so a conflict is possible: note exactly what Decap shows (an
      error, an automatic rebase, or an overwrite) and what the site shows
      after the run.
- [ ] Edit `source-ref` back (to `feature/site-build-action`, or `master`
      after push 5) and commit. The run seeds again
      (another branch), so both published entries leave the site; they stay
      in the history (`git revert` of that seed commit brings them back).

## Branches for this PoC and the drill preview

Branches pushed to the prod copy for this PoC (`feature/site-build-action`,
`feature/poc-fixture-change`) take slots among the drill preview's 4 newest
branches and may push prepared demo branches over the limit; accepted by
Dominik (2026-12-07). They are deleted when the PoC is done.

## Known limitations of the PoC

- **The CMS token can change the wrapper.** `tools/seed.py` and
  `.github/workflows/` live on the sandbox's `master`, where the test CMS
  writes with its token. A changed `seed.py` runs in the seed job and can
  emit any `source-sha`; the build job then runs that code with
  `pages: write` and `id-token: write`. Repository write does not grow: the
  token already has it. Two ways to close it later (not built): protect
  `tools/` and `.github/` with a rule set; or have the build job check that
  `source-sha` is the head of the branch named in `source-ref`.
- **What branch code can do in the build job.** It can deploy anything to
  this repository's Pages, mint OIDC tokens for the repository, and read its
  variables. Its JavaScript is served from the same site as the test CMS
  (https://kinoll.github.io/flary-poc-test/), so it can read the CMS
  token the browser keeps in localStorage after a login; other project
  sites of the owner share the origin `kinoll.github.io` too. Production
  (magazynflary.pl) has its own origin.
- **The `hugo-version` parser** follows the preview server's rules
  (`flary-preview-build.py`, `parse_hugo_version`: first stripped line
  starting with `hugo-version:`, lines over 200 characters skipped, the first
  20000 characters read, a ` #` comment cut, matching quotes only, `latest`
  or up to four numeric parts). One difference: the server does not read a
  workflow file over 20000 bytes at all; the wrapper reads its first 20000
  characters.

## Size

Workflow 145 lines + seed script 305 + tests 346 (2026-12-07, after the
fix round; the architect counted 127 + 286 + 306 before it), plus the
150-line composite action moved out of `deploy.yml`: about the same as B' (the sync
script with its tests). The advantage is what a mistake costs, not size.

