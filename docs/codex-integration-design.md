# Codex Integration Design

> 目標：讓同一個 `pr-review-toolkit` repository 同時支援 Claude Code plugin 與 Codex skills，並以 `.pr-review-cache/pr-#.json` 作為 Claude、Codex、Gemini 與 dev agent 之間唯一的 PR review 狀態 contract。

## 背景與設計目標

目前 workflow 以 Claude Code marketplace plugin 為主：

```text
pr-review-and-document
→ gemini-review-integrator
→ pr-review-resolver
→ repeat review / resolve loop
```

新的實際使用情境是：dev agent 會自行操作 Claude Code 與 Codex 兩個 tool 完成 PR review 與修復，不需要透過 Claude Code 間接呼叫 Codex。因此 Codex 應該有自己的 skills：

```text
codex-review-pass
pr-review-and-document
gemini-review-integrator
pr-review-resolver
codex-fix-worker
```

Codex skills 必須使用現有 cache/comment contract，不建立額外狀態檔，避免 workflow 分裂。

## Single Source of Truth

唯一允許的 PR review 狀態檔是：

```text
.pr-review-cache/pr-#.json
```

這個檔案有兩層 schema，必須明確區分：

- **Cache envelope schema**：`.pr-review-cache/pr-#.json` 外層結構，由 `scripts/cache-*.sh` 擁有，維持 `schema_version: "1.0"`。
- **Comment metadata schema**：`content` 內 `<!-- pr-review-metadata ... -->` 的 JSON，由 skills 擁有，會從 `1.0` 升級到 `1.1`。

目前 cache envelope 結構：

```json
{
  "schema_version": "1.0",
  "pr_number": 123,
  "source_comment_id": 1234567890,
  "cached_at": "2026-04-30T12:00:00Z",
  "pr_state": "OPEN",
  "branch": "feature-branch",
  "base": "main",
  "content": "<!-- pr-review-metadata ... -->\n\n## PR Review\n...",
  "content_hash": "sha256:..."
}
```

`content` 內的 PR review Markdown 與 hidden metadata 才是 review 狀態本體。Codex 不應在 cache envelope 上新增持久欄位，因為 `cache-write-comment.sh` 會重建 envelope，額外欄位可能被覆蓋。

所有 tool 必須透過既有 scripts 操作 contract：

```bash
scripts/get-pr-number.sh
scripts/cache-read-comment.sh
scripts/cache-write-comment.sh --stdin
```

禁止：

- 建立 `.pr-review-cache/pr-#-codex*.json` 或其他 review 狀態檔
- 直接使用 `gh api` 更新 canonical PR review comment
- 建立第二個 PR review comment
- 讓 Codex 自行 commit、push 或 merge

## Write Concurrency

`cache-write-comment.sh --stdin` 支援 `--expected-content-hash` 作為本地 compare-and-swap 保護；`--sync-from-cache` 仍使用 remote `updated_at` freshness check。因此 Claude、Codex、Gemini 對同一個 PR review comment 做 read-modify-write 時，應傳入讀取時看到的 cache `content_hash`。

可接受的寫入保護：

1. **Compare-and-swap（已實作，推薦）**：使用 `cache-write-comment.sh --stdin --expected-content-hash HASH`。寫入前比對現有 cache 的 `content_hash`，不一致時退出 `4`，由 dev agent 重新讀取、merge、retry。
2. **File lock**：在 `.pr-review-cache/pr-#.lock` 使用 `flock` 序列化 read-modify-write 區段。
3. **明確序列化**：dev agent 保證所有 review comment 寫入階段不並行。這只能作為 MVP 約束，不適合長期依賴。

本文後續流程要求所有 read-modify-write producer 優先使用 compare-and-swap。若某個 producer 暫時無法傳入 expected hash，dev agent 必須序列化該 producer 的寫入階段。

Bootstrap 階段也必須序列化。若兩個 tool 同時判斷沒有 comment，可能建立兩個 PR comments；後續 `find-review-comment.sh` 只會選第一個 match。dev agent 必須避免並行 bootstrap；後到者應重新執行 `cache-read-comment.sh`，若 comment 已存在則降級為 append mode。

若 race 已經發生且 PR 上存在多個 `<!-- pr-review-metadata` comments，dev agent 必須執行人工 recovery：只保留 `.pr-review-cache/pr-#.json` 的 `source_comment_id` 指向的 canonical comment，刪除或標記其他重複 comments。長期可考慮讓 `find-review-comment.sh` 在多 match 時直接 fail，而不是 warn 後取第一筆。

## Shared Metadata Schema

新 comment metadata 從單一 `skill` 模型演進為多來源模型，同時保留舊欄位相容性。

```json
{
  "schema_version": "1.1",
  "created_by": "pr-review-and-document",
  "last_writer": "pr-review-and-document",
  "skill": "pr-review-and-document",
  "review_round": 1,
  "created_at": "2026-04-30T12:00:00Z",
  "updated_at": "2026-04-30T12:00:00Z",
  "branch": "feature-branch",
  "base": "main",
  "issues": {
    "critical": { "total": 0, "fixed": 0 },
    "important": { "total": 0, "fixed": 0 },
    "suggestions": { "total": 0, "fixed": 0 }
  },
  "review_sources": {
    "claude": {
      "last_reviewed_head": null,
      "last_reviewed_at": null,
      "agents_run": []
    },
    "gemini": {
      "consumed_comment_ids": [],
      "last_integrated_at": null
    },
    "codex": {
      "last_reviewed_head": "abc123",
      "last_reviewed_at": "2026-04-30T12:00:00Z",
      "agents_run": ["code-reviewer", "code-simplifier", "silent-failure-hunter", "type-design-analyzer", "pr-test-analyzer", "comment-analyzer"],
      "posted_finding_ids": []
    }
  }
}
```

`created_by` 表示第一次建立 canonical review comment 的 producer。`last_writer` 表示最後一次更新 comment 的 skill。`skill` 是 legacy 欄位；bootstrap 時設為 `last_writer`（也就是與 `created_by` 相同），append/upgrade 既有 1.0 comment 時可保留舊值一個過渡 release。新版邏輯應優先讀取 `review_sources`。

`review_round` 是 PR-global review producer 輪次，不是 per-source 輪次。Claude/Codex `pr-review-and-document` 這類會發布 review results 的 producer 在產生含有新增 findings 的 review pass 時應 increment；空 review pass 只更新 source timestamp，不 increment。`codex-review-pass` 只產生 read-only review bundle，不直接 increment。`gemini-review-integrator` 只整合外部 comment，不 increment；`codex-fix-worker` 與 `pr-review-resolver` 只修復或更新狀態，也不 increment。

`Reviewer Sources` 顯示行是由 metadata 派生的 UI 字串，依固定順序 `Claude, Gemini, Codex, Grok` 列出有參與的 source。參與判斷：Claude/Codex/Grok 使用 `last_reviewed_at != null`，Gemini 使用 `last_integrated_at != null` 或 `consumed_comment_ids` 非空。Grok source 的包裝細節見 [`docs/grok-integration-design.md`](grok-integration-design.md)。

### Metadata Migration

每個會寫 metadata 的 skill 在 read 時都要做 upgrade，write 時統一寫 comment metadata schema `1.1`。優先使用 shared helper，避免 Claude/Codex 各自重寫 migration：

```bash
review-metadata-upgrade.sh --stdin --last-writer <skill-name>
```

After modifying the returned JSON, use the paired helper to put it back into the comment without touching issue sections:

```bash
review-metadata-replace.sh --stdin --metadata-file <metadata-json-file>
```

| 1.0 欄位 | 1.1 欄位 | 規則 |
|---|---|---|
| `schema_version` | `schema_version` | comment metadata 升為 `"1.1"`；cache envelope 不變 |
| `skill` | `created_by`, `last_writer`, `skill` | 若 `created_by` 不存在，以舊 `skill` 初始化；`last_writer` 設為目前寫入者；`skill` 保留為 legacy |
| `agents_run` | `review_sources.claude.agents_run` | 搬移到 Claude source；Phase 2 寫入時 top-level 與 nested 同時保留，read 時優先 nested；移除 top-level 必須另開 release 並寫入 release notes |
| `gemini_integrated_ids` | `review_sources.gemini.consumed_comment_ids` | numeric GitHub comment IDs；避免與 Codex finding IDs 混淆 |
| `gemini_integration_date` | `review_sources.gemini.last_integrated_at` | 保留整合時間 |
| 無 | `review_sources.codex.agents_run` | Codex review pass 實際完成的六個 read-only subagents |
| 無 | `review_sources.codex.posted_finding_ids` | Codex 自產 finding IDs |

不支援 downgrade。多來源 metadata 上線後，不應再使用舊版 Claude skills 寫回同一個 PR review comment，否則可能抹掉 `review_sources` 與 `[Codex]` issues。

## codex-review-pass

`codex-review-pass` 是 Codex 的 read-only review producer。它負責像 Claude `review-pr` 一樣同時啟動六個 review subagents，彙整結果，並回傳 normalized review bundle。它不負責建立 comment、更新 `.pr-review-cache`、修改 metadata、commit 或 push。

六個 subagents 固定為：

- `code-reviewer`
- `code-simplifier`
- `silent-failure-hunter`
- `type-design-analyzer`
- `pr-test-analyzer`
- `comment-analyzer`

每個 subagent 只讀 PR diff / working tree / existing review context，回傳 findings。主 `codex-review-pass` 去重、分類 severity、產生 finding IDs，並把結果交給 `pr-review-and-document`。

### Environment Contract

Codex skills 需要知道 toolkit root。建議約定：

```text
PR_REVIEW_TOOLKIT_ROOT=/path/to/pr-review-toolkit/plugins/pr-review-toolkit
```

解析順序：

1. 若環境變數 `PR_REVIEW_TOOLKIT_ROOT` 存在，使用它。指向 packaged plugin root（上例）是支援的 runtime 設定；指向 repo root（`/path/to/pr-review-toolkit`）僅為 source-tree 開發便利，並非支援配置。
2. 若環境變數未設定，從 `$SKILL_PATH` 推導 packaged plugin root。SKILL.md 位於 `<root>/codex/skills/<skill-name>/SKILL.md`，因此 `<root>` 為三層之上的目錄。需以 sentinel 檔案驗證：`<root>/.codex-plugin/plugin.json` 與 `<root>/scripts/cache-write-comment.sh` 必須存在。
3. 若上述兩步皆失敗，停止並要求 dev agent 提供 `PR_REVIEW_TOOLKIT_ROOT`。

無論透過步驟 1 或步驟 2 解析成功，在使用前都應將 root 規範化為絕對路徑（canonicalize）。
`PR_REVIEW_TOOLKIT_ROOT` 一旦設定即視為不可變且為絕對路徑——所有消費者（helpers、workflow 與其他 scripts）可自由 `cd` 而不影響其值。

不要在 Codex skill 中使用 `${CLAUDE_PLUGIN_ROOT}`；那是 Claude Code plugin runtime 的環境變數。

### Review Bundle

`codex-review-pass` 的輸出必須可被 `pr-review-and-document` 直接消費：

```text
Codex review bundle:
- PR number
- Head SHA
- Agents completed
- New findings grouped by critical / important / suggestion
- Strengths
- Type ratings
- Follow-up notes
```

## Codex pr-review-and-document

Codex `pr-review-and-document` 是 comment/cache/documentation owner。它負責呼叫 `codex-review-pass`，接收六 subagent 彙整後的 review bundle，並把結果寫入 canonical PR review comment。

它支援兩種模式。

### Bootstrap Mode

當尚未存在 canonical PR review comment 時，Codex 可以成為第一步：

```bash
PR_NUMBER=$("${PR_REVIEW_TOOLKIT_ROOT}/scripts/get-pr-number.sh")

set +e
REVIEW_CONTENT=$("${PR_REVIEW_TOOLKIT_ROOT}/scripts/cache-read-comment.sh" "$PR_NUMBER")
EXIT_CODE=$?
set -e

case "$EXIT_CODE" in
  0) MODE="append" ;;
  2) MODE="bootstrap" ;;
  *) exit "$EXIT_CODE" ;;
esac
```

Bootstrap comment 必須使用既有 marker：

```markdown
<!-- pr-review-metadata
{
  "schema_version": "1.1",
  "created_by": "pr-review-and-document",
  "last_writer": "pr-review-and-document",
  "skill": "pr-review-and-document",
  "review_round": 1,
  "review_sources": {
    "claude": { "last_reviewed_head": null, "last_reviewed_at": null, "agents_run": [] },
    "gemini": { "consumed_comment_ids": [], "last_integrated_at": null },
    "codex": {
      "last_reviewed_head": "abc123",
      "last_reviewed_at": "2026-04-30T12:00:00Z",
      "agents_run": ["code-reviewer", "code-simplifier", "silent-failure-hunter", "type-design-analyzer", "pr-test-analyzer", "comment-analyzer"],
      "posted_finding_ids": ["codex:src/foo.ts:symbol-name:error-propagation:abcd1234"]
    }
  }
}
-->

## PR Review

**Reviewer Sources:** Codex

### Summary

### Critical Issues

### Important Issues

<details>
<summary><b>I1. ⚠️ [Codex] Missing error propagation</b></summary>

**Source:** Codex  
**File:** `src/foo.ts:42`

**Problem:** ...

**Fix:** ...

</details>

### Suggestions

### Action Plan
```

### Append Mode

當 comment 已存在時，Codex 應：

1. 讀取現有 metadata 與 issue sections
2. 將 metadata in-memory upgrade 到 `1.1`
3. 呼叫 `codex-review-pass` review 目前 PR diff / working tree，並取得 normalized review bundle
4. 使用 review bundle 中的 finding ID
5. 依 `review_sources.codex.posted_finding_ids` 與現有 section 內容去重
6. 只插入新的 Codex findings
7. 若有新增 finding，increment PR-global `review_round`；若沒有新發現，只更新 `last_reviewed_head` / `last_reviewed_at`，不 increment
8. 更新 summary counts、`updated_at`、`last_writer: pr-review-and-document`、`review_sources.codex`
9. 透過 `cache-write-comment.sh --stdin` 寫回

Codex finding 一律標示來源：

```markdown
<summary><b><ID>. ⚠️ [Codex] Issue title</b></summary>

**Source:** Codex
```

Claude 既有 issue 沒有 `[Claude]` prefix；新版 resolver 應明確約定「沒有來源 prefix 的 issue 視同 Claude」。Gemini 與 Codex issue 則以 `[Gemini]` / `[Codex]` 區分。

若沒有新發現，仍可更新 `last_reviewed_head` 與 `last_reviewed_at`，但不應改動既有 issue 狀態。

**Canonical taxonomy invariant.** All actionable Codex findings — those that
require action before merge — MUST be inserted into the existing canonical
sections (`### 🔴 Critical Issues`, `### 🟡 Important Issues`, `### 💡 Suggestions`),
appended at the end of the section with the next unused category ID (`C<n>`,
`I<n>`, `S<n>`; existing IDs are never renumbered, and review items are never
referenced as `#<n>`, which GitHub autolinks to an issue or PR), and the
corresponding `issues.{cat}.total` counter in metadata MUST be incremented.
Parallel sections (e.g. `### 🟠 Codex Follow-up Notes`) are reserved for non-canonical content: validation confirmations,
environmental observations, and audit trails that do not change merge status.

Rationale: the Summary table and `pr-review-resolver`'s default discovery flow
both rely on canonical sections as the single source of truth for unresolved
work. Parallel actionable blocks cause counter drift and resolver blind spots.

### Finding ID

Codex finding ID 是 best-effort 去重機制，不保證跨輪 100% 穩定。建議格式：

```text
codex:<file>:<symbol-or-nearest-heading>:<diagnostic-kind>:<snippet-hash>
```

避免只使用絕對行號，因為修復後行號容易漂移。`snippet-hash` 應來自相關程式碼片段或 diff hunk，而不是自然語言 title。若仍發生重複，`pr-review-resolver` 或 dev agent 可將重複 issue 標記為 `⏭️ Duplicate`。

## codex-fix-worker

`codex-fix-worker` 是 Codex 的 resolver-managed bounded implementation skill。它只修復 `pr-review-resolver` 指派的一個 review issue，並回報修改檔案、validation 與剩餘風險。它不更新 canonical review comment，也不讀寫 `.pr-review-cache`。

必要輸入：

```text
PR number: 123
Issue source: Claude / Gemini / Codex
Issue title: ...
Issue file references:
- path/to/file.ts:42
Decision:
Fix using approach X.
Owned files:
- path/to/file.ts
Resolver context:
This issue was selected by the user in pr-review-resolver.
```

工作流程：

1. 確認 issue、使用者選擇的修復方案與 owned files 都存在。
2. 閱讀 referenced code 與必要的鄰近 context。
3. 只修改 owned files；若必須修改其他檔案，停止並回報 `pr-review-resolver` 要求擴大 scope。
4. 執行相關驗證，例如測試、lint、`git diff --check`、script syntax check。
5. 回報 modified files、validation result、fix summary、remaining risk、commit message draft。

`codex-fix-worker` 可以：

- 修改 code
- 執行 targeted validation
- 回報修復結果給 `pr-review-resolver`

`codex-fix-worker` 不可以：

- 自行把 issue 標記為 Deferred 或 N/A
- 讀寫 `.pr-review-cache`
- 呼叫 `cache-read-comment.sh` 或 `cache-write-comment.sh`
- 更新 canonical review comment 或 metadata
- 修改無關 issue 狀態
- 建立新 cache 檔或新 PR comment
- commit、push、merge

Output contract：

```text
Files changed:
- path/to/file.ts

Validation:
- npm test -- ...

Review comment update:
- None. pr-review-resolver updates the canonical review comment.

Commit message draft:
fix(scope): address missing error propagation

Remaining risk:
- ...
```

`pr-review-resolver`、dev agent 或人類負責更新 review comment、commit / push。Codex 修改完但未 commit 前，不應啟動下一輪 review pass，避免 review 工具把未整理的 working tree 當成噪音。

## Codex gemini-review-integrator

Codex `gemini-review-integrator` 對應 Claude `gemini-review-integrator` 的行為。它負責把 Gemini Code Assist inline review comments 整合進同一份 canonical PR review comment。

責任：

1. 使用 `get-pr-number.sh` 找到 PR，並用 `find-review-comment.sh` 確認 canonical review comment 已存在。
2. 使用 `fetch-gemini-comments.sh` 取得 Gemini Code Assist inline comments。
3. 過濾 outdated comments (`is_outdated: true`)。
4. 以 `review_sources.gemini.consumed_comment_ids` 為主、legacy `gemini_integrated_ids` 為 fallback 去重。
5. 將 Gemini priority 映射到 canonical sections：
   - high + security → Critical
   - high → Important
   - medium + security → Important
   - medium / low → Suggestions
6. 以 `[Gemini]` prefix 插入 canonical severity sections，保持初始狀態 `⚠️`。
7. metadata dual-write：
   - `review_sources.gemini.consumed_comment_ids`
   - `review_sources.gemini.last_integrated_at`
   - legacy `gemini_integrated_ids`
   - legacy `gemini_integration_date`
8. 保留 `review_sources.codex`、`review_sources.claude`、`[Codex]` issues 與未標來源的 Claude issues。
9. 保持 `review_round` 不變；Gemini integration 不是新的 review producer。
10. 透過 `cache-write-comment.sh --stdin --expected-content-hash` 寫回。

## Codex pr-review-resolver

Codex `pr-review-resolver` 是互動式決策協調器，不是 `codex-fix-worker` 的別名。它對應 Claude `pr-review-resolver` 的行為：讀取 canonical review comment，逐一呈現未解決 issue，用繁體中文和使用者討論處理方式，等待使用者決定後才執行。

責任：

1. 使用 `get-pr-number.sh` 與 `cache-read-comment.sh` 讀取當前 PR 的 canonical review comment。
2. 解析未解決項目：
   - `⚠️` / `🔴`
   - `[Codex]` / `[Gemini]` issue
   - 無來源 prefix 的 Claude issue
   - unchecked Action Plan items
3. 每次只處理一個 issue，以繁中說明問題、影響、檔案位置與選項。
4. 等待使用者決定：Fix / Deferred / N/A / Skip。
5. 若使用者選擇 Fix，確認 owned files 後才派發 bounded fix work；使用 managed-only `codex-fix-worker` contract 修單一 issue。
6. 若使用者選擇 Deferred 或 N/A，記錄自包含的 Design Decision 註解，避免依賴 PR link。
7. 統一更新 canonical review comment 狀態、summary counts、metadata `last_writer: pr-review-resolver`，並保持 `review_round` 不變。
8. 一律透過 `cache-write-comment.sh --stdin --expected-content-hash` 寫回，不直接使用 `gh api`。

和 `codex-fix-worker` 的差異：

| Skill | 職責 | 是否和使用者逐一討論 | 是否修 code | 是否更新整體 resolver 狀態 |
|---|---|---:|---:|---:|
| `pr-review-resolver` | 互動式 issue 決策與狀態協調 | 是 | 可協調 worker | 是 |
| `codex-fix-worker` | 修一個已決策 issue | 否 | 是 | 否，只回報 resolver |

`pr-review-resolver` 不應跳過使用者決策，也不應自行將 issue 標記 Deferred / N/A。若多個修復會修改同一檔案，resolver 必須序列化或等待前一個 worker 完成，避免並行修改衝突。

## Cross-Tool Workflow

Claude-first workflow：

```text
Claude:    pr-review-and-document
Claude:    gemini-review-integrator
Codex:     pr-review-and-document
Codex:     gemini-review-integrator
Codex:     pr-review-resolver
Codex:     codex-fix-worker for selected issues selected by resolver
dev agent: commit fix-worker changes
Claude:    pr-review-resolver when Claude-side human decision flow is preferred
```

Codex-first workflow：

```text
Codex:     pr-review-and-document
Codex:     gemini-review-integrator
Codex:     pr-review-resolver
Codex:     codex-fix-worker for selected issues selected by resolver
dev agent: commit fix-worker changes
Claude:    pr-review-resolver when Claude-side human decision flow is preferred
```

Loop：

```text
Claude or Codex: review pass
Codex or Claude: resolver decides selected issues
Codex or Claude: fix selected issues
dev agent:       commit changes
Claude/Codex:    resolver for ambiguous decisions
repeat until Summary shows no remaining blocking issues
```

## Packaging and Distribution Plan

This repository should remain the source of truth for both ecosystems.

Current Claude Code distribution:

```text
.claude-plugin/plugin.json
.claude-plugin/marketplace.json
skills/*/SKILL.md
commands/*.md
scripts/*.sh
```

Codex distribution layout (as shipped):

```text
plugins/pr-review-toolkit/
├── .codex-plugin/
│   └── plugin.json
├── codex/
│   └── skills/
│       ├── codex-review-pass/
│       │   ├── references/
│       │   │   └── agents/
│       │   │       ├── code-reviewer.md
│       │   │       ├── code-simplifier.md
│       │   │       ├── silent-failure-hunter.md
│       │   │       ├── type-design-analyzer.md
│       │   │       ├── pr-test-analyzer.md
│       │   │       └── comment-analyzer.md
│       │   └── SKILL.md
│       ├── pr-review-and-document/
│       │   └── SKILL.md
│       ├── gemini-review-integrator/
│       │   └── SKILL.md
│       ├── pr-review-resolver/
│       │   ├── references/
│       │   │   └── interaction-example.md
│       │   └── SKILL.md
│       └── codex-fix-worker/
│           └── SKILL.md
└── scripts/
    ├── *.sh
    └── lib/
        └── common.sh
```

The Codex package is self-contained so installed skills resolve `PR_REVIEW_TOOLKIT_ROOT` to the packaged plugin root and execute `scripts/*` there. The repository root `scripts/` directory remains authoritative; CI (`validate.yml` and `release.yml`) enforces bidirectional content and git-index-mode equality between each packaged copy under `plugins/pr-review-toolkit/scripts/` and the root script.

Release requirements (CI-enforced):

- Claude plugin version is authoritative in `.claude-plugin/plugin.json`.
- `.claude-plugin/marketplace.json` plugin version must match `.claude-plugin/plugin.json`.
- Codex package metadata must use the same semantic version as the Claude plugin.
- Release validation must check Claude metadata, Codex metadata, packaged helper scripts (content + index mode), and cross-package version consistency.
- `CHANGELOG.md` includes one release stream covering both install targets.

## Implementation Phases

### Phase 0: Design & Review

- Add this design document
- Review the contract, migration, concurrency, and packaging assumptions
- Do not change runtime behavior yet

### Phase 1: Contract Safety

- Add compare-and-swap support to `cache-write-comment.sh --stdin`
- Add shared metadata migration helper and fixtures for schema `1.0` to `1.1`
- Add shared metadata replacement helper and preservation fixtures
- Document retry behavior for content hash mismatches
- Add tests or validation commands for cache write behavior

### Phase 2: Multi-Source Compatibility Release

Phase 2 must ship Claude compatibility updates and Codex skill scaffolding together. Do not enable Codex skills before Claude skills preserve Codex metadata and issue sections.

- Update `pr-review-and-document` to merge existing metadata and issue sections instead of blindly regenerating the whole comment
- Update `gemini-review-integrator` to migrate and preserve `review_sources`
- Update `pr-review-resolver` to recognize `[Codex]` issues and untagged Claude issues
- Add `codex/skills/codex-review-pass/SKILL.md`
- Add `codex/skills/pr-review-and-document/SKILL.md`
- Add `codex/skills/gemini-review-integrator/SKILL.md`
- Add `codex/skills/pr-review-resolver/SKILL.md`
- Add `codex/skills/codex-fix-worker/SKILL.md`
- Ensure Codex write-capable skills use only `cache-read-comment.sh` and `cache-write-comment.sh` for review state

### Phase 3: Packaging

- Add Codex package metadata after confirming the target format
- Extend validation workflow to check Codex skill files and metadata
- Update `README.md` installation docs for both Claude Code and Codex
