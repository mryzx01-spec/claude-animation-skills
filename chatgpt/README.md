# ChatGPT adaptation layer

This additive layer adapts all 16 animation workflows for ChatGPT-assisted production while retaining the original renderer and style templates.

## Setup
1. Open this repository in a ChatGPT Project or coding workspace with repository access.
2. Copy `chatgpt/PROJECT_INSTRUCTIONS.md` into the Project instructions.
3. Give ChatGPT an animation brief and name a style, or ask it to route the brief.
4. ChatGPT reads `chatgpt/skills/ADAPTERS.md` and then the matching original `skills/<slug>/SKILL.md`.
5. Run the original renderer in a supported shell. Linux/macOS: `bash kit/setup.sh`; Windows: `kit/setup.ps1`.
6. Render a snapshot first, inspect it, then render the final MP4.

## Important
These are portable instruction assets, not native ChatGPT slash commands. A normal chat does not automatically have arbitrary local shell access. Actual rendering requires a supported execution environment or local execution. GitHub edits alone do not produce MP4 files.

Original Claude files remain unchanged. See `chatgpt/skills/ADAPTERS.md` for all 16 style adapters.
