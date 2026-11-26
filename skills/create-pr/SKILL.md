---
name: create-pr
description: Create a PR on an OSAC component repo (including the osac mono-repo, which may need per-component validation for multiple touched components in one pass) using the fork-based workflow. Runs repo-specific validation (build, test, lint), pushes to the developer's push remote, and opens a PR against the upstream repo with proper title format. Use when the user says 'create PR', 'open PR', 'submit for review', 'push and create PR', or when finishing a feature branch.
metadata:
  version: "0.3.0"
---

# Create PR

Create a PR on an OSAC component repo using the fork-based workflow.

**Announce at start:** "Using the create-pr skill to validate and submit a PR."

## Prerequisites

- `gh` CLI authenticated (`gh auth status`)
- A push remote configured (developer's personal repo — the push target)
- Commits on a feature branch, not `main`
- `resolve-remotes.sh` available via a vendored `osac-ai-skills` checkout (`~/.osac-ai-skills` or `$REPO_DIR/.osac-ai-skills` — run `tools/bootstrap.sh` if neither exists)

## Step 1: Detect Context

Determine which component repo you're in and gather branch state.

```bash
REPO_DIR=$(git rev-parse --show-toplevel)
BRANCH=$(git branch --show-current)
```

**Resolve remote names** before deriving the repo name or running gate
checks — see [resolve-remotes.md](references/resolve-remotes.md) for the
vendor-lookup snippet. Sets `$UPSTREAM_REMOTE`, `$PUSH_REMOTE`, and
`$OSAC_AI_SKILLS_DIR`.

```bash
# Derive from the resolved upstream remote, not $(basename "$REPO_DIR") -- a
# worktree's directory name (e.g. ../osac-feature-branch, per
# cross-repo-workflow.md) doesn't match the repo name, which would silently
# skip mono-repo component detection below. Also not remote.origin.url
# directly -- resolve-remotes.sh already found the real upstream remote by
# URL/org, not by assuming it's named "origin".
REPO_NAME=$(git -C "$REPO_DIR" remote get-url "$UPSTREAM_REMOTE")
REPO_NAME="${REPO_NAME##*/}"
REPO_NAME="${REPO_NAME%.git}"
```

**Gate checks — stop if any fail:**

| Check | Command | Fail action |
|-------|---------|-------------|
| Not on main | `[[ "$BRANCH" != "main" ]]` | Stop: "You're on main. Create a feature branch first." |
| Push remote exists | `git remote get-url "$PUSH_REMOTE"` | Stop: "No push remote detected." — see [No push remote detected](#no-push-remote-detected) below |
| Has commits ahead of main | `git log main..HEAD --oneline` | Stop: "No commits ahead of main. Nothing to submit." |
| Clean working tree | `git status --porcelain` | Stop: "Uncommitted changes detected. Commit or stash before proceeding." |

### Mono-repo component detection

`osac` is a mono-repo containing `fulfillment-service`, `osac-operator`,
`osac-aap`, `osac-installer`, `bare-metal-fulfillment-operator`, and
`osac-csi-driver` as subdirectories — a single PR can touch more than one of
them. When `$REPO_NAME` is `osac`, detect which subdirectories this branch
actually touches instead of assuming a single component:

```bash
# Keep the (fulfillment-service|osac-operator|osac-aap|osac-installer|
# bare-metal-fulfillment-operator|osac-csi-driver) list in sync with
# bootstrap.sh's MERGED_COMPONENTS array (in consumer repos), references/
# file-classification.md's File Classification table, and references/
# validation-commands.md's per-component "## <name>" sections, if a future
# component merges into osac or one of these splits out.
#
# KNOWN GAP: osac-metering is a real mono-repo subdirectory (consumer
# AGENTS.md) absent from all four lists above, with no build/test tooling
# defined yet -- flagged below (UNSUPPORTED_COMPONENTS_TOUCHED) instead of
# guessed commands, so it's never silently treated as "no component touched."
if [[ "$REPO_NAME" == "osac" ]]; then
  # Diff from the merge-base, not a raw two-ref diff against main's current
  # tip — see review-gate's Step 1 for why (main advancing after divergence
  # would otherwise misclassify touched components). No trailing `|| true`
  # on the awk pipelines: "nothing matched" is a valid empty result, but a
  # genuine `git diff`/`git merge-base` failure must still propagate.
  MERGE_BASE_FOR_COMPONENTS=$(git merge-base main HEAD)
  CHANGED_PATHS=$(git diff "$MERGE_BASE_FOR_COMPONENTS" --name-only)
  TOUCHED_COMPONENTS=$(printf '%s\n' "$CHANGED_PATHS" \
    | awk -F/ '$1 ~ /^(fulfillment-service|osac-operator|osac-aap|osac-installer|bare-metal-fulfillment-operator|osac-csi-driver)$/ { print $1 }' \
    | sort -u)
  UNSUPPORTED_COMPONENTS_TOUCHED=$(printf '%s\n' "$CHANGED_PATHS" \
    | awk -F/ '$1 == "osac-metering" { print $1 }' | sort -u)
else
  TOUCHED_COMPONENTS="$REPO_NAME"
  UNSUPPORTED_COMPONENTS_TOUCHED=""
fi
```

`$TOUCHED_COMPONENTS` may list zero, one, or multiple names. Use it in Steps 2
and 3 to select which per-component block(s) apply — run every matching block,
not just the first. Three distinct cases, not two:

- **Both empty** — a genuine no-component change (e.g. `osac/README.md`).
  Skip the component-specific parts of Steps 2 and 3.
- **`$UNSUPPORTED_COMPONENTS_TOUCHED` non-empty** (currently only
  `osac-metering`) — **stop**, don't skip. Read that component's own
  CLAUDE.md/Makefile, confirm the correct build/lint/test sequence
  manually, and only then continue.
- **`$TOUCHED_COMPONENTS` empty but root-level files affecting multiple
  builds are touched** (`osac/go.work`, a root `Makefile`,
  `.github/workflows/`) — don't skip validation, read `osac`'s own
  `AGENTS.md`/`CLAUDE.md` for the correct root-level check.

## Step 2: Run Validation

Record the full `HEAD` SHA being validated. Run the checks for every
component in `$TOUCHED_COMPONENTS` **before**
pushing. See [validation-commands.md](references/validation-commands.md)
(**read before running this step**) for the exact per-component
build/lint/test commands — if `$TOUCHED_COMPONENTS` lists more than one,
run **every** matching block in the same pass; that's the point of one PR
covering multiple mono-repo components.

**If any check fails:** Stop. Show the failure output. Do not proceed to push.

If the recorded HEAD changes or validation leaves the tree dirty, stop
and resolve that before continuing.
**If all checks pass on the same clean commit:** Continue to Step 3.

## Step 3: Check Test Coverage

Analyze the diff to detect production code changes that lack corresponding test changes. This is **advisory only** — it warns but does not block PR creation.

Compute the merge-base first — same fail-closed pattern as `review-gate`'s
Prerequisites:

```bash
MERGE_BASE=$(git merge-base main HEAD)
```

If this command fails, stop and report the error — do not continue with an
empty or missing merge-base. Step 1 already validated that `main` exists,
so a failure here indicates a deeper problem (e.g., unrelated histories).

Then list the changed files:

```bash
git diff "$MERGE_BASE" --name-only --diff-filter=AMR
```

Classify each changed file using the component-specific rules in
[file-classification.md](references/file-classification.md) (**read
before running this step**) — for `osac`, only apply the row(s) matching
`$TOUCHED_COMPONENTS`.

**If gaps exist**, print a warning and continue:

```
⚠️  Test coverage gaps detected:

| Production file changed | Expected test file |
|------------------------|--------------------|
| fulfillment-service/internal/servers/foo_server.go | fulfillment-service/internal/servers/foo_server_test.go |

These files were added or modified without corresponding test changes.
This is a warning — proceeding with PR creation.
```

**If no gaps**, print: "✅ Test coverage looks good — all changed production files have corresponding test changes."

**Always continue to Step 4** regardless of the result.

## Step 4: Pre-Flight Review Gate

Read the [reviewer config](references/reviewer-config.md) and
[finding dispositions](references/finding-dispositions.md) references.
Review the same clean commit that passed Step 2.

### 4.1: Validate Config and Launch Reviewers in Parallel

Read `${OSAC_AI_SKILLS_DIR}/skills/.config/create-pr-reviewers.yaml` and run
the reference's Validation Checklist in order. Also require the
CI-mandated `security-review` entry to be enabled, marked
`mandatory: true`, and point to `skills/security-review/SKILL.md`.
Report any failed check as `INVALID` before fan-out.

Capture the [review scope](references/finding-dispositions.md#review-report).
For each enabled reviewer, substitute `{skill}` (resolved under
`$OSAC_AI_SKILLS_DIR`), `{base}` (default `main`), `{category}`, and
`{repo_dir}` (`$REPO_DIR`) into `prompt_template`. Each reviewer diffs from
its own configured base's merge-base with HEAD in `$REPO_DIR`.

Launch one background subagent per enabled reviewer, all in the same
message, each with its substituted prompt. Wait for every reviewer.
Lack of concurrent fan-out or a way to bound the wait, and any reviewer
taking more than 10 minutes, are `INVALID`. Use a wall-clock timeout
where available.

### 4.2: Validate Outputs and Aggregate Results

Apply the [Output Contract](references/reviewer-config.md#output-contract)
to each reviewer response. If any result is `INVALID`, missing,
unparseable, or timed out, name the reviewer and report every spawned
reviewer's redacted output. Use raw output if unparseable and findings
otherwise. The overall result is `INVALID`.

Verify the reviewed scope stayed stable. A changed or unverifiable scope
makes the review `INVALID`. For valid reviews, give the report a fresh
review ID and each real finding a per-review ID. Keep the original
severity and configured reviewer name. Exclude `NONE` rows. Apply the
Output Contract's redaction rules to every displayed finding.

```markdown
| ID | Severity | Reviewer | Category | File:Line | Issue | Suggestion |
|----|----------|----------|----------|-----------|-------|------------|
| F1 | ... | performance-review | Performance | ... | ... | ... |
```

### 4.3: Determine Overall Verdict

| Condition | Original verdict |
|-----------|------------------|
| Config, reviewer result, or review scope is invalid | INVALID |
| Any finding is `CRITICAL` or `IMPORTANT` | BLOCKED |
| Only `ADVISORY` findings or no findings | PASS |

### 4.4: Gate and Report

**INVALID:** Stop. Report every spawned reviewer's redacted result.
Resolve the reported config, review tooling or scope problem, or escalate
it. Do not edit the reviewed change or its Git state to make a failed
scope computation succeed.

**BLOCKED:** Show the report and hold publication. For fixes, use a new
commit, refresh Step 1's context, and rerun Steps 2–4 with a new report.
The developer can also provide dispositions for the current report.

**PASS:** Show the report, including any advisory findings. Continue
normally to Step 5 unless the developer requests a disposition.

**With dispositions:** Use the
[developer decision rules](references/finding-dispositions.md#developer-decisions)
for individual false-positive dismissals and deferrals at any severity
and from any reviewer. Verify every decision and require one for every
blocker. Wait for affirmative developer direction on the current report
and decision set. Keep the original verdict and finding rows, and report
`PROCEED WITH DISPOSITIONS` as the publication outcome for a draft only.
Failed validation and `INVALID` always stop publication.

## Step 5: Push to Push Remote

Always push to `$PUSH_REMOTE`, never to `$UPSTREAM_REMOTE`.

Before pushing on either path, check the outgoing branch history and
any prepared publication material using
[Publication safety](references/finding-dispositions.md#publication-safety).

**With dispositions:** Prepare the draft PR details from Steps 6 and 7
before pushing. Verify the current report, its decisions, and the fork
destination using
[Before push and PR creation](references/finding-dispositions.md#before-push-and-pr-creation).
Immediately after the checks pass, push only the reviewed full HEAD SHA
(`$REVIEWED_HEAD`) to the approved fork branch:

```bash
git push --no-follow-tags "$PUSH_REMOTE" "$REVIEWED_HEAD:refs/heads/$BRANCH"
```

**Ordinary path:**

```bash
git push -u "$PUSH_REMOTE" "$BRANCH"
```

If push fails due to diverged history, do not force-push automatically. Show the push error to the user and ask them for explicit instructions on how to proceed.

## Step 6: Determine PR Title

The PR title must include the Jira ticket key if one exists.

**Format:** `<TICKET-KEY>: <short description>`

Examples:
- `OSAC-853: add AAP presubmit e2e-vmaas job`
- `MGMT-24256: add E2E test skill stubs`

Extract the ticket key from the branch name if it follows the convention (`feat/OSAC-123`, `fix/MGMT-456`):

```bash
TICKET=$(echo "$BRANCH" | grep -oE '(OSAC|MGMT)-[0-9]+' || true)
```

If no ticket key is found, ask: "Is there a Jira ticket for this work? (e.g., OSAC-123)"

If none, omit the prefix — just use a descriptive title.

## Step 7: Create PR

`fulfillment-service`, `osac-operator`, `osac-aap`, `osac-installer`,
`bare-metal-fulfillment-operator`, and `osac-csi-driver` share one remote pair
— the `osac` mono-repo — so this step creates a single PR covering every
component touched in `$TOUCHED_COMPONENTS`, not one PR per component.

Determine the upstream repo from the resolved upstream remote. On the
ordinary path, resolve the fork owner as below. For dispositions, use
the fork owner verified from the effective push destination.

```bash
UPSTREAM=$(gh repo view "$(git remote get-url "$UPSTREAM_REMOTE")" --json nameWithOwner -q .nameWithOwner)
FORK_OWNER=$(gh repo view "$(git remote get-url "$PUSH_REMOTE")" --json owner -q .owner.login)
```

Construct the title from the ticket key and a short description (ask the user if unclear):

```bash
PR_TITLE="${TICKET:+$TICKET: }<short description>"
```

Create the PR from `$PUSH_REMOTE` to upstream. Replace `<SKILL_VERSION>` in
the trailer with this skill's `metadata.version` value and check the
title, body and links for publication safety. On the disposition path, include
the [disposition summary](references/finding-dispositions.md#publication-safety)
in the body, recheck the bindings and pushed ref immediately before
creation, and set `PR_MODE=(--draft)`. Set `PR_MODE=()` on the ordinary
path. If draft creation fails, stop and report the state of the fork
branch. Ordinary CI, human review, and merge requirements still apply.

```bash
gh pr create \
  "${PR_MODE[@]}" \
  --repo "$UPSTREAM" \
  --head "$FORK_OWNER:$BRANCH" \
  --base main \
  --title "$PR_TITLE" \
  --body "$(cat <<'EOF'
## Summary
<1-3 bullet points describing what changed and why>

## Jira
<link to Jira ticket, or "N/A">

## Test plan
- [ ] <verification steps taken>
- [ ] Unit tests pass
- [ ] Lint/format checks pass

<Insert the publication-safe disposition summary for a draft with dispositions. Omit this line otherwise.>

---

_This PR description was drafted with AI assistance ([create-pr](https://github.com/osac-project/osac-workspace/tree/main/skills/create-pr) v<SKILL_VERSION>). Review for accuracy_
EOF
)"
```

## Step 8: Report Result

Display the PR URL as a clickable markdown link:

```text
PR created: [#<number>](<url>)
```

If published with dispositions, verify the PR is a draft on the reviewed
head and report `PROCEED WITH DISPOSITIONS` with the publication-safe summary.

If PRs in genuinely separate repos exist (e.g. `osac` + `osac-test-infra` — not
just multiple components within `osac`, which is one PR), remind: "Link
related PRs in the description (e.g., 'Depends on osac-project/osac#123')."

## Quick Reference

| Step | What | Gate |
|------|------|------|
| 1 | Detect context, resolve remotes | Not on main, push remote exists, commits ahead |
| 2 | Run validation | All checks pass |
| 3 | Check test coverage | Advisory warning (does not block) |
| 4 | Pre-flight review gate | Run all enabled reviewers, including Security. Continue on ordinary PASS or with valid, developer-authorized dispositions. INVALID stops. |
| 5 | Push branch | Publication safety and applicable binding checks pass, then push to `$PUSH_REMOTE` |
| 6 | Determine title | Jira key included if available |
| 7 | Create PR | PR created against upstream repo. Dispositions require current bindings and a draft. |
| 8 | Report | Show PR URL |

## Common Issues

### No push remote detected

Run `"${OSAC_AI_SKILLS_DIR}/tools/resolve-remotes.sh" --print` to see detected remotes (`$OSAC_AI_SKILLS_DIR` is always set by this point). If no push remote was found, add one:

```bash
git remote add <name> git@github.com:<your-username>/<repo>.git
```

The name can be anything (`fork`, `myfork`, your username) — `resolve-remotes.sh` detects it by URL, not by name.

### `gh pr create` fails with "not authenticated"

```bash
gh auth status
gh auth login
```

### Push rejected (branch already exists on remote)

Do not force-push automatically. Show the push error to the user and ask them for explicit instructions on how to proceed.

### PR already exists

```bash
gh pr list --repo <upstream> --head <push-remote-owner>:<branch>
```

If a PR already exists, show its URL instead of creating a duplicate.
On the disposition path, check before pushing as well so the push can't
update an open PR outside the draft workflow.

## Red Flags

**Never:**
- Push to `$UPSTREAM_REMOTE` — always use `$PUSH_REMOTE`
- Create a PR from `main`
- Skip validation checks
- Skip the pre-flight review gate (Step 4) or push after an INVALID result
- Publish with blockers lacking valid dispositions or with decisions that are stale, incomplete, or lack affirmative developer direction
- Create a ready-for-review PR or mark it ready as part of the disposition path
- Expose sensitive material in branch history, the PR, or linked material
- Force-push without user confirmation
- Create a PR with failing tests
- Amend an existing commit — always create a new one

**Always:**
- Resolve remotes with `resolve-remotes.sh` before pushing
- Run repo-specific validation first
- Run the pre-flight review gate before pushing
- Push to `$PUSH_REMOTE`
- Include Jira ticket key in title when available
- Check for existing PRs before creating duplicates
