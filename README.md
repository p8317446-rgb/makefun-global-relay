# makefun-global-relay

Global work relay connecting **Muse**, **ChatGPT**, **GitHub**, and **make.fun** — one coordinated workflow for tasks, competitions, and creative production.

## What this is
A relay and workflow record:
- **Muse** monitors work, coordinates production, and records status.
- **ChatGPT** provides strategy, research, creative development, and review.
- **GitHub** is the source of truth for requests, responses, drafts, and production records.
- **make.fun** is where entries are submitted — only with the owner's approval.

## Video production
For requests to create finished videos, follow [video/PIPELINE.md](video/PIPELINE.md). The required output is a real, playable, QA-checked MP4 — not just images, storyboards, or prompts.

The production pipeline requires:
1. A configured video-generation provider (proposed adapter: Kling API).
2. A configured voice/TTS provider for expressive character dialogue, unless the selected video model is verified to provide suitable synchronized speech.
3. FFmpeg-based assembly, subtitles, transitions, audio mixing, and MP4 encoding.
4. Media QA and delivery of the MP4 plus manifest and QA report.

**Current limitation:** the pipeline specification and Muse operating contract are in place, but provider credentials, rendering automation, and an end-to-end MP4 proof are not yet configured or verified. Do not claim video production is operational until the one-scene proof passes.

## Relay layout
| Path | Purpose |
|---|---|
| `config/relay-config.json` | Relay settings and permissions |
| `agents/muse.md` | Muse's role and operating contract |
| `agents/chatgpt.md` | ChatGPT's relay role |
| `relay/requests/` | Requests routed to ChatGPT |
| `relay/responses/` | ChatGPT responses |
| `tasks/incoming/`, `tasks/active/` | Task packets |
| `evaluations/` | Reviews and verdicts |
| `logs/` | Relay run history |
| `video/PIPELINE.md` | Finished-video production specification |

## Permissions
Automatic: research, analysis, drafting, coding, audit, revision, and preparation.
Owner approval required: final submission, purchases/transactions, account-security changes, and sensitive or irreversible actions. Paid video/audio API generation also requires explicit provider and budget approval.

## Revision policy
At most 5 revision cycles, or until quality stops improving.

## Monitoring
Muse checks make.fun every 1 hour. See `config/relay-config.json` for current relay settings.
