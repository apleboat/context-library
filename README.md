<p align="center"><img src="assets/banner.svg" alt="Context Library" width="560"></p>

# Context Library

Context Library is an open source agent skill that turns documentation websites, PDFs, and folders of Markdown files into a compact Markdown library. Use it when building an app whose agent needs to answer questions from specific documentation. The library works offline and covers only what your app needs.

It supports Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot, OpenCode, Windsurf, and other agents.

```sh
npx skills add ryukk15/context-library --skill context-library
```

## What you get

```
library/
  index.md                    every source
  <source>/                   one folder per website or PDF
    index.md                  every topic and entry
    <topic>/<entry>.md        one fact, rule or how-to per file
```

A script collects the pages. The model writes the entries. A checker confirms every page is used, skipped with a reason, or reported missing, and that exact values (commands, numbers, names) match the source. Add sources later and the earlier ones are kept.

The app's agent reads the indexes and relevant entries using file reading and text search.

## Installation

Pick one method per agent. A plugin updates itself. `npx skills` copies editable files into your project, and you update them by hand.

### 1. Get the skill

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin marketplace add ryukk15/context-library
claude plugin install context-library@context-library
```

Then restart Claude Code. The skill is called `context-library`.

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add ryukk15/context-library
codex plugin add context-library@context-library
```

</details>

<details>
<summary><strong>Gemini CLI</strong> (manual updates)</summary>

```bash
gemini skills install https://github.com/ryukk15/context-library.git --path skills/context-library
```

Re-run the command to update.

</details>

<details>
<summary><strong>Cursor, GitHub Copilot, OpenCode, Windsurf and others</strong> (manual updates)</summary>

```bash
npx skills@latest add ryukk15/context-library --skill context-library
```

The installer asks which agent to install for. Update with `npx skills@latest update`.

</details>

<details>
<summary><strong>Any other agent, or by hand</strong></summary>

Copy the `skills/context-library/` folder into the folder your agent reads skills from, for example `.claude/skills/` or `.agents/skills/`. If your agent has no skills folder, paste the contents of `SKILL.md` into its instructions file and keep the `scripts/` and `references/` folders next to it.

</details>

The skill needs Python 3.10+ and network access for websites. It installs its own dependencies (`skills/context-library/scripts/requirements.txt`).

### 2. Build your first library

In your project, tell your agent:

> Build a context library from https://example.com/docs. My app will be asked: "how do I do X?"

It asks for anything missing, collects the pages, writes the entries, checks that nothing was dropped, and tells you what it covers. You can also point it at a PDF or a folder of Markdown files.

### 3. Let your agent use the library

The skill finishes by running `connect.py`, which writes a short block into `AGENTS.md` and imports it from `CLAUDE.md`, so Claude Code, Codex, and any agent that reads `AGENTS.md` answers from `library/` and says so when nothing covers a question. Add more sources any time by asking again; earlier ones are kept.

## Learn more

- [Skill workflow](skills/context-library/SKILL.md)
- [Library specification](skills/context-library/references/library-specification.md)
- [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md)

## License

[MIT](LICENSE)
