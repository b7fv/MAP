# 🗺️ MAP: Make Anything Possible

**Get the best out of your AI coding agent.**

MAP is a drop-in set of instructions for [OpenCode](https://opencode.ai) and [Claude Code](https://code.claude.com/docs) that helps your agent do its best work. It all lives in one file: [`AGENTS.md`](AGENTS.md).

No packages, no build step, no dependencies. Copy, paste, and start building.

## 🚀 Installation

First, open [`AGENTS.md`](AGENTS.md) in this repo and copy its contents. Then follow the steps for your agent.

### OpenCode

Paste the contents into one of these files:

| Scope | File |
| --- | --- |
| One project | `AGENTS.md` in your project root |
| All projects | `~/.config/opencode/AGENTS.md` |

If the file already exists, add MAP to the end so you keep your own instructions.

### Claude Code

Paste the contents into one of these files:

| Scope | File |
| --- | --- |
| One project | `AGENTS.md` in your project root |
| All projects | `~/.claude/CLAUDE.md` |

Claude Code reads `AGENTS.md` directly in version 2.1.277 or later, as long as there is no `CLAUDE.md` or `CLAUDE.local.md` in your working directory or above it.

If your project already has a `CLAUDE.md`, or you use an older version, add this line to `CLAUDE.md`:

```markdown
@AGENTS.md
```

## ✅ Check that it works

Start a new session in your project and ask:

```text
What do your project instructions say?
```

The answer should reflect what's in MAP.

## 💡 Usage

There are no special commands. Use your agent as you normally would:

```text
Build a to-do app with user login.
```

```text
Find out why this test is failing and fix it.
```

## 🤝 Contributing

Ideas and improvements are welcome. Open an issue to discuss a change, or send a pull request.

When suggesting an edit to `AGENTS.md`, include an example of how it changed your agent's behavior.

## ⭐ Support

If MAP helps you, give the repo a star.
