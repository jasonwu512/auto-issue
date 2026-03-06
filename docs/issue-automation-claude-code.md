# GitHub Issue 自動化 — 本地 Claude Code 方案（v3）

**日期**: 2026-03-06
**狀態**: 設計規劃
**版本**: v3 — 參考 OpenClaw 架構，升級 Gateway、Command Queue、HTTP GATE、Session 持久化
**相關文件**: docs/plans/issue-automation-copilot-sdk.md

## 1. 概述

本地優先方案，利用 Claude Code CLI 的 skill 機制，直接在開發環境中操作。完整存取 Flutter 工具鏈、CLAUDE.md 生態、`.claude/skills/` 目錄，以及所有已授權的 CLI 工具（gh、git、flutter、adb 等）。

核心設計：
- **兩個 Skill**：`/assess-issue`（唯讀分析）+ `/work-issue`（完整實作）
- **Gateway 架構**：參考 OpenClaw，以 Channel Adapter 抽象 messaging 層
- **原生整合**：自動繼承 CLAUDE.md 所有規則與 patterns

### 版本演進

| 版本 | 新增能力 |
|------|---------|
| **v1** | 兩個 Skill（assess-issue / work-issue）、cron 排程、GitHub Label 觸發 |
| **v2** | Telegram Bot 互動、自動合入 master、多專案支援、無 worktree 策略 |
| **v3** | Gateway + Channel Adapter、Command Queue、HTTP GATE signaling、Session 持久化、動態工具生成 |

### v3 架構設計靈感：OpenClaw

[OpenClaw](https://github.com/openclaw/openclaw) 是 2026 年初爆紅的開源 AI Agent 框架（250K+ GitHub stars），其核心架構啟發了 v3 的五項改進：

| OpenClaw 概念 | v2 做法 | v3 改進 |
|---|---|---|
| **Gateway** — WebSocket 中心路由，統一 messaging channel | 直接耦合 grammY | Channel Adapter 介面，可擴展 Discord/LINE |
| **Command Queue** — per-session 序列化執行 | `/tmp/issue-bot.lock` 單一鎖 | 任務佇列，支援排隊、狀態查詢、自動恢復 |
| **Agentic Loop** — message → context → inference → exec → persist | 一次性 `claude -p`，無記憶 | JSONL transcript + MEMORY.md 跨 session |
| **Pi Agent** — LLM 自行撰寫並執行腳本 | 預定義固定工具 | Phase 4 允許動態建立輔助腳本 |
| **Gateway IPC** — 程序間通訊 | file-based polling（2 秒延遲） | Local HTTP server，零延遲回應 |

## 2. 架構概念圖

```mermaid
flowchart TD
    subgraph triggers ["觸發源"]
        T1["Telegram"]
        T2["Discord (未來)"]
        T3["GitHub Label"]
        T4["cron 排程"]
        T5["手動 CLI"]
    end

    subgraph gateway ["Gateway（Channel Adapter 抽象層）"]
        G1["ChannelAdapter 介面"]
        G2["NormalizedMessage 標準化"]
    end

    subgraph runtime ["Agent Runtime"]
        R1["Command Queue\n任務佇列"]
        R2["GATE Manager\n(HTTP Server :7777)"]
        R3["Session Store\n(JSONL + MEMORY.md)"]
    end

    subgraph claude ["Claude Code CLI"]
        C1["/assess-issue"]
        C2["/work-issue"]
    end

    subgraph auto_merge ["自動合入"]
        M1{"S/M + 0 Critical\n+ 0 Warning?"}
        M2["自動 merge"]
        M3["Channel 詢問"]
    end

    T1 & T2 --> G1
    T3 & T4 --> R1
    T5 --> C1 & C2
    G1 --> G2 --> R1
    R1 -->|dequeue| C1 & C2
    C2 -->|PR 建立| M1
    M1 -->|是| M2
    M1 -->|否| M3 --> G1
    C1 & C2 -->|HTTP POST :7777| R2 --> G1
    C1 & C2 -->|完成| R3
```

## 3. Skill 設計

### 3.1 /assess-issue — 唯讀分析

**檔案位置**: `.claude/skills/assess-issue/SKILL.md`

```yaml
---
name: assess-issue
description: >-
  Analyze a GitHub issue, assess implementation complexity, and post a
  structured plan as an issue comment. Read-only — does not create branches
  or modify code.
argument-hint: <issue_number>
user-invocable: true
allowed-tools: Bash(gh *), Bash(git log *), Bash(git diff *), Bash(curl *), Read, Grep, Glob
---

# Assess GitHub Issue

Analyze the specified GitHub issue, evaluate implementation complexity against
the current codebase, and publish a structured plan as an issue comment.

**This skill is READ-ONLY** — it does not create branches, modify files, or
push code.

## Steps

### Phase 1: 取得 Issue 資訊

```bash
gh issue view $ARGUMENTS --json number,title,body,labels,assignees,comments
```

檢查 issue comments 中是否已有「自動分析報告」（搜尋 `<!-- auto-assess -->` 標記）。
若已有分析報告，詢問使用者是否要重新分析或直接結束。

**GATE 確認方式**：
- 互動模式 → 終端提示
- Remote 模式 → HTTP POST 到 `localhost:7777/gate`，Bot 推送到使用者的 channel

### Phase 2: 掃描 Codebase 影響範圍

根據 issue 內容中提到的功能、頁面、元件：

1. 使用 Grep 搜尋相關類別、函式、變數名稱
2. 使用 Glob 找出可能受影響的檔案
3. 使用 Read 讀取關鍵檔案理解現有實作
4. 檢查 `lib/core/dependency_injection/injection.dart` 確認 DI 影響
5. 檢查 `lib/routes/routes.dart` 確認路由影響
6. 若涉及後端，讀取 `lib_backend/docs/database/collection.json` 確認 schema

### Phase 3: 複雜度分級

根據影響範圍評估複雜度：

| 等級 | 估計檔案數 | 說明 | 典型範例 |
|------|-----------|------|---------|
| **S** | 1-3 | 單一功能修改，不影響其他模組 | 修 bug、調 UI 文字、更新翻譯 |
| **M** | 4-8 | 跨模組修改，需更新 DI 註冊 | 新增 use case、調整現有 feature |
| **L** | 9-15 | 新增 feature 模組，含 domain + presentation | 新 feature、新頁面含 CRUD |
| **XL** | 16+ | 跨多模組重構，需拆分子任務 | 架構調整、大型 feature |

若為 XL，額外列出建議的子任務拆分方式。

### Phase 4: 產出分析報告

將結果以結構化 Markdown 發布為 issue comment：

```bash
gh issue comment $ARGUMENTS --body '<report>'
```

**報告模板**：

```markdown
<!-- auto-assess -->
## 自動分析報告

**分析時間**: <timestamp>
**複雜度**: <S/M/L/XL>

### 影響範圍

| 層級 | 檔案 | 修改類型 |
|------|------|---------|
| domain | lib/feat/xxx/domain/... | 新增/修改 |
| presentation | lib/feat/xxx/presentation/... | 新增/修改 |
| data | lib/feat/xxx/data/... | 新增/修改 |
| core | lib/core/... | 修改 |
| backend | lib_backend/migrations/... | 新增 |
| routes | lib/routes/routes.dart | 修改 |
| DI | lib/core/dependency_injection/injection.dart | 修改 |

### 實作步驟

1. <步驟描述>
2. <步驟描述>
3. ...

### 風險評估

- <潛在風險或需注意事項>

### 相關檔案

- `path/to/file.dart` — <簡述>
```

$ARGUMENTS
```

### 3.2 /work-issue — 完整實作流程

**檔案位置**: `.claude/skills/work-issue/SKILL.md`

```yaml
---
name: work-issue
description: >-
  Read a GitHub issue, create a branch, implement the solution, run analysis,
  review code, and create a PR. Full automated workflow with safety gates.
  Supports auto-merge for S/M complexity with clean review.
argument-hint: <issue_number> [--plan-only]
user-invocable: true
allowed-tools: Bash(gh *), Bash(git *), Bash(flutter *), Bash(curl *), Read, Grep, Glob, Write, Edit
---

# Work on GitHub Issue

Complete workflow: read issue → plan → implement → review → PR → auto-merge.
Includes safety gates requiring user confirmation at critical points.
Gates confirmed via terminal (interactive) or HTTP → Channel Adapter (remote).

## Flags

- `--plan-only`: 只執行到 Phase 3（產出計畫），不進行實作

## Steps

### Phase 0: Pre-flight 檢查

確認環境就緒：

```bash
# Git 狀態乾淨
git status --porcelain  # 必須為空，否則提示使用者先 stash/commit

# gh 認證
gh auth status

# Flutter SDK
flutter --version

# 當前分支
git rev-parse --abbrev-ref HEAD
```

若 git status 不乾淨，**停止並提示使用者處理**。

### Phase 1: 讀取 Issue + 偵測既有計畫

```bash
gh issue view $ISSUE_NUMBER --json number,title,body,labels,assignees,comments
```

搜尋 comments 中是否已有 `<!-- auto-assess -->` 標記的分析報告。
- **有既有計畫**：顯示計畫摘要，詢問使用者「沿用此計畫？」
- **無既有計畫**：進入 Phase 2 自行分析

### Phase 2: 複雜度評估 + XL 自動拆分

使用與 /assess-issue Phase 2-3 相同的邏輯：
1. Grep/Glob/Read 掃描影響範圍
2. 分級為 S/M/L/XL

若為 **XL**：
- 自動產出子任務拆分建議
- 詢問使用者是否要拆成多個 sub-issue
- 若使用者同意，用 `gh issue create` 建立 sub-issues
- 本次只處理第一個子任務

### Phase 3: 發布計畫 + GATE 1

將計畫發布到 issue comment（若尚未發布）：

```bash
gh issue comment $ISSUE_NUMBER --body '<plan>'
```

**GATE 1 — 使用者確認計畫**：
- 互動模式 → 在終端顯示計畫摘要，等待使用者確認
- Remote 模式 → HTTP POST 到 `localhost:7777/gate`：
  ```bash
  curl -s -X POST http://localhost:7777/gate \
    -H "Content-Type: application/json" \
    -d '{"gate":"GATE_1","task_id":"$TASK_ID","summary":"...","options":["approve","reject","modify"]}'
  ```
  Bot 透過 Channel Adapter 推送 inline keyboard，使用者回覆後 curl 收到 response。
  - `approve` → 繼續 Phase 4
  - `reject` → 結束
  - `modify` → 根據回饋調整計畫

若使用了 `--plan-only` flag，到此結束。

### Phase 4: 建立分支 + 實作 + 分析

```bash
# 從 master 建立分支
git checkout master
git pull origin master
git checkout -b issue/$ISSUE_NUMBER-<short-description>
```

按照計畫逐步實作：
1. 建立/修改檔案（Write/Edit）
2. 每完成一個邏輯單元就 commit（遵循 commit convention）
3. 執行 `flutter analyze` 確認無錯誤
4. 若有 model 變更，執行 `flutter packages pub run build_runner build`

**動態工具生成**（v3 新增，參考 OpenClaw Pi Agent）：
若既有工具不足以完成任務，Claude 可自行撰寫輔助腳本並執行（例如資料遷移、批量重命名、API 驗證），
但**必須在 PR 中清理臨時檔案**，不將一次性腳本提交至 codebase。

**Commit Convention**：
- `feat(scope): 描述` — 新功能
- `fix(scope): 描述` — 錯誤修復
- `refactor(scope): 描述` — 程式碼重構
- Commit 訊息使用繁體中文

### Phase 5: Code Review — GATE 2

執行內嵌 review-branch 的審查邏輯：

```bash
git diff --stat master..HEAD
git diff master..HEAD
```

逐一檢查以下標準（引用自 review-branch skill）：

- **Correctness**: 邏輯錯誤、off-by-one、null safety、edge cases
- **Security**: Injection 風險、未轉義的使用者輸入、暴露的 secrets
- **Architecture**: Clean Architecture 層級分離、DI patterns、Either 錯誤處理
- **State Management**: BLoC/Cubit 使用、state immutability、proper emit patterns
- **Code Quality**: Dead code、unused imports、naming conventions、duplication
- **Project Rules**: Talker logging（禁止 print）、UTC timestamps、XFile for images、i18n
- **Edge Cases**: 空列表、null 值、邊界值、並發操作、網路中斷
- **UI/UX**: Loading/empty/error states、overflow prevention、accessibility
- **Operation Logic**: 使用者流程完整性、狀態轉換、返回導航行為

若發現問題：
- Critical → 自動修復後重新 review
- Warning → 列出供使用者判斷

**GATE 2 — 使用者確認 Review 結果**：
- 互動模式 → 在終端顯示 review 結果，等待確認
- Remote 模式 → HTTP POST 到 `localhost:7777/gate`，推送 review 摘要

### Phase 6: Push + PR + 更新 todo — GATE 3

```bash
# 推送分支
git push -u origin issue/$ISSUE_NUMBER-<short-description>

# 建立 PR
gh pr create \
  --title "feat(scope): 描述" \
  --body "Closes #$ISSUE_NUMBER\n\n## 變更內容\n\n<summary>" \
  --base master
```

**GATE 3 — 使用者確認 PR**：
顯示 PR URL，確認是否要更新 `docs/todo/todo.csv`。

若使用者確認：
1. 更新 `docs/todo/todo.csv` 的對應項目狀態
2. Commit 更新：`chore(todo): 更新 issue #N 狀態`
3. Push 更新

### Phase 7: 自動合入判斷（v2+）

PR 建立後，根據複雜度與 review 結果決定是否自動合入：

```bash
# 讀取 review 結果
COMPLEXITY="<from Phase 2>"
CRITICAL_COUNT=<from Phase 5>
WARNING_COUNT=<from Phase 5>
```

執行 `decideMerge()` 邏輯（見 §6），決定：
- 自動 `gh pr merge --squash`
- 或透過 Channel Adapter 詢問使用者確認

$ARGUMENTS
```

## 4. Gateway + Channel Adapter 架構（v3 重構）

### 4.1 設計理念

參考 OpenClaw 的 Gateway 架構：**分離 messaging 介面層與 Agent Runtime**。所有 channel（Telegram、Discord、LINE...）透過統一的 `ChannelAdapter` 介面接入，Runtime 層不直接依賴任何特定 messaging SDK。

```mermaid
flowchart LR
    subgraph adapters ["Channel Adapters"]
        A1["TelegramAdapter\n(grammY)"]
        A2["DiscordAdapter\n(discord.js)\n（未來）"]
        A3["CLIAdapter\n（本地測試）"]
    end
    subgraph core ["Agent Runtime"]
        B1["ChannelAdapter\n介面"]
        B2["CommandQueue"]
        B3["GateHTTPServer"]
        B4["SessionStore"]
    end
    A1 & A2 & A3 --> B1
    B1 --> B2
    B2 --> B3
    B3 --> B4
```

### 4.2 技術選型

| 項目 | 選擇 | 理由 |
|------|------|------|
| Bot 框架 | [grammY](https://grammy.dev/) | TypeScript-first，Telegram adapter 首選 |
| Gateway 抽象 | 自定義 ChannelAdapter 介面 | 參考 OpenClaw Gateway，輕量不過度設計 |
| GATE IPC | Local HTTP Server (:7777) | 取代 file-based polling，零延遲 |
| 任務管理 | Command Queue (in-memory + JSON 持久化) | 取代 lock 檔案，支援排隊 |
| Session 記錄 | JSONL + Markdown | 參考 OpenClaw MEMORY.md 模式 |
| 語言 | TypeScript + Node.js | 統一技術棧 |
| 常駐方式 | pm2 / launchd | 本地 macOS 環境穩定運行 |
| 目錄位置 | `tools/issue-bot/` | 獨立於主專案，不影響 Flutter 建置 |

### 4.3 ChannelAdapter 介面

```typescript
// tools/issue-bot/src/gateway/adapter.ts

/** 標準化訊息，與 channel 無關 */
export interface NormalizedMessage {
  channelType: "telegram" | "discord" | "cli";
  chatId: string;
  userId: string;
  text: string;
  timestamp: Date;
  raw?: unknown; // 原始 channel 物件，供特殊用途
}

/** Inline button 定義 */
export interface Button {
  text: string;
  callbackData: string;
}

/** 所有 channel 必須實作此介面 */
export interface ChannelAdapter {
  readonly type: string;

  /** 啟動 adapter（連接 messaging 平台） */
  start(): Promise<void>;

  /** 停止 adapter */
  stop(): Promise<void>;

  /** 註冊訊息處理器 */
  onMessage(handler: (msg: NormalizedMessage) => Promise<void>): void;

  /** 註冊 callback query 處理器（inline keyboard 回覆） */
  onCallbackQuery(handler: (chatId: string, data: string) => Promise<void>): void;

  /** 發送純文字 */
  sendText(chatId: string, text: string): Promise<void>;

  /** 發送帶 inline keyboard 的訊息 */
  sendButtons(chatId: string, text: string, buttons: Button[][]): Promise<void>;

  /** 更新已發送的訊息 */
  editMessage(chatId: string, messageId: string, text: string): Promise<void>;
}
```

### 4.4 Telegram Adapter 實作

```typescript
// tools/issue-bot/src/gateway/telegram_adapter.ts
import { Bot, InlineKeyboard } from "grammy";
import type { ChannelAdapter, NormalizedMessage, Button } from "./adapter";

export class TelegramAdapter implements ChannelAdapter {
  readonly type = "telegram";
  private bot: Bot;
  private messageHandler?: (msg: NormalizedMessage) => Promise<void>;
  private callbackHandler?: (chatId: string, data: string) => Promise<void>;

  constructor(token: string) {
    this.bot = new Bot(token);
  }

  async start(): Promise<void> {
    this.bot.on("message:text", async (ctx) => {
      if (!this.messageHandler) return;
      await this.messageHandler({
        channelType: "telegram",
        chatId: String(ctx.chat.id),
        userId: String(ctx.from?.id ?? ""),
        text: ctx.message.text,
        timestamp: new Date(),
        raw: ctx,
      });
    });

    this.bot.on("callback_query:data", async (ctx) => {
      if (!this.callbackHandler) return;
      await this.callbackHandler(
        String(ctx.chat?.id ?? ""),
        ctx.callbackQuery.data
      );
      await ctx.answerCallbackQuery();
    });

    this.bot.start();
  }

  async stop(): Promise<void> {
    await this.bot.stop();
  }

  onMessage(handler: (msg: NormalizedMessage) => Promise<void>): void {
    this.messageHandler = handler;
  }

  onCallbackQuery(handler: (chatId: string, data: string) => Promise<void>): void {
    this.callbackHandler = handler;
  }

  async sendText(chatId: string, text: string): Promise<void> {
    await this.bot.api.sendMessage(Number(chatId), text, { parse_mode: "Markdown" });
  }

  async sendButtons(chatId: string, text: string, buttons: Button[][]): Promise<void> {
    const keyboard = new InlineKeyboard();
    for (const row of buttons) {
      for (const btn of row) {
        keyboard.text(btn.text, btn.callbackData);
      }
      keyboard.row();
    }
    await this.bot.api.sendMessage(Number(chatId), text, {
      parse_mode: "Markdown",
      reply_markup: keyboard,
    });
  }

  async editMessage(chatId: string, messageId: string, text: string): Promise<void> {
    await this.bot.api.editMessageText(Number(chatId), Number(messageId), text, {
      parse_mode: "Markdown",
    });
  }
}
```

### 4.5 Bot 指令清單

| 指令 | 說明 | 範例 |
|------|------|------|
| `/new_issue <project> <title>` | 建立 GitHub Issue | `/new_issue eatdiary 修正登入 UI` |
| `/assess <project> <N>` | 觸發 /assess-issue | `/assess eatdiary 71` |
| `/work <project> <N>` | 觸發 /work-issue | `/work eatdiary 71` |
| `/status` | 查看佇列狀態（執行中 + 排隊中） | `/status` |
| `/queue` | 顯示完整任務佇列 | `/queue` |
| `/projects` | 列出所有可用專案 | `/projects` |
| `/cancel [task_id]` | 取消指定或目前執行中的任務 | `/cancel` |
| `/history [N]` | 查看最近 N 筆任務記錄 | `/history 5` |

**Inline Keyboard Callback**：

| Callback Data | 用途 |
|---------------|------|
| `gate_approve:<id>` | 核准 GATE 請求 |
| `gate_reject:<id>` | 拒絕 GATE 請求 |
| `gate_modify:<id>` | 要求修改（Bot 追問細節） |
| `merge_approve:<pr>` | 核准 PR 合入 |
| `merge_reject:<pr>` | 拒絕 PR 合入 |

### 4.6 GATE 確認流程（HTTP Server — v3 重構）

v2 使用 file-based signaling（`/tmp/*.request` + 2 秒輪詢），存在延遲與可靠性問題。
v3 參考 OpenClaw Gateway IPC，改用 **Local HTTP Server + 長輪詢 (long-poll)**：

```mermaid
sequenceDiagram
    participant CC as claude -p (子程序)
    participant HTTP as HTTP Server (:7777)
    participant Bot as Agent Runtime
    participant GA as Channel Adapter
    participant User as 使用者

    CC->>HTTP: POST /gate {gate, summary, options}
    Note over HTTP: 請求 hold 住（long-poll）
    HTTP->>Bot: 通知新 GATE 請求
    Bot->>GA: sendButtons(chatId, summary, keyboard)
    GA->>User: 推送 InlineKeyboard
    User->>GA: 點擊按鈕
    GA->>Bot: callback(gate_approve:id)
    Bot->>HTTP: 回寫 response
    HTTP-->>CC: 200 {"action":"approve"}
    Note over CC: 收到結果，繼續或中止
```

**優勢對比**：

| | v2 file-based | v3 HTTP long-poll |
|---|---|---|
| 延遲 | 2 秒輪詢間隔 | 即時（~50ms） |
| 可靠性 | 依賴檔案寫入時序 | HTTP 語意保證 |
| 清理 | 需手動清理 /tmp 垃圾檔案 | 無檔案殘留 |
| 實作複雜度 | 低 | 中（需 HTTP server） |
| Timeout | 需自行處理 | HTTP timeout 原生支援 |

### 4.7 GATE HTTP Server 實作

```typescript
// tools/issue-bot/src/gate_server.ts
import http from "http";
import { v4 as uuidv4 } from "uuid";
import type { ChannelAdapter, Button } from "./gateway/adapter";

export interface GateRequest {
  gate: string;
  taskId: string;
  project: string;
  issue: number;
  summary: string;
  options: string[];
}

interface PendingGate {
  request: GateRequest;
  resolve: (response: GateResponse) => void;
  timeout: NodeJS.Timeout;
}

export interface GateResponse {
  action: "approve" | "reject" | "modify";
  message: string;
}

const GATE_TIMEOUT_MS = 10 * 60 * 1000; // 10 分鐘
const pendingGates = new Map<string, PendingGate>();

export function createGateServer(
  adapter: ChannelAdapter,
  chatId: string,
  port = 7777
): http.Server {
  const server = http.createServer(async (req, res) => {
    if (req.method !== "POST" || req.url !== "/gate") {
      res.writeHead(404);
      res.end("Not found");
      return;
    }

    // 讀取 body
    let body = "";
    for await (const chunk of req) body += chunk;
    const gateReq: GateRequest = JSON.parse(body);
    const gateId = gateReq.taskId + ":" + gateReq.gate;

    // 建立 Promise，hold 住 HTTP response 直到使用者回覆
    const responsePromise = new Promise<GateResponse>((resolve) => {
      const timeout = setTimeout(() => {
        pendingGates.delete(gateId);
        resolve({ action: "reject", message: "Timeout — no response within 10 minutes" });
      }, GATE_TIMEOUT_MS);

      pendingGates.set(gateId, { request: gateReq, resolve, timeout });
    });

    // 推送到 channel
    const buttons: Button[][] = gateReq.options.map((opt) => [
      { text: opt.charAt(0).toUpperCase() + opt.slice(1), callbackData: `gate_${opt}:${gateId}` },
    ]);
    await adapter.sendButtons(
      chatId,
      `**${gateReq.gate}** | ${gateReq.project} #${gateReq.issue}\n\n${gateReq.summary}`,
      buttons
    );

    // 等待使用者回覆
    const gateRes = await responsePromise;

    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify(gateRes));
  });

  server.listen(port, "127.0.0.1", () => {
    console.log(`GATE HTTP server listening on 127.0.0.1:${port}`);
  });

  return server;
}

/** 由 Channel Adapter callback 呼叫 */
export function resolveGate(gateId: string, action: string, message = ""): boolean {
  const pending = pendingGates.get(gateId);
  if (!pending) return false;

  clearTimeout(pending.timeout);
  pending.resolve({ action: action as GateResponse["action"], message });
  pendingGates.delete(gateId);
  return true;
}

export function getPendingGates(): GateRequest[] {
  return Array.from(pendingGates.values()).map((p) => p.request);
}
```

### 4.8 Runner（claude -p 執行器）

```typescript
// tools/issue-bot/src/runner.ts
import { spawn, type ChildProcess } from "child_process";
import type { SessionStore, TaskSession } from "./session_store";

export interface RunOptions {
  project: string;
  projectPath: string;
  skill: string;
  issueNumber: number;
  taskId: string;
  onOutput: (chunk: string) => void;
  onComplete: (exitCode: number, output: string) => void;
}

let currentProcess: ChildProcess | null = null;

export function runClaude(options: RunOptions, sessionStore: SessionStore): void {
  const { projectPath, skill, issueNumber, taskId, onOutput, onComplete } = options;

  // 建立 session 記錄
  sessionStore.create({
    taskId,
    project: options.project,
    issue: issueNumber,
    skill,
    startedAt: new Date().toISOString(),
    status: "running",
    events: [],
  });

  const prompt = `/${skill} ${issueNumber}`;
  const env = {
    ...process.env,
    ISSUE_BOT_TASK_ID: taskId,
    ISSUE_BOT_GATE_PORT: "7777",
  };

  const child = spawn("claude", ["-p", prompt], {
    cwd: projectPath,
    env,
    stdio: ["pipe", "pipe", "pipe"],
  });
  currentProcess = child;

  let output = "";
  child.stdout.on("data", (data) => {
    const chunk = data.toString();
    output += chunk;
    onOutput(chunk);
    sessionStore.appendEvent(taskId, { type: "stdout", data: chunk, ts: new Date().toISOString() });
  });
  child.stderr.on("data", (data) => {
    const chunk = data.toString();
    output += chunk;
    sessionStore.appendEvent(taskId, { type: "stderr", data: chunk, ts: new Date().toISOString() });
  });

  child.on("close", (code) => {
    currentProcess = null;
    const exitCode = code ?? 1;
    sessionStore.complete(taskId, exitCode);
    onComplete(exitCode, output);
  });
}

export function cancelCurrent(): boolean {
  if (!currentProcess) return false;
  currentProcess.kill("SIGTERM");
  currentProcess = null;
  return true;
}
```

### 4.9 建立 Issue 流程

```mermaid
sequenceDiagram
    participant User as 使用者
    participant GA as Channel Adapter
    participant Bot as Agent Runtime
    participant GH as GitHub CLI

    User->>GA: /new_issue eatdiary 修正登入頁面 UI 對齊問題
    GA->>Bot: NormalizedMessage
    Bot->>Bot: 解析專案 + 標題
    Bot->>GA: sendButtons("確認建立？", [confirm, cancel])
    GA->>User: InlineKeyboard
    User->>GA: 點擊確認
    GA->>Bot: callback(confirm)
    Bot->>GH: gh issue create --title "..." --repo owner/repo
    GH-->>Bot: Issue #75 created
    Bot->>GA: sendButtons("Issue #75 已建立", [assess_now, later])
    GA->>User: "要立即分析嗎？"
```

### 4.10 Bot 入口（整合 Gateway）

```typescript
// tools/issue-bot/src/index.ts
import { loadConfig, getProject } from "./config";
import { TelegramAdapter } from "./gateway/telegram_adapter";
import { createGateServer, resolveGate, getPendingGates } from "./gate_server";
import { CommandQueue } from "./command_queue";
import { SessionStore } from "./session_store";
import { runClaude, cancelCurrent } from "./runner";
import { decideMerge, executeMerge } from "./auto_merge";
import { v4 as uuidv4 } from "uuid";
import { execSync } from "child_process";
import type { ChannelAdapter, NormalizedMessage } from "./gateway/adapter";

const config = loadConfig();
const sessionStore = new SessionStore(config);
const queue = new CommandQueue(sessionStore);

// --- 初始化 Channel Adapter ---
// 未來可根據 config 動態載入多個 adapter
const adapter: ChannelAdapter = new TelegramAdapter(process.env.TELEGRAM_BOT_TOKEN!);
const defaultChatId = String(config.defaults.telegram_chat_id);

// --- 啟動 GATE HTTP Server ---
const gateServer = createGateServer(adapter, defaultChatId);

// --- Callback Query 路由 ---
adapter.onCallbackQuery(async (chatId, data) => {
  const [action, id] = data.split(":");

  if (action.startsWith("gate_")) {
    const gateAction = action.replace("gate_", "");
    const resolved = resolveGate(id, gateAction);
    if (!resolved) {
      await adapter.sendText(chatId, "Gate expired or already resolved.");
    }
    return;
  }

  if (action === "merge_approve") {
    const prNumber = parseInt(id, 10);
    const current = queue.current();
    if (current) {
      await executeMerge(
        getProject(config, current.project)!.path,
        prNumber,
        adapter,
        chatId
      );
    }
    return;
  }

  if (action === "merge_reject") {
    await adapter.sendText(chatId, `PR #${id} — Skipped.`);
  }
});

// --- 訊息（指令）路由 ---
adapter.onMessage(async (msg: NormalizedMessage) => {
  const text = msg.text.trim();
  const chatId = msg.chatId;

  if (text.startsWith("/projects")) {
    const list = Object.entries(config.projects)
      .map(([key, p]) => `- \`${key}\`: ${p.repo}`)
      .join("\n");
    await adapter.sendText(chatId, `Available projects:\n${list}`);
    return;
  }

  if (text.startsWith("/new_issue")) {
    const args = text.replace("/new_issue", "").trim();
    const spaceIdx = args.indexOf(" ");
    if (spaceIdx === -1) {
      await adapter.sendText(chatId, "Usage: /new_issue <project> <title>");
      return;
    }
    const projectKey = args.substring(0, spaceIdx);
    const title = args.substring(spaceIdx + 1);
    const project = getProject(config, projectKey);
    if (!project) {
      await adapter.sendText(chatId, `Unknown project: ${projectKey}`);
      return;
    }
    try {
      const result = execSync(
        `gh issue create --title "${title}" --repo ${project.repo}`,
        { cwd: project.path, encoding: "utf-8" }
      );
      await adapter.sendText(chatId, `Issue created: ${result.trim()}`);
    } catch (e: any) {
      await adapter.sendText(chatId, `Failed: ${e.message}`);
    }
    return;
  }

  if (text.startsWith("/assess") || text.startsWith("/work")) {
    const isWork = text.startsWith("/work");
    const skill = isWork ? "work-issue" : "assess-issue";
    const args = text.replace(/^\/(assess|work)/, "").trim().split(/\s+/);
    if (args.length < 2) {
      await adapter.sendText(chatId, `Usage: /${isWork ? "work" : "assess"} <project> <issue_number>`);
      return;
    }
    const [projectKey, issueNum] = args;
    const project = getProject(config, projectKey);
    if (!project) {
      await adapter.sendText(chatId, `Unknown project: ${projectKey}`);
      return;
    }

    const taskId = uuidv4();
    const position = queue.enqueue({
      taskId,
      project: projectKey,
      projectPath: project.path,
      skill,
      issueNumber: parseInt(issueNum, 10),
      chatId,
    });

    if (position === 0) {
      await adapter.sendText(chatId, `Starting ${skill} for ${projectKey} #${issueNum}...\nTask: \`${taskId.slice(0, 8)}\``);
    } else {
      await adapter.sendText(chatId, `Queued at position #${position + 1}.\nTask: \`${taskId.slice(0, 8)}\``);
    }
    return;
  }

  if (text.startsWith("/status") || text.startsWith("/queue")) {
    const current = queue.current();
    const pending = queue.pending();
    let msg = current
      ? `Running: ${current.skill} ${current.project} #${current.issueNumber} (\`${current.taskId.slice(0, 8)}\`)`
      : "No task running.";
    if (pending.length > 0) {
      msg += `\n\nQueued (${pending.length}):`;
      for (const [i, t] of pending.entries()) {
        msg += `\n${i + 1}. ${t.skill} ${t.project} #${t.issueNumber}`;
      }
    }
    const gates = getPendingGates();
    if (gates.length > 0) {
      msg += `\n\nPending GATEs:`;
      for (const g of gates) {
        msg += `\n- ${g.gate} (${g.project} #${g.issue})`;
      }
    }
    await adapter.sendText(chatId, msg);
    return;
  }

  if (text.startsWith("/cancel")) {
    const cancelled = cancelCurrent();
    if (cancelled) {
      await adapter.sendText(chatId, "Task cancelled.");
    } else {
      await adapter.sendText(chatId, "No task running.");
    }
    return;
  }

  if (text.startsWith("/history")) {
    const n = parseInt(text.replace("/history", "").trim() || "5", 10);
    const sessions = sessionStore.recent(n);
    if (sessions.length === 0) {
      await adapter.sendText(chatId, "No history yet.");
      return;
    }
    const lines = sessions.map((s) =>
      `- \`${s.taskId.slice(0, 8)}\` ${s.skill} ${s.project} #${s.issue} — ${s.status} (${s.startedAt})`
    );
    await adapter.sendText(chatId, `Recent tasks:\n${lines.join("\n")}`);
    return;
  }
});

// --- Queue: 任務執行回呼 ---
queue.onExecute(async (task) => {
  runClaude(
    {
      project: task.project,
      projectPath: task.projectPath,
      skill: task.skill,
      issueNumber: task.issueNumber,
      taskId: task.taskId,
      onOutput: () => {}, // 可選：串流到 channel
      onComplete: async (exitCode, output) => {
        const status = exitCode === 0 ? "Completed" : "Failed";
        const truncated = output.length > 500 ? "..." + output.slice(-500) : output;
        await adapter.sendText(
          task.chatId,
          `${task.skill} ${status} (exit: ${exitCode})\n\`\`\`\n${truncated}\n\`\`\``
        );
        queue.complete(task.taskId);
      },
    },
    sessionStore
  );
});

// --- 啟動 ---
adapter.start().then(() => {
  console.log("Issue Bot started with Gateway architecture.");
});
```

### 4.11 部署方式

**macOS launchd（推薦）**：

```xml
<!-- ~/Library/LaunchAgents/com.issue-bot.plist -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.issue-bot</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/node</string>
        <string>/Users/jasonwu512/tools/issue-bot/dist/index.js</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>EnvironmentVariables</key>
    <dict>
        <key>TELEGRAM_BOT_TOKEN</key>
        <string>YOUR_TOKEN</string>
    </dict>
</dict>
</plist>
```

**或使用 pm2**：

```bash
cd tools/issue-bot
npm run build
pm2 start dist/index.js --name issue-bot
pm2 save
pm2 startup  # 開機自動啟動
```

## 5. Command Queue 任務佇列（v3 新增）

### 5.1 設計理念

v2 使用 `/tmp/issue-bot.lock` 單一鎖檔案，新任務只能被拒絕。
v3 參考 OpenClaw 的 Command Queue，實作 per-project 序列化佇列：

- 使用者可連續下達多個任務，自動排隊
- 每個專案同一時間只執行一個任務（避免 git 衝突）
- 佇列狀態持久化到 JSON 檔案（意外重啟後可恢復）
- `/status` 和 `/queue` 指令可查看完整佇列

### 5.2 流程圖

```mermaid
flowchart TD
    New["新任務到達"] --> Enqueue["加入 CommandQueue"]
    Enqueue --> CheckRunning{"有任務執行中?"}
    CheckRunning -->|是| Wait["排隊等待\n通知使用者位置"]
    CheckRunning -->|否| Dequeue["取出執行"]
    Dequeue --> RecordBranch["記錄當前分支"]
    RecordBranch --> CheckDirty{"git status 乾淨?"}
    CheckDirty -->|否| Stash["git stash push\n-m 'issue-bot:taskId'"]
    CheckDirty -->|是| Checkout["git checkout -b\nissue/N-desc"]
    Stash --> Checkout
    Checkout --> Work["啟動 claude -p"]
    Work --> Done["任務完成"]
    Done --> Restore["git checkout 原始分支\n+ stash pop（如有）"]
    Restore --> Next{"佇列還有任務?"}
    Next -->|是| Dequeue
    Next -->|否| Idle["閒置"]
    Wait -.->|前一個完成| Dequeue
```

### 5.3 實作

```typescript
// tools/issue-bot/src/command_queue.ts
import { readFileSync, writeFileSync, existsSync } from "fs";
import { execSync } from "child_process";
import type { SessionStore } from "./session_store";

export interface QueueTask {
  taskId: string;
  project: string;
  projectPath: string;
  skill: string;
  issueNumber: number;
  chatId: string;
  enqueuedAt?: string;
}

interface BranchState {
  originalBranch: string;
  hasStash: boolean;
}

const QUEUE_FILE = "/tmp/issue-bot-queue.json";

export class CommandQueue {
  private queue: QueueTask[] = [];
  private running: QueueTask | null = null;
  private branchState: BranchState | null = null;
  private executeHandler?: (task: QueueTask) => Promise<void>;
  private sessionStore: SessionStore;

  constructor(sessionStore: SessionStore) {
    this.sessionStore = sessionStore;
    this.restore();
  }

  /** 註冊任務執行回呼 */
  onExecute(handler: (task: QueueTask) => Promise<void>): void {
    this.executeHandler = handler;
  }

  /** 加入佇列，回傳佇列中的位置（0 = 立即執行） */
  enqueue(task: QueueTask): number {
    task.enqueuedAt = new Date().toISOString();
    this.queue.push(task);
    this.persist();

    if (!this.running) {
      this.executeNext();
      return 0;
    }
    return this.queue.length - 1;
  }

  /** 目前執行中的任務 */
  current(): QueueTask | null {
    return this.running;
  }

  /** 等待中的任務 */
  pending(): QueueTask[] {
    return this.queue.filter((t) => t.taskId !== this.running?.taskId);
  }

  /** 標記任務完成，執行下一個 */
  complete(taskId: string): void {
    // 還原分支
    if (this.branchState && this.running) {
      this.restoreBranch(this.running.projectPath);
    }

    this.queue = this.queue.filter((t) => t.taskId !== taskId);
    this.running = null;
    this.branchState = null;
    this.persist();

    // 自動執行下一個
    if (this.queue.length > 0) {
      this.executeNext();
    }
  }

  private async executeNext(): Promise<void> {
    if (this.queue.length === 0 || this.running) return;

    const task = this.queue[0];
    this.running = task;

    // 安全切換分支
    this.branchState = this.safeBranchSwitch(task.projectPath, task.taskId);

    // 建立 issue 分支
    execSync(`git checkout master && git pull origin master`, {
      cwd: task.projectPath,
      encoding: "utf-8",
      shell: "/bin/zsh",
    });

    this.persist();

    if (this.executeHandler) {
      await this.executeHandler(task);
    }
  }

  private safeBranchSwitch(projectPath: string, taskId: string): BranchState {
    const originalBranch = execSync("git rev-parse --abbrev-ref HEAD", {
      cwd: projectPath,
      encoding: "utf-8",
    }).trim();

    const status = execSync("git status --porcelain", {
      cwd: projectPath,
      encoding: "utf-8",
    }).trim();
    const hasChanges = status.length > 0;

    if (hasChanges) {
      execSync(`git stash push -m "issue-bot:${taskId}"`, {
        cwd: projectPath,
        encoding: "utf-8",
      });
    }

    return { originalBranch, hasStash: hasChanges };
  }

  private restoreBranch(projectPath: string): void {
    if (!this.branchState) return;

    try {
      execSync(`git checkout ${this.branchState.originalBranch}`, {
        cwd: projectPath,
        encoding: "utf-8",
      });

      if (this.branchState.hasStash) {
        execSync("git stash pop", { cwd: projectPath, encoding: "utf-8" });
      }
    } catch (e) {
      console.error("Failed to restore branch:", e);
    }
  }

  private persist(): void {
    writeFileSync(QUEUE_FILE, JSON.stringify({
      queue: this.queue,
      running: this.running?.taskId ?? null,
      branchState: this.branchState,
    }, null, 2));
  }

  private restore(): void {
    if (!existsSync(QUEUE_FILE)) return;
    try {
      const data = JSON.parse(readFileSync(QUEUE_FILE, "utf-8"));
      this.queue = data.queue ?? [];
      this.branchState = data.branchState ?? null;
      // running 任務在重啟後不自動恢復（需手動），避免狀態不一致
      console.log(`Queue restored: ${this.queue.length} task(s)`);
    } catch {
      console.warn("Failed to restore queue, starting fresh.");
    }
  }
}
```

## 6. 自動合入 master 邏輯（v2+）

### 6.1 流程圖

```mermaid
flowchart TD
    PR["PR 已建立"] --> ReadReview["讀取 Review 結果"]
    ReadReview --> CheckCritical{"Critical > 0?"}
    CheckCritical -->|是| Block["不合入，通知修復"]
    CheckCritical -->|否| CheckComplexity{"複雜度?"}
    CheckComplexity -->|S 或 M| CheckWarning{"Warning > 0?"}
    CheckComplexity -->|L 或 XL| AskUser["Channel 通知\n完整摘要，詢問確認"]
    CheckWarning -->|0| AutoMerge["自動 gh pr merge --squash"]
    CheckWarning -->|> 0| AskWarning["Channel 通知\nWarning 列表，詢問確認"]
    AskUser -->|核准| AutoMerge
    AskUser -->|拒絕| Skip["不合入"]
    AskWarning -->|核准| AutoMerge
    AskWarning -->|拒絕| Skip
    AutoMerge --> Notify["Channel 通知合入成功"]
    AutoMerge --> CleanBranch["刪除遠端分支"]
```

### 6.2 判斷條件表

| 複雜度 | Review 結果 | 動作 |
|--------|------------|------|
| S / M | 0 Critical, 0 Warning | 自動 `gh pr merge --squash` |
| S / M | 0 Critical, N Warning | Channel 通知 Warning 列表，詢問確認 |
| L / XL | 任何 | Channel 通知完整摘要，詢問確認 |
| 任何 | 有 Critical | 不合入，通知修復 |

### 6.3 程式碼範例

```typescript
// tools/issue-bot/src/auto_merge.ts
import { execSync } from "child_process";
import type { ChannelAdapter, Button } from "./gateway/adapter";

interface ReviewResult {
  complexity: "S" | "M" | "L" | "XL";
  criticalCount: number;
  warningCount: number;
  warnings: string[];
  summary: string;
}

interface MergeDecision {
  action: "auto_merge" | "ask_user" | "block";
  reason: string;
}

export function decideMerge(review: ReviewResult): MergeDecision {
  if (review.criticalCount > 0) {
    return {
      action: "block",
      reason: `${review.criticalCount} critical issue(s) found — must fix before merge`,
    };
  }

  const isSimple = review.complexity === "S" || review.complexity === "M";

  if (isSimple && review.warningCount === 0) {
    return {
      action: "auto_merge",
      reason: `${review.complexity} complexity, clean review — auto-merging`,
    };
  }

  return {
    action: "ask_user",
    reason: isSimple
      ? `${review.warningCount} warning(s) found`
      : `${review.complexity} complexity requires manual approval`,
  };
}

export async function executeMerge(
  projectPath: string,
  prNumber: number,
  adapter?: ChannelAdapter,
  chatId?: string
): Promise<boolean> {
  try {
    execSync(`gh pr merge ${prNumber} --squash --delete-branch`, {
      cwd: projectPath,
      encoding: "utf-8",
      timeout: 30000,
    });

    if (adapter && chatId) {
      await adapter.sendText(chatId, `PR #${prNumber} merged successfully.`);
    }
    return true;
  } catch (e: any) {
    if (adapter && chatId) {
      await adapter.sendText(chatId, `Merge failed: ${e.message}`);
    }
    return false;
  }
}

export async function handleAutoMerge(
  review: ReviewResult,
  projectPath: string,
  prNumber: number,
  adapter: ChannelAdapter,
  chatId: string
): Promise<void> {
  const decision = decideMerge(review);

  switch (decision.action) {
    case "auto_merge":
      await adapter.sendText(chatId, `Auto-merge: ${decision.reason}`);
      await executeMerge(projectPath, prNumber, adapter, chatId);
      break;

    case "ask_user": {
      const detail = review.warnings.length > 0
        ? `\n\nWarnings:\n${review.warnings.map((w) => `- ${w}`).join("\n")}`
        : "";
      const buttons: Button[][] = [
        [
          { text: "Merge", callbackData: `merge_approve:${prNumber}` },
          { text: "Skip", callbackData: `merge_reject:${prNumber}` },
        ],
      ];
      await adapter.sendButtons(
        chatId,
        `**PR #${prNumber}** — ${decision.reason}${detail}\n\n${review.summary}`,
        buttons
      );
      break;
    }

    case "block":
      await adapter.sendText(
        chatId,
        `**PR #${prNumber} blocked** — ${decision.reason}\nPlease fix and re-run.`
      );
      break;
  }
}
```

## 7. 多專案支援（v2+）

### 7.1 projects.yaml 格式

```yaml
# ~/.config/issue-bot/projects.yaml

defaults:
  merge_strategy: squash
  auto_merge_complexity: ["S", "M"]
  telegram_chat_id: 123456789
  branch_prefix: "issue"

projects:
  eatdiary:
    path: /Users/jasonwu512/projects/2026/eatDiary/eatDiary-dev2
    repo: buildPolis/eatDiary
    default_labels: []
    branch_prefix: issue
    commands:
      analyze: flutter analyze
      build: flutter packages pub run build_runner build
      test: flutter test

  eatdiary-backend:
    path: /Users/jasonwu512/projects/2026/eatDiary/eatDiary-dev2/lib_backend
    repo: buildPolis/eatDiary
    default_labels: ["backend"]
    branch_prefix: backend
    commands:
      analyze: go vet ./...
      build: go build .
      test: go test ./...

  another-project:
    path: /Users/jasonwu512/projects/2026/another
    repo: user/another-repo
    default_labels: []
    commands:
      analyze: npm run lint
      build: npm run build
      test: npm test
```

### 7.2 設定讀取邏輯

```typescript
// tools/issue-bot/src/config.ts
import { readFileSync } from "fs";
import { parse } from "yaml";
import path from "path";
import os from "os";

export interface ProjectConfig {
  path: string;
  repo: string;
  default_labels: string[];
  branch_prefix: string;
  commands: {
    analyze: string;
    build: string;
    test: string;
  };
}

export interface BotConfig {
  defaults: {
    merge_strategy: string;
    auto_merge_complexity: string[];
    telegram_chat_id: number;
    branch_prefix: string;
  };
  projects: Record<string, ProjectConfig>;
}

const CONFIG_PATH = path.join(
  os.homedir(),
  ".config",
  "issue-bot",
  "projects.yaml"
);

export function loadConfig(): BotConfig {
  const raw = readFileSync(CONFIG_PATH, "utf-8");
  const config: BotConfig = parse(raw);

  // 套用 defaults 到各專案
  for (const [, project] of Object.entries(config.projects)) {
    if (!project.branch_prefix) {
      project.branch_prefix = config.defaults.branch_prefix;
    }
  }

  return config;
}

export function getProject(
  config: BotConfig,
  key: string
): ProjectConfig | undefined {
  return config.projects[key];
}

export function listProjects(config: BotConfig): string[] {
  return Object.keys(config.projects);
}
```

### 7.3 Bot 指令的專案路由

所有 Bot 指令的第一個參數都是 `<project>`，Bot 根據 `projects.yaml` 路由到對應的目錄：

```
/work eatdiary 71       → cd /Users/.../eatDiary-dev2 && claude -p "/work-issue 71"
/work another-project 5 → cd /Users/.../another      && claude -p "/work-issue 5"
```

若專案不存在，回覆 `Unknown project: <key>`。

## 8. Session 持久化與記憶（v3 新增）

### 8.1 設計理念

v2 每次 `claude -p` 都是全新 session，不保留任何歷史。
v3 參考 OpenClaw 的 **JSONL Transcripts + MEMORY.md** 模式，實作跨 session 的知識累積。

```
tools/issue-bot/data/
├── sessions/
│   ├── <task_id>.jsonl        # 每次任務的事件記錄
│   └── ...
├── memory/
│   ├── eatdiary.md            # per-project 累積知識
│   └── another-project.md
└── queue.json                 # 任務佇列持久化
```

### 8.2 JSONL 事件記錄

每次任務執行時，所有事件寫入 `<task_id>.jsonl`：

```jsonl
{"type":"start","skill":"work-issue","project":"eatdiary","issue":71,"ts":"2026-03-06T10:00:00Z"}
{"type":"stdout","data":"Phase 1: Reading issue...","ts":"2026-03-06T10:00:05Z"}
{"type":"gate","gate":"GATE_1","action":"approve","ts":"2026-03-06T10:02:30Z"}
{"type":"stdout","data":"Phase 4: Implementing...","ts":"2026-03-06T10:03:00Z"}
{"type":"gate","gate":"GATE_2","action":"approve","ts":"2026-03-06T10:15:00Z"}
{"type":"merge","pr":42,"action":"auto_merge","ts":"2026-03-06T10:16:00Z"}
{"type":"complete","exitCode":0,"ts":"2026-03-06T10:16:05Z"}
```

### 8.3 Project Memory

每個專案維護一份 Markdown 記憶檔，在任務完成後自動追加摘要：

```markdown
<!-- tools/issue-bot/data/memory/eatdiary.md -->

# eatDiary 專案知識

## Issue #71 — 修正 restaurant 搜尋 bug (2026-03-06)
- 複雜度: M
- 影響: `lib/feat/restaurant/domain/use_cases/search_restaurant.dart`, `lib/feat/restaurant/presentation/bloc/`
- 關鍵發現: 搜尋 query 未做 URL encode，導致含空格的搜尋詞回傳空結果
- PR: #42 (auto-merged)

## Issue #68 — 新增飲品記錄功能 (2026-03-04)
- 複雜度: L
- 影響: 新增 `lib/feat/drink/` 模組、更新 DI、新增路由
- 關鍵發現: PocketBase drink_records collection 需先建立 migration
- PR: #40
```

### 8.4 SessionStore 實作

```typescript
// tools/issue-bot/src/session_store.ts
import { existsSync, mkdirSync, appendFileSync, readFileSync, readdirSync } from "fs";
import path from "path";
import type { BotConfig } from "./config";

export interface TaskSession {
  taskId: string;
  project: string;
  issue: number;
  skill: string;
  startedAt: string;
  completedAt?: string;
  exitCode?: number;
  status: "running" | "completed" | "failed" | "cancelled";
  events: SessionEvent[];
}

export interface SessionEvent {
  type: string;
  data?: string;
  ts: string;
  [key: string]: unknown;
}

export class SessionStore {
  private dataDir: string;
  private sessionsDir: string;
  private memoryDir: string;
  private sessions = new Map<string, TaskSession>();

  constructor(config: BotConfig) {
    // 預設在 tools/issue-bot/data/
    this.dataDir = process.env.ISSUE_BOT_DATA_DIR
      ?? path.join(__dirname, "..", "data");
    this.sessionsDir = path.join(this.dataDir, "sessions");
    this.memoryDir = path.join(this.dataDir, "memory");
    mkdirSync(this.sessionsDir, { recursive: true });
    mkdirSync(this.memoryDir, { recursive: true });
  }

  create(session: TaskSession): void {
    this.sessions.set(session.taskId, session);
    this.appendToFile(session.taskId, {
      type: "start",
      skill: session.skill,
      project: session.project,
      issue: session.issue,
      ts: session.startedAt,
    });
  }

  appendEvent(taskId: string, event: SessionEvent): void {
    const session = this.sessions.get(taskId);
    if (session) {
      session.events.push(event);
    }
    this.appendToFile(taskId, event);
  }

  complete(taskId: string, exitCode: number): void {
    const session = this.sessions.get(taskId);
    if (!session) return;

    session.completedAt = new Date().toISOString();
    session.exitCode = exitCode;
    session.status = exitCode === 0 ? "completed" : "failed";

    this.appendToFile(taskId, {
      type: "complete",
      exitCode,
      ts: session.completedAt,
    });
  }

  /** 取得最近 N 筆 session 摘要 */
  recent(n: number): TaskSession[] {
    const files = readdirSync(this.sessionsDir)
      .filter((f) => f.endsWith(".jsonl"))
      .sort()
      .reverse()
      .slice(0, n);

    return files.map((f) => {
      const lines = readFileSync(path.join(this.sessionsDir, f), "utf-8")
        .trim()
        .split("\n");
      const first = JSON.parse(lines[0]);
      const last = JSON.parse(lines[lines.length - 1]);
      return {
        taskId: f.replace(".jsonl", ""),
        project: first.project ?? "",
        issue: first.issue ?? 0,
        skill: first.skill ?? "",
        startedAt: first.ts,
        completedAt: last.type === "complete" ? last.ts : undefined,
        exitCode: last.exitCode,
        status: last.type === "complete"
          ? (last.exitCode === 0 ? "completed" : "failed")
          : "running",
        events: [],
      };
    });
  }

  /** 追加摘要到 project memory */
  appendProjectMemory(project: string, summary: string): void {
    const memoryFile = path.join(this.memoryDir, `${project}.md`);
    if (!existsSync(memoryFile)) {
      appendFileSync(memoryFile, `# ${project} 專案知識\n\n`);
    }
    appendFileSync(memoryFile, summary + "\n\n");
  }

  /** 讀取 project memory（可注入到 claude -p prompt） */
  getProjectMemory(project: string): string {
    const memoryFile = path.join(this.memoryDir, `${project}.md`);
    if (!existsSync(memoryFile)) return "";
    return readFileSync(memoryFile, "utf-8");
  }

  private appendToFile(taskId: string, data: Record<string, unknown>): void {
    const filePath = path.join(this.sessionsDir, `${taskId}.jsonl`);
    appendFileSync(filePath, JSON.stringify(data) + "\n");
  }
}
```

### 8.5 注入歷史 Context 到 claude -p

在 `runner.ts` 啟動 `claude -p` 時，可選擇性注入 project memory：

```typescript
// runner.ts（修改 prompt 建構邏輯）
const memory = sessionStore.getProjectMemory(options.project);
const contextPrefix = memory
  ? `以下是此專案的歷史知識，供參考：\n\n${memory}\n\n---\n\n`
  : "";

const prompt = `${contextPrefix}/${skill} ${issueNumber}`;
```

這讓 Claude 能利用過去的任務經驗，避免重複踩坑。

## 9. 觸發方式

### 9.1 Channel 觸發（Telegram / Discord / ...）

透過 Channel Adapter 接收指令，Bot 在背景啟動 `claude -p`：

```
/assess eatdiary 71    → queue → claude -p "/assess-issue 71"
/work eatdiary 71      → queue → claude -p "/work-issue 71"
```

Bot 常駐於本地機器，即使人不在電腦前也能透過手機操作。

### 9.2 手動 CLI 觸發

最直接的使用方式：

```bash
# 唯讀分析
claude /assess-issue 71

# 完整實作
claude /work-issue 71

# 只產出計畫，不實作
claude /work-issue 71 --plan-only
```

### 9.3 cron + claude -p 排程

設定 cron job 定期輪詢帶有特定 label 的 issue：

```bash
#!/bin/bash
# scripts/auto_assess_issues.sh
# 用法：加入 crontab，例如每小時檢查一次
# 0 * * * * /path/to/eatDiary-dev2/scripts/auto_assess_issues.sh

set -euo pipefail

PROJECT_DIR="$(cd "$(dirname "$0")/.." && pwd)"
cd "$PROJECT_DIR"

LOG_FILE="$PROJECT_DIR/logs/auto_assess_$(date +%Y%m%d).log"
mkdir -p "$(dirname "$LOG_FILE")"

echo "[$(date)] Checking for auto-assess issues..." >> "$LOG_FILE"

# 取得帶有 auto-assess label 的 open issues
ISSUES=$(gh issue list --label "auto-assess" --state open --json number,title --jq '.[].number')

if [ -z "$ISSUES" ]; then
  echo "[$(date)] No issues found." >> "$LOG_FILE"
  exit 0
fi

for ISSUE_NUM in $ISSUES; do
  echo "[$(date)] Processing issue #$ISSUE_NUM..." >> "$LOG_FILE"

  # 檢查是否已有分析報告
  HAS_REPORT=$(gh issue view "$ISSUE_NUM" --json comments \
    --jq '.comments[].body | select(contains("<!-- auto-assess -->"))' | head -1)

  if [ -n "$HAS_REPORT" ]; then
    echo "[$(date)] Issue #$ISSUE_NUM already assessed, skipping." >> "$LOG_FILE"
    continue
  fi

  # 使用 claude -p 非互動模式執行分析
  claude -p "/assess-issue $ISSUE_NUM" >> "$LOG_FILE" 2>&1

  # 移除 label（避免重複觸發）
  gh issue edit "$ISSUE_NUM" --remove-label "auto-assess"

  echo "[$(date)] Issue #$ISSUE_NUM assessed." >> "$LOG_FILE"
done
```

### 9.4 GitHub Label 混合觸發

GitHub Action 偵測 label → 發送通知 → 本地手動或自動執行：

```yaml
# .github/workflows/issue-notify.yml
name: Issue Auto-Assess Notification
on:
  issues:
    types: [labeled]

jobs:
  notify:
    if: contains(github.event.label.name, 'auto-assess') || contains(github.event.label.name, 'auto-work')
    runs-on: ubuntu-latest
    steps:
      - name: Send notification
        run: |
          curl -s \
            -H "Title: eatDiary Issue #${{ github.event.issue.number }}" \
            -H "Tags: robot" \
            -d "Label: ${{ github.event.label.name }} - ${{ github.event.issue.title }}" \
            https://ntfy.sh/eatdiary-issues
```

## 10. Token 防護機制

| # | 防線 | 機制 | 說明 |
|---|------|------|------|
| 1 | Label 觸發 | 僅特定 label 啟動 | 避免所有 issue 都觸發 |
| 2 | 已分析偵測 | 檢查 `<!-- auto-assess -->` | 避免重複分析同一 issue |
| 3 | GATE 1 | 使用者確認計畫 | 在消耗大量 token 前攔截 |
| 4 | GATE 2 | 使用者確認 review | 在 push 前確認品質 |
| 5 | GATE 3 | 使用者確認 PR | 在建立 PR 前最終確認 |
| 6 | --plan-only | 僅產出計畫 | 低成本試探性分析 |
| 7 | XL 拆分 | XL 複雜度自動拆分 | 避免單次消耗過多 token |
| 8 | Command Queue | 序列化執行 | 避免併發衝突與重複浪費 |
| 9 | Session Memory | 注入歷史 context | 減少重複探索已知模式 |

**Max plan 使用者**：Claude Max plan 提供無限量使用，token 防護主要目的轉為**品質控管**而非成本控制。

## 11. 與現有 review-branch Skill 的整合

`/work-issue` 的 Phase 5 直接引用 `review-branch` skill 的所有審查標準：

| 審查項目 | review-branch | /work-issue Phase 5 |
|---------|--------------|-------------------|
| Correctness | v | v |
| Security | v | v |
| Architecture | v | v |
| State Management | v | v |
| Code Quality | v | v |
| Project Rules | v | v |
| Edge Cases | v | v |
| UI/UX | v | v |
| Operation Logic | v | v |

兩者的差異：
- `review-branch`：審查已完成的 branch，產出 review 報告
- `/work-issue` Phase 5：在自動實作後進行自我審查，發現問題可自動修復

## 12. CLAUDE.md 建議新增內容

以下內容建議新增至 `CLAUDE.md`：

```markdown
## Issue 自動化 Skills

### 可用 Skills
- `/assess-issue <number>` — 唯讀分析 issue，評估複雜度，發布計畫到 issue comment
- `/work-issue <number> [--plan-only]` — 完整實作流程：分析 → 計畫 → 實作 → review → PR

### Issue Bot（Gateway 架構）
- Bot 常駐於本地，透過 `tools/issue-bot/` 管理
- 設定檔：`~/.config/issue-bot/projects.yaml`
- 架構：Channel Adapter（Telegram/Discord）→ Command Queue → GATE HTTP Server
- 可用指令：`/new_issue`、`/assess`、`/work`、`/status`、`/queue`、`/projects`、`/cancel`、`/history`
- GATE 確認：透過 HTTP (:7777) 即時通訊，非 file-based polling
- Session 記錄：`tools/issue-bot/data/sessions/` (JSONL) + `data/memory/` (Markdown)

### 自動合入規則
| 複雜度 | Review 結果 | 動作 |
|--------|------------|------|
| S / M | 0 Critical, 0 Warning | 自動 squash merge |
| S / M | 有 Warning | Channel 詢問 |
| L / XL | 任何 | Channel 詢問 |
| 任何 | 有 Critical | 不合入 |

### GitHub Label 觸發
| Label | 動作 | 對應 Skill |
|-------|------|-----------|
| `auto-assess` | 自動分析，產出計畫 | /assess-issue |
| `auto-work` | 完整自動實作流程 | /work-issue |

### 複雜度分級
| 等級 | 估計檔案數 | 說明 |
|------|-----------|------|
| S | 1-3 | 單一功能修改 |
| M | 4-8 | 跨模組修改 |
| L | 9-15 | 新增 feature 模組 |
| XL | 16+ | 跨多模組重構（需拆分） |

### 多專案設定
- 設定路徑：`~/.config/issue-bot/projects.yaml`
- 每個專案定義：path、repo、commands（analyze/build/test）
```

## 13. 優勢與限制

**優勢**：
- 原生整合 CLAUDE.md / skills 生態，無需重複定義規則
- 完整 Flutter 工具鏈（flutter analyze、build_runner、test）
- 即時回饋，可在終端互動調整
- 三道 GATE 確保品質與安全
- review-branch 審查標準直接複用
- Max plan 無限量使用
- **Gateway 抽象**：Channel Adapter 解耦 messaging 平台，未來可擴展 Discord/LINE/Slack
- **Command Queue**：支援排隊、狀態查詢、意外重啟恢復，不再只能拒絕
- **HTTP GATE**：即時回應（~50ms），取代 file-based 2 秒輪詢
- **Session 持久化**：跨 session 累積專案知識，減少重複探索
- **動態工具生成**：LLM 可自行撰寫輔助腳本，不受預定義工具限制
- **隨時隨地操作**：透過 Telegram/Discord 手機觸發任務、審核 GATE
- **多專案統一管理**：單一 Bot 管理多個 repo
- **自動合入**：S/M 複雜度 + 乾淨 review → 零人工 merge

**限制**：
- 需要本地機器運行 Claude Code CLI
- Token 消耗在個人帳號（Max plan 無限制則此項不成問題）
- cron 模式下機器需持續開機
- **需常駐 Bot 服務**：需透過 pm2/launchd 保持運行
- **序列化執行**：Command Queue 逐一處理，高峰時任務排隊（參考 OpenClaw：序列化是刻意設計，避免 git 衝突）
- **GATE HTTP port 占用**：:7777 需確保不與其他服務衝突
- **Session Memory 膨脹**：長期使用後 JSONL 和 memory.md 需定期清理

## 14. 方案比較摘要

| 比較項目 | Copilot SDK 方案 | 本地 Claude Code 方案 |
|---------|-----------------|---------------------|
| 執行環境 | 雲端 / VPS / 本地 server | 本地開發機 |
| LLM 選擇 | Copilot 內建模型或 BYOK | Claude（Max plan 無限量） |
| Flutter 工具鏈 | 需額外配置（本地 server 才有） | 直接使用 |
| 與 CLAUDE.md 整合 | 需手動注入 system prompt | 原生整合 |
| 自動化程度 | 全自動（webhook 觸發） | 半自動 + Channel Bot |
| 自動合入 | 需自行實作 | 內建（依複雜度判斷） |
| 遠端操作 | 天然支援（雲端） | Channel Adapter（Telegram 等） |
| 多專案支援 | 需自行實作路由 | projects.yaml 設定 |
| 多 Channel 支援 | 需自行實作 | Gateway + ChannelAdapter 介面 |
| 任務佇列 | 需自行實作 | Command Queue 內建 |
| Session 記憶 | 需自行實作 | JSONL + MEMORY.md |
| 初始設置成本 | 高（webhook server + tool 定義） | 中（SKILL.md + Bot + Gateway） |
| 月費估算 | $39+ 或 API 費用 | Claude Max plan 費用 |
| 離線可用 | 否 | 否（需 API） |
| 穩定性 | Technical Preview | 穩定（GA） |
| 架構參考 | GitHub Copilot SDK | OpenClaw Gateway 模式 |
| 適合場景 | 團隊協作、CI/CD 整合 | 個人開發、快速迭代 |

## 15. OpenClaw 設計參考

本方案 v3 的設計靈感來自 [OpenClaw](https://github.com/openclaw/openclaw)（250K+ stars），
以下整理借鏡的核心概念與取捨：

| OpenClaw 概念 | 本方案採納程度 | 說明 |
|---|---|---|
| Gateway（多 Channel 統一入口） | 完整採納 | `ChannelAdapter` 介面 + `TelegramAdapter` 實作 |
| Command Queue（序列化執行） | 完整採納 | 取代 lock 檔案，支援排隊 + 持久化 |
| JSONL Transcripts + MEMORY.md | 完整採納 | `SessionStore` 記錄 + project memory 注入 |
| Pi Agent（LLM 寫自己的 tool） | 部分採納 | Phase 4 允許動態腳本，但依賴 Claude Code 原生能力 |
| Gateway WebSocket IPC | 簡化採用 | 用 local HTTP long-poll 取代完整 WebSocket |
| Skill as Markdown | 已有 | Claude Code 的 `.claude/skills/` 與 OpenClaw 不謀而合 |
| 完整 Agentic Loop（多輪推理） | 未採納 | 依賴 `claude -p` 內建的 agentic loop，不重新實作 |
| Web UI Dashboard | 未採納 | 以 Telegram 為主要介面，保持輕量 |

**核心取捨**：本方案不重新造一個 OpenClaw，而是**以 Claude Code CLI 為 Agent Runtime，借用 OpenClaw 的 Gateway/Queue/Memory 模式作為外圍基礎設施**。這保留了 Claude Code 原生整合 CLAUDE.md 的最大優勢，同時補足了 v2 在 IPC、佇列、記憶方面的不足。
