# Agent Note: Web 审批应答的失败关闭期限

Status: implemented

[English](2026-08-14-approval-answer-deadline-fail-closed.md) | 中文

## Problem

Web 会话中发起的沙箱升级审批会变成一个可应答的 `approval/requested` mux 帧，而网关的 `approval/request` 应答者对 client 的 respond 等待没有任何上限。这段等待只有三个出口：client 通过 `POST /api/respond` 应答、ask 的中断信号撤回问题、或网关被销毁。`ApprovalService` 的失败关闭兜底只覆盖完全没有组合应答者的情形；网关永远注册着应答者，因此一旦它认领了请求，就没有任何其他机制能结束这段等待。

requested 帧以 fire-and-forget 方式推入每个打开的 mux 队列。当它在传输中丢失、或 client 从未渲染它时，除非 client 恰好重新打开 mux，否则没有任何机制重新投递；工具调用会无限期停摆，`approval/asked` 审计半对也永远等不到它的 `approval/decided` 配对。在一个真实会话中观察到：同一会话、同一策略下，部分 ask 在一分钟内被应答，另一些却挂到被取消为止——其中一次挂了 44 分钟且全程没有可见弹窗——指向投递竞态而非配置问题。

## Decision

`createApiProxy` 为每个发布的审批问题架设一个期限，通过 `@deepseek-ai/dsh-timeout` 的 `deadline()` 把 ask 的中断信号与配置的应答超时熔合在一起（中断原因码 `APPROVAL_ANSWER_TIMEOUT`）。当期限先抵达时，网关把 pending 条目以 `unavailable` 失败关闭，广播 `approval/resolved`，`ApprovalService.request` 随之补上配对的 `approval/decided` 审计事件，审计对因此总是完整。ask 自身信号的中断仍以 `cancelled` 落定：落定路径读取熔合信号的中断原因来区分两者。任何一次落定都会清除计时器，因此及时应答的问题不会留下未处理的句柄。

该超时是网关插件的 `approvalRequestTimeoutMs` Config 字段：默认 300000 毫秒，加载时校验为正数且不超过可调度的最大计时器延迟（`MAX_TIMER_DELAY_MS`），并经 `ApiProxyDefaults` 传递给直接调用 `createApiProxy` 的使用方。期限自发布时刻起算；刷新恢复保持完整，因为窗口内打开 mux 的 client 仍会收到重放的 requested 帧，并经不变的 respond 路径应答。[Web 权限与审批决策](../feature/2026-07-23-web-permission-and-approval.md)拥有本期限所约束的注册表。

## Alternatives considered

**请求时没有已连接 client 就立即失败。** 不予采纳：这会破坏刷新恢复——pending 条目必须在断连后存活、由后连接的 client 应答重放帧，这正是该机制存在的目的；[Web 权限与审批决策](../feature/2026-07-23-web-permission-and-approval.md)否决订阅者门控应答者的理由同样适用。期限在不让重载窗口内的 ask 落空的前提下，约束了无 client 的情形。

**在 `ApprovalService.decide` 内加服务级期限。** 本次变更不予采纳：seam 是通道中立的，而合理的应答时延是通道相关的——ACP 机器策略应答者瞬间应答，Web 应答者要等人。期限属于拥有这段等待的应答者。为未来应答者保留服务级兜底仍然开放。

**对 requested 帧做确认或重投。** 暂缓：client 侧根因（帧在传输中丢失还是从未被渲染）尚未最终定论，确认协议是更大的协议变更。期限使 host 在任一成因下都安全，并能与后续的投递修复共存。

**以零作为「永久等待」的显式开关。** 不予采纳：无界等待正是要修复的失效模式，且 `coldBlankProbeMaxBytes` 的「零即禁用」先例不适用于安全边界。schema 采用 `streamIdleTimeoutMs` 的模式——正数、以 `MAX_TIMER_DELAY_MS` 为上限——需要更长窗口的部署显式配置。

## Consequences

丢失或从未渲染的审批帧，如今让工具调用付出一次有界等待（默认五分钟）而不是让轮次无限期停摆；ask 以 `unavailable` 落定——这正是模型运行时上下文快照已宣告的失败关闭结果，因此模型可以重试或另择路径，审计对也保持完整。把弹窗放置超过窗口未应答的人，会得到一次失败关闭的落定而非一个陈旧的活问题；窗口内的应答与窗口内的刷新恢复不受影响。部署旋钮：`dsh-host-apiproxy` 插件条目上的 `approvalRequestTimeoutMs`。覆盖率：审批注册表测试套件固定了期限失败关闭落定（结果、广播、审计对、迟到应答被拒、不再重放）、及时应答清除计时器、期限前中断以 `cancelled` 落定、窗口内迟到订阅者的刷新恢复，以及 Config schema 边界。
