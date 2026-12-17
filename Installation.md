# Install the Flow Nodes plugin

Use the instructions for **[Codex](#codex)** or **[Claude Code](#claude-code)**, whichever you’re using. For **[Claude chat](#claude-chat)**, use the skill ZIP.

Flow Nodes isn’t listed in the official Codex or Claude plugin catalogs yet. The first command adds the [Flow Nodes GitHub repository](https://github.com/heestand-xyz/Flow-Nodes-Plugin) as a marketplace. If you’ve already added it, skip that command.

## Codex

Run these commands in a terminal with the Codex CLI installed.

```sh
codex plugin marketplace add heestand-xyz/Flow-Nodes-Plugin
codex plugin add flow-nodes@flow-nodes
codex plugin list --marketplace flow-nodes --json
```

Check that `flow-nodes` appears in the installed plugins. Start a new Codex session and select **Flow Nodes**.

## Claude Code

Run these commands in a terminal with Claude Code installed.

```sh
claude plugin marketplace add heestand-xyz/Flow-Nodes-Plugin
claude plugin install flow-nodes@flow-nodes
claude plugin list
```

Check that `flow-nodes@flow-nodes` is enabled. Start a new Claude Code session or run `/reload-plugins` in the current one. Type `/flow-nodes:flow-nodes-guide` to invoke the skill. See [Claude Code’s plugin guide](https://code.claude.com/docs/en/plugins/install) for troubleshooting.

## Claude chat

If a [GitHub release](https://github.com/heestand-xyz/Flow-Nodes-Plugin/releases) includes `flow-nodes-guide-<version>.zip`, download it and upload it through **Customize → Skills** with code execution enabled. See the [custom skill upload instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Try it

> Show me exactly how to wire a slider to control an image’s blur.

## Local installation and ZIP downloads

If you’ve cloned the repository, run the commands for your assistant from the repository root, replacing `heestand-xyz/Flow-Nodes-Plugin` with `.` in the first command. To try the plugin in Claude Code for one session, run `claude --plugin-dir ./flow-nodes`.

When a [release](https://github.com/heestand-xyz/Flow-Nodes-Plugin/releases) includes ZIP downloads, choose the package for your assistant.

| ZIP | Use |
| --- | --- |
| `flow-nodes-<version>.zip` | Portable plugin package for ChatGPT/Codex. |
| `flow-nodes-<version>-claude-code.zip` | Claude Code plugin. Extract it, then run `claude --plugin-dir ./flow-nodes` from the extracted parent folder. |
| `flow-nodes-guide-<version>.zip` | Skill upload for [Claude chat](#claude-chat). |

See the [changelog](Changelog.md) for updates.
