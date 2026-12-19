# Efficient, resumable tutorial production

Apply this workflow to multi-lesson courses and interrupted production. Its purpose is to reduce repeated work, missing lessons, and avoidable stalls, not to guarantee uninterrupted operation or claim unperformed work.

## One authoritative tracker

Use permanent lesson IDs and one authoritative tracker for production decisions. Reconcile older trackers, actual artifacts, and release receipts before resuming; do not select a status solely because a file was regenerated most recently. Preserve supporting evidence and backups. Keep separate fields for:

- Preparation: brief, script, rights, assets, starting project, prerequisites and lesson dependencies.
- Production: recorded sections, narration, edited source, current stage, last verified checkpoint and exact next action.
- Delivery: final 4K file, finishing tool/settings, captions, thumbnail, practice guide and editable project.
- Review: technical validation, full picture-and-sound review, outstanding corrections and any explicitly authorized review exception.
- Publication: platform/account, video ID, source-file identity, processing status, visibility, URL and time of live verification.
- Recovery: blocker, evidence, attempts already made, next safe action and whether user input is required.

A script is not a video; a recording is not a finished master; technical QA is not a full watch-through; an upload is not verified publication. Report each separately. An explicit publication exception does not make an unperformed review complete.

Regeneration must merge and preserve verified progress instead of resetting publication to not_uploaded or review to pending indiscriminately. Mark only checks affected by changed source files as needing revalidation; retain historical upload receipts even when a revised local video is created. Before retrying an uncertain upload, reconcile the existing platform item rather than blindly uploading again. Write tracker updates safely using a temporary file and replacement, and serialize shared-tracker writes.

## Plan broadly, finish small batches

Map the requested lesson range, dependencies and acceptance criteria first. Start with a working batch of about five lessons unless the user specifies otherwise; adjust using observed production times and available resources. Preparation of a future batch may continue independently, but prioritize finishing active lessons over accumulating partially finished ones.

Record short, meaningful sections while preserving instructional continuity. After each section, save the native project and capture, confirm the capture is usable, and record the last completed action and next starting state. Save checkpoints after narration, editing, review, upscale and packaging as well. On restart, inspect actual files and resume at the last verified checkpoint; rerun only invalid or unfinished stages. Preserve originals and usable takes.

Finish the full authorized range across batches and continue through routine checkpoints without requesting repeated approval. Preserve course-level restrictions such as app-only scope, the approved browser, and skipped microphone or connector lessons. When asked to skip microphone lessons, skip the exercises that require live microphone input and continue ordinary narration using the approved workflow. Keep temporary skips visible with their dependencies. Apply permanent removals or public renumbering only when the user requests them. Reconcile the expected lesson IDs against the tracker before reporting what remains.

## Readiness and resource scheduling

Before a recording session, verify the correct application/version, project, media, available storage, capture target, pointer/click visibility and audio. Test a page switch and timeline playback where applicable and inspect the actual recorded picture. Responsive controls or successful automation calls do not prove that the application canvas is refreshing. For microphone lessons, record and listen to intelligible speech at a usable level before the teaching take.

Allow only one controller to operate the recording desktop at a time. Independently prepare scripts, captions, practice guides and metadata when resources permit. Initially schedule GPU-heavy upscaling separately from native recording; allow overlap only after a representative stability test. Treat contention as a hypothesis to test, not an assumed cause of application failure. Record settings that worked and retain them for that production environment.

For native apps, save the completed project, confirm the capture and required in-app exports are finished, then close only the demonstration instance created for that lesson. Verify that instance has exited before opening a fresh one for the next lesson. Preserve unrelated windows, browser sessions, and active uploads. If a shared process prevents isolated shutdown, close the lesson’s document or window and record the exact limitation in the tracker.

## Bounded recovery

When a stage fails, preserve the project, capture and diagnostic evidence, identify the precise unfinished step, and determine whether the failure affects one lesson or a shared application/resource.

Use a small retry budget, normally no more than two safe recovery attempts for the same unchanged failure. Verify actual application output after each attempt. Do not repeat failed restarts or commands indefinitely. After the budget is exhausted, record the blocker and move to independent work: editing usable recordings, narration, captions, packaging or lessons without that dependency. Do not record other lessons through the same broken application or skip prerequisites silently.

Request user intervention only when necessary, such as a required Windows restart or human microphone reading. Explain the exact action and preserve a restart point. Existing authorization persists; do not repeatedly seek permission for work already authorized. Keep blocked lessons visible in the tracker and revisit them when the dependency changes. Do not promise background progress unless a real job is running and can be monitored or resumed.

## Review before expensive finishing

Review the edited source for teaching completeness, visible controls and entries, narration alignment, privacy and intelligibility before expensive 4K finishing. Correct source defects first. For every tutorial and lesson across all applications and courses, use Video2X only for upscaling. Never substitute REAL Video Enhancer or another upscaler unless the user explicitly changes this requirement. Preserve the original and aspect ratio, and verify 3840x2160 output for 16:9 or 2160x3840 for 9:16. Do not re-upscale an already-4K final. If Video2X is unavailable or fails, preserve completed work and record the blocker rather than switching tools.

Verify the delivered file's integrity, duration, resolution, audio, captions and playback after finishing. Retain full picture-and-sound review as a distinct requirement; sampled frames and automated checks do not replace it. Carry review evidence forward only when it still applies to the actual delivered version. Rereview changes and affected transitions; perform the required final playback review before declaring the lesson fully reviewed.

When reducing file size, verify that the new encode preserves runtime, framing, visible actions, intelligible audio, and captions. Keep the original and record which file was delivered or uploaded.

## Reuse templates and measure bottlenecks

Reuse approved brief structures, result-preview openings, where/what/why narration, caption styling, thumbnail layout, export settings and delivery folder conventions. Keep each lesson's assets, demonstration and learning outcome specific and substantive. Preserve visible steps and natural pacing rather than speeding up instruction to meet a production target.

Measure preparation, recording, editing, review, upscale and packaging times on a representative completed batch. Base delivery estimates and batch size on those measurements; identify the slowest stage before adding concurrency. Include retakes and review time. Report counts by stage, missing lesson IDs, blockers and the next action. Reconcile the entire requested range at batch completion so temporarily skipped lessons cannot disappear.

After a recurring failure, add a concise cause/evidence/recovery note to the project's production records and improve the relevant script or workflow when authorized. Do not overwrite successful settings with untested alternatives. Maintain user-facing progress without presenting partial work as finished.
