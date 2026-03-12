# dotclaude

Claude Code settings with notification sound hooks for macOS.

## What this does

When you're using [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and switch to another app, these hooks play a sound to let you know Claude needs your attention.

Two different sounds are configured so you can tell the type of notification apart without looking:

- **Glass** — plays when Claude is asking for permission to run a tool (e.g. file edits, shell commands)
- **Frog** — plays for all other notifications (e.g. questions, task completion)

Sounds only play when your terminal is **not in focus**, so they won't interrupt you while you're actively working with Claude.

## Setup

Copy `settings.json` to your Claude Code config directory:

```sh
cp settings.json ~/.claude/settings.json
```

Or merge the `hooks` section into your existing `settings.json` if you already have one.

## Customizing sounds

macOS system sounds are located at `/System/Library/Sounds/`. Available options:

`Basso`, `Blow`, `Bottle`, `Frog`, `Funk`, `Glass`, `Hero`, `Morse`, `Ping`, `Pop`, `Purr`, `Sosumi`, `Submarine`, `Tink`

Preview a sound with:

```sh
afplay /System/Library/Sounds/Frog.aiff
```

Then update the `command` field in `settings.json` to use your preferred sound.
