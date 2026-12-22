# rack-doc-audit

AI-assisted audits that check a module's manual against its source code. Written for VCV Rack plugins, useful anywhere.

## What it does

[AUDIT.md](AUDIT.md) is a set of instructions for an AI coding assistant. You give it to the assistant in a clone of a plugin's repository, and the assistant writes a report that lists:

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

1. Clone this repository somewhere outside the plugin's repository.
2. Clone the plugin you want to audit, and start your AI assistant in that folder.
3. Paste a prompt like this, with your own paths:

   ```text
   Read /path/to/rack-doc-audit/AUDIT.md and follow it to audit this repository.
   Keep your notes and the report in /path/to/audit-notes/.
   ```

4. Answer the assistant's questions: which docs are maintained, where people read them, who the report is for, and which modules to start with.
5. **Read the report yourself before you send it.** The assistant makes mistakes. Each finding cites file and line numbers so you can check it quickly.

Don't copy `AUDIT.md` into the audited repository, and don't name it `CLAUDE.md` or `AGENTS.md` there: the audit must leave that repository untouched.

## Auditing someone else's plugin

Ask the author first, and send the report privately, in the way they prefer. Some developers don't want public issues, and some are wary of AI tools. Neither is a reason to skip the courtesy. The point is to hand the author useful observations, not to create work for them in public.

## Adapting it

Parts 1–3 and 5–6 of `AUDIT.md` don't depend on VCV Rack. For another kind of project, replace Part 4 with the facts of your framework: where it keeps parameter ranges, menu text, saved state and so on. Pull requests that improve the instructions are welcome.

## License

[MIT](LICENSE). VCV and VCV Rack are trademarks of VCV. This project is not affiliated with or endorsed by VCV.
