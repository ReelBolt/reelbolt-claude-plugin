---
description: Cut a long piece of footage down to its good parts over MCP - read the analysis (spoken lines, shots, quiet gaps, moments), keep the lines worth keeping, remove whole items, and know what a good cut looks like. Use when asked to shorten a recording, remove mistakes or silence, pick the best takes, or tighten a rough cut.
---

# Cut well from footage

You cut by **what is said and shown**, using the analysis the timeline already holds. You do not
guess at times: the tools take aliases, never seconds.

Tools are named `mcp__plugin_reelbolt_reelbolt__<ToolName>`.

## What the analysis gives you

`ReadTimeline` returns a `document` view (untrusted text, between `<untrusted>` marks). In it:

| Alias | What it is | Use it to |
|---|---|---|
| `l1`, `l2`… | one spoken line, grouped at pauses and sentence ends | keep or drop what is said |
| `h1`, `h2`… | one shot, with word-only descriptors (short/long, motion, light, colour, an optional caption) | judge what is shown |
| `e1`, `e2`… | one moment in the picture: a cut, an appear, a hit, a move | anchor a title or a sound; do not cut on it over MCP |
| `i1`, `i2`… | one item already on the timeline (clip, title, caption…) | remove a whole item |
| `x1`, `x2`… | one sound file offered for placement | place a sound |

Quiet gaps are listed as words ("quiet gap, about two seconds") with no alias. The
"Facts available" line tells you what exists: transcript and shots, one of them, moments only, or
none. **If it says none**, the footage has not been analysed: ask the person to run the analysis
for that file in the ReelBolt editor (its analysis panel), or run a workflow that analyses it, then
read again. Do not cut on what you cannot see or hear.

## Cut

1. **Read.** `ReadTimeline`. Skim the lines and shots; note the strongest opening, the lines that
   carry the story, and the mistakes or repeats.
2. **Choose whole lines.** Work in sentences, not fragments. Keep a line if it advances the story
   or makes the point; drop filler, false starts, repeats and anything that repeats a kept line.
3. **Keep them in one call per clip.** `KeepSpans` with the line ids to keep, comma-separated
   (`l3,l4,l7`). It keeps only those lines of each clip; the rest of those clips is cut. All the ids
   may belong to different clips in one call; the tool groups them.
4. **Remove whole items** that do not belong with `RemoveSpan` (an item id, `i6`): a stray title, a
   clip that is all wrong. This removes the item, not a time range.
5. **Say why.** Put the editing reason in `reason`; the person reads it when reviewing the set.
6. **Check.** `ReadTimeline` again: `items` lists your staged changes, `pending` what the person
   will see. `CheckTimeline` shows `stagedItems` and `pendingOverlaps`.
7. **Hand over.** Tell the person the change set is ready and they accept it in the editor. You
   cannot accept it over MCP yet.

## What a good cut looks like

- **Every kept sentence is whole.** A line ends at a pause or punctuation, so keeping a line never
  cuts mid-word. Never try to keep "half a line": there is no half-line id.
- **Leave a breath between lines.** The tool keeps the gaps between kept lines; do not try to butt
  them together.
- **Open strong, close clean.** Keep the best first line and a real ending; drop throat-clearing.
- **Drop repeats, not variety.** If two lines say the same thing, keep the clearer one.
- **Do not keep everything.** A first pass that keeps 80% of the lines is not a cut; say what you
  dropped and why.
- **Respect the story.** Shots `h` and moments `e` tell you what is on screen at a line; use them to
  decide, not to place a cut you cannot place over MCP.

## Not available over MCP yet

These are real editor/workflow capabilities that the MCP surface does not expose today. Say so;
do not improvise:

- **Keeping an arbitrary time span** (a start and end you choose). Over MCP you keep spoken lines
  or whole items. The person can set exact spans in the editor.
- **Silence trimming with a policy** (trim, shorten, leave; a minimum pause). The editor and the
  silence tools do this; over MCP it is not published.
- **A transcript export** as text with times. The analysis is shown as `l`/`h`/`e` aliases, not as a
  downloadable transcript.
- **Cutting on an event** (`e`) as a cut point. Events anchor titles and sounds today.

When these land they will be additional tools on this server; until then, use the editor for them.

## Cost

`ReadTimeline`, `CheckTimeline`, `DescribeTimelineItem`, `ListTimelineChanges`, `KeepSpans`,
`RemoveSpan` are all free: no model call, no credits. Staging a change spends nothing; only the
person's acceptance and a later render do.

## Limits

200 actions per open change set (each kept line counts). 60 writes and 600 reads per minute per
person per project. An id that is not offered answers `unknown_id`; read again and use the current
aliases.
