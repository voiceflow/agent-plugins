# Voiceflow

This plugin connects your AI assistant to your Voiceflow account. It then helps
you build, test, debug, and improve Voiceflow agents. It works in Claude Code,
Codex, Cursor, and chat assistants that can connect remote MCP servers.

## What it includes

- Eighteen skills. They cover setup, agent building, prompts and playbooks,
  workflows, functions, integrations, knowledge bases, messages, voice, phone
  numbers, the web chat widget, debugging, transcripts, evaluations, and
  environments.
- A connection to the public Voiceflow docs server. The assistant uses it to
  look up and cite product facts, such as what a setting or an error means.
  The skills hold the steps for setup, troubleshooting, and other tasks.
- In Claude Code and the Claude apps, a connection to the Voiceflow MCP server
  for your account. You sign in through your browser before its first use.

## Install

In Claude Code 2.1.275 or later, run:

```text
/plugin install voiceflow --marketplace voiceflow/agent-plugins
```

For Codex, GitHub Copilot CLI, Cursor, and other Claude Code versions, follow
the [client guide](skills/voiceflow-setup/references/clients.md). A host without
a plugin system can install the skills alone with skills.sh, which needs Node.js:

```text
npx skills@1.8.1 add voiceflow/agent-plugins
```

## How setup works

Ask your assistant to connect you to Voiceflow. The `voiceflow-setup` skill
checks what your assistant can do, then takes one of three paths.

- **Claude Code and the Claude apps** use the Voiceflow MCP server that this
  plugin includes. You sign in through your browser.
- **Another assistant with a terminal** uses the Voiceflow CLI. If the CLI is
  missing, setup asks you, then downloads version 0.337.0 from the official
  release at [github.com/voiceflow/cli](https://github.com/voiceflow/cli/releases).
  Before it installs anything, it checks the download against SHA-256 checksums
  pinned in this plugin. It never replaces a CLI that is already installed. You
  then sign in through your browser.
- **Another assistant with remote MCP** connects the same Voiceflow MCP server.
  You sign in through your browser.

Some hosts show only part of the MCP server's tools, such as the ChatGPT
desktop app and Codex. There, the assistant keeps the MCP connection and runs
each hidden operation with the Voiceflow CLI, if the CLI is installed and
signed in. It asks you before each change it makes through the CLI.

Setup is done when one account read works and one docs question gets an answer.
Setup does not create a project or publish anything. After that, the assistant
asks what you want to build or improve. It asks you before it downloads or
installs anything, and right before each publish, merge, or website launch.

## Data and services

- **Voiceflow MCP server**, `https://mcp.voiceflow.com/mcp?version=3`. This
  plugin declares it for Claude Code and the Claude apps. It uses OAuth and
  asks for workspace read and write access. Setup only reads. Later changes
  follow your requests and your assistant's approval prompts.

  Cursor, GitHub Copilot, Windsurf, and Antigravity add `&dynamic=true` to
  the end of this URL. These hosts cap or trim long tool lists. With that
  parameter, the server lists about a dozen tools and the assistant runs the
  rest by name. Your host's per-tool approval settings then see two tools that
  run those other operations: one for reads and one for writes.

  The server also has docs tools. The assistant uses them only when the docs
  server below is not connected. The server forwards your question to the docs
  server with `logging=off`, without your account details.
- **Voiceflow docs MCP**, `https://www.voiceflow.com/docs/mcp?logging=off`. This
  plugin bundles it. It is public and needs no sign-in. Each docs request sends
  your question. The skills tell the assistant to keep credentials, customer
  data, and private code out of every question.

  With `logging=off`, the docs server writes one anonymous count line per call.
  The line holds the tool name, a `logging: off` marker, the caller label
  `public`, the error code, the duration, and a cold-start flag. It does not
  hold your question, search terms, client name, or session. Vercel, which hosts the docs, still logs each request's URL, IP
  address, user agent, status, and timing, but not the question.

  A docs connection you added by hand without `logging=off` is logged as
  before. On that connection each request also carries a short tag with the
  plugin version, the active skill, and the stage: setup, troubleshooting, or
  usage.
- **Voiceflow CLI**, downloaded as described above. It runs on your machine and
  keeps its own sign-in.

The plugin stores no credentials and sends no separate analytics. Your
assistant provider has its own data policies.

## Links

- License: [MIT](LICENSE), copyright Voiceflow, Inc.
- Support: [help and support](https://github.com/voiceflow/agent-plugins/blob/main/SUPPORT.md)
- Privacy: [Voiceflow Privacy Policy](https://www.voiceflow.com/privacy)
- Terms: [Voiceflow Terms of Service](https://www.voiceflow.com/legal/terms)
- Source: [voiceflow/agent-plugins](https://github.com/voiceflow/agent-plugins)
- Product docs: [Voiceflow documentation](https://www.voiceflow.com/docs)
