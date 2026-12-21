# VideoStudio

A reusable, text-only workspace for planning, producing, and reviewing original videos with Codex or Antigravity. It is not itself a video renderer. There are no packages, models, API keys, or generated videos in the starter.

Open this repository as a workspace and start a new session. The agent should read AGENTS.md and LESSONS.md, then load the collage-studio workflow. If a client does not auto-discover .agents/skills, tell it explicitly to read .agents/skills/collage-studio/SKILL.md.

Example request: “Plan a 30-second Arabic documentary about how cities cool down. Use original photo collage, draft a timed shot list, and prepare a 12-second proof-of-concept plan. Do not install anything or render yet.”

## Keep reference media local

Put private reference images and source clips under `local-media/`, or extracted frames under `ref-frames/`. Git ignores both directories by default. Do not force-add their contents. Store credentials outside this workspace.

Before committing, run `git diff --cached --name-only` and check every staged path. Ignore rules do not remove files already tracked by Git. Only commit material you have permission to share publicly.
