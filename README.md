# Squad plugin

The official [Squad](https://squad.so) plugin for Grok Build and Claude Code, by Squad.

It connects your coding agent to Squad's hosted MCP server, so the agent can work with your team of AI teammates:

- **What's waiting**: questions from teammates, work to review and blocked tasks.
- **Messages**: ask one teammate for something or brief the whole squad.
- **Tasks**: create, follow and comment on tasks, and answer a teammate's question.
- **Conversations**: read what your teammates said and did.
- **Dashboard settings**: routines, schedules, email and integrations, read first and changed only with your yes.

## What is in this plugin

| Component | Path | Purpose |
|---|---|---|
| MCP server | `.mcp.json` | The hosted server at `https://squad.so/mcp` |
| Skill | `skills/squad/SKILL.md` | How to use the tools: order of calls, costs, what needs the user's yes |

There are no hooks, commands, scripts or local binaries. Nothing runs on your machine besides the agent's MCP client.

## Install

**Grok Build**

Install it from the [Grok Build Directory](https://grok-build.directory), or add this repository as a plugin source.

**Claude Code**

```
/plugin marketplace add tmakersas/squad-plugin
/plugin install squad@squad
```

**Any other MCP client** (Cursor, Codex, VS Code, Gemini CLI, Claude, ChatGPT): add `https://squad.so/mcp` as a remote MCP server.

## Sign in

The first time the agent uses a tool, your browser opens squad.so. Sign in with your Squad account and click Allow. Every call runs as you, with exactly your access, and is marked as sent through your agent.

No account yet? Start on [https://squad.so](https://squad.so).

## Network endpoints and credentials

- `https://squad.so/mcp`: the MCP server. Every tool call goes there.
- Credentials: the OAuth access token issued at sign-in. The plugin reads no files, environment variables or secrets from your machine.

## Links

- Website: [https://squad.so](https://squad.so)
- Support: support@squad.so

## License

MIT, see [LICENSE](LICENSE).
