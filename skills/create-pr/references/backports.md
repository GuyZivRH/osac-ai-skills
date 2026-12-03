# Backports to Release Branches

Land a change on `main` first. Only after that PR merges, comment on it:

```text
/cherry-pick release-0.5
```

`openshift-cherrypick-robot` opens a `[release-0.5] <original title>` PR that
keeps the original Jira reference. `osac`'s `jira-reference` check exempts
that title shape, so leave the bot's title as it is instead of rewriting it
to a bare `OSAC-1234: ...` form. The bot reads the merged PR, so commenting
`/cherry-pick` on an open PR does nothing.

## Do not hand-build a backport PR

Release branches carry a `pull_request` ruleset, so commits cannot be pushed
to them directly — a PR is required either way, and it should be the robot's.
A hand-built branch also drifts: copying whole files from the `main` PR's
branch silently reverts commits that landed on `main` after that branch was
created.

If the robot is unavailable and the cherry-pick must be manual:

1. Branch from the release branch, not from `main`.
2. `git cherry-pick <commits>` rather than copying files.
3. `git diff <release-branch>` and confirm the change is limited to the
   intended files and no `main`-only changes are reverted.
4. Open the PR with the Jira key in the title — not the `[release-0.5] ...`
   prefix, which `jira-reference` only accepts from the robot.
