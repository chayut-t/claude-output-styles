# claude-output-styles

Custom output styles for [Claude Code](https://claude.com/claude-code).
An output style changes how Claude talks to you. It does not change how Claude codes.

## Styles

| Style | What it does |
|---|---|
| [Plain](output-styles/Plain.md) | Short, clear, no jargon (ELI5 + STE) |
| [ELI5](output-styles/ELI5.md) | Keep it simple pls |
| [STE](output-styles/STE.md) | Simplified Technical English (ASD-STE100 Issue 9) |

## Install with Claude Code (easiest)

Open Claude Code and paste this prompt:

```
Install the output styles from https://github.com/chayut-t/claude-output-styles
Follow the "Instructions for Claude" section in its README.md.
```

Then pick a style with:

```
/output-style
```

## Install by hand

```sh
git clone https://github.com/chayut-t/claude-output-styles.git
mkdir -p ~/.claude/output-styles
cp claude-output-styles/output-styles/*.md ~/.claude/output-styles/
```

Then run `/output-style` in Claude Code and pick one.

## Instructions for Claude

You are Claude Code. A user asked you to install these output styles. Do this:

1. Make sure the target directory exists: `mkdir -p ~/.claude/output-styles`
2. Get the style files from this repo. Either way works:
   - Clone: `git clone https://github.com/chayut-t/claude-output-styles.git` into a temp directory, then copy `output-styles/*.md` into `~/.claude/output-styles/`
   - Or download each file raw:
     ```sh
     for f in Plain ELI5 STE; do
       curl -fsSL "https://raw.githubusercontent.com/chayut-t/claude-output-styles/main/output-styles/$f.md" \
         -o ~/.claude/output-styles/$f.md
     done
     ```
3. If a file with the same name already exists in `~/.claude/output-styles/`, ask the user before you overwrite it.
4. Make sure each installed file starts with YAML frontmatter that has `name:` and `description:` keys. If a download failed or a file is empty, retry it.
5. Tell the user the install worked and that they can pick a style with `/output-style`.

Do not change the file contents. Do not install anything else.

## Uninstall

Delete the files you don't want from `~/.claude/output-styles/`.

## File format

Each style is a Markdown file with YAML frontmatter:

```markdown
---
name: Plain
description: short, clear, no jargon (ELI5 + STE)
keep-coding-instructions: true
---

(instructions for how Claude should talk)
```

`keep-coding-instructions: true` keeps Claude's normal coding behavior and only changes its writing style.
