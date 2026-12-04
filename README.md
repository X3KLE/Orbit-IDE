# Orbit IDE

An AI chat app and a full code editor in one Windows app. Ask it a question, or point it at a project and let it do the work.

**Made by [X3KLE](https://github.com/X3KLE)** · about 19,000 lines of TypeScript, React and CSS

![Orbit's agent finding and fixing two bugs](videos/orbit-agent-12x.gif)

*A real run, sped up 12×. A free AI model running on my own PC (Qwen3 8B) finds two bugs in a small practice project, asks before each edit, then runs the tests. [Sharper video](videos/orbit-agent-12x.mp4)*

## Two modes

**Chat** talks to many different AI models, with history, pinned chats, search, images, file attachments and web search.

![Orbit's chat screen](images/chat-home.png)

**Code** is a full editor with a file explorer, search, git, a terminal and an AI agent.

| It asks before changing anything | It runs the tests when it's done |
|---|---|
| ![The agent asking to apply a one-line fix](images/approve-a-change.png) | ![The agent's summary after the tests pass](images/finished-tests-pass.png) |

## What's inside

### The editor

- The same editing engine as VS Code, with a file explorer, project search, git and a real Windows terminal
- AI in the editor: press Ctrl+K to change the selected code, or turn on suggestions as you type
- VS Code themes, syntax colors and snippets from the Open VSX store

### The agent

- **Tools:** reads, writes and searches files, runs commands, keeps a to-do list, searches the web and drives a real browser.
- **Helpers in parallel:** the main agent can hand out several jobs at once. A lock on each file stops two helpers from editing it together.
- **Plug-in tools:** connects to MCP servers, the standard way to give AI apps extra tools. It finds the ones already set up in other apps on the PC.
- **Project rules:** follows the instruction files a project already has, such as `AGENTS.md`.
- **Your own automation:** custom slash commands, and hooks that run a command before or after the agent acts.

### Staying in control

- Four permission levels: ask first, auto-edit, full auto, and read-only planning
- Lists of commands that are always or never allowed
- One click to undo everything the agent changed in a turn
- API keys encrypted by Windows

There's also a full-access setting for jobs across the whole PC, which skips the questions. It can be switched off.

### Models and cost

- **More than 25 providers**, plus free models that run on your own PC.
- **Auto mode** picks a model for each message: one that can see for images, a strong one for code, and a fast one for quick questions. It uses simple rules, so choosing is instant and free.
- **A usage dashboard** shows tokens and estimated cost by day and by model.
- **Long chats stay affordable** because old tool output is trimmed as the conversation grows.

| Connect providers | Pick a look |
|---|---|
| ![Settings page listing AI providers](images/ai-providers.png) | ![Theme gallery](images/themes.png) |

## The hard part

Every AI company's service works a little differently: how text streams in, how the AI asks to use a tool, how it shares its reasoning, and how it reports errors. Orbit turns them all into one common format. The agent, the undo system, the permissions and the cost tracking are written once and work with any model.

## Where it stands

It installs and runs on Windows 11. VS Code extensions that run their own code aren't supported yet, only themes, languages and snippets.

## Built with

Electron, React, TypeScript, Zustand, the Monaco editor, xterm.js and the Model Context Protocol SDK.

---

Made by [X3KLE](https://github.com/X3KLE), with help from AI coding tools including Claude. The code is private; this page is a showcase. See [all my projects](https://github.com/X3KLE/X3KLE).
