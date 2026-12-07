# Hook into Inferge

Tang does not modify Inferge in v0. It prepares the **repo contract** Inferge workers should honor.

## Prerequisites

- Repo under [DataKnifeAI](https://github.com/DataKnifeAI) (or mirrored org Inferge allowlists)
- `make verify` green locally
- Tang skills/rules installed (`tang adopt`)

## Allowlist

Inferge uses `INFERGE_REPO_ALLOWLIST` (`owner/name` or `owner/*`). After publish:

```text
DataKnifeAI/<repo>
```

Example for this project once public:

```text
DataKnifeAI/tang
```

Set on the Inferge deployment secret/config (see [inferge README](https://github.com/DataKnifeAI/inferge)). Leave `INFERGE_DRY_RUN=true` until ready.

## Worker contract

Warm `dkai-agent` workspaces claim jobs and run `agent -p`. Tang’s expectation:

1. Clone the allowlisted repo
2. Implement the issue
3. Run **`make verify`** before `complete` with `ok`
4. Open MR/PR; report URL via Inferge progress

Document in the job prompt or Coder template that verify is required. Tang skills (`tang-mode`) already encode that loop for interactive agents.

## Webhooks

Org/repo Issue webhooks → Inferge (`POST /webhooks/github` or `/webhooks/gitlab`) are configured on Inferge’s side. Tang only ensures the target repo is ready to be allowlisted.
