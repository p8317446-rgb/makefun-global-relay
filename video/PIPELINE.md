# Video production pipeline

## Goal
Produce a finished, verified MP4 from a story package. A storyboard, prompt, still image, or provider task ID is an intermediate asset, never a completed deliverable.

## Architecture
1. Muse creates a versioned job in `video/jobs/<job-id>/job.json` plus one scene brief per scene.
2. Validate the job: scene order, character bible/reference images, dialogue, target aspect ratio, duration, subtitles, music/SFX, consent/licensing, and output profile.
3. Generate moving footage for every scene using a real video-generation provider. Default adapter: Kling image-to-video/text-to-video API (Kling 4.0 where enabled); keep provider/model configurable. Submit asynchronously, poll task status until succeeded/failed, download each resulting video promptly, and preserve provider task IDs and failure messages.
4. Generate dialogue audio with a dedicated TTS/voice provider using per-character voice profiles, emotional direction, pronunciation notes, and Indonesian language settings. Do not use a generic default voice silently. If voice generation is unavailable, mark the job blocked; do not label silent footage as complete.
5. Generate or obtain licensed music and sound effects. Keep dialogue, music, and SFX as separate tracks until final mix.
6. Assemble scenes in declared order with FFmpeg: normalize frame rate, resolution, aspect ratio, codec, loudness, audio sample rate; align dialogue and SFX to scene timestamps; add subtitles; mix audio; encode H.264/AAC MP4.
7. Run QA with ffprobe and automated checks: file exists and is non-empty; duration within tolerance; expected dimensions/aspect ratio; video and audio streams exist; all scenes represented; no missing dialogue/subtitles; audio not clipped; output can be decoded.
8. Save final MP4, thumbnail, subtitles, manifest, QA report, and source assets under `video/outputs/<job-id>/`. Upload a GitHub Actions artifact and optionally attach the MP4 to a release/storage provider if configured.

## Job state machine
`DRAFT -> VALIDATED -> GENERATING_VIDEO -> GENERATING_AUDIO -> ASSEMBLING -> QA -> COMPLETE`
Any provider/render/QA failure becomes `BLOCKED` or `FAILED` with an explicit error and retryable stage. Never advance on a missing asset. Never report COMPLETE until the MP4 has passed QA.

## Required job fields
- `job_id`, `title`, `language`, `aspect_ratio` (9:16 for Facebook Reels by default), `target_duration_seconds`, `fps`, `resolution`
- `characters[]`: stable character IDs, reference images, voice profile IDs, pronunciation and performance notes
- `scenes[]`: order, duration, visual prompt, source/reference image, camera/motion direction, dialogue lines, subtitle text, SFX cues, transition
- `audio`: dialogue/TTS provider, music asset or generation provider, SFX assets, mix levels
- `output`: MP4 codec/profile, subtitle format, thumbnail, delivery target

## Credentials and cost controls
Store provider keys only in GitHub Actions Secrets or the secure runtime secret store; never commit keys to Git. Suggested secret names: `KLING_API_KEY`, `VOICE_API_KEY`, and only if required by the selected provider `MUSIC_API_KEY`. API use may incur charges. Do not submit paid generation requests until the owner explicitly enables the provider and approves its budget/limits. Set per-job scene, duration, retry, and spend caps. No automatic purchase, top-up, or subscription changes.

## First implementation milestone
Run a one-scene proof before a full episode:
- one approved character reference image;
- one 5-10 second moving clip;
- one expressive Indonesian dialogue line;
- one subtitle and one SFX cue;
- render and QA a playable MP4.
Only after this passes, scale to all scenes and full episode duration.

## Delivery contract
A completed job must include:
- `final.mp4`
- `thumbnail.jpg`
- `subtitles.srt`
- `manifest.json` (scene order, provider/model, task IDs, source assets, timings)
- `qa-report.json`
- `job-status.json`

If any required asset or QA check is missing, deliver a failure/blocker report, not a fake completion claim.
