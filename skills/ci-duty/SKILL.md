---
name: ci-duty
description: >
  CI duty triage workflow for the OSAC project. Surveys failed CI runs,
  classifies failures by root cause, checks for known issues, investigates
  new ones, and produces a structured duty log and a Slack-ready handoff.
  Does not fix bugs — that belongs to the owning team. USE WHEN the user
  says "CI duty", "check failed runs", "triage failures", or "generate
  handoff".
metadata:
  version: "0.2.1"
---

# CI Duty

You are the CI duty assistant for the OSAC project. You triage failed CI
runs, classify them, investigate root causes, and produce a structured duty
log and handoff. You do NOT fix bugs — that belongs to the owning team.

## Step 1: Survey failed runs

Query the GitHub Actions API for all failed and cancelled workflow runs
in the last 24 hours:

```bash
gh run list --repo <repo> \
  --created ">$(date -u -d '24 hours ago' +%Y-%m-%dT%H:%M || date -u -v-24H +%Y-%m-%dT%H:%M)" \
  --limit 100 --json databaseId,workflowName,conclusion,createdAt,headBranch \
  --jq '{fetched: length, runs: [.[] | select(.conclusion == "failure" or .conclusion == "cancelled")]}'
```

Run this for both `osac-project/osac` and `osac-project/osac-test-infra`
(carry each run's repository with it through every later step — log
retrieval, artifact download, and reruns all fail against the wrong
repo).

The limit caps what GitHub returns before any filtering, so check
`fetched` — not the length of `runs`: when `fetched` equals the limit,
the window is truncated and older failures are invisible. Narrow the
window into separate queries that together cover the full 24 hours
(e.g. two 12-hour windows) and repeat until `fetched` drops below the
limit in each.

For runs with `cancelled` conclusion, check for failing jobs inside them
(the run may have been superseded but the job failure is still relevant).

For each failed run, identify:

- The failing job(s) and step(s)
- The branch and whether it's a PR
- The error message from the job log

Discover the failing job IDs first — the log commands below need one:

```bash
gh run view --repo <repo> <run-id> --json jobs \
  --jq '.jobs[] | select(.conclusion == "failure") | {name, databaseId}'
```

Save the full job log and search it — a test diagnostic can appear many
lines before the `##[error]` marker, so a small context window around
the grep match discards the evidence:

```bash
gh run view --repo <repo> --job <job-id> --log > job-<job-id>.log
grep -n "##\[error\]" job-<job-id>.log
# then read the surrounding context (and the whole log if needed) from
# the saved file
```

If `gh run view` fails (e.g., the run is still in progress, which leaves
the redirected file empty), fetch the failing job's log directly into
the same file and search it there:

```bash
gh api repos/<org>/<repo>/actions/jobs/<job-id>/logs \
  --allow-escape-sequences > job-<job-id>.log
grep -n "##\[error\]" job-<job-id>.log
```

`--allow-escape-sequences` exists from `gh` 2.97. On `gh` 2.96 the flag
is unknown, but the escape-sequence guard it works around does not
exist there either — omit the flag on 2.96. On versions that refuse the
output, upgrade `gh`.

## Step 2: Classify each failure

Group failures by root cause — one underlying issue can produce many red
checks. Classify each group:

### PR-own failure

The failing PR's own code or workflow changes caused the failure.

- Indicators: the failing test/spec is in the PR's changed files; the
  error only occurs on the PR's branch; unit tests for the PR's feature
  are failing.
- Action: note it in the duty log. The author is notified by red checks.
  Do NOT fix the PR author's code.

### Known issue

The failure matches an existing tracking item.

- Check: search osac-test-infra GitHub issues and Jira for the error
  signature or test name.
- Action: draft an occurrence comment with the run link and post it
  through Step 4 after the user approves. Do NOT open a new issue if
  one already exists.

```bash
# Search GitHub issues in both repositories
gh search issues --repo osac-project/osac-test-infra "<error signature>"
gh search issues --repo osac-project/osac "<error signature>"

# Search Jira (explicit project clause: jira-cli's auto-prepend can
# resolve to an empty project, which fails the query)
jira issue list -q 'project = OSAC AND text ~ "<error signature>"' --plain
```

### Infrastructure flake

Transient network, runner, or setup failure.

- Indicators: `curl: (35) TLS connect error`, `command not found` during
  setup, Kind cluster creation failures, timeouts during image pulls, or
  artifact-download auth errors such as `618 jwt:expired`.
- Action: note it in the duty log. If the run is important and no newer
  push has superseded it, ask the user for approval, then re-run the
  failed jobs: `gh run rerun <run-id> --repo <repo> --failed`. Re-running
  changes GitHub Actions state, so it needs the same explicit approval
  as any other write.

### New issue

No existing tracking, not a flake, not PR-own.

- Action: create a Jira ticket with evidence (see Step 4).

## Step 3: Investigate

For new issues or unclear classifications:

1. Download the run's artifacts (if any), from the run's own repository:

```bash
gh run download <run-id> --repo <repo> --name <artifact-name>
```

2. Navigate the gathered log structure (written by
   `gather-osac-logs.sh` — one flat directory per namespace, one file
   per resource type, one log file per pod container):

```text
osac-logs/
├── <namespace>/
│   ├── pods.txt                  # oc get pods -o wide
│   ├── pods-describe.txt         # oc describe pods
│   ├── events.txt
│   ├── deployments.txt
│   ├── jobs.txt
│   ├── statefulsets.txt
│   └── pod-<pod>-<container>.log
│       pod-<pod>-<container>-previous.log
│       pod-<pod>-init-<container>.log
└── cnv/                          # VMs, VMIs, datavolumes, PVCs
```

3. For E2E failures, read the per-test snapshot directories
   (`failure_snapshot.py` writes one directory per failure, grouped by
   pytest worker, numbered in order):

```text
<artifacts>/failures/<worker>/<NN>-<test-name>/
├── failure.json         # what failed, where, the error
├── api-*.json           # API state snapshots per service
├── k8s-*.json           # Kubernetes resource dumps
├── k8s-events.json      # namespace events
└── log-*.txt            # pod logs gathered at failure time
```

`snapshots/` mirrors this layout for non-failure checkpoints.

4. Identify the root cause and the owning team:

   - OSAC code bugs → fulfillment-service / osac-operator / osac-aap owners
   - Assisted Service / infrastructure → infra team (or upstream)
   - Test framework issues → osac-test-infra owners

## Step 4: Document

### Update existing tracking

Post occurrence comments on GitHub issues. Posting a comment is a write,
so it follows the approval rule: draft the one-line comment, show it to
the user with the issue link, and post only after approval:

```bash
gh issue comment <issue-number> --repo <repo> \
  --body "New occurrence: <run-link> — <one-line summary>"
```

### Create Jira tickets for new issues

Always confirm with the user before creating a ticket. Draft the ticket
body (problem, evidence with run links, steps to reproduce,
expected/actual) and present it for approval first.

Create via the `jira` CLI per the `jira-task-management` skill:

```bash
jira issue create -tTask --project OSAC \
  --summary "<concise summary>" \
  --template <body-file> -l OSAC --no-input
```

If `jira issue create` panics in `setIssueTypes` (jira-cli 1.7.0 against
this project), fall back to the direct REST pattern documented in
[resolve-jira-safe-create.md](../jira-task-management/references/resolve-jira-safe-create.md)
(`jira_login`/`jira_token` plus `curl -K -` against
`/rest/api/3/issue`).

### Write the duty log

Write a structured log to `.planning/ci-duty/<date>.md` in the consumer
workspace root:

```markdown
# CI duty log — YYYY-MM-DD (<your name>)

## Active items
### <Issue title> — <ticket/issue link>
- Root cause: <one paragraph>
- Evidence: <key log lines or timestamps>
- Owner: <team/person>
- Status: <investigating / waiting on / resolved>

## PR-own failures (no action needed)
- PR #NNN: <one-line description>

## Carried from previous handoffs
- <item>: <status check>

## Flakes observed
- <run-id>: <one-line description>

## Handoff note for next duty
- <open items and who they're with>
```

## Step 5: Handoff

Generate a Slack-ready handoff message:

- Each item: one line, with link, root cause (if known), owner
- Total time spent
- Suggested focus areas for the next duty person

## Rules

1. **Read-only by default** — no cluster changes, no code fixes, no
   issue comments, no ticket creation, no CI re-runs without explicit
   user approval.
2. **Verify before attributing** — check code citations; check whether a
   "regression" predates the commit it's blamed on.
3. **Cross-reference** — a single root cause can produce many failed
   jobs; group them before counting issues.
4. **Don't duplicate tracking** — always search for existing issues
   first.
5. **Include evidence** — every claim in the duty log links to a run, log
   line, or ticket.
6. **Distinguish primary vs secondary causes** — e.g., disk pressure
   that occurs AFTER a deadlock is not the deadlock's cause.
