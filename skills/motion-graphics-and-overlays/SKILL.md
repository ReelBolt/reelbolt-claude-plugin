---
description: Add a title, a picture overlay, a screen insert, a camera move, a speed ramp, a flash or an effect on an object in ReelBolt over MCP - which of these work today, which are editor-only, and how to choose the right one. Use when asked for graphics, titles, text on screen, a move or zoom, a speed change, a screen recording on a screen, or an effect on a face or a product.
---

# Motion, graphics, overlays and inserts

Five different things people call "graphics". Pick the right one before you call anything:

| The user wants | It is | Over MCP today |
|---|---|---|
| words on screen | a **title** | `AddTitle` (staged) |
| a still they designed | a **graphic asset** | editor only; or `DesignGraphic` in the picture editor for a standalone picture |
| a picture or video over the film | a **media overlay** | `SetMediaOverlay` (saved to a compile step) |
| a screen recording inside a phone/laptop screen | a **screen insert** | `GreenScreenInsert` |
| a zoom, push, shake, slow-mo, flash | a **motion cue** | editor only; or a workflow with motion |
| blur/pixelate/spotlight on a face, plate or product | an **object effect** | `ObjectEffect` |

Tools are named `mcp__plugin_reelbolt_reelbolt__<ToolName>`.

## Titles (works, staged)

1. `ReadTimeline`; pick an anchor moment (`e12`) — a cut, an appear, a hit.
2. `AddTitle` with `text`, `anchor`, optional `kind` (`LowerThird`, `Title`, `Callout`, `Tag`) and
   `hold` (`Short`, `Medium`, `Hold`). Text is cleaned and capped; say why in `reason`.
3. The title is staged; the person accepts it in the editor. It is not in the film yet.

A titles specialist can do more (a plan with several titles, timing and copy). `AskSpecialist`
with `craft: "graphics"` runs one metered turn; call it without `quote` first to see the cost.

## A picture or video over the film (works)

`SetMediaOverlay` saves an overlay onto a workflow's **VideoCompile step**; it starts no run.

- `mediaFileId` (a project picture or video), `workflowId`, `stepOrder` (the compile step), and
  optional `form` (`FullScreen` for a card filling the frame, or `Inset` for a picture-in-picture
  box, the default), `anchor` (a corner), `size` (`Small`/`Medium`/`Large`), `startSec`/`endSec`,
  `opacity`, `cardAudio` (`Keep`/`Mute`), `audio` (`Muted`/`Mixed`) and `audioLevel`
  (`Quiet`/`Balanced`/`Prominent`).
- It writes the compile step's config, not a timeline. Run the workflow to see it.

For a timeline edit, the person adds the overlay in the editor. Over MCP there is no timeline
overlay tool.

## A screen recording inside a screen (works)

`GreenScreenInsert` (`plateFileId`, `content`, optional `fit` `cover`/`contain`/`stretch`, `name`)
creates a workflow from the green-screen insert recipe with the recording pinned into the tracked
screens. It saves the workflow and starts no run; processing time is charged when it runs. The
plate must be a project file. `content` is an object naming the recording, with a required `from`:
`{ "from": "ProjectFile", "projectFileId": "…" }`, `{ "from": "Step", "stepOrder": n }` or
`{ "from": "StepResult", "stepResultId": "…" }`. If the clip has no tracked screens, the run says
the insert was not applied.

## An effect on an object (works, may cost)

`ObjectEffect` (`objectDescription`, `effect`, optional `timelineName`, `fileName`, `strength`,
`everythingExceptObject`) finds an object in a clip on an **editor timeline** by name and puts
`blur`, `pixelate`, `highlight`, `spotlight`, `colorpop` or `outline` on it.

- It queues an object search; the search is paid the first time and free when the same search was
  done before.
- It needs the project's one-time consent to send video frames to the object-detection service.
  Only the person can give that, in the editor. Without it the call is refused.
- The finished effect is added to the timeline when the search completes; it is not a staged
  change set.

## Motion cues: editor or workflow

`AddMove` (punch in, push in, pull out, pans, shake), `AddRamp` (slow motion, speed up, freeze,
ramps), `AddFlash`, `FollowSubject`, `PinScreen`, `AddGraphicAsset` and `ApplyRegionEffect` are
listed tools but **not stageable yet**: they answer `not_stageable_yet`.

Use one of these instead, and say which:

- **`edit-my-video` recipe** with its motion option: the motion director plans moves, ramps and
  flashes on the events of the cut, and the compile applies them.
- **`effects-on-a-clip` recipe**: three branches — blur an object, follow a subject, or put content
  on a tracked screen.
- **The editor**: the person adds a move, ramp or flash by hand on the timeline.

`AddMove` with `AddRamp`/`AddFlash` also needs the run to re-encode; the workflow handles that.

## Improve or slow a video (works)

`EnhanceVideo` (`op`, `engine`, and the op's inputs; name the source with `fileId` or `outputId`)
finishes one video:

- `Upscale` (2x or 4x, or a target height), `Interpolate` (smooth slow motion, 2x/4x/8x locally,
  2x/4x hosted), `Denoise` and `MotionBlur` (local only), `Extend` (generate new picture past the
  border; hosted only).
- `engine: Local` is free and runs on ReelBolt's servers; `engine: Hosted` is paid and needs the
  project's one-time consent, which only the person gives in the editor. A hosted call without it is
  refused; do not retry.
- The result is a new project file; the original is untouched. Start it and watch with
  `run-and-watch`; the person then switches the clip to the new file in the editor.

## The difference that matters

- A **title** is text; a **graphic asset** is a designed still; an **overlay** is a picture or video
  on top; an **insert** is content mapped onto a surface in the picture; a **motion cue** changes
  how the picture moves; a **region effect** changes what one object looks like.
- A staged title lives in a change set the person accepts. An overlay or green-screen insert is
  saved into a workflow the person then runs. An object effect lands on the timeline when its
  search finishes. Say which of the three you did.

## Cost

`AddTitle`, `SetMediaOverlay`, `GreenScreenInsert` are free (they stage or save a config).
`GreenScreenInsert`'s processing time is charged when the run executes. `ObjectEffect` may be paid
for the search. `AskSpecialist` is paid. A workflow with motion or effects is paid where it uses AI;
price it with `EstimateWorkflowRun`.
