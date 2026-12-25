# dsh-leader-mode — Leader（只委派）Agent Preset

给 [DSH](https://github.com/deepseek-ai) 新增一个独立的 **Agent Preset**：`leader`（显示名「Leader（只委派）」）。

它基于 DSH 内置的 `standard` 工具集，但去掉所有 shell 与通用文件工具；需要读写文件、执行命令或检索工作区的 leader，必须通过 `subagent` 启动子代理，子代理固定使用 `standard`。

- 包名：`@local/dsh-leader-mode`
- 版本：`0.1.0`
- 类型：profile bundle / patch-only（`index.js` 不注册运行时代码，内容全在 `cordis.patch.yml`）
- 不覆盖 `preset-standard`：新增独立的 `preset-leader` 行，`config.id: leader`、`order: 5`
- **不修改 `standard`，默认 preset 仍是 `standard`**
- 安装后**默认自动启用**（`dsh.bundle.listedByDefault: true`）

## 能力

- 在 DSH 的 `standard` preset 基础上**新增**一个独立的 `leader` preset；不改 `standard` 的工具集、persona 或默认选择。
- 移除 shell 与通用文件工具：`tool-bash`、`tool-pwsh`、`tool-fs`、`tool-fs-search`。
- 移除 `tool-subagent-fork` 与 `workflow`（`workflow-ptc` + `tool-workflow`）：fork 和 workflow 的子代目前继承父 preset，无法为它们单独指定子代理 preset；若保留，子代理会继承 leader 的工具集而失去文件/命令能力。
- 子代理入口只保留 `subagent`（`tool-subagent`），并强制 `agentPreset: standard`；另有 `send_message` / `interrupt_agent` / `list_agents` 管理子代理。
- 含 leader 专用系统提示词：通过 `@deepseek-ai/dsh-persona` 的 `suffix` 注入，`complete: false`，与工具说明、agent instructions、runtime context 等其它系统提示段落合并。
- 实测 leader 可见 **23** 个工具，**没有** `bash`、`pwsh`、`read`、`read_image`、`write`、`edit`、`glob`、`grep`、`apply_patch`、`subagent_fork`、`workflow`。

## 安装

### 方式一：`plugin_manager`（推荐）

```text
plugin_manager action=install_bundle target=<path-to-dsh-leader-mode>
```

`target` 指向本 repo 的本地检出目录即可。

> 运行中的 Web Host 有时会在 apply 阶段报
> `HMR transactions cannot be nested`。此时依赖已经安装，但 bundle 可能尚未写入
> `dsh.profile.bundles`。把 `@local/dsh-leader-mode` 手工加入该数组，让 profile HMR
> 自己重载；没有 HMR 时重启 DSH。

### 方式二：手动编辑 profile

在 profile 的 `package.json`（如 `~/.dsh/profiles/web/package.json`）中登记依赖与 bundle：

```json
{
  "dependencies": {
    "@local/dsh-leader-mode": "link:/path/to/dsh-plugins/dsh-leader-mode"
  },
  "dsh": {
    "profile": {
      "bundles": [
        "@deepseek-ai/dsh-base",
        "@deepseek-ai/dsh-web-app",
        "@local/dsh-leader-mode"
      ]
    }
  }
}
```

保存后由 profile 的 HMR 重载；没有 HMR 时重启 DSH。

### 默认启用

本包的 `package.json` 声明了：

```json
"dsh": {
  "bundle": {
    "patch": "./cordis.patch.yml",
    "listedByDefault": true
  }
}
```

因此安装到 profile 后即**默认启用**，不需要再单独 enable。

### 卸载

```text
plugin_manager action=remove_bundle target=@local/dsh-leader-mode
```

或从 `dsh.profile.bundles` 中移除 `@local/dsh-leader-mode`（依赖可保留），让 HMR 重载。

## 使用

1. 打开 **New Session**，在预设选择器里选「**Leader（只委派）**」。
2. **已有 session 不能中途切换 preset**，会保持创建时的旧 revision；当前 session 也不能切。要试用 leader，请新建 session。
3. 空白 session 在第一条消息发出前可以切 preset；发出第一条消息后请按新 session 处理。
4. 通过 API 创建 session 时传 `agentPreset: leader`，例如：

   ```json
   {
     "method": "session/create",
     "params": {
       "agentPreset": "leader"
     }
   }
   ```

5. leader 需要文件、命令或工作区数据时调用 `subagent`，子代理以 `standard` 运行；leader 用 `send_message` 追加指示、`list_agents` 查看状态。

## 配置与结构

| 文件 | 作用 |
|---|---|
| `package.json` | 包元数据、`dsh.bundle` 声明、`engines.dsh` 要求 |
| `cordis.patch.yml` | 实际内容：插入 `preset-leader`（`config.id: leader`） |
| `index.js` | 空模块；仅说明本包是 patch-only bundle，不注册运行时 API |
| `README.md` | 本文档 |
| `LICENSE` | AGPL-3.0 |

### preset 定义

```yaml
- insert:
    - id: preset-leader
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: leader
        name: Leader（只委派）
        description: 不能读写文件或执行 shell；通过 subagent 交给 standard 子代理。
        order: 5
        plugins:
          - id: persona
            name: '@deepseek-ai/dsh-persona'
            config:
              prefix: You are a coding agent powered by the {{model}} model.
              suffix: >-
                You are the leader for this session. ... # 完整文本见 cordis.patch.yml
              # complete 未设置 → 默认 false：与其它系统提示 section 合并
```

### persona 字段

| 字段 | 默认 | 作用 |
|---|---|---|
| `prefix` | 必填 | 个人 persona 前缀，覆盖部署级 `deployment:persona-prefix` |
| `suffix` | `''` | 个人 persona 后缀；省略/空会遮掉部署级 suffix；与其它系统提示段落**合并** |
| `complete` | `false` | `true` 时只用 `prefix` 作为完整系统提示，忽略 suffix/其它 section（**替换**，不是合并） |
| `includeRuntimeContext` | `true` | `false` 时抑制可选 runtime context |

本插件**没有**用 `complete: true`；leader 使用 `suffix`，因此工具说明、agent instructions、runtime context 仍在，只多出 leader 说明。

> 注意两层「合并」的区别：**同一个 preset 内**，`dsh-persona` 的 prefix/suffix 与其它系统提示 section 合并；但 `standard` 与 `leader` 是**两个 preset**，session 只选一个，不会同时挂载。本插件在 leader preset 里复制了 `standard` 同款 prefix，再加 leader suffix。

### leader 系统提示词（suffix）

```text
You are the leader for this session. You cannot read, write, edit, or search
files, or run commands, directly. When work needs files, shell commands, or
workspace data, delegate it with the subagent tool; your subagents run the
standard preset and have the full toolset. Use send_message and list_agents to
manage and follow up with subagents. Do not claim that you executed code or
edited files yourself; report only what you delegated and what subagents
returned. Break work into clear tasks, give each subagent explicit instructions
and acceptance criteria, and follow up promptly if the watchdog reports a
silent or timed-out child.
```

这只是提示词，不是强制限制；真正的工具裁剪靠 preset 的插件列表。

### 相对 `standard` 去掉的行

| 行 | 去掉原因 |
|---|---|
| `tool-bash` | shell 工具 `bash` |
| `tool-pwsh` | Windows 下的 shell 工具 `pwsh` |
| `tool-fs` | `read` / `read_image` / `write` / `edit`（含可选 `apply_patch`） |
| `tool-fs-search` | `glob` / `grep` |
| `tool-subagent-fork` | fork 后端不支持 `agentPreset`，fork 子代理会继承 leader preset 而失去文件工具 |
| `workflow-ptc` + `tool-workflow` | workflow 的 `agent()` 不能指定 child preset，子代理同样会继承 leader preset |

### 保留的插件行

- `persona`、`agent-instructions`、`time-context`
- `tool-jobs`、`tool-schedule`
- `skill-filesystem` + `tool-skill`
- `command-goal` + `tool-goal`
- `plan-mode`（挂载；`exit_plan_mode` 只在进入 `/plan` 后出现）
- `compaction`（`compaction-basic`、`command-compact`、`tool-result-pruner`）
- `tool-subagent-control`（`send_message`、`interrupt_agent`、`list_agents`）
- `tool-subagent`：

  ```yaml
  config:
    provider: spawn
    toolName: subagent
    modelSelection: true
    modelDiscovery: true
    agentPreset: standard   # 子代理必须用 standard
  ```

- `tool-ask-user`、`tool-todo`、`tool-web`、`present`
- `tool-plugin-manager`（standard 的非文件工具；见下方风险）
- `tool-plugin-market`（与 standard 一样 `disabled: true`）

## 验证方法

1. **preset 注册**：调用 `agentPresets/list`，应能同时看到 `standard`（默认）、`ptc`、`minimal`、`cordis`、`leader`；`leader` 的 `name` 为「Leader（只委派）」，没有 `broken`。
2. **新 session 工具数**：新建一个 `agentPreset: leader` 的 session，读取其 `request/header`，工具 schema 应为 **23** 个：

   ```text
   ask_user_question, create_goal, get_goal, interrupt_agent, job_kill, job_list,
   job_output, list_agents, list_subagent_models, plugin_manager, present,
   schedule_create, schedule_edit, schedule_list, schedule_view, send_message,
   skill, subagent, todo_write, update_goal, web_fetch, web_search,
   working_directory
   ```

   确认其中没有 `bash`、`pwsh`、`read`、`read_image`、`write`、`edit`、`glob`、`grep`、`apply_patch`、`subagent_fork`、`workflow`。

3. **系统提示**：同一 session 的 `system/message` 事件应包含上文的完整 leader 文本；`standard` session 的 `system/message` 不应包含。
4. **子代理 preset**：由 leader 通过 `subagent` 启动的 session，其 header `agentPreset: "standard"`、`origin: "subagent"`、`delegationDepth: 1`；其 `request/header` 应有 **32** 个工具（含 `bash`、`read`、`write`、`edit`、`glob`、`grep`、`subagent_fork`、`workflow` 等完整 standard 工具）。
5. **default 未被改动**：不修改 `agent-preset-registry.default`，新 session 默认仍为 `standard`。

> DSH 把系统提示记在 `system/message` 事件里，`request/header` 记的是工具 schema 与请求 envelope；验证时两者要分别读。

## 限制与风险

- **preset 不是安全沙箱**：它只决定挂载哪些工具插件，不限制插件代码、配置写入或模型提示词。YAML 和插件仍能执行 Host 代码。
- **host-plane 工具仍在**：`working_directory` 是 host-plane（`dsh-base`）工具，不随 preset 移除；它只切当前目录，不读写文件。profile 自己安装的插件如果注册全局工具，leader 也会继承。需要绝对白名单时，用插件里的 `ctx.tools.restrict()` / `tools/pre-execute` 做二次拦截。
- **`plugin_manager` 仍在 leader 里**：它可安装/移除 bundle、改 profile。如果 leader 不应有配置权限，从 `cordis.patch.yml` 删除 `tool-plugin-manager` 行（`tool-plugin-market` 本来就是 disabled）。
- **受控文件读取仍在**：leader 保留 `tool-skill`（只加载已注册 skill 文档，不是任意路径读取）和 `agent-instructions`（加载 AGENTS.md）。若要求 leader 绝对不读取任何文件，删除 `tool-skill` / `skill-filesystem` / `agent-instructions` 行。
- **Agent Teams**：teammate 会继承 Lead 的 preset；如果启用 `dsh-experimental-agent-team-profile`，teammate 也会继承 leader 的工具集（Team 自己还会给每个成员安装九个 Team 工具）。本插件不改变 Team 的 Lead 角色或 Team 工具；Team 的 Lead 与 teammate 工具隔离需要另做方案。
- **watchdog**：只做子代理沉默超时通知，不参与工具拦截；本插件也不依赖 watchdog。两者同时启用没有问题。
- **fork/workflow 被移除**：若以后 DSH 为它们增加 `agentPreset` 能力，可把对应行加回 leader preset。
- **删除/停用 bundle 的风险**：已有 leader session 的日志记录了 `agentPreset=leader`；重启后如果 `leader` 定义缺失，恢复会失败。先处理/归档已有 leader session，再移除或停用 bundle；停用同样会使 preset 定义从组合中消失。只是暂时不用的话，保留 bundle 启用但不新建 leader session 即可。
- **不从 standard 自动继承未来变更**：leader 是 standard 插件列表的副本；DSH 升级后 standard 新增的工具不会自动出现在 leader，需要手动同步（尤其新增的文件/shell 工具时）。
- **不修改 standard**：standard 仍是默认，且工具清单已对照验证未变。

## 兼容性

- `package.json` 声明 `engines.dsh: ">=0.2.2-rc.1"`。
- 已在 DSH `0.2.2-rc.1` 上实测通过（preset 注册、23 个工具、persona 注入、子代理为 standard）。

## License

[AGPL-3.0](./LICENSE) © 2026 Slarper
