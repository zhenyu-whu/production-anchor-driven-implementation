# openspec-propose artifact 运行约束

当执行或触发 `openspec-propose` 技能创建 OpenSpec change 时，必须遵守以下约束。

本文档面向当前默认 schema `production-anchor-driven`。历史 change 如果在 `.openspec.yaml` 中显式声明旧 schema `production-spec-driven`，可继续按该 change 自身 schema instructions 读取旧 artifacts；但新 change 不再生成 `source-truth.md` 或独立 `acceptance.md`。

## Artifact 中文约束

1. 创建或修改 OpenSpec artifacts 时，必须面向中文 reviewer；适用范围包括 `openspec/changes/**`、`openspec/specs/**` 以及由 schema template 生成的 artifact 内容。
2. 固定模板结构可以保持英文或原文，不需要也不应该强行翻译。这包括 artifact instruction / template 要求的固定标题、表头、字段名、trace block 字段名、规范关键字、ID、路径、代码/API/DB/package 标识、命令、文件名、模块名、函数名、类型名、枚举值，以及需要精确引用的源文档原文术语。
3. 上一条只豁免“固定字段或标识本身”，不豁免 agent 填写的解释性内容。凡是 agent 自己写入的句子、短语说明、表格单元格说明、trace block 字段值、proof、preserve、risk、verification、acceptance、design rationale、task description、Requirement 正文、Scenario 的 WHEN/THEN 条件与结果正文，都必须使用简体中文。
4. 技术英文术语可以作为标识或名词短语保留，但承载语义的句子必须中文化。允许写 `fixture loader`、`GET /api/health`、`pnpm -w check` 这类标识；不允许写 `Runtime checks prove default wiring` 这类英文解释句，应改为“运行时检查证明默认 wiring 可用”。
5. 表格判定规则：表头可以按 template 保持英文；表格中由 agent 填写的每个说明类单元格都按正文处理，必须中文。只有单元格内容完全由 ID、路径、代码标识、任务编号、capability 名称或源文档精确术语组成时，才可以保持英文或原文。
6. `tasks.md` 的 `Source Anchors:`、`Spec:`、`Design:`、`Acceptance:`、`Source:`、`Preserve:`、`Proof:`、`Mock Policy:` 字段名可以保持英文；字段值必须中文，除非字段值只是 ID、路径、代码标识、命令或精确 requirement/scenario 名称。checkbox 后的任务标题属于 task description，必须中文。
7. specs artifact 中 OpenSpec 固定关键词和 heading 可保持 template 要求；Requirement 正文、Scenario 的 WHEN/THEN 条件与结果说明必须中文。Requirement / Scenario 名称若由 agent 新拟定，优先中文；只有需要精确引用已有英文规范名或源文档原文术语时才保留英文。
8. proposal / design / tasks artifact 的固定章节标题可保持 template 形式；Why、What、Impact、Design decisions、Risks、Open Questions、Alignment Gate、AC 说明、Proof、Mock Policy 等解释性正文必须中文。
9. 语言自查最低标准：把反引号中的代码/路径/命令/ID 暂时忽略后，每个由 agent 填写的自然语言句子仍应主要是简体中文；若剩余内容是一句英文或英文主导的说明，即判定为不合格。
10. 每生成或修订一个 artifact 后，写入它的 agent 必须做语言自查。OpenSpec 结构校验或 schema validate 通过，不等同于语言门禁通过。
11. 若 artifact instruction 或 template 要求保留英文结构标题，不得为满足中文约束改写这些固定标题；正文用中文填充即可。

## 无显式 Change 名时的自动推断

当用户触发 `openspec-propose` 但没有提供明确 change 名、也没有提供足够明确的 change 描述时，不得立即询问用户“要做什么 change”。必须先根据已完成/已存在 change 和 `openspec/orchestrate/change-plan.md` 自动推断下一个应处理的 planned change。

推断流程：

1. 读取 `openspec/orchestrate/change-plan.md`，按 `## Change Roadmap` 下的 `### \`<change-slug>\`` heading 顺序提取 planned changes。推断出的 change 名必须使用 change plan 中的 exact slug，不得自行改名。
2. 读取 `openspec/orchestrate/change-capability-anchors/index.md`，确认每个候选 planned change 有 canonical anchor file 和 capability anchor files。
3. 运行 `openspec list --json`，并检查 `openspec/changes/` 与 `openspec/changes/archive/` 中现有 change 目录。历史归档目录可能带日期前缀；推断时应读取 `.openspec.yaml` 或结合目录名去除日期前缀后匹配 planned change slug。
4. 将 planned changes 分类：
   - `completed`: 已归档，或有明确证据显示该 planned change 已完成并不再需要 propose。
   - `active-incomplete`: `openspec/changes/<change-slug>/` 存在但 apply-ready artifacts 尚未完成，或 tasks/implementation 尚未完成。
   - `active-apply-ready`: `openspec/changes/<change-slug>/` 存在且 proposal/specs/design/tasks 已生成，但仍未归档。
   - `not-started`: 未归档且没有 active change 目录。
5. 如果 roadmap 顺序中最早的未完成 planned change 是 `active-incomplete`，继续该 change 的 artifact 生成，不创建重复目录。
6. 如果最早的未完成 planned change 是 `active-apply-ready`，不得自动跳到后续 change；报告该 change 已 propose 完成、下一步应 apply 或 archive。只有用户明确要求并行规划后续 change 时，才允许继续推断下一个 `not-started` change。
7. 如果最早的未完成 planned change 是 `not-started`，自动选择它作为本次 propose 目标，并继续执行 `openspec new change "<change-slug>"`。
8. 如果无法可靠判断 completed / active 状态，或多个候选同等合理，才向用户提出一个简短澄清问题，并列出候选 change slug 与阻塞原因。

推断门禁：

- 自动推断只能选择 change plan 中已存在的 planned change。
- 自动推断不得跳过尚未完成的 dependency。若候选 change 的 `Dependencies:` 指向的 planned change 未完成或未归档，必须选择依赖链上最早未完成的 change，或报告 blocker。
- 如果 `alignment-final-report.md` 不是 `Decision: complete`，不得自动 propose，必须报告需要先完成 source-aligned change plan coverage。
- 如果候选 change 缺少 `openspec/orchestrate/change-capability-anchors/<change-slug>/<change-slug>.md`，不得自动 propose，必须报告 Phase 2 anchor 缺失。

## Production Anchor Driven 入口

1. 严格执行 `openspec-propose` 技能原有流程，但在创建 change 前必须先完成 change 目标解析：若用户未提供明确目标，按“无显式 Change 名时的自动推断”选择目标；若用户提供的目标不在 change plan 中，按 Source Anchor 输入契约报告需要先更新 change plan，而不是自行扩展 scope。
2. 创建或继续目标 change 后，运行 `openspec status --change "<name>" --json`、按 artifact dependency graph 读取依赖、对每个 ready artifact 运行 `openspec instructions <artifact-id> --change "<name>" --json`。
3. 当前默认 schema 应为 `production-anchor-driven`。该 schema 的 artifact 顺序为：
   - `proposal.md`
   - `specs/**/*.md`
   - `design.md`
   - `tasks.md`
4. `applyRequires` 只应包含 `tasks`。如果新 change 的 status 仍要求 `source-truth` 或 `acceptance`，说明 schema 未切换成功，必须先修复 schema/config，而不是继续生成旧 artifacts。
5. `context` 与 `rules` 是 agent 必须遵守的约束，不得复制进 artifact 正文。

## Source Anchor 输入契约

1. 不创建任何前置 source artifact。`proposal.md` 是第一个标准 artifact，并且必须直接消费已完成的 `openspec/orchestrate/` 产物。
2. 生成 proposal 前必须读取并检查：
   - `openspec/orchestrate/reports/alignment-final-report.md`
   - `openspec/orchestrate/reviews/coverage-review.md`
   - `openspec/orchestrate/change-plan.md`
   - `openspec/orchestrate/change-capability-anchors/index.md`
   - 当前 change 的 `openspec/orchestrate/change-capability-anchors/<change-slug>/<change-slug>.md`
   - 当前 change 的 `openspec/orchestrate/change-capability-anchors/<change-slug>/capability-anchors/*.md`
3. Phase 3 final decision 必须是 `complete`。否则不得开始 proposal。
4. 当前 change 必须存在于 change plan 和 anchor index。若用户请求不是 plan 中的 change，必须报告需要先重新运行 source-aligned change-plan coverage，而不是在 proposal 中扩展范围。
5. canonical per-change anchor file 是当前 change 的 source truth。proposal 必须为每个 canonical anchor row 分配稳定 `SA-###`，形成 `Source Anchor Coverage Register`。
6. proposal 生成时必须对每个 implementation-candidate anchor 定点重读原始 `Source Document` + `Lines`。Implementation-candidate 指 `Coverage Status` 为 `current-change` 或 `capability-boundary`，或 canonical row 的 `Roles` 标记为 direct capability-boundary work。这不是重新做全量 source extraction，而是确认原文语义、标识符、失败路径、边界和验证义务。
7. proposal 必须记录 `Source Window Read Set`，列出被重读的 `SA-###`、source path、line range、重读目的和 interpretation result。
8. downstream artifacts 只能通过 proposal register 中的 exact `SA-###`、source document 和 line range 定点读取原始 docs。不得重新做全量 source extraction。

## Proposal 门禁

1. proposal 必须包含 `Source Anchor Coverage Register`，且每个 canonical anchor row 正好对应一个 `SA-###`。
2. proposal 必须保留 canonical row 的 `Source Document`、`Anchor`、`Lines`、`Coverage Status`、`Capabilities`、`Roles`、`Source Phrase` 和 `Propose Use`。
3. proposal 必须将 current-change、capability-boundary、preserve-existing、explicit-non-goal、later-change、reference-only、superseded、prototype-only-not-production 等不同 anchor 状态分别处理，不能把边界或 reference-only anchor 误转成实现 scope。
4. proposal 的 `Capabilities` 必须匹配 change plan 中的 planned capability increments；除非 canonical anchor file 明确记录非阻塞 gap 或 blocker。
5. 每个 implementation-candidate anchor 必须有 downstream coverage expectation，至少说明它将落到哪些 specs、design section、AC/tasks/proof。不能留下 orphan implementation-candidate `SA-###`。
6. proposal alignment gate 必须声明 Phase 3 complete、change slug、canonical anchor file、capability anchor files、Source Anchor IDs、current-change anchors、preserve/non-goal anchors、source windows re-read、orphan implementation-candidate anchors、capability increment coverage 和 blockers。

## Specs / Design 门禁

1. specs 必须从 proposal register 和 per-change capability anchor file 生成；每个 requirement/scenario 必须列出 exact `SA-###` 和 concrete `Source Trace`。
2. specs 不得使用 `SA-001-SA-010`、`SA-001..SA-010`、`SA-001 through SA-010` 等范围。
3. specs 的 Requirement / Scenario 名称若非源文档固定术语，优先使用中文。
4. specs 生成前必须建立 capability-to-anchor map。每个 proposal implementation-candidate `SA-###` 必须落到某个 capability 的 requirement/scenario，或在 proposal 支持的状态下明确作为 preserve/deferred/non-goal guard；否则视为 artifact blocker。
5. 每个 spec 的 Production Alignment Gate 必须列出 `Orphan implementation-candidate Source Anchors: none`，或列出 blocker。
6. design 必须把 proposal/spec 中的 `SA-###` 落到可执行实现义务，包括 module、data/API、auth/security、worker/realtime、frontend/UX、ops/deployment 和 verification。
7. design 生成前必须建立 design source-anchor matrix。每个 implementation-candidate `SA-###` 和每个 in-scope spec scenario 必须映射到至少一个 design obligation。
8. 如果 source anchor 只定义行为、不定义实现形态，design 可以选择最小 source-compatible 技术形态，但必须标注为 source-backed implementation decision，记录 source gap、选择的最小技术形态、对应 `SA-###`、以及拒绝的 scope-expanding alternatives。

## Acceptance-Driven Tasks 门禁

1. 不生成独立 `acceptance.md`。`tasks.md` 是实现计划和验收合同。
2. tasks 必须按 `## AC-### <name>` 分组。每个 AC section 必须有 `Acceptance:`、`Source Anchors:`、`Spec:`、`Design:`、`Primary Proof:`、`Required Evidence:`、`Mock Policy:`。
3. AC heading 的 `<name>` 和 checkbox task description 必须使用中文，除非它们完全是固定 ID、路径、命令或源文档精确术语。
4. 每个 checkbox task 必须包含 `Source Anchors:`、`Spec:`、`Design:`、`Acceptance:`、`Source:`、`Preserve:`、`Proof:`、`Mock Policy:` trace 字段。
5. `tasks.md` 必须包含 `## Acceptance-Driven Coverage`，并按顺序包含三张非 checkbox 表：
   - `### Source Anchor Coverage`
   - `### Requirement / Scenario Coverage`
   - `### Design Obligation Coverage`
6. 每个 current-change source anchor 必须有 implementation task 和 verification/acceptance proof，除非该 anchor 明确是 deferred/non-goal/reference-only 并只作为 guard。
7. `Source Anchor Coverage` 每行只能包含一个 `SA-###`，不得使用 aggregate row、range 或多 ID 单元格。
8. 三张 coverage 表中的每个 `Implementation Task IDs` 和 `Verification Task IDs` 必须解析到实际 checkbox task ID。只引用 AC heading 不足以作为 executable proof；需要显式 final verification / acceptance checkbox。
9. 每个 AC section 必须至少有一个 final verification / acceptance checkbox，并在 `Primary Proof`、`Required Evidence` 和相关 coverage rows 中被引用。
10. tasks 必须定义每个 AC 的 evidence ledger expectation，包括 commands、browser/rendered artifacts、API/DB/job/storage/log/audit facts、default-production-path proof。
11. Proof 必须达到验收强度：用户可见行为需要 browser/rendered evidence；后端/data/worker/storage/security 行为需要 API、DB、job、asset、log、audit 或 authorization facts；默认生产路径不能只用 mock 或 isolated unit test 证明。

## Artifact 生成自查

每个 artifact 写入后，必须执行对应的结构自查，而不是只依赖 OpenSpec CLI 格式校验：

1. 全部 artifacts：按“Artifact 中文约束”做语言自查；忽略反引号中的标识后，不得存在英文主导的解释性句子；checkbox task description 必须中文。
2. `proposal.md`：canonical anchor row 数量 = proposal register row 数量；implementation-candidate anchors 均已出现在 `Source Window Read Set`；无 orphan implementation-candidate `SA-###`；无 SA ranges。
3. specs：proposal implementation-candidate `SA-###` 均映射到 requirement/scenario 或被 source-backed guard 分类；每个 scenario 有 exact `Source Anchors` 和 concrete `Source Trace`；无 orphan implementation-candidate `SA-###`；无 SA ranges。
4. `design.md`：每个 in-scope scenario 和 implementation-candidate `SA-###` 有 design obligation；source-backed implementation decisions 记录 source gap、最小技术形态和 rejected expansion；无需要 implementer 猜测的行为。
5. `tasks.md`：三张 coverage 表完整；`Source Anchor Coverage` 单行单 SA；所有 task ID 引用都能解析到 checkbox；每个 AC 有 final verification checkbox；每个 AC 有 evidence ledger expectation；无 SA ranges、无 aggregate row、无 orphan current-change anchor。

## Legacy Schema 兼容

1. 如果打开的是历史 change，且 `openspec status --change "<name>" --json` 返回 `schemaName: production-spec-driven`，可继续按该 schema 的 artifacts 和 instructions 处理。
2. 不得把旧 schema 的 `source-truth.md` 或 `acceptance.md` 要求带入 `production-anchor-driven` 新 change。
