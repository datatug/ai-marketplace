# DataTug AI Marketplace

Multi-agent marketplace for AI plugins aligned with the [DataTug](https://datatug.io) data tooling ecosystem. Claude Code and Codex consume this marketplace directly; the individual plugins also install into Gemini CLI, GitHub Copilot CLI, and Cursor (see [Other agents](#other-agents)).

> **Plugins vs CLIs.** This marketplace indexes AI-agent **plugins** - skill bundles that teach AI agents how to use DataTug and related tooling. The CLI binaries themselves are separate; see the [DataTug CLI](https://github.com/datatug/datatug-cli) and [SpecScore install](https://specscore.md/install) docs for CLI installation.

## Install

### Claude Code

Add this marketplace once, then install any plugin from it:

```
/plugin marketplace add datatug/ai-marketplace
/plugin install datatug@datatug
/plugin install specscore@datatug
/plugin install specstudio@datatug
```

Claude Code reads [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json).

### Codex

Add this marketplace once, then enable the plugins you want from Codex's plugin directory:

```
codex plugin marketplace add datatug/ai-marketplace
```

Codex reads [`.agents/plugins/marketplace.json`](./.agents/plugins/marketplace.json), which references each plugin repo directly (no vendored copies).

> **Note — `ref: "main"` is intentional.** The `git-subdir` sources pin Codex to each plugin's `main` branch rather than to a release tag. Only releasable changes land on `main`, so Codex always tracks a shippable tip and picks up updates automatically without a per-release `ref` bump here. The `<name>--v<version>` tags remain as release markers (and for Claude Code's resolver); switch a `ref` to a tag only if you need Codex pinned to a specific release.

## Plugins

| Plugin | Claude Code | Codex | Repository |
|---|---|---|---|
| `datatug` | `/plugin install datatug@datatug` | from plugin directory | [`datatug/ai-plugin`](https://github.com/datatug/ai-plugin) |
| `specscore` | `/plugin install specscore@datatug` | from plugin directory | [`specscore/ai-plugin-specscore`](https://github.com/specscore/ai-plugin-specscore) |
| `specstudio` | `/plugin install specstudio@datatug` | from plugin directory | [`specscore/specstudio-skills`](https://github.com/specscore/specstudio-skills) |

## Other agents

Gemini CLI, GitHub Copilot CLI, and Cursor have no marketplace concept - install each plugin straight from its own repository:

| Agent | `datatug` | Other plugins |
|---|---|---|
| Gemini CLI | `gemini extensions install https://github.com/datatug/ai-plugin` | install from the plugin's repo URL |
| GitHub Copilot CLI | `copilot plugin install datatug/ai-plugin` | `copilot plugin install <owner>/<repo>` |
| Cursor | copy the plugin's `skills/` into `.cursor/skills/` | same per plugin repo |

Each plugin repo's README documents the exact per-agent install commands.

## Plugin Details

### `datatug`

Wraps the [`datatug` CLI](https://github.com/datatug/datatug-cli) as agent skills. Teaches AI agents how to use `datatug` for data exploration, dataset management, schema scanning, and query execution.

### `specscore`

Wraps the [`specscore` CLI](https://github.com/specscore/specscore-cli) as agent skills. Teaches AI agents how to use `specscore` for spec navigation, linting, and lifecycle operations.

### `specstudio`

**SpecScore Studio** is the first-party authoring surface for SpecScore. The `specstudio` plugin delivers the spec-driven development workflow - ideate, design, plan, build, verify, recap, review, ship - as an AI-agent skills bundle. Distributed from [`specscore/specstudio-skills`](https://github.com/specscore/specstudio-skills).

## Why A Separate Marketplace

This marketplace is the canonical home for first-party DataTug plugins and adjacent workflow plugins DataTug users commonly need. Hosting it under `@datatug` keeps DataTug-aligned AI tooling in the DataTug namespace while still allowing broader marketplaces to index it separately.

## Contributing

If you have a third-party DataTug-aligned plugin you want indexed here, open an issue in this repository.

## License

MIT - see [LICENSE](LICENSE).
