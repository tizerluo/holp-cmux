# holp-cmux PR SPEC 索引

本仓承接核心仓 [holp](https://github.com/tizerluo/holp) 的 Harness Workspace UI 链(原 holp 仓 issue #66 → #103)。这些 spec 从核心仓原样迁入,历史编号指向核心仓的 issue/PR;spec 文内出现的 `daemon/`、`docs/positioning.md`、`scripts/smoke/` 等仓内相对路径同样指核心仓文件——历史原样保留,不做改写。拆仓后的新工作在本仓开新编号。

协议/adapter/runtime-surface 链的 spec(PR1-PR17、issue-11/45/47-52/54/63/65)仍在核心仓 `docs/pr-specs/`。

## UX 设计源

- [Issue #66 - HOLP Harness Workspace for cmux UX Design Note](./issue-66-holp-harness-workspace-for-cmux.md):Focus Shell、Overview/Inspect(agent)、cmux Team Layout、role skins、双语和非抢焦点原则。non-normative。

## Usable UI before learned data(#69 拆分)

- [Issue #69 - Usable UI Before Real-Usage Data Sufficiency](./issue-69-holp-harness-workspace-usable-ui-before-data.md):阶段入口;可用 UI 是 #41 real-usage 数据的前置
- [Issue #70 - Architecture Baseline](./issue-70-harness-workspace-architecture-spec.md)
- [Issue #71 - Sidecar State And Render Model](./issue-71-sidecar-state-render-model.md)
- [Issue #72 - Focus Shell And Sidecar TUI](./issue-72-focus-shell-sidecar-tui.md)
- [Issue #73 - Inspect(agent), Evidence, And Failure UX](./issue-73-inspect-evidence-failure-ux.md)
- [Issue #74 - cmux Team Layout Integration](./issue-74-cmux-team-layout-integration.md)
- [Issue #75 - Replay, Session Continuity, Operator Affordances](./issue-75-replay-session-continuity-operator-affordances.md)
- [Issue #76 - User Validation Gate](./issue-76-user-validation-gate.md):真实使用验收 gate,记录在 [harness-workspace-user-validation.md](../harness-workspace-user-validation.md)

## True interactive Harness Workspace TUI

- [Issue #87 - Broker + TUI Shell Foundation](./issue-87-harness-workspace-broker-tui-shell.md)
- [Issue #89 - TUI cmux Real Pane Integration](./issue-89-harness-workspace-tui-cmux-integration.md)
- [Issue #91 - TUI Visual Polish And Human Validation Gate](./issue-91-harness-workspace-tui-human-validation.md)
- [Issue #97 - Real Agent-Interactive Entry](./issue-97-real-agent-interactive-harness-workspace-entry.md)
- [Issue #99 - `holp` Native-Style Same-Pane CLI Entry](./issue-99-holp-native-same-pane-cli-entry.md)
- [Issue #101 - Focus And Worker Refresh](./issue-101-holp-focus-and-worker-refresh.md)
- [Issue #103 - Harness Workspace Continuity Affordance Completion](./issue-103-harness-workspace-continuity-affordances.md):#99/#102 后的 continuity/operator 补修:attach command 派生、rerun goal 暴露、continue unsupported 收窄为 action-level limitation;不改 daemon/core/protocol,不声明 `cmux-ready`、#41 sufficiency、#36 readiness。(原 holp 仓 PR #104 移植,在本仓重新过 review/验收)

## 拆分原则

每个 PR 保留独立 review / 验收边界。不声明 `cmux-ready`、#41 sufficiency、#36 readiness——gate 定义在核心仓,本仓只提供真实使用验收证据。
