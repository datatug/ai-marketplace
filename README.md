# DataTug AI Marketplace

Claude Code marketplace for AI plugins aligned with the [DataTug](https://datatug.io) data tooling ecosystem.

> **Plugins vs CLIs.** This marketplace indexes Claude Code **plugins** - skill bundles that teach AI agents how to use DataTug and related tooling. The CLI binaries themselves are separate; see the [DataTug CLI](https://github.com/datatug/datatug-cli) and [SpecScore install](https://specscore.md/install) docs for CLI installation.

## Install

Add this marketplace to Claude Code once:

```
/plugin marketplace add datatug/ai-marketplace
```

Then install any plugin from it:

```
/plugin install datatug@datatug
/plugin install specscore@datatug
/plugin install specstudio@datatug
```

## Plugins

| Plugin | Install | Repository |
|---|---|---|
| `datatug` | `/plugin install datatug@datatug` | [`datatug/ai-plugin`](https://github.com/datatug/ai-plugin) |
| `specscore` | `/plugin install specscore@datatug` | [`specscore/ai-plugin-specscore`](https://github.com/specscore/ai-plugin-specscore) |
| `specstudio` | `/plugin install specstudio@datatug` | [`specscore/specstudio-skills`](https://github.com/specscore/specstudio-skills) |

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
