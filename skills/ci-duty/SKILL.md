---
name: ci-duty
description: CI duty triage workflow for OSAC. Surveys failed CI runs from the last 24 hours, classifies each failure (PR-own, known issue, infrastructure flake, new issue), investigates root causes from job logs and gathered artifacts, and produces a structured duty log and handoff summary. Use when the user says 'CI duty', 'check failed runs', 'triage failures', 'start duty', or 'generate handoff'.
metadata:
  version: "0.1.0"
---

# CI Duty

Triage failed CI runs for the OSAC project, classify each failure,
investigate root causes, and produce a structured duty log and handoff.
You do NOT fix bugs — that belongs to the owning team.

**Announce at start:** "Starting CI duty triage."

## Step 1: Survey Failed Runs

Query the GitHub Actions API for all failed workflow runs in the last 24
hours:

```bash
gh run list --repo osac-project/osac \
  --created ">$(date -u -d '24 hours ago' +%Y-%m-%dT%H:%M)" \
  --limit 100 --json databaseId,workflowName,conclusion,createdAt,headBranch \
  --jq '.[] | select(.conclusion == "failure")'
```

Also check `osac-project/osac-test-infra` for infrastructure failures.

For runs with `cancelled` conclusion, check for failing jobs inside them
(the run may have been superseded but the job failure is still relevant).

For each failed run, identify:
- The failing job(s) and step(s)
- The branch and whether it's a PR
- The error message from the job log

```bash
gh run view --repo osac-project/osac --job <job-id> --log | grep -B5 "##[error]"
```

## Step 2: Classify Each Failure

Group failures by root cause — one underlying issue can produce many red
checks. Classify each group:

### PR-own failure
The failing PR's own code or workflow changes caused the failure.
- Indicators: the failing test/spec is in the PR's changed files; the
  error only occurs on the PR's branch; unit tests for the PR's feature
  are failing.
- Action: Note it in the duty log. The author is notified by red checks.
  Do NOT fix the PR author's code.

### Known issue
The failure matches an existing tracking item.
- Check: search osac-test-infra GitHub issues and Jira for the error
  signature or test name.
- Action: Post an occurrence comment with the run link. Do NOT open a
  new issue if one already exists.

```bash
# Search GitHub issues in osac-test-infra
gh search issues --repo osac-project/osac-test-infra "<error signature>"

# Search Jira (if the jira CLI or REST API is available)
jira search "text ~ '<error signature>' AND project = OSAC"
```

### Infrastructure flake
Transient network, runner, or setup failure.
- Indicators: `curl: (35) TLS connect error`, `command not found` during
  setup, Kind cluster creation failures, timeout during image pulls.
- Action: Note in the duty log. Suggest a retry if the run is important.

### New issue
No existing tracking, not a flake, not PR-own.
- Action: Create a Jira ticket with evidence (see Step 3). Always
  confirm with the user before creating a ticket.

## Step 3: Investigate

For new issues or unclear classifications:

1. Download the job's artifacts (if any):
```bash
gh run download <run-id> --repo osac-project/osac --name <artifact-name>
```

2. Navigate the gathered log structure:
```
osac-logs/
├── <namespace>/
│   ├── pods/<pod-name>/<container>.log
│   ├── events.txt
│   ├── resources.txt
│   └── deployments.txt
├── keycloak/
├── ansible-aap/
└── ...
```

3. For E2E failures, read the per-test artifact directories:
```
e2e/failures/<test-name>/
├── api-*.json          # API state snapshots
├── caas-*.json         # CaaS resource dumps
├── caas-*.log          # pod logs (assisted-service, operators)
├── guest-*.json        # guest cluster events
└── worker-console/     # serial console logs
```

4. Identify the root cause and the owning team:
   - OSAC code bugs → fulfillment-service / osac-operator / osac-aap owners
   - Assisted Service / infrastructure → infra team (or upstream)
   - Test framework issues → osac-test-infra owners

## Step 4: Document

### Update existing tracking
Post occurrence comments on GitHub issues:
```bash
gh issue comment <issue-number> --repo osac-project/osac-test-infra \
  --body "New occurrence: <run-link> — <one-line summary>"
```

### Create Jira tickets for new issues
Always confirm with the user before creating a ticket. Include:
- Problem description
- Evidence (log lines, timestamps, run links)
- Steps to reproduce
- Expected vs actual result

### Write the duty log
Generate a structured log:

```markdown
# CI duty log — YYYY-MM-DD (<duty person>)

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

## Important rules

1. **Read-only by default** — no cluster changes, no code fixes, no
   ticket creation without explicit user approval
2. **Verify before attributing** — check code citations, check whether
   a "regression" predates the commit it's blamed on
3. **Cross-reference** — a single root cause can produce many failed
   jobs; group them before counting issues
4. **Don't duplicate tracking** — always search for existing issues first
5. **Include evidence** — every claim in the duty log should have a
   link to a run, log line, or ticket
6. **Distinguish primary vs secondary causes** — e.g., disk pressure
   that occurs AFTER a deadlock is not the deadlock's cause
7. **Check ownerReferences on recreated objects** — when investigating
   why a resource keeps reappearing, check its ownerReferences to find
   the true source reconciler before fighting symptoms
