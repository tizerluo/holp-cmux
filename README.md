# holp-cmux — HOLP Harness Workspace for cmux

**HOLP 的参考 consumer 产品仓**:在 cmux 中提供可用的 multi-agent 编排工作台——broker、Go Sidecar TUI、cmux bridge 和 `holp` 命令行入口。

协议、参考 daemon、adapters 在核心仓 [holp](https://github.com/tizerluo/holp)。本仓只通过 HOLP public wire(spawn daemon 子进程 + stdio JSON-RPC)与核心仓通信,不 import 核心仓任何代码(唯一例外:`consumers/cli/wire.ts` 是从核心仓复制的自包含 stdio client)。

## 依赖核心仓

broker 启动 daemon 的入口按以下顺序解析:

1. 环境变量 `HOLP_DAEMON_ENTRY`(指向 `daemon/runtime/server.ts` 的绝对路径)
2. 默认:同级目录 clone `../holp/daemon/runtime/server.ts`

两者都找不到时 fail-closed 报错。快速开始:

```bash
cd <你的工作目录>
git clone https://github.com/tizerluo/holp.git
git clone https://github.com/tizerluo/holp-cmux.git
cd holp-cmux && npm install
```

## 快速体验

```bash
./bin/holp workers                    # 列出可用 worker
./bin/holp codex "让 worker 检查当前仓库的测试风险"   # cmux 内:单 pane,左 Codex Controller,右 Sidecar TUI
npm run harness:workspace -- --no-ansi   # 离线 fixture demo,不启动 daemon
```

`holp demo` 明确拒绝;用户入口不设置 `HOLP_REGISTRY=fake`,只跑真实 worker(要求 `direct_user_session`、supported、非 fake/stub、ready、`owner_verified`)。

## 仓结构

```
holp-cmux/
  bin/holp                       短命令入口(tsx 启动 holp.ts)
  consumers/harness-workspace/   broker、client、state/render model、Go TUI(tui/)
  consumers/cmux-bridge/         cmux pane/manifest/launcher/team layout
  consumers/cli/wire.ts          自包含 stdio JSON-RPC client(核心仓复制件)
  tests/consumers/               vitest 测试
  docs/pr-specs/                 UI 链 spec(#66 → #103)
  docs/harness-workspace-user-validation.md   真实使用验收 gate 记录
```

## 与核心仓共享的环境变量语义

- `HOLP_REGISTRY`:daemon 侧 registry 选择;本仓用户入口从不设置 `fake`
- `HOLP_REAL_CODEX_SMOKE`:Codex direct readiness opt-in;语义以核心仓为准
- `HOLP_DAEMON_ENTRY`:本仓专用,覆盖 daemon 入口路径

## 边界

- 不改 HOLP 协议/daemon/core;协议变更走核心仓
- 不声明 `cmux-ready`、#41 data sufficiency、#36 learned readiness——这些 gate 的定义在核心仓,真实使用验收记录在本仓 `docs/harness-workspace-user-validation.md`
- Controller Agent CLI 永远是真实 pane,不被嵌入/重绘/伪装
