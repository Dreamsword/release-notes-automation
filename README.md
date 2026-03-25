# AI-Powered Release Notes Automation

Automated, customer-facing release notes generated from PR metadata across multiple repositories — polished by Claude AI, stored in S3, and delivered to users via an in-app notification system.

Built for multi-repo organisations where feature PRs target a shared development branch and production releases merge to `main`.

## How It Works

```
Production deploy merged to main
  │
  ├─ Path filter: only app deploys trigger (infra changes ignored)
  │
  ▼
notify-release-notes.yml
  │  repository_dispatch → actions repo
  │
  ▼
generate-release-notes.yml
  │
  ├─ 1. Debounce (15 min wait, cancel-in-progress)
  ├─ 2. Download previous release from S3 (auto-detect date range)
  ├─ 3. Scan all app repos for merged PRs with release notes
  ├─ 4. Parse PR templates: Change Type checkboxes + Release Note field
  ├─ 5. Strip conventional commit prefixes (feat:, fix:, etc.)
  ├─ 6. Categorise into New Features / Bug Fixes / Improvements
  ├─ 7. Deduplicate exact matches across repos
  ├─ 8. Send to Claude AI for polishing and consolidation
  ├─ 9. Validate AI output (graceful fallback to raw notes)
  └─ 10. Upload to S3 + notify users via backend API
```

## Key Design Decisions

**Debounce pattern** — Microservices rarely deploy in isolation. The 15-minute wait with `concurrency: cancel-in-progress: true` ensures only the _last_ deploy in a batch generates notes. No duplicate entries, no race conditions.

**Date window with upper bound** — PRs are collected between `last_release_date` and `latest_merge_to_main`. This prevents unreleased work sitting in `development` from leaking into release notes prematurely.

**Graceful AI degradation** — Every AI interaction can fail: missing API key, HTTP errors, invalid JSON, empty response, malformed structure. The workflow handles all five cases and falls back to categorised raw notes. The release pipeline never breaks because of an AI hiccup.

**Same-day deduplication** — Multiple deploys on the same day replace the existing entry instead of stacking duplicates. `jq` handles the merge logic in a single expression.

**PR template as the source of truth** — Developers declare change type and release note text in structured PR templates. The workflow parses checkbox state and extracts text between `## Release Note` and the next `##` header. No magic, no guessing.

## Architecture

```
┌─────────────┐     dispatch      ┌──────────────────┐
│ Deploy Repo  ├─────────────────►│  Actions Repo     │
│ (trigger)    │                  │  (generate)       │
└─────────────┘                  └────────┬───────────┘
                                          │
                                          ▼
                              ┌───────────────────────┐
                              │  GitHub API            │
                              │  (scan N app repos)    │
                              └───────────┬───────────┘
                                          │
                                          ▼
                              ┌───────────────────────┐
                              │  Claude AI API         │
                              │  (polish & consolidate)│
                              └───────────┬───────────┘
                                          │
                              ┌───────────▼───────────┐
                              │  S3 Bucket             │
                              │  release-notes.json    │
                              └───────────┬───────────┘
                                          │
                              ┌───────────▼───────────┐
                              │  Backend API           │
                              │  (notify users)        │
                              └───────────────────────┘
```

## Setup

### Prerequisites

- GitHub App with read access to all application repositories
- AWS credentials (OIDC recommended) with S3 write access
- Anthropic API key (optional — workflow works without it)
- PR template deployed across all app repos (see `examples/pull_request_template.md`)

### Repository Variables

| Variable | Description | Example |
|---|---|---|
| `AWS_REGION` | AWS region for S3 | `us-east-1` |
| `RELEASE_NOTES_BUCKET` | S3 bucket name | `my-app-prod` |
| `GITHUB_ORG` | GitHub organisation name | `my-org` |
| `APP_REPOS` | Space-separated repo list | `api web mobile` |
| `PR_BASE_BRANCH` | Branch feature PRs target | `development` |
| `BACKEND_URL` | Backend API base URL (optional) | `https://api.example.com` |
| `ACTIONS_REPO` | Repo with the generate workflow | `infra-actions` |

### Repository Secrets

| Secret | Description |
|---|---|
| `APP_ID` | GitHub App ID |
| `APP_PRIVATE_KEY` | GitHub App private key |
| `AWS_ROLE_ARN` | IAM role ARN for OIDC auth |
| `ANTHROPIC_API_KEY` | Claude API key (optional) |
| `CHANGELOG_SERVICE_TOKEN` | Backend auth token (optional) |

### Deploy

1. Copy `.github/workflows/generate-release-notes.yml` into your actions/automation repository
2. Copy `.github/workflows/notify-release-notes.yml` into your deployment repository (adjust path filters)
3. Deploy `examples/pull_request_template.md` as `.github/pull_request_template.md` across your app repos
4. Configure variables and secrets listed above
5. Run manually via **Actions → Generate Release Notes → Run workflow** with `skip_delay` checked

## Output Format

```json
{
  "releases": [
    {
      "version": "2026.03.18",
      "date": "2026-03-18",
      "categories": [
        {
          "icon": "🚀",
          "title": "New Features",
          "items": ["You can now search for users by email address."]
        },
        {
          "icon": "🐛",
          "title": "Bug Fixes",
          "items": ["Fixed an issue where progress wasn't saved after resuming."]
        }
      ]
    }
  ]
}
```

See `examples/release-notes.example.json` for a full example.

## Customisation

**AI prompt** — The Claude system/user prompts in the workflow are tuned for a general SaaS platform. Edit the `SYSTEM_PROMPT` and `USER_PROMPT` variables in the "Polish with Claude AI" step to match your product's voice and terminology.

**Categories** — Add or rename categories by editing the `jq` expression in the "Categorise release notes" step and updating the checkbox labels in your PR template.

**Notification endpoint** — The final step calls a backend API to mark users as having unread updates. Remove or replace this step to match your notification system.

## Lessons Learned

A few things that bit me during development — saved here so they don't bite you:

- **Feature PRs don't target `main`** in many workflows. If your team uses a `development` or `develop` branch, make sure `PR_BASE_BRANCH` is set correctly or you'll only collect version bump PRs. Ask me how I know.
- **S3 key paths matter**. If your backend reads from `release-notes/release-notes.json` but the workflow uploads to `release-notes.json` (root), you'll get 404s in production and wonder why the presigned URL "works in curl but not in the app." Again, ask me how I know.
- **AI output validation is not optional**. Claude is good, but it _will_ occasionally return markdown fences around JSON, or valid JSON missing required fields, or nothing at all. Every edge case in the validation block exists because it happened in production.

## License

MIT
