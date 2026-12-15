# qwang07's plugins

A plugin marketplace for [Claude Code](https://claude.com/claude-code) and [Codex](https://developers.openai.com/codex). The catalog links to the plugin repositories. Milestone publishes its Claude Code, Codex and Antigravity bundles on its [`plugin` branch](https://github.com/qwang07/milestone-mod/tree/plugin/plugins/milestone).

## Install

### Claude Code

```
/plugin marketplace add qwang07/plugins
/plugin install wecom@qwang07
/plugin install archify@qwang07
/plugin install milestone@qwang07
/plugin install codegraph@qwang07
/plugin install sealos@qwang07
/plugin install memdex@qwang07
/plugin install sky-cu@qwang07
```

### Codex

```
codex plugin marketplace add qwang07/plugins
codex plugin add wecom@qwang07
codex plugin add archify@qwang07
codex plugin add milestone@qwang07
codex plugin add codegraph@qwang07
codex plugin add sealos@qwang07
codex plugin add memdex@qwang07
codex plugin add sky-cu@qwang07
```

Or run `/plugins` in the Codex CLI and install from the browser.

To refresh an existing Milestone installation, run:

```sh
codex plugin marketplace upgrade qwang07
codex plugin add milestone@qwang07
```

### Antigravity

Clone the Milestone release branch.

```sh
git clone --branch plugin --single-branch https://github.com/qwang07/milestone-mod.git milestone-release
```

Copy `milestone-release/plugins/milestone/antigravity` to `~/.gemini/config/plugins/milestone`.
Follow the [Milestone setup guide](https://github.com/qwang07/milestone-mod/blob/plugin/plugins/milestone/antigravity/README.md) to enable the panel.
Run `git -C milestone-release pull --ff-only` to fetch updates, then replace the installed plugin directory with the updated bundle.

For CodeGraph, copy or symlink `plugins/codegraph` from this repository to `~/.gemini/config/plugins/codegraph` (or for Gemini CLI, link/install `plugins/codegraph` via its `gemini-extension.json`).

For Memdex, clone the `plugin` branch and copy or symlink `plugins/memdex` into `~/.gemini/config/plugins/memdex`:

```sh
git clone --branch plugin --single-branch https://github.com/qwang07/memdex.git memdex-release
ln -s "$(pwd)/memdex-release/plugins/memdex" ~/.gemini/config/plugins/memdex
```

For Sky CU, clone the `plugin` branch and copy or symlink `plugins/sky-cu` into `~/.gemini/config/plugins/sky-cu`:

```sh
git clone --branch plugin --single-branch https://github.com/qwang07/sky-cu.git sky-cu-release
ln -s "$(pwd)/sky-cu-release/plugins/sky-cu" ~/.gemini/config/plugins/sky-cu
```

## Plugins

| Plugin | What it does | Source |
|---|---|---|
| `wecom` | 79 WeCom (企业微信) tools, 8 resources, 3 prompts — Contact, Approval, Drive, Doc/Smartsheet/Form over MCP | [qwang07/wecom-mcp](https://github.com/qwang07/wecom-mcp) |
| `archify` | Interactive architecture and workflow diagrams, sequence diagrams and source-backed explainers; upstream skill synced daily | [qwang07/archify](https://github.com/qwang07/archify/tree/plugin/plugins/archify) |
| `milestone` | Project goals, deliverables, and live progress for Claude Code, Codex and Antigravity | [Milestone packages](https://github.com/qwang07/milestone-mod/tree/plugin/plugins/milestone) |
| `codegraph` | Local-first semantic code intelligence over MCP (`@colbymchenry/codegraph@latest`) plus CLI index/impact skill for Claude Code, Codex, Antigravity, and Gemini CLI | [plugins/codegraph](https://github.com/qwang07/plugins/tree/main/plugins/codegraph) |
| `sealos` | Deploy and operate Sealos Cloud apps, managed databases, and S3-compatible object storage via interactive and Brain managed skills | [labring/sealos-skills](https://github.com/labring/sealos-skills/tree/main/plugins/sealos) |
| `memdex` | Local-first cross-project conversation memory — SessionStart index, incremental Stop-hook sync, Chinese/English MCP recall, and manual Dream review | [qwang07/memdex](https://github.com/qwang07/memdex/tree/plugin/plugins/memdex) |
| `sky-cu` | Local-first macOS Codex Sky Computer Use bridge over MCP — fail-closed per-app policy intersection, 11 structured tools (including restricted batch), in-memory native screenshots, ownership-verified release cleanup, and redacted audit logging | [qwang07/sky-cu](https://github.com/qwang07/sky-cu/tree/plugin/plugins/sky-cu) |

### Credentials

`wecom` needs a self-built WeCom app's corp ID and secret. The two clients collect them differently:

- **Claude Code** prompts you when the plugin is enabled; the secret is stored in the system keychain, not in `settings.json`.
- **Codex** forwards `WECOM_CORP_ID`, `WECOM_CORP_SECRET`, and `WECOM_ADMIN_USERID` from your shell environment — export them before starting Codex.

`archify` needs no credentials; its CLI requires Node.js 18+. The generated `plugin` branch tracks upstream daily at 04:23 Asia/Shanghai (GitHub schedules may be delayed). The catalog uses `git-subdir` with `path: plugins/archify` so clients can use blob-filtered sparse checkout rather than clone the fork with all file history. Each package records its upstream commit in `plugins/archify/upstream.json`. Refresh / update the installed plugin to receive changes; [packaging details](https://github.com/qwang07/archify/tree/packaging/.github/plugin).

`codegraph` needs no credentials; it requires Node.js (`npx`) and runs `npx -y @colbymchenry/codegraph@latest serve --mcp` so the MCP server tracks the latest upstream npm release without version pinning. Run `npx -y @colbymchenry/codegraph@latest init` inside each project you want indexed.

`sealos` tracks [`labring/sealos-skills`](https://github.com/labring/sealos-skills) directly via `git-subdir` (`plugins/sealos`), using the upstream repository's own `plugin.json` version. Authentication uses `~/.sealos/kubeconfig` via the `use-sealos` sign-in flow.

`memdex` needs no credentials; it requires Node.js 22.5+ (uses built-in `node:sqlite`). All hosts share one local store under `~/.memdex` (override with `MEMDEX_HOME`). The generated `plugin` branch bundles the CLI, MCP server, and hooks into `dist/memdex.mjs`, so no `npm install` is needed.

`sky-cu` needs no credentials; it requires macOS, Node.js 22.5+, and a compatible local Codex CLI + Sky Computer Use runtime. All apps default to deny until explicitly authorized via `~/.config/sky-cu/policy.json` (`dist/sky-cu.mjs policy set <bundleId> read-only|interactive`). The generated `plugin` branch bundles the CLI and MCP server into `dist/sky-cu.mjs`, so no `npm install` is needed.

## Why two catalog files

Each client discovers a marketplace by scanning fixed paths, and their lists differ:

| Client | Path | Notes |
|---|---|---|
| Claude Code | `.claude-plugin/marketplace.json` | the only path it reads |
| Codex | `.agents/plugins/marketplace.json` | ranks above `.claude-plugin/`, so Codex reads this one and never sees the other |

Because Codex stops at the first match, its catalog has to carry the full plugin list on its own. Keep fields shared by Claude Code and Codex in sync. Milestone's two catalog entries point at different package folders of the same `plugin` branch (`plugins/milestone/claude` and `plugins/milestone/codex`); that is the only allowed difference in its `source`. `tests/catalog_sync.py` checks both against each other and against the table above.

Each plugin's own `plugin.json` declares its version. Publish the Milestone packages to the `plugin` branch of `qwang07/milestone-mod` when releasing a new version.

## License

MIT
