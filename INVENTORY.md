# MCP tool inventory

What this plugin's skills are written against. Read from the server code, not from old docs.

- **Chat surface:** 153 tools (152 when no chat thread is attached).
- **MCP catalog:** **124** tools = 101 base + 23 timeline.
  - 101 base: 52 standalone + 47 collapsed Propose/Apply pairs + `BeginUpload` + `CompleteUpload`.
  - The two social pairs (schedule and cancel a post) are **not** published over MCP.
  - The chat-only `WatchExecution` is **not** published over MCP.
  - Admin tools are 9 MCP entries, absent unless the account's admin-tools setting is on.
- **Timeline family:** 4 reads + 18 writes + `AskSpecialist`. Two writes create a new timeline
  (`CreateEditTimeline`, `CreateEditTimelineFromRun`); 8 stage a change; the other 8 answer
  `not_stageable_yet`.
- **Not over MCP yet:** accept/reject a staged set, render a timeline, fetch the film, analysis slice
  reads, silence trim. The design records them as the lifecycle gate; until they ship, the skills
  say so.

## Coverage: every published capability has a skill

| Group | Tools | Skill |
|---|---|---|
| Start / orientation | `ListProjects`, `GetProject` | `start-here`, `inspect-run` |
| Projects and files | `CreateProject`, `UpdateProject`, `DeleteProject`, `ListProjectFiles`, `ReadProjectFile`, `ReadProjectFileLines`, `GetProjectFileOutline`, `WriteProjectFile`, `EditProjectFile`, `InsertProjectFileLines`, `DeleteProjectFile`, `BeginUpload`, `CompleteUpload`, `ImportFileFromUrl` | `start-here`, `author-workflow`, `pictures` |
| Workflows and recipes | `ListWorkflows`, `GetWorkflow`, `ValidateWorkflow`, `SaveWorkflow`, `PatchWorkflow`, `CloneWorkflow`, `DeleteWorkflow`, `ListWorkflowTemplates`, `GetWorkflowTemplate`, `GetProjectReadiness`, `EstimateWorkflowRun`, `CreateFromTemplate`, `ExecuteWorkflow`, `StopExecution`, `ListWorkflowExecutions`, `GetWorkflowExecution`, `GetExecutionStatus`, `ListStepSchemas`, `GetStepCatalog`, `ListAgents`, `ListStyles`, `SaveStyle` | `author-workflow`, `run-and-watch`, `inspect-run`, `what-it-costs` |
| Timeline | `CreateEditTimeline`, `CreateEditTimelineFromRun`, `ReadTimeline`, `DescribeTimelineItem`, `ListTimelineChanges`, `CheckTimeline`, `KeepSpans`, `RemoveSpan`, `PlaceMusic`, `PlaceSound`, `AddTitle`, `AddGraphicAsset`, `PinScreen`, `SetLook`, `AddMove`, `FollowSubject`, `AddRamp`, `AddFlash`, `ApplyRegionEffect`, `ReviseItem`, `RemoveItem`, `AddNote`, `AskSpecialist` | `edit-timeline`, `cut-from-footage`, `music-and-sound`, `motion-graphics-and-overlays`, `what-it-costs` |
| Outputs and publishing | `GetOutput`, `LookAtOutput`, `SaveOutputAsFile`, `WritePostText`, `ListSocialAccounts`, `ListScheduledPosts`, `GetPostPerformance`, `SearchMarketplaceRecipes`, `GetMarketplaceRecipe`, `CopyMarketplaceRecipe` | `outputs-and-publishing` |
| Pictures | `DescribePictureDocument`, `ListPictureTools`, `LookAtPicture`, `AddTextLayer`, `EditPictureLayers`, `DeletePictureLayers`, `ChangePictureCanvas`, `RunPictureTool`, `DesignGraphic`, `CreatePictureDocument` | `pictures` |
| Video, audio and events | `CleanAudio`, `EnhanceVideo`, `SetMediaOverlay`, `ObjectEffect`, `GreenScreenInsert`, `ListVideoEvents`, `DescribeVideoWindow`, `GetMusicBeats`, `SearchSoundEffects`, `AddSoundEffect` | `music-and-sound`, `motion-graphics-and-overlays`, `inspect-run` |
| Voices | `ListProjectVoices`, `SearchVoiceLibrary`, `AddLibraryVoice`, `SavePronunciation` | `voice-and-dubbing` |
| Avatars and objects | `ListProjectAvatars`, `ListAvatarLibrary`, `CreateObjectAvatar`, `ExtractObjectFromVideo`, `CreateAvatarVariant`, `ImportLibraryAvatar`, `GenerateSubjectClip` | `avatars-and-objects` |
| Change requests and revisions | `GetChangeOptions`, `StepChange`, `ReviseComposition` | `voice-and-dubbing`, `music-and-sound`, `outputs-and-publishing` |
| Project history | `ListProjectVersions`, `GetProjectChanges`, `SaveProjectVersion`, `RestoreProjectVersion` | `outputs-and-publishing` |
| Brand and design system | `GetDesignSystem`, `ListDesignChanges`, `SaveDesignSystem`, `DecideDesignChange` | `design-system` |
| Knowledge and credits | `SearchPlatformDocs`, `GetCreditBalance` | `start-here`, `what-it-costs` |
| Admin (gated, 9 entries) | `ListInferenceProviders`, `TestInferenceProvider`, `CreateInferenceProvider`, `UpdateInferenceProvider`, `DeleteInferenceProvider`, `ListAgentsAdmin`, `ListSkills`, `AssignAgentSkills`, `GetDecisionCalibration` | none: absent from the catalog unless the account's admin-tools setting is on; a call when off is `MCP_ADMIN_TOOLS_DISABLED`. No skill teaches them. |

## Timeline writes: create, stage, or not yet

**Create a new timeline:** `CreateEditTimeline` (blank) and `CreateEditTimelineFromRun` (from a
workflow step result's manifest).

**Stageable:** `KeepSpans`, `RemoveSpan`, `PlaceSound`, `AddTitle`, `SetLook`, `AddNote`,
`ReviseItem`, `RemoveItem`.

**Listed but `not_stageable_yet`:** `PlaceMusic`, `AddGraphicAsset`, `PinScreen`, `AddMove`,
`FollowSubject`, `AddRamp`, `AddFlash`, `ApplyRegionEffect`.

The two create tools and each of the eight stageable writes have a worked sequence in
`skills/edit-timeline` or the skill for its job; the eight others are named as editor-only in the
same skills, with the editor or a workflow as the way to do them. `AskSpecialist` is documented with
its estimate-first flow in `skills/edit-timeline` and `skills/what-it-costs`.

## Deliberately not in a skill

| Tool | Why |
|---|---|
| `WatchExecution` | chat-only; `GetExecutionStatus` is the MCP answer, and `run-and-watch` uses it. |
| `SchedulePost`, `CancelScheduledPost` (the pair) | not published over MCP; always-ask actions in the dashboard. `outputs-and-publishing` says so. |
| `WaitForExecution` | removed; not a tool. |
| `Propose*` / `Apply*` names | not MCP tools; the server collapses each pair into the single name above. |
| Admin tools | gated; no skill describes how to use them, because the catalog hides them unless the account has them. |

## Keeping this true

`tools/list` on the server is the source of truth. When a tool is added, removed or becomes
stageable, this file and the matching skill change in the same commit. A skill may not name a tool,
argument or code that is not in the merged catalog.
