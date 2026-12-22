# rack-doc-audit

AI-assisted audits that check a module's manual against its source code. Written for VCV Rack plugins, useful anywhere.

## What it does

[SKILL.md](rack-doc-audit/SKILL.md) is a set of instructions for an AI coding assistant. You give it to the assistant in a clone of a plugin's repository, and the assistant writes a report that lists:

- places where the documentation and the code disagree: ranges, defaults, units, CV scaling, menu text, polyphony, bypass behavior, colors;
- mistakes in the documentation itself: contradictions, wrong module names, broken links and anchors, typos;
- possible bugs in the code that turn up along the way.

**It changes nothing.** The assistant doesn't edit, commit, push, open issues or post anything. The report is a Markdown file that the plugin's author reads, and the author decides what to do about each finding.

## Why

Manuals drift away from the code. A knob's range changes and the manual keeps the old one. A menu item is renamed. A sentence about bypass was true three versions ago. These are hard to spot by reading, because you have to hold the code and the doc side by side, line by line, for every module.

An AI assistant that can read the repository and run small programs is good at this tedious cross-checking. I developed these instructions while auditing my own plugin, [Sapphire](https://github.com/cosinekitty/sapphire), and then another developer's large plugin, with their permission. Both audits found dozens of documentation mismatches and several likely bugs in the code.

## What you need

- An AI assistant that can read files in a local folder and run commands: an "agentic" coding tool such as Claude Code, OpenAI Codex CLI, Gemini CLI, Cursor, or GitHub Copilot in agent mode. A chat window that can't see your files won't work well.
- A clone of the plugin's repository, ideally with the Rack SDK so the assistant can build the plugin and small test programs.
- Your own AI subscription. A full audit of a large plugin uses a lot of it, so start with a few modules.

## How to use it

The instructions are an [Agent Skill](https://agentskills.io/), an open format that many AI tools read: the folder [rack-doc-audit](rack-doc-audit/), with everything in one plain-English file, [SKILL.md](rack-doc-audit/SKILL.md). It contains no scripts. Read it before you install it; it takes about ten minutes.

### As a skill

1. Copy the `rack-doc-audit` folder into your tool's **user-level** skills folder. For Claude Code that is `~/.claude/skills/`, giving `~/.claude/skills/rack-doc-audit/SKILL.md`. Other tools: see their documentation.
2. Clone the plugin you want to audit, and start your AI assistant in that folder.
3. Type `/rack-doc-audit` (in Claude Code; other tools may use a different syntax). Tell it where to keep its notes and the report, outside the plugin's folder.

Never install the skill inside the plugin's repository (for example in its `.claude/skills/` or `.agents/skills/` folder): the audit must leave that repository untouched.

The skill is set to start only when you ask for it, because a full audit uses a lot of your subscription. In Claude Code, `disable-model-invocation: true` enforces this; other tools rely on the description, which says to start only on an explicit request.

### Without skill support

Any agent that can read files can follow the same instructions:

```text
Read /path/to/rack-doc-audit/SKILL.md and follow it to audit this repository.
Keep your notes and the report in /path/to/audit-notes/.
```

### Then

1. Answer the assistant's questions: which docs are maintained, where people read them, who the report is for, and which modules to start with.
2. **Read the report yourself before you send it.** The assistant makes mistakes. Each finding cites file and line numbers so you can check it quickly.

## Auditing someone else's plugin

Ask the author first, and send the report privately, in the way they prefer. Some developers don't want public issues, and some are wary of AI tools. Neither is a reason to skip the courtesy. The point is to hand the author useful observations, not to create work for them in public.

## Adapting it

Parts 1–3 and 5–6 of `SKILL.md` don't depend on VCV Rack. For another kind of project, replace Part 4 with the facts of your framework: where it keeps parameter ranges, menu text, saved state and so on. Pull requests that improve the instructions are welcome.

## License

[MIT](LICENSE). VCV and VCV Rack are trademarks of VCV. This project is not affiliated with or endorsed by VCV.
