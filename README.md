# DataTug AI Marketplace

Claude Code marketplace for first-party AI plugins aligned with the [DataTug](https://datatug.io) data tooling ecosystem.

> **Plugins vs CLIs.** This marketplace indexes Claude Code **plugins** - skill bundles that teach AI agents how to use DataTug tooling. The CLI binaries themselves are separate; see the [DataTug CLI](https://github.com/datatug/datatug-cli) repository for CLI installation.

## Install

Add this marketplace to Claude Code once:

```
/plugin marketplace add datatug/ai-marketplace
```

Then install any plugin from it:

```
/plugin install datatug@datatug
```

## Plugins

| Plugin | Install | Repository |
|---|---|---|
| `datatug` | `/plugin install datatug@datatug` | [`datatug/ai-plugin`](https://github.com/datatug/ai-plugin) |

## Plugin Details

### `datatug`

Wraps the [`datatug` CLI](https://github.com/datatug/datatug-cli) as agent skills. Teaches AI agents how to use `datatug` for data exploration, dataset management, schema scanning, and query execution.

## Why A Separate Marketplace

This marketplace is the canonical home for first-party DataTug plugins. Hosting it under `@datatug` keeps DataTug-aligned AI tooling in the DataTug namespace while still allowing broader marketplaces to index it separately.

## Contributing

This marketplace currently lists first-party plugins only. If you have a third-party DataTug-aligned plugin you want indexed here, open an issue in this repository.

## License

MIT - see [LICENSE](LICENSE).
