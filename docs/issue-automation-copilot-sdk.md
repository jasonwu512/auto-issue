# GitHub Issue 自動化 — Copilot SDK 方案

**日期**: 2026-03-06
**狀態**: 設計規劃
**相關文件**: docs/plans/issue-automation-claude-code.md

## 1. 概述

GitHub Copilot SDK（2026-01 Technical Preview）是 GitHub 官方推出的 Agent 開發框架，允許開發者建立自訂 AI Agent，透過 tool loop 機制自動完成任務。

核心能力：
- **Planner**: 根據 system prompt + user message 產生執行計畫
- **Tool Loop**: 自動呼叫已註冊的 tools，迭代直到任務完成
- **Runtime**: 管理 session、context、tool 執行與錯誤處理

支援語言：TypeScript、Python、Go、.NET

本方案將 Copilot SDK 應用於 GitHub Issue 自動化：當 issue 被標記特定 label 時，自動分析 codebase、評估複雜度、產出實作計畫並回寫至 issue comment。

## 2. 架構概念圖

```mermaid
flowchart TD
    A["GitHub Issue 異動\n（加上 label）"] --> B["GitHub Webhook\n(issues.labeled)"]
    B --> C["Node.js Express Server\n（驗證 signature）"]
    C --> D["Copilot SDK Agent Session"]
    D --> T1["Tool: read_file\n讀取專案檔案"]
    D --> T2["Tool: search_codebase\n搜尋程式碼"]
    D --> T3["Tool: run_flutter_analyze\n執行靜態分析"]
    D --> T4["Tool: gh_issue_comment\n回寫分析結果"]
    T1 & T2 & T3 & T4 --> E["GitHub Issue Comment\n（結構化分析報告）"]
```

## 3. 認證與計費

### 3.1 Copilot Pro+ 訂閱（Premium Requests）

- 透過 GitHub token 認證，扣 premium request 配額
- 可選用 Claude Opus 4、o3 等高階模型
- 每月 1,500 premium requests（Pro+ 方案）
- 超額後降級至基礎模型或暫停服務

```typescript
import { CopilotSDK } from "@github/copilot-sdk";

const sdk = new CopilotSDK({
  auth: {
    type: "github-token",
    token: process.env.GITHUB_TOKEN,
  },
  model: "claude-opus-4", // 扣 premium request
});
```

### 3.2 BYOK（Bring Your Own Key）

- 自帶 Anthropic API key，不走 GitHub 計費
- 完全按 token 量計費，無配額限制
- 需自行管理 API key 安全與成本控制

```typescript
import { CopilotSDK } from "@github/copilot-sdk";

const sdk = new CopilotSDK({
  auth: {
    type: "byok",
    provider: "anthropic",
    apiKey: process.env.ANTHROPIC_API_KEY,
  },
  model: "claude-opus-4",
});
```

## 4. 成本分析

| 項目 | Copilot Pro+ | BYOK Anthropic |
|------|-------------|----------------|
| 月費 | $39/月 | $0 |
| 單次成本 | 扣 premium request（1,500/月） | ~$0.015-0.075 / 1K tokens |
| 每月 30 issue 估算 | 可能超配額（每次 ~5-10 requests） | ~$15-45 |
| Tool loop 每輪計費 | 可能各算一次 request | 按 token 計費 |
| 模型選擇彈性 | 限 GitHub 提供的模型 | 任意 Anthropic 模型 |
| 超額處理 | 降級或暫停 | 持續按量計費 |

**建議**：個人開發者使用 BYOK 較划算，團隊可評估 Pro+ 的配額是否足夠。

## 5. 核心程式碼範例

### 5.1 SDK 初始化

```typescript
// src/agent.ts
import { CopilotSDK, Agent } from "@github/copilot-sdk";
import { tools } from "./tools";
import { systemPrompt } from "./prompts";

const sdk = new CopilotSDK({
  auth: {
    type: "byok",
    provider: "anthropic",
    apiKey: process.env.ANTHROPIC_API_KEY,
  },
  model: "claude-opus-4",
});

export function createIssueAgent(): Agent {
  return sdk.createAgent({
    name: "eatdiary-issue-analyzer",
    systemPrompt,
    tools,
    maxIterations: 15,
  });
}
```

### 5.2 自訂 Tool 定義

```typescript
// src/tools.ts
import { Tool } from "@github/copilot-sdk";
import { execSync } from "child_process";
import * as fs from "fs";
import * as path from "path";

const PROJECT_ROOT = process.env.PROJECT_ROOT || "/app/eatDiary-dev2";

export const tools: Tool[] = [
  // Tool 1: 讀取專案檔案
  {
    name: "read_file",
    description: "讀取專案中的檔案內容",
    parameters: {
      type: "object",
      properties: {
        file_path: {
          type: "string",
          description: "相對於專案根目錄的檔案路徑",
        },
      },
      required: ["file_path"],
    },
    handler: async ({ file_path }: { file_path: string }) => {
      const fullPath = path.resolve(PROJECT_ROOT, file_path);
      // 防止路徑穿越
      if (!fullPath.startsWith(PROJECT_ROOT)) {
        throw new Error("Access denied: path traversal detected");
      }
      return fs.readFileSync(fullPath, "utf-8");
    },
  },

  // Tool 2: 搜尋 codebase
  {
    name: "search_codebase",
    description: "在專案中搜尋符合 pattern 的檔案或內容",
    parameters: {
      type: "object",
      properties: {
        query: {
          type: "string",
          description: "搜尋關鍵字或正則表達式",
        },
        file_pattern: {
          type: "string",
          description: "檔案 glob pattern，例如 **/*.dart",
        },
      },
      required: ["query"],
    },
    handler: async ({
      query,
      file_pattern,
    }: {
      query: string;
      file_pattern?: string;
    }) => {
      const pattern = file_pattern || "**/*.dart";
      const cmd = `grep -rn --include="${pattern}" "${query}" ${PROJECT_ROOT}/lib/ | head -50`;
      return execSync(cmd, { encoding: "utf-8", timeout: 10000 });
    },
  },

  // Tool 3: 執行 Flutter 靜態分析
  {
    name: "run_flutter_analyze",
    description: "執行 flutter analyze 取得靜態分析結果",
    parameters: {
      type: "object",
      properties: {},
    },
    handler: async () => {
      try {
        return execSync("flutter analyze --no-pub 2>&1", {
          cwd: PROJECT_ROOT,
          encoding: "utf-8",
          timeout: 60000,
        });
      } catch (e: any) {
        return e.stdout || e.message;
      }
    },
  },

  // Tool 4: 回寫 GitHub Issue Comment
  {
    name: "gh_issue_comment",
    description: "在指定的 GitHub issue 上發布 comment",
    parameters: {
      type: "object",
      properties: {
        issue_number: {
          type: "number",
          description: "GitHub issue 編號",
        },
        body: {
          type: "string",
          description: "Comment 內容（Markdown 格式）",
        },
      },
      required: ["issue_number", "body"],
    },
    handler: async ({
      issue_number,
      body,
    }: {
      issue_number: number;
      body: string;
    }) => {
      const escaped = body.replace(/'/g, "'\\''");
      return execSync(
        `gh issue comment ${issue_number} --body '${escaped}'`,
        {
          cwd: PROJECT_ROOT,
          encoding: "utf-8",
          timeout: 15000,
        }
      );
    },
  },
];
```

### 5.3 Webhook Server

```typescript
// src/server.ts
import express from "express";
import crypto from "crypto";
import { createIssueAgent } from "./agent";

const app = express();
app.use(express.json());

const WEBHOOK_SECRET = process.env.GITHUB_WEBHOOK_SECRET!;
const TRIGGER_LABELS = ["auto-assess", "auto-work"];
const DAILY_LIMIT = 20;
let dailyCount = 0;

// 每日重置計數
setInterval(() => { dailyCount = 0; }, 24 * 60 * 60 * 1000);

// 驗證 GitHub webhook signature
function verifySignature(req: express.Request): boolean {
  const signature = req.headers["x-hub-signature-256"] as string;
  if (!signature) return false;
  const hmac = crypto.createHmac("sha256", WEBHOOK_SECRET);
  const digest = "sha256=" + hmac.update(JSON.stringify(req.body)).digest("hex");
  return crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(digest));
}

app.post("/webhook", async (req, res) => {
  // 1. 驗證 signature
  if (!verifySignature(req)) {
    return res.status(401).json({ error: "Invalid signature" });
  }

  // 2. 只處理 issues.labeled 事件
  const event = req.headers["x-github-event"];
  if (event !== "issues") {
    return res.status(200).json({ skipped: true });
  }

  const { action, issue, label } = req.body;
  if (action !== "labeled" || !TRIGGER_LABELS.includes(label?.name)) {
    return res.status(200).json({ skipped: true });
  }

  // 3. 檢查每日上限
  if (dailyCount >= DAILY_LIMIT) {
    console.warn(`Daily limit reached (${DAILY_LIMIT}), skipping issue #${issue.number}`);
    return res.status(200).json({ skipped: true, reason: "daily_limit" });
  }
  dailyCount++;

  // 4. 非同步處理（立即回應 webhook）
  res.status(202).json({ accepted: true, issue: issue.number });

  // 5. 啟動 Agent 分析
  try {
    const agent = createIssueAgent();
    const session = await agent.createSession();

    const userMessage = label.name === "auto-assess"
      ? `分析 GitHub Issue #${issue.number}，評估實作複雜度並產出計畫。\n\nIssue 標題: ${issue.title}\nIssue 內容:\n${issue.body}`
      : `根據 GitHub Issue #${issue.number} 進行完整實作。\n\nIssue 標題: ${issue.title}\nIssue 內容:\n${issue.body}`;

    await session.run(userMessage);
  } catch (error) {
    console.error(`Failed to process issue #${issue.number}:`, error);
  }
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Webhook server running on port ${PORT}`);
});
```

### 5.4 Issue 分析 Prompt 設計

```typescript
// src/prompts.ts
export const systemPrompt = `你是 eatDiary 專案的技術分析助手。

## 專案背景
- Flutter 專案，遵循 Clean Architecture
- 狀態管理：BLoC/Cubit + GetIt DI
- 錯誤處理：either_dart Either<Failure, Success> pattern
- 後端：PocketBase v0.29.3
- 日誌：Talker（禁止使用 print）
- 時間戳：UTC 儲存，前端轉 local
- i18n：雙語（zh/en）

## 專案結構
- lib/core/ — 共用服務、auth、DI、common UI
- lib/feat/ — 功能模組（domain/presentation/data）
- lib/routes/ — GoRouter 導航
- lib_backend/ — PocketBase 後端

## 分析任務
1. 使用 read_file 讀取相關程式碼
2. 使用 search_codebase 搜尋影響範圍
3. 評估複雜度（S/M/L/XL）
4. 產出結構化分析報告
5. 使用 gh_issue_comment 將報告發布到 issue

## 複雜度分級
| 等級 | 估計檔案數 | 說明 |
|------|-----------|------|
| S | 1-3 | 單一功能修改，不影響其他模組 |
| M | 4-8 | 跨模組修改，需更新 DI 註冊 |
| L | 9-15 | 新增 feature 模組，含 domain + presentation |
| XL | 16+ | 跨多模組重構，需拆分子任務 |

## 報告格式
使用 Markdown 格式，包含：影響範圍、複雜度分級、實作步驟、風險評估。`;
```

### 5.5 結果回寫 GitHub Issue Comment

```typescript
// src/utils/github.ts
import { execSync } from "child_process";

/**
 * 使用 gh CLI 回寫 issue comment
 * （也可改用 GitHub REST API + Octokit）
 */
export function postIssueComment(
  issueNumber: number,
  body: string,
  cwd: string
): void {
  // 方式 1: gh CLI
  const escaped = body.replace(/'/g, "'\\''");
  execSync(`gh issue comment ${issueNumber} --body '${escaped}'`, {
    cwd,
    encoding: "utf-8",
  });
}

/**
 * 方式 2: GitHub REST API（適合無 gh CLI 的環境）
 */
export async function postIssueCommentViaAPI(
  owner: string,
  repo: string,
  issueNumber: number,
  body: string
): Promise<void> {
  const response = await fetch(
    `https://api.github.com/repos/${owner}/${repo}/issues/${issueNumber}/comments`,
    {
      method: "POST",
      headers: {
        Authorization: `Bearer ${process.env.GITHUB_TOKEN}`,
        "Content-Type": "application/json",
        Accept: "application/vnd.github+json",
      },
      body: JSON.stringify({ body }),
    }
  );
  if (!response.ok) {
    throw new Error(`GitHub API error: ${response.status} ${response.statusText}`);
  }
}
```

### 5.6 完整流程串接

```mermaid
sequenceDiagram
    participant GH as GitHub
    participant WH as Express Server
    participant AG as Copilot SDK Agent
    participant CB as Codebase
    participant API as GitHub API

    GH->>WH: 1. Webhook POST (issues.labeled: auto-assess)
    WH->>WH: 2. 驗證 signature + 檢查 label + 每日配額
    WH->>AG: 3. 建立 Agent Session
    Note over AG: 注入 system prompt + user message

    loop Tool Loop
        AG->>CB: read_file (CLAUDE.md)
        CB-->>AG: 檔案內容
        AG->>CB: search_codebase (相關程式碼)
        CB-->>AG: 搜尋結果
        AG->>CB: read_file (受影響的檔案)
        CB-->>AG: 檔案內容
        AG->>CB: run_flutter_analyze (可選)
        CB-->>AG: 分析結果
    end

    AG->>API: gh_issue_comment (分析報告)
    API-->>GH: 4. 發布 Issue Comment
    Note over AG: 5. Session 結束
```

## 6. 部署方式

| 方式 | 成本 | 適合場景 | 說明 |
|------|------|---------|------|
| 本地 + ngrok | 免費 | 開發測試 | `ngrok http 3000` 產生公開 URL 供 webhook 使用 |
| VPS | $5-10/月 | 持久運行 | DigitalOcean / Linode，需自行維護 |
| 雲端 Function | 按量計費 | 低頻觸發 | AWS Lambda / GCP Cloud Run，冷啟動延遲 |

**本地 + ngrok 快速測試**：
```bash
# Terminal 1: 啟動 server
npm run dev

# Terminal 2: 啟動 ngrok
ngrok http 3000

# 在 GitHub repo Settings > Webhooks 設定 ngrok URL
# Payload URL: https://xxxx.ngrok.io/webhook
# Content type: application/json
# Secret: <your-webhook-secret>
# Events: Issues
```

## 7. Token / 配額管理策略

| 防線 | 機制 | 說明 |
|------|------|------|
| Label 觸發 | 僅 `auto-assess`、`auto-work` label 觸發 | 避免所有 issue 事件都消耗配額 |
| 每日上限 | `DAILY_LIMIT = 20` | 超過則跳過，隔日重置 |
| maxIterations | Agent `maxIterations: 15` | 限制單次 tool loop 迭代次數 |
| Tool timeout | 每個 tool 設定 timeout | 避免 hang 住消耗資源 |
| 配額用完 fallback | Copilot Pro+ 降級至基礎模型 | BYOK 無此問題 |
| 成本監控 | Anthropic Dashboard / GitHub Usage | 定期檢查用量 |

## 8. 與現有 CLAUDE.md 生態的整合難度

| 項目 | 難度 | 說明 |
|------|------|------|
| CLAUDE.md 規則 | 中 | 需手動擷取並注入 system prompt，無法自動讀取 |
| `.claude/skills/` | 高 | SDK 不認識 skill 格式，需重新實作為 tool |
| `flutter analyze` | 中 | 需在 server 本地安裝 Flutter SDK |
| `gh` CLI | 低 | server 環境可安裝 gh CLI |
| review-branch 邏輯 | 高 | 需將 SKILL.md 的審查標準轉譯為 prompt |
| 專案文件引用 | 中 | `@docs/claude/...` 引用需手動解析 |

**核心挑戰**：Copilot SDK 的 Agent 與 Claude Code CLI 是完全獨立的生態。CLAUDE.md 中的規則、skill 定義、allowed-tools 等都無法直接使用，需要在 system prompt 和 tool 定義中重新建構。

## 9. 優勢與限制

**優勢**：
- 雲端原生，可部署在任何 Node.js 環境
- GitHub 原生整合（webhook + API），事件驅動
- 不需本地機器持續運行
- 支援多模型切換（Claude Opus 4、o3 等）
- 適合團隊共用，不綁定個人開發環境

**限制**：
- Technical Preview 階段，API 可能變動
- 需手動複製 CLAUDE.md 知識到 system prompt
- 無法直接使用 `.claude/skills/` 生態
- Flutter 工具鏈需額外配置（除非 server 在本地）
- Premium request 配額有限（Pro+ 方案）
- 需額外維護 webhook server 基礎設施

## 10. 方案比較摘要

| 比較項目 | Copilot SDK 方案 | 本地 Claude Code 方案 |
|---------|-----------------|---------------------|
| 執行環境 | 雲端 / VPS / 本地 server | 本地開發機 |
| LLM 選擇 | Copilot 內建模型或 BYOK | Claude（Max plan 無限量） |
| Flutter 工具鏈 | 需額外配置（本地 server 才有） | 直接使用 |
| 與 CLAUDE.md 整合 | 需手動注入 system prompt | 原生整合 |
| 自動化程度 | 全自動（webhook 觸發） | 半自動（手動/cron/label） |
| 初始設置成本 | 高（webhook server + tool 定義） | 低（新增 2 個 SKILL.md） |
| 月費估算 | $39+ 或 API 費用 | Claude Max plan 費用 |
| 離線可用 | 否 | 否（需 API） |
| 穩定性 | Technical Preview | 穩定（GA） |
| 適合場景 | 團隊協作、CI/CD 整合 | 個人開發、快速迭代 |
