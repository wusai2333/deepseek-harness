# Agent Note: Fail-closed deadline for web approval answers

Status: implemented

English | [中文](2026-08-14-approval-answer-deadline-fail-closed.zh.md)

## Problem

A sandbox-escalation approval asked from a web session becomes an answerable `approval/requested` mux frame, and the gateway's `approval/request` answerer waits for the client's respond with no bound. The wait has exactly three exits: the client answers through `POST /api/respond`, the ask's abort signal withdraws the question, or the gateway is disposed. The `ApprovalService` fail-closed default covers only the absence of any composed answerer; the gateway always registers one, so once it claims a request nothing else can end the wait.

The requested frame is pushed fire-and-forget into every open mux queue. When it is lost in transit or never rendered by the client, nothing re-delivers it unless the client happens to reopen the mux, and the tool call parks indefinitely while the `approval/asked` audit half never receives its `approval/decided` pair. Observed in one live session: some asks were answered within a minute while others hung until cancellation — one for 44 minutes with no popup ever visible — in the same session under the same policy, pointing at a delivery race rather than configuration.

## Decision

`createApiProxy` arms one deadline per published approval question, fusing the ask's abort signal with a configured answer timeout through `deadline()` from `@deepseek-ai/dsh-timeout` (abort-reason code `APPROVAL_ANSWER_TIMEOUT`). When the deadline wins the race, the gateway settles the pending entry fail-closed as `unavailable`, broadcasts `approval/resolved`, and `ApprovalService.request` appends the matching `approval/decided` audit event, so the audit pair always completes. An abort of the ask's own signal still settles `cancelled`: the settlement path reads the fused signal's abort reason to distinguish the two. Every settlement clears the timer, so an answered-in-time question leaves no outstanding handle.

The timeout is the gateway plugin's `approvalRequestTimeoutMs` Config field: default 300000 ms, validated at load as positive and no greater than the largest schedulable timer delay (`MAX_TIMER_DELAY_MS`), and plumbed through `ApiProxyDefaults` for direct `createApiProxy` callers. The deadline measures from publication; refresh recovery stays intact because a client that opens the mux within the window still receives the replayed requested frame and answers it through the unchanged respond path. The [web permission and approval decision](../feature/2026-07-23-web-permission-and-approval.md) owns the registry this deadline bounds.

## Alternatives considered

**Fail immediately when no client is connected at request time.** Rejected: it breaks refresh recovery, which exists precisely so a pending entry survives disconnects and a later-connecting client answers the replayed frame — the same reason the [web permission and approval decision](../feature/2026-07-23-web-permission-and-approval.md) rejected a subscriber-gated answerer. The deadline bounds the no-client case without failing asks closed during a reload window.

**A service-level deadline inside `ApprovalService.decide`.** Rejected for this change: the seam is channel-neutral while legitimate answer latencies are channel-specific — the ACP machine-policy answerer answers instantly, the web answerer waits for a human. The deadline belongs to the answerer that owns the wait. A service-level backstop for future answerers remains open.

**Acknowledged or retried delivery of the requested frame.** Deferred: the client-side root cause (frame lost on the wire versus never rendered) is not conclusively identified, and an acknowledgement protocol is a larger wire change. The deadline makes the host safe under either cause and composes with a later delivery fix.

**Zero as a wait-forever opt-in.** Rejected: unbounded waiting is the failure mode under repair, and the `coldBlankProbeMaxBytes` zero-disables precedent does not transfer to a safety bound. The schema follows the `streamIdleTimeoutMs` pattern — positive, capped at `MAX_TIMER_DELAY_MS` — and a deployment needing a longer window configures one explicitly.

## Consequences

A lost or unrendered approval frame costs the tool call a bounded wait (five minutes by default) instead of parking the turn indefinitely; the ask resolves `unavailable`, the fail-closed outcome the model's runtime-context snapshot already advertises, so the model can retry or choose another path and the audit pair is complete. A human who leaves a popup unanswered past the window receives a fail-closed settlement rather than a stale live question; answers inside the window and refresh recovery inside the window are unchanged. Deployment knob: `approvalRequestTimeoutMs` on the `dsh-host-apiproxy` plugin entry. Coverage: the approval registry suite pins the deadline fail-closed settle (outcome, broadcast, audit pair, late-answer rejection, no replay), the in-time answer clearing the timer, abort-before-deadline settling `cancelled`, late-subscriber refresh recovery inside the window, and the Config schema bounds.
