# VDPC V1 — Virtual Dialogue & Project Console

**VDPC V1** is a universal Markdown prompt that turns an AI conversation into an organized workspace with topics, profiles and slash-style commands.

## Download

[Download VDPC V1.2 — Markdown edition](./VDPC_V1_prompt_v1.2.md)

## What it does

- Organizes separate projects and subjects into named topics.
- Provides commands such as `/help`, `/topic create`, `/topic open`, `/summarize` and `/code full`.
- Offers profiles for development, research, analysis, writing, learning and creative work.
- Tracks decisions, constraints, summaries and next steps within the available conversation context.
- Supports topic export and import to transfer project summaries between chats.
- Encourages complete code files and honest capability claims.
- Requires a visible `VDPC V1` watermark on generated images unless the user explicitly requests its removal.

## Quick start

1. Download [VDPC_V1_prompt_v1.2.md](./VDPC_V1_prompt_v1.2.md).
2. Paste the complete prompt into a new AI conversation or a supported custom-instructions field.
3. Enter `/help` to see the command reference.
4. Create a workspace with `/topic create Project name`.
5. Use `/topic export` or `/topic backup` to save a portable text summary.

Read [HOW_IT_WORKS.md](./HOW_IT_WORKS.md) for the full guide.

## Important limitations

VDPC is a prompt, not a standalone application or real operating-system terminal. Commands are interpreted by the AI in the conversation. A prompt cannot create permanent storage, grant external access, enable unavailable tools, bypass platform rules or guarantee that context survives in a new chat. Use topic export/backup when you need to transfer work reliably.

Actual capabilities depend on the AI platform, model, enabled tools and context limits.

## Repository contents

- `VDPC_V1_prompt_v1.2.md` — original prompt, version 1.2.
- `index.html` — landing page for GitHub Pages.
- `HOW_IT_WORKS.md` — usage guide.
- `.gitignore` — common local/editor exclusions.
- `LICENSE` — project license.
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow.

## License

The prompt and documentation are published under **Creative Commons Attribution 4.0 International (CC BY 4.0)**, unless a file states otherwise. You may share and adapt them, including commercially, with appropriate attribution.

See [LICENSE](./LICENSE).

---

**VDPC V1 · Virtual Dialogue & Project Console**  
Version **1.2 — Markdown edition**
