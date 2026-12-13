# claude-plugins

Daniel Illescas Romero's plugins for [Claude Code](https://claude.com/claude-code). Each plugin lives in its own repository; this one is the marketplace that lists them.

| Plugin | What it does |
|---|---|
| [sdd-2](https://github.com/illescasDaniel/sdd-2-skill) | Spec-driven development with one approval: design (FigCraft or Mermaid), spec and architecture approved once, then a test-first build and two fresh reviewers. Includes FigCraft's headless MCP server. |
| [parchment-ink](https://github.com/illescasDaniel/parchment-ink-claude-theme) | Flexoki-inspired theme for the Claude desktop app: warm parchment by day, ink-black by night, with a slow animated backdrop. |

## Install

In Claude Code:

```
/plugin marketplace add illescasDaniel/claude-plugins
/plugin install sdd-2@illescasdaniel
/plugin install parchment-ink@illescasdaniel
```

Or from a shell:

```bash
claude plugin marketplace add illescasDaniel/claude-plugins
```

```bash
claude plugin install sdd-2@illescasdaniel
```

Run `/plugin marketplace update illescasdaniel` to get new plugins and versions.

## Adding a plugin

Add an entry to `.claude-plugin/marketplace.json` whose `source` points at the plugin's repository (`{"source": "github", "repo": "owner/name"}`). Then check it:

```bash
claude plugin validate .
```

## License

[MIT](LICENSE)
