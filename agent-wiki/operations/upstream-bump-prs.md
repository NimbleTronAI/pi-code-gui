# Upstream bump PRs

> **Status:** evolving

How the extension keeps up with the two upstream releases Dependabot cannot handle, by opening a
pull request that already does the bump, the way Dependabot does for ordinary dependencies.

## What is tracked, and why Dependabot can't

| target | what moves | why not Dependabot |
|---|---|---|
| `@earendil-works/pi-ai` | the devDependency **and** `src/model-registry.generated.json` (the bundled catalog, which carries model PRICING) | a bare version bump fails the build until the catalog is regenerated, so `.github/dependabot.yml` ignores it by name |
| `@earendil-works/pi-coding-agent` | `testedAgainst` in `src/pi-sdk-version.json` | installed globally, not a manifest dependency, and moving the number means actually running the extension on that release |

## The flow (`.github/workflows/upstream-currency.yml`, Mondays 07:00 UTC)

1. **check:** `scripts/check-currency.mjs --json` says which targets are behind.
2. **prepare-pi-ai** (read-only token): `pnpm add -D` the new version, `gen:model-registry`, then the
   supply-chain scan, type-check, lint, unit tests, catalog consistency and a production build.
   `scripts/registry-diff.mjs` tables the catalog changes. A move of 2x or more, or a model going
   to or from free, is flagged. A CACHE price appearing is not: pi-ai fills those in routinely,
   and flagging them buried the real moves.
3. **prepare-sdk** (read-only token, no secrets): installs the release globally and
   runs `scripts/live-sdk-check.mjs`, described below. `testedAgainst` moves only on a pass.
4. **open-prs** (the only job that can push, as the org's bot App): `scripts/upstream-pr.mjs`
   refuses a patch that touches files outside its target's allowlist. It then commits to
   `upstream/<target>-<version>` on top of main and opens or updates the PR. A newer release
   closes the older PR. Because the App's pushes and PRs trigger workflows, CI runs on them as on
   anyone's.
5. **report:** `scripts/report-currency-issue.mjs` keeps an issue open only for a stale target
   with no PR (preparation failed, or PR creation failed) or a CRITICAL supply-chain finding,
   and in exactly those cases it then **fails the run**, with one annotation per reason. A
   green run means every stale target has a PR. (Until 2026-11-24 a stuck run finished green.)

The pi-ai PR bumps the patch version and adds a CHANGELOG line, so merging it releases the new
catalog. The line also says which Pi SDK it was tested against: the new release if its live check
passed in the same run (its own PR may still be open), otherwise the one main records. Either way
the line is true, so the two PRs can be merged in any order, and the PR says so. The SDK PR changes nothing that ships, so it does neither. A PR whose checks failed
opens as a draft. A failed live check opens no PR, and the issue carries its report.

**Auto-merge.** Every bot PR whose checks passed merges itself once CI passes; only a draft
(a failed check) waits. There is deliberately no hold for price moves (founder's decision,
2026-11-24); the price table stays in the PR as a record. main needs one approval and a PR's
author cannot approve it, so the job's GITHUB_TOKEN approves (repo setting "Allow GitHub Actions
to create and approve pull requests") and the App enables auto-merge, so the merge into main is
the App's and triggers `release.yml`: **an auto-merged pi-ai PR releases with nobody involved.**
Dependabot minor and patch PRs get the same treatment in `dependabot-auto-merge.yml`
(`dependabot/fetch-metadata` reads the update type); majors wait. Dependabot PRs carry no version
bump; `release-pr.yml` opens one auto-merging "Release X" PR after they merge (see
[Build Pipeline](build-pipeline.md)). This relies on main requiring
the CI check ("Lint, type-check and test", which `ci.yml` also runs on `merge_group`), and on the
repo's "Allow auto-merge" setting.

**Trust split:** upstream code (the install, the generator, the live check) runs only in the
read-only prepare jobs. The job that can push applies a patch and calls git and gh; it never
installs or imports upstream code.

**Why a GitHub App pushes, not GITHUB_TOKEN.** Three rules meet. `main` requires signed commits,
and a `git commit` on a runner is unsigned, so the bot builds the commit locally (for its exact
tree) and recreates it through GitHub's git-data API (blobs, tree, commit, ref), which GitHub signs
for a bot token only when the request names no custom author. The org ruleset
`nimbletron-author-email` restricts commit authors on every branch, so the bot's own author has to
be allowed by name (see setup step 4). The first real run (2026-11-24, as `github-actions[bot]`) was refused with GH013, and
#99 carried the error, as designed. The script stops if GitHub's tree differs from the local one
or the commit comes back unverified.

**Weekly reruns:** the branch is rebuilt on the latest main and force-pushed, but only when its
content would change, since a needless push re-runs CI and dismisses reviews. Once anyone else
pushes to the branch, the bot stops rebuilding it and only refreshes the description.

## The live SDK check

`pnpm run check:live-sdk` drives the real `PiService` and `SdkService` against the installed SDK
under the vscode stub, in a scratch `PI_CODING_AGENT_DIR`. It covers a tool-call turn, a thinking
turn, manual compaction, HTML export, persistence, reopen and replay, bridge tools in the resumed
session, Pi's reload refusal and its exact wording (SdkService matches it with a regex), a
/tools-narrowed reopen that keeps its history, and no unhandled events. Exit codes: 0 passed,
1 failed, 2 could not run. It is the committed form of the [1.5.2 live run](pi-1.5.2-findings.md).

**No API key.** The model is pi-ai's own faux provider, scripted in the check. It is registered in
the *installed SDK's* copy of pi-ai (the api-registry the SDK dispatches through; a provider
registered in our `node_modules` copy is invisible to it) and declared to the SDK as a custom
provider in the scratch `models.json`. The SDK's agent loop, tools, compaction and persistence all
run for real; only the vendor HTTP call is replaced. The script answers from the context the SDK
sends it, so the checks stay strict: the secret word comes back only if the read tool's real
output reached the model, it thinks only if the SDK passed the thinking level through, and recall
after reopen works only if the history (here the compaction summary) went back into the context.
Two consequences of a scripted model, both handled in the check: the bridge-tool turn holds its
first answer until the reload-mid-response attempt has run (otherwise it finishes first and the
check measures a race), and the double is installed again after `session.reload()`, which resets
pi-ai's registry to the built-ins. Not covered: a vendor's wire format, which is pi-ai's to test.
Verified on 1.5.2 and 1.6.0, and it fails on a deliberately dropped thinking-delta.

## One-time setup

1. Org → Settings → Developer settings → GitHub Apps → **New GitHub App**: any name (the bot
   commits as `<slug>[bot]`), Homepage URL the repo, Webhook **Active** unticked, repository
   permissions **Contents** and **Pull requests** read and write, installable on this account only.
2. **Generate a private key**; **Install App** on `pi-code-gui` only.
3. Repo → Settings → Secrets and variables → Actions: secret **`UPSTREAM_BOT_PRIVATE_KEY`** (the
   `.pem` contents) and variable **`UPSTREAM_BOT_APP_ID`** (the numeric App ID; a secret of that
   name is accepted too).
4. Org ruleset **`nimbletron-author-email`** → its author-email metadata restriction is
   **"Must match a given regex pattern"** (not "must end with", which takes the pattern as literal
   text), allowing `@nimbletron.ai` and exactly the three bot identities that commit here:

   ```
   ^([A-Za-z0-9._%+-]+@nimbletron\.ai|49699333\+dependabot\[bot\]@users\.noreply\.github\.com|360807551\+nimbletron-upstream-bot\[bot\]@users\.noreply\.github\.com|41898282\+github-actions\[bot\]@users\.noreply\.github\.com)$
   ```

   Dependabot, the bot App, and `github-actions[bot]` (`release.yml`). A new App means a new
   `<id>+<slug>[bot]` address here. **Why not the bypass list:** auto-merge waits for every rule to
   pass. With `@nimbletron.ai` as a plain suffix rule, Dependabot PR #121 sat at "Merge is blocked"
   with the App's auto-merge on (2026-11-25); the regex unblocked it, and the next three App PRs
   (#122 Release 0.2.11, #123, #124) merged unattended. A bypass entry for the App is harmless but
   no longer needed. The author email is unverified text anyway; main's signed-commit rule is the
   real check.

5. Repo Actions **event policy** allowing `pull_request_target` for
   `dependabot-auto-merge.yml` only. Since 2026-12-02 GitHub blocks `pull_request_target` by
   default in public repositories unless an Actions event policy allows it; a blocked run ends in
   `startup_failure` with no jobs and no log (#131, 2026-12-07, the first Dependabot PR after the
   cutoff). The workflow needs the event, because Dependabot-triggered `pull_request` runs cannot
   read Actions secrets and the bot App's key is one, and it is safe with it: it checks out and runs
   nothing from the PR, and acts only for Dependabot. Created through the API (policy 26009,
   https://github.com/NimbleTronAI/pi-code-gui/settings/actions/rules/26009):

   ```bash
   gh api -X POST repos/NimbleTronAI/pi-code-gui/actions/policies \
     -H "X-GitHub-Api-Version: 2026-03-10" --input - <<'JSON'
   {"name":"Allow pull_request_target for Dependabot auto-merge","enforcement":"active",
    "conditions":{"workflow_path":{"include":[".github/workflows/dependabot-auto-merge.yml"],"exclude":[]}},
    "rules":[{"type":"restrict_action_events","parameters":{"allowed_events":["pull_request_target"]}}]}
   JSON
   ```

   **Allowed events is an allowlist:** a workflow the policy targets may run on the listed events
   only, so never widen its target to other workflows (CI, release) or they stop starting.
   Enforcement must be `active`; `evaluate` only records, and is Enterprise-only. A new
   `pull_request_target` workflow needs its own path added (after the same safety review), or it
   fails to start. Blocked runs show under Settings → Actions → **Policy insights**. The first
   POST returned 404 and the identical retry succeeded, so a 404 there most likely means the token
   could not write at that moment (GitHub answers 404 rather than 403 to hide what it refuses).

   **Retrying a blocked Dependabot PR:** the workflow runs on `opened`/`reopened` only, and acts
   only when Dependabot is the actor, so reopening by hand runs it as *skipped*. Closing a
   *grouped* Dependabot PR deletes its branch at once, so `@dependabot reopen` cannot work either;
   use Insights → Dependency graph → Dependabot → **Check for updates**, which opens a fresh PR
   (#132 did, and released v0.2.15 unattended).

The same App makes the signed "Release X" commit on `release/next` (`release-pr.yml`) and
enables auto-merge on Dependabot minor/patch PRs (`dependabot-auto-merge.yml`).

Without 1–3 no PR is attempted and the issue says the App is not set up. The live check needs no
secret.

Related: [Build Pipeline](build-pipeline.md), [SDK Resolution](sdk-resolution.md),
[Open items](open-items.md).

> **Last updated:** 2026-12-07 — setup step 5: repo Actions event policy allowing `pull_request_target` for the auto-merge workflow (GitHub blocks it by default in public repos since 2026-12-02). 2026-11-30 — `release-pr.yml` starts this workflow (workflow_dispatch) when a Dependabot update is waiting and the catalog is behind ([Build Pipeline](build-pipeline.md)). 2026-11-25 — the author-email ruleset allows the bot identities by regex instead of a bypass list (auto-merge never uses a bypass); first unattended chain Dependabot → Release PR → upstream PRs → v0.2.12. 2026-11-24 — created: the currency issue became PRs (branch `ci/upstream-bump-prs`); live check moved to the faux provider, so no API key; bot commits signed through the API and pushed by an org GitHub App on the ruleset's bypass list; a stuck run now fails; the pi-ai note names the tested SDK; auto-merge for every passing bot PR and Dependabot minor/patch; Dependabot releases via one release/next PR instead of per-PR bumps.
