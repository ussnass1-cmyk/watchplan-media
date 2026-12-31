# Impeccable for WatchPlan designs

Shared reference for every WatchPlan project. Read it; do not edit it from a project.

- Approved example: `youtube/2026-12/2026-12-31-rolex-daytona-v3.mp4` (replaces v2; same audio, timing and outro)
- `daytona-text-layer.html`: the text and timeline layer of that reel, 1080x1920. `window.seek(frame)` renders one frame at 30 fps. Add `#play` to the address to preview it.
- Fonts: Oswald (Latin and numerals) and IBM Plex Sans Arabic (Arabic), both under the SIL Open Font License.

## Get the tool

`npx impeccable install` cannot download its files in a Claude cloud session. Read the playbooks from GitHub instead:

    git clone --depth 1 --filter=blob:none --sparse https://github.com/pbakaus/impeccable.git /tmp/impeccable
    cd /tmp/impeccable && git sparse-checkout set .claude/skills/impeccable

Then read in `.claude/skills/impeccable/reference/`: `craft-floor.md` always, plus `typeset.md`, `layout.md`, `animate.md` or `polish.md` for the job.

Check the HTML of a design before rendering it:

    npx --yes impeccable detect --json design.html

`[]` means no findings. It checks HTML, not JPG or MP4, and it does not replace looking at the frames.
