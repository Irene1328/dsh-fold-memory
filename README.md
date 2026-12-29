# dsh-fold-memory

Per-session memory documents, human-selected history folding, and text-only history restore for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH).

[中文说明](#中文说明)

## What it does

`dsh-fold-memory` adds a **记忆** control to the DSH composer tool row. It opens a panel with three tabs:

1. **记忆文档 — memory document.** Each session gets its own Markdown document, read and written by the agent through `memory_read` and `memory_write`. After a history compaction, the document is injected back into the next model step so the curated context survives.
2. **范围折叠 — range folding.** Pick a completed turn range, and the agent first updates the memory document, then calls `compact_range` to fold that range through DSH's official compaction engine. Earlier compaction checkpoints before the selected start are absorbed into the same fold instead of accumulating.
3. **历史恢复 — history restore.** Browse the complete raw session log, including history already shadowed by folding. Select pure-text user messages and assistant replies, then queue them as reference context for the next step. Tool calls, tool results, reasoning, system prompts, compaction checkpoints, and other plugin injections are never restored.

## Install

Requires DSH 0.4.x (`engines.dsh`: `^0.4.0-rc.1`).

- **DSH Desktop:** open **插件 → 添加插件** (**Plugins → Add plugin**), enter `dsh-fold-memory`, install, and enable it.
- **CLI:** install it into the profile you use:

  ```sh
  dsh plugin --profile <profile> add dsh-fold-memory
  ```

After enabling, click **记忆** in the composer tool row.

## Usage

### 记忆文档

- The document is stored at `$DSH_HOME/storages/dsh-fold-memory/<sessionId>.md`, outside the session log.
- The document is capped at 20,000 characters. `memory_write` has `replace` and `append` modes.
- After any compaction, one injection carries up to 12,000 characters of the document and points the agent at `memory_read` for the full text.
- The document is additional context. It does not replace the official compaction checkpoint.

### 范围折叠

- Select a start and end turn from completed turns. The current open turn and the system-prompt node are not foldable.
- The agent is instructed to read the memory document, write anything worth keeping, and then call `compact_range`.
- `compact_range` only accepts a balanced span with complete tool-call pairs. If there are older compaction checkpoints before the start, the replaced span is widened to the earliest one automatically.
- Compaction is durable and cannot be undone. It invalidates the provider prefix cache from the first shadowed token, so pick the earliest useful range to keep the retained tail hot.
- A fold request costs one model turn, and the target session must be open in a live agent.

### 历史恢复

- The picker reads the full raw session log, including completed turns whose surface events were folded away.
- Only user messages with source kind `user` and assistant messages containing text but no tool-call blocks are listed. An assistant message that issued any tool call is omitted entirely, including its narration.
- Search is literal and case-insensitive. Results are paginated and include the open turn's already-logged messages.
- Restoring calls `agent.inject()` with a plugin-authored notice. It does not wake an idle agent; the restored background enters with the next human message or the running session's next step boundary.
- Limits: at most 30 messages and 40,000 characters per restore, with each message clipped at 12,000 characters and marked when truncated. A selection over the total budget is refused so you can choose fewer messages.
- Restoring history neither rewinds nor un-folds the session. It adds a new context row and costs its characters as tokens.

## Data and permissions

- Reads the current session log and writes local Markdown documents under `$DSH_HOME/storages/dsh-fold-memory/`.
- Serves local DSH web routes under `/api/fold-memory`.
- The plugin does not call external services and needs no API key or configuration.
- Memory documents and restored history become part of the model context, so your configured model provider processes their contents.
- Uninstalling the plugin leaves the memory documents on disk; the session log remains readable without the plugin.

## Limits

- A compaction checkpoint still contains the official engine's recent-messages tail. The memory document is injected in addition to that checkpoint, so the resulting context is not limited to the document's size.
- The panel UI and model instructions are currently in Chinese.
- History restore adds its selected text as new context; it is not a rollback or a rewrite of the durable session log.

## Project layout

| Path | Role |
|---|---|
| `index.js` | Host plugin: tools, routes, system-prompt guidance, post-compaction injection, mount stamp |
| `client.js` | Browser module for the **记忆** panel |
| `lib/doc-store.mjs` | Atomic per-session Markdown store |
| `lib/history.mjs` | Raw-log extraction, search, pagination, selection, and bounds |
| `lib/ranges.mjs` | Turn↔surface math and compaction-checkpoint merging |
| `lib/guidance.mjs` | Model-facing copy and request instructions |
| `locale/en.json`, `locale/zh.json` | Plugin-manager title and description |
| `test/*.test.mjs` | Node test coverage for the pure modules |

## Development

The package is plain ESM with no build step and no dependencies. From a source checkout:

```sh
npm test
```

## License

[MIT](LICENSE) © 2026 Irene1328

## 中文说明

`dsh-fold-memory` 给 DSH 增加一个“记忆”面板：

- **记忆文档**：每个会话一份长期记忆，用 `memory_read` / `memory_write` 读写；历史压缩后自动注入下一步请求。
- **范围折叠**：选择已结束的轮次，AI 会先整理记忆，再通过 DSH 官方压缩通道折叠；起点前的旧检查点会自动合并，避免越积越多。
- **历史恢复**：从完整原始日志里挑选纯文本对话，恢复为参考上下文；不会展开已折叠的历史，也不会回退会话。

安装：桌面版在 **插件 → 添加插件** 输入 `dsh-fold-memory`；命令行使用 `dsh plugin --profile <你的profile> add dsh-fold-memory`。

记忆文档保存在 `$DSH_HOME/storages/dsh-fold-memory/`。插件本身不调用外部服务；记忆文档和恢复的历史会进入模型上下文，因此会由你配置的模型提供方处理。
