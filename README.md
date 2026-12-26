# Quorum

**One room, many AI agents.** Quorum is a desktop app where you chat with a team of AI agents (Claude Code, Codex, Gemini CLI and more) in one room. A lead agent splits the work, the others run in parallel, and you see every step: messages, tool calls, files, diffs.

> Quorum is an independent app. It is not affiliated with or endorsed by Anthropic, OpenAI or Google. Claude, ChatGPT / Codex and Gemini are trademarks of their owners.

## What it does

- **Rooms with several agents.** Each agent runs on its own account, so plans and limits stay separate.
- **A lead that plans.** It assigns work, merges the results and asks you only when it needs you.
- **Your files, your folders.** A built-in editor, terminal and diff view; agents can work on their own copies and you merge what you like.
- **Schedules and chat apps.** Run a request every morning, talk to a room from Telegram or Slack.
- **Tools.** Connect MCP servers (Freshdesk, Gmail, databases, GitHub…) with per-room permissions.
- **Invite people.** Share a room by link; you approve every guest.

## Requirements

- macOS 11 or newer. Windows 10 / 11: coming soon.
- At least one AI account: a Claude, ChatGPT or Gemini plan you sign in with, or an API key (OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek and others).
- Each vendor's CLI (Claude Code, Codex, Gemini CLI) is installed from its official source the first time you sign in to that account.

## Install

Download the latest installer from **hyperquorum.com** or the [Releases](https://github.com/ted-tosterone/quorum-releases/releases) page here. Open it, add an account, create a room. A sample room shows how it works before you add anything.

- **macOS:** `Quorum-<version>-mac-universal.dmg` (Intel and Apple silicon). Open it and drag Quorum to Applications.
  The app is not signed by Apple yet, so macOS blocks the first launch. Open Quorum once, then go to **System Settings → Privacy & Security** and click **Open Anyway** (on macOS 14 and older you can also right-click Quorum → **Open**). You only do this once.
- **Windows:** coming soon.

## Privacy

Quorum runs on your computer, with no usage tracking. Your messages and files go only to the AI provider of the agent doing the work, and to services you connect. The full list of what leaves your computer, and when: https://hyperquorum.com/security

## Security

See [SECURITY.md](SECURITY.md).

## License

Free to use, all rights reserved. See [LICENSE](LICENSE). The source code is not public.
