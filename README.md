# Translation terminology

`translation-terminology` is an agent skill for writing and reviewing research on biological translation. Use it to define terms, revise manuscript text, interpret evidence, or draft a rebuttal.

The skill distinguishes an ORF (a sequence feature), a translon (a region decoded by ribosomes), and a polypeptide (the molecular product). It checks whether the evidence supports a claim about translation, a specific product, or its function. In manuscript reviews, it points to the wording at issue and suggests the smallest correction the evidence supports.

The complete skill is in [SKILL.md](SKILL.md).

## Install in Codex, Claude Code, Antigravity, or OpenCode

Clone or download this repository. Create a `translation-terminology/` folder inside one of the directories below and copy `SKILL.md` into it. Project paths are relative to the root of the project where you want to use the skill.

| Client | Project directory | Personal directory | Invoke in chat | Docs |
| --- | --- | --- | --- | --- |
| Codex | `.agents/skills/` | `~/.agents/skills/` | `$translation-terminology` | [Codex](https://learn.chatgpt.com/docs/build-skills) |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | `/translation-terminology` | [Claude Code](https://code.claude.com/docs/en/skills) |
| Google Antigravity (`agy`) | `.agents/skills/` | `~/.gemini/config/skills/` | `/translation-terminology` | [Antigravity](https://antigravity.google/docs/skills/) |
| OpenCode | `.opencode/skills/` | `~/.config/opencode/skills/` | Ask OpenCode to use `translation-terminology` | [OpenCode](https://opencode.ai/docs/skills/) |

Run this example from the root of this repository to install the skill for Codex or Antigravity in this project. Set `skill_dir` to the directory you want to use. For a different project, use its full path, such as `/path/to/manuscript/.claude/skills`.

```bash
skill_dir=.agents/skills
mkdir -p "$skill_dir/translation-terminology" && cp SKILL.md "$skill_dir/translation-terminology/"
```

The copied file should be at `translation-terminology/SKILL.md` inside the chosen directory. Start a new session in the project and invoke the skill.

## Use in ChatGPT on the web

### Try it in one chat

1. Open [SKILL.md](SKILL.md) on GitHub and click **Copy raw file** next to **Raw**.
2. In a new ChatGPT chat, type `Follow the instructions below for my request.` Then paste the file contents and add your request or the example below in the same message.

### Install it as a skill

If your workspace allows skill uploads, you can add the skill for use in new chats. [ChatGPT Skills help](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

1. Open [SKILL.md](SKILL.md) on GitHub and click **Download raw file** next to **Raw**.
2. In ChatGPT, open **Plugins → Skills → Add → Upload from your computer** and select `SKILL.md`. Review the details and click **Create**. [Single-file upload walkthrough](https://www.promptu.dev/learn/skills/chatgpt)
3. Once the skill appears under **Installed**, type `@` in a chat and select `translation-terminology`. [ChatGPT skill invocation](https://learn.chatgpt.com/docs/build-skills)

### Reuse it in a ChatGPT Project

If skill uploads are unavailable, create a ChatGPT Project. Download `SKILL.md` using **Download raw file** on GitHub and add it as a project source. Under **Project settings → Instructions**, add `Follow SKILL.md when defining translation terms, reviewing manuscripts, or drafting rebuttals.` Run the example below in a chat inside that project. [ChatGPT Projects help](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)

## Example prompt

> Review this manuscript sentence using the translation terminology skill. "Ribosome profiling identifies a novel functional microprotein." Ribosome footprints show clear three-nucleotide periodicity across the region. Explain what those data support and suggest the smallest wording change.
