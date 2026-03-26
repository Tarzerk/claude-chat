# claude-chat

Chat with Claude directly from your terminal. No API key needed — uses your existing Claude Code subscription.

```bash
claude-chat
```

## Features

- **Directory-aware** — automatically sends your current working directory and file listing as context
- **File reading** — send file contents to Claude with `/read`
- **Session memory** — conversation persists across messages
- **Streaming output** — responses stream in real-time
- **Multiline input** — use `"""` to start/end multiline blocks

## Prerequisites

- [Node.js](https://nodejs.org/) >= 18
- [Claude Code](https://claude.ai/code) installed and authenticated

## Install

```bash
git clone https://github.com/Tarzerk/claude-chat.git
cd claude-chat
npm install -g .
```

Or just symlink:

```bash
ln -s "$(pwd)/claude-chat" ~/.local/bin/claude-chat
```

## Commands

| Command | Description |
|---|---|
| `/ls` | List files in current directory |
| `/read <file>` | Send file contents to Claude |
| `/clear` | Start a new session |
| `/help` | Show help |
| `"""` | Start/end multiline input |
| `Ctrl+C` | Cancel request or exit |

## Options

| Flag | Description |
|---|---|
| `--no-context` | Skip sending directory context |
| `--model=MODEL` | Use a specific model |
| `--session=ID` | Resume a specific session |

## How it works

Wraps the `claude` CLI (Claude Code). It spawns `claude -p` with session persistence, so your conversation carries across messages. On the first message, your working directory and file listing are automatically included so Claude knows what you're working on.

## License

MIT
