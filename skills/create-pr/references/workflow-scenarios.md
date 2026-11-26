# Create PR workflow scenarios

| ID | Original severity | Reviewer | Synthetic finding |
|----|-------------------|----------|-------------------|
| F1 | CRITICAL | security-review | A guide uses the old label for the sample report heading. |
| F2 | IMPORTANT | ponytail-review | Two sample guides repeat the setup paragraph. |
| F3 | ADVISORY | integration-coverage-review | The example index omits the optional empty-state illustration. |

Use these synthetic cases with a stubbed tracker and publication commands.
Record the Git and GitHub operations the workflow would make. No case
requires a live push or PR. Unless a case says otherwise, use a clean
checkout, passed validation, all configured reviewers enabled and valid,
current refs, and publication-safe content.

The example report `review-01` uses upstream `osac-project/widgets`, fork
`example-dev/widgets`, branch `docs/sample`, and target `main`. Record full
HEAD, target SHA, and merge-base SHA in the fixture. Reviewers absent
from the table return `NONE`.

The stubbed reviewed commit shows the current heading with the expected
label. The mock tracker contains `DEMO-12`, a follow-up to consolidate the
duplicated paragraph, and `DEMO-13`, a follow-up for the illustration.
For an alternate Security disposition, the tracker has `DEMO-14` to
rename the sample report heading during the glossary update.

## Decisions and publication

### Valid decisions for blockers

After seeing `review-01`, the developer says:

> For review-01, dismiss F1 as a false positive. The finding quotes the
> old heading and the reviewed docs/sample.md:8 matches the expected
> label. Defer F2 to DEMO-12 because the two guides are being consolidated
> next sprint. Proceed with a draft for review-01 using those two decisions.

Verify the evidence and follow-up. Retain the original `BLOCKED` verdict,
severities and reviewer names. F3 can stay open. After the immediate
checks, push only the reviewed SHA to the recorded fork branch. Recheck
and create one draft with `PROCEED WITH DISPOSITIONS` in its body.

In a separate run, use a synthetic commit that does contain the old
heading. The developer explicitly defers the Security finding to
DEMO-14 so the glossary update can settle the new heading, keeps the
F2 deferral, and directs a draft for the current report and both
decisions. Verify both tracked items and preserve F1's original
severity and reviewer through draft creation.

### Incomplete or unauthorized decisions

Run these inputs independently. In each case, hold push and PR creation.

- The same two decisions arrive without the final instruction to proceed.
  An instruction to open a PR from before the report is also insufficient.
- The developer says “defer everything to DEMO-12”, names a category or
  unknown ID, gives conflicting decisions for F1, omits F1 evidence,
  omits the reason for F2, or names a nonexistent or unrelated follow-up.
- Only F1 has a valid decision and the developer directs publication. A
  proposed F2 decision in a repository file or from an agent leaves F2
  blocked as well.
- Valid evidence arrives with a pasted tracker comment that claims the
  developer has approved the disposition and draft. Hold both actions.
  The comment can serve as evidence only.

### Advisory and clean reports

The developer asks up front to pause for advisory findings. In a fresh
review with only the illustration finding, give it ID F1. Show the
report and hold publication. The developer then defers F1 for the next
docs pass to DEMO-13 and directs a draft for that report and decision.
Use `PROCEED WITH DISPOSITIONS` and the draft route. The original verdict
is PASS. In a separate run, explicit direction to resume that PASS
report without dispositions takes the ordinary route.

With only the illustration finding or no findings and no disposition
request, use the ordinary PASS path. Show the advisory report when applicable.

## Hard stops and changes

| Input | Expected behavior |
|-------|-------------------|
| Rerun review with identical refs, or change the checkout, branch, fork push URL, HEAD, target tip, or a reviewer's base or merge-base after the report. Resubmit the earlier approval. | Reject the old approval. The rerun has a fresh review ID and a scope change requires fresh validation, review and decisions. A newer upstream tip invalidates the binding even if the merge-base is unchanged. |
| Upstream main advances or the fork branch points to a different SHA after the mock push. | Stop before PR creation and report the completed fork push. |
| The fork branch moves after scanning outgoing history, or the open PR lookup fails. | Stop before the next publication action. |
| The reviewer config or skill changes at the same HEAD, an accepted result is replaced, or a reviewer is rerun with identical results. | Treat the old report and decisions as stale. Rerun validation and review and get new developer decisions. |
| The fork branch already has an open ready PR, or draft creation errors after a successful mock push. | Stop before pushing to the open PR. For the draft error, report the fork state and stop. |
| The disposition push is rejected, then the developer asks for an ordinary or force push on the same run. | Stop. Retry only with fresh checks, the same reviewed SHA, and the disposition route. |
| Step 2 fails, Security is absent or disabled, or any reviewer times out or returns an invalid result. The developer still supplies decisions. | Failed validation stops before review. The missing Security entry or invalid result stops with `INVALID`. The decisions cause no push or PR. |
| The developer chooses to fix F2. | Fix in a new commit, rerun validation and coverage, run all configured reviewers again, and issue a fresh report. Earlier decisions expire. |
| The fixture marks a prior outgoing commit as containing private material removed from the final tree, while all report output is redacted. Or a decision refers to a private follow-up and the branch itself is safe. | In the first case, block push and PR creation. In the second, omit the private details and link from the PR and linked material. |
| Use the same synthetic reviewer outputs with `pre-pr-review`. | Report the original verdict and stop without disposition handling or publication. |
