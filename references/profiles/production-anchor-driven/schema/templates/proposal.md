## Anchor Source Preconditions

<!-- 确认 `openspec/orchestrate/reports/alignment-final-report.md` 为 complete，并列出当前 change 使用的 change slug、canonical anchor file、capability anchor files。若有 blocker，停止而不是填写后续章节。 -->

## Why

<!-- 说明此 production change 的动机：它解决或解锁了哪个产品、架构、production-readiness 或 verification 缺口？引用 exact Source Anchor IDs，例如 SA-001。 -->

## Change Plan Boundary

<!-- 从 `openspec/orchestrate/change-plan.md` 摘要当前 change 的 closed-loop outcome、in scope、out of scope、vertical slice、dependencies、archive readiness。不得扩展计划外范围。 -->

## What Changes

<!-- 描述此 change 修改的 source-backed 产品行为、生产代码、data/API contracts、routes、objects、jobs、events、auth/security rules、storage、billing/entitlement rules、observability、deployment 与 verification surfaces。引用 exact SA-### IDs，不使用 ranges。 -->

## Capabilities

### New Capabilities
<!-- 描述新增 capabilities。将 <name> 替换为 kebab-case identifier；每个 capability 会创建 specs/<name>/spec.md。 -->
- `<name>`: <概述该 capability 覆盖的范围；Source Anchors: SA-...>

### Modified Capabilities
<!-- 描述 REQUIREMENTS 发生变化的 existing capabilities。使用 openspec/specs/ 中已有 spec 名称；没有 requirement 变化时留空。 -->
- `<existing-name>`: <说明变化的 requirement；Source Anchors: SA-...>

## Source Anchor Coverage Register

<!-- 每个 canonical anchor row 一行。Source Anchor ID 必须按 canonical anchor table 顺序分配，且每行只能一个 SA ID。Downstream Coverage 先写 proposal/spec/design/tasks/proof expected coverage，后续 artifacts 必须引用这些 IDs。current-change 与 direct capability-boundary anchor 不得留下 orphan downstream coverage。 -->

| Source Anchor ID | Source Document | Anchor | Lines | Coverage Status | Capabilities | Roles | Source Phrase | Propose Use | Downstream Coverage |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `SA-001` | <!-- exact source path --> | <!-- canonical anchor title --> | <!-- Lx-Ly --> | <!-- current-change / preserve-existing / explicit-non-goal / ... --> | <!-- planned capabilities or change-level-context --> | <!-- primary / verification / dependency / ... --> | <!-- concise source phrase --> | <!-- canonical propose use --> | <!-- proposal/spec/design/tasks coverage expectation --> |

## Production Source Coverage

<!-- 列出此 change 必须保持一致的 exact source files、anchor titles、line ranges 与 exact SA IDs。不要新增宽泛整篇文档读取义务。 -->

## Source Window Read Set

<!-- 对每个 current-change 与 direct capability-boundary anchor，列出已定点重读的 original source window。boundary/reference anchor 只在需要精确边界时列入。不要用整篇文档代替 line ranges。 -->

| Source Anchor ID | Source Window | Re-read Purpose | Interpretation Result |
| --- | --- | --- | --- |
| `SA-001` | <!-- exact source path Lx-Ly --> | <!-- scope / identifier / failure path / verification / boundary --> | <!-- confirmed / refined / blocker；说明是否改变 proposal interpretation --> |

## Non-Goals

<!-- 明确排除 source-backed later-change boundaries、global forbidden drift 与 out-of-scope work；适用时引用 SA IDs。 -->

## Impact

<!-- 说明受影响的 apps、packages、database migrations、APIs、workers、queues、SSE/outbox events、frontend routes、components、assets、auth/security/privacy boundaries、observability、deployment、verification scripts 与 dependencies。 -->

## Rollout / Readiness

<!-- 说明 migration ordering、environment/config needs、backfill、compatibility、staging/production smoke、operational runbook、monitoring/audit readiness；不适用时写“无”。 -->

## Proposal Alignment Gate

- Phase 3 final decision: <!-- complete / blocker -->
- Change slug: <!-- exact slug -->
- Canonical anchor file consumed: <!-- path -->
- Capability anchor files consumed: <!-- paths -->
- Source Anchor IDs assigned: <!-- SA-001, SA-002, ...；逐个枚举，不使用 ranges -->
- Current-change anchors covered by proposal: <!-- SA-... -->
- Preserve / dependency / non-goal anchors captured: <!-- SA-... -->
- Source windows re-read for implementation-candidate anchors: <!-- SA-001 -> path Lx-Ly, SA-002 -> path Lx-Ly；无遗漏或列 blocker -->
- Orphan implementation-candidate anchors: <!-- none / 具体 SA blocker -->
- Capability increments covered or gap-classified: <!-- 说明 -->
- Blockers: <!-- 无 / 具体 blocker -->
