# Changelog

## 0.8.0

The plugin becomes a full editing companion: task-shaped skills for the jobs people actually ask
for, written against the tools the server publishes today.

### Added

- **`start-here`** — the entry point: what a project, timeline, run and output are, your first
  calls, which skill to read next, and what is not available over MCP yet.
- **`edit-timeline`** — create a blank timeline or one from a run (`CreateEditTimeline`,
  `CreateEditTimelineFromRun`), read it and stage changes on it; the exact read and write tools;
  what is stageable today and what answers `not_stageable_yet`; checking and undoing your own
  staging; the action and rate limits.
- **`cut-from-footage`** — cut a recording down using the analysis (spoken lines, shots, quiet
  gaps, moments), keep whole lines, remove whole items, and what a good cut looks like.
- **`captions-and-subtitles`** — burn-in, sidecar SRT/VTT and translated subtitles through the
  `languages` recipe; what the transcript does and does not give you.
- **`voice-and-dubbing`** — voices, the library, pronunciation, dubbing, and redoing one spoken line
  with a change request; the consent rule for cloned voices.
- **`music-and-sound`** — the free sound library, placing a sound on a moment, music and a planned
  mix through a recipe, and audio cleanup (local free, hosted blocked over MCP).
- **`motion-graphics-and-overlays`** — titles, picture overlays, screen inserts, object effects, and
  the motion and region tools that are editor-only today.
- **`avatars-and-objects`** — making objects, not people; the object statement; library import;
  clips with avatars; media consent.
- **`pictures`** — the picture and thumbnail editor: layers, canvas, the paid AI picture tools and
  designed graphics.
- **`outputs-and-publishing`** — output links, keeping a render, shapes and resolutions, post text,
  social reads, and the publishing actions that stay in the app.
- **`what-it-costs`** — free versus paid tools, pricing a run, holds and refunds, rate and call
  limits.
- **`when-something-refuses`** — the refusal codes an MCP call returns and the fix for each.

### Changed

- **`design-system`** now covers the product profile, the extra brand fields and the workspace brand
  library boundary.
- **`inspect-run`** now covers the free video-event reads.
- **`consent-and-budget`** now covers per-call media permission for avatars and picture subjects.
- **`author-workflow`** names the current gallery recipes.
- The README lists every skill and the full tool set, and documents the timeline tools.

## 0.7.0

- Run watcher, browser sign-in, recipes, runs, design system and the consent and budget rules.

## 0.5.0

- First published marketplace entry.
