# AppFS Git Connector v0

Status: design

## Purpose

The AppFS Git connector exposes repository state through the AppFS filesystem contract so shell-first agents can inspect repositories, pull requests, workflow status, and graph metadata without using bespoke GitHub tool calls.

The first version is read-only. Mutating actions are intentionally deferred until proposal, policy, and local-worktree semantics are specified.

## Scope

v0 targets GitHub-backed repositories and read-only repository inspection.

Future versions may add local git workers, GitLab, Gitea, Forgejo, bare repositories, proposal actions, policy-gated merges, and graph-native import helpers.

## Mount shape

```text
/git/
  repos/
    <owner>/
      <repo>/
        repo.res.json
        branches.res.json
        tags.res.json
        prs.res.json
        workflows.res.json
        events.res.jsonl
        branches/
          <branch>/
            head.res.json
            tree.res.json
            status.res.json
        prs/
          <number>/
            summary.res.json
            files.res.json
            checks.res.json
            events.res.jsonl
        files/
          <ref>/
            <path>.res.txt
        graph/
          items.res.json
          edges.res.json
          duplicates.res.json
          validation.res.json
          ranked.res.json
```

## Read resources

### `repo.res.json`

Repository identity and default branch metadata.

### `branches.res.json`

Branch names, head SHAs, stale status, and default-branch relationship.

### `prs.res.json`

Open and recently closed pull requests.

### `workflows.res.json`

Recent workflow runs and status summaries.

### `events.res.jsonl`

Append-only connector event stream. Initial event types:

```text
repo.snapshot
branch.snapshot
pr.snapshot
workflow.snapshot
connector.error
```

## Graph-aware views

Graph-aware views are optional and enabled per repository policy.

For repositories with graph artifacts, the connector may expose:

```text
graph/items.res.json
graph/edges.res.json
graph/duplicates.res.json
graph/validation.res.json
graph/ranked.res.json
```

The intelligence-factory repository is the first target for this path.

## v0 non-goals

- no branch creation
- no file writes
- no pull request creation
- no merge operations
- no force push
- no local rebase or patch application
- no credential materialization inside the mounted tree

## Future action paths

Future versions may add proposal-only actions:

```text
actions/create_branch.act
actions/batch_commit.act
actions/open_pr.act
actions/validate_branch.act
```

Execution actions such as `merge_pr.act` require a separate policy and approval design.

## Safety rules

- Default mode is read-only.
- Secrets and tokens never appear in resources.
- Each resource includes source timestamps or SHAs when available.
- Mutating actions must use `client_token` for idempotency when introduced.
- High-risk operations must be represented as proposals before execution.
