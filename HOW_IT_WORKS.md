# How VDPC V1 works

VDPC V1 (Virtual Dialogue & Project Console) is a structured prompt. It gives an AI assistant a consistent way to organize work inside a conversation using human-readable slash commands.

It does not install software, open a real terminal or add permissions to the AI. Commands are conversational instructions defined by the prompt.

## 1. Initialize VDPC

1. Download [VDPC_V1_prompt_v1.2.md](./VDPC_V1_prompt_v1.2.md).
2. Start a new conversation with your chosen AI assistant.
3. Paste the entire Markdown prompt as the initial instruction, or add it to a custom-instructions feature if it supports a prompt of this size.
4. Enter `/help` to view the command reference.

If a platform has a small custom-instructions limit, use the prompt as the first message in a new chat instead.

## 2. Create and manage topics

Topics separate unrelated work so project details do not get mixed together.

Example:

```text
/topic create Website development
/topics
/topic open T001
/topic note T001 Use Firebase Realtime Database
/topic summary T001
/topic next T001
```

A topic can contain a unique ID, title, description, status (ACTIVE, PAUSED or ARCHIVED), decisions, constraints, a summary, the last confirmed point and the next step.

The assistant should only record information available in the conversation. It must not invent missing history or dates.

## 3. Slash commands

Commands begin with `/` and are interpreted by the assistant as text instructions.

| Command | Purpose |
| --- | --- |
| `/help` | Show available commands |
| `/about` | Explain VDPC |
| `/version` | Show prompt version |
| `/profile developer` | Use the development profile |
| `/profile researcher` | Use the research profile |
| `/summarize` | Summarize supplied content |
| `/code full html` | Request a complete HTML file |
| `/plan` | Build a step-by-step plan |
| `/risks` | Review risks in a plan |

The prompt also defines commands for writing, coding, research, learning, analysis, settings and creative work. Use `/help` in the active conversation for the complete list.

## 4. Transfer work between chats

A conversation may reach its context limit, and a new chat may not know what happened in an older one. VDPC includes export and import commands.

Export one topic:

```text
/topic export T001
```

Export all known topics:

```text
/topics export
```

Create a larger backup:

```text
/topic backup
```

Save the resulting text block. In a new conversation initialized with VDPC, use `/topic import` and provide the saved block.

This is a portable text summary, not an automatic cloud database. Save it yourself if you need a reliable backup.

## 5. Image watermark

The VDPC V1.2 prompt instructs the assistant to put the visible text `VDPC V1` watermark on every generated image, including each image in a batch or series. It also says not to claim that a watermark was applied if the available image tools cannot actually add it. The user can explicitly request removal.

## 6. Profiles

Profiles change the assistant's approach to a task. Examples:

- `direct` — concise, direct responses.
- `developer` — software and website development.
- `researcher` — research and source checking.
- `analyst` — comparisons and structured reasoning.
- `writer` — drafting and editing.
- `tutor` — explanations and learning.
- `security` — defensive security work.
- `creative` — brainstorming and creative tasks.

Example: `/profile developer`.

## 7. Limitations

VDPC is not an executable shell, plugin, agent runtime or database. A prompt alone cannot access accounts, websites, files or devices without platform-provided tools and permission. It cannot save topic data permanently outside the conversation, change the AI model, unlock unavailable features, bypass platform safety rules or guarantee identical behavior across services.

The assistant must describe its actual capabilities honestly. Tool access depends on the platform and user settings.

## Version

This guide describes **VDPC V1, prompt version 1.2 — Markdown edition**.
