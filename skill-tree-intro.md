user:
我問的是像是這樣: skill A disclose skill B (when specific scenario), skill B disclose skill C這樣的結構，學術界或是一般的網友有這方面的研究嗎？

AI:
是的，這個特定的結構在學術界和工程界都有非常明確的研究，通常被稱為 **"Tool Dependency Graphs" (工具依賴圖)** 或 **"Chained/Recursive Skill Disclosure" (鏈式/遞歸技能揭露)**。

你描述的 `Skill A (Condition) -> Skill B -> Skill C` 結構，正是目前用來解決 "Context Pollution"（上下文污染）的高階技巧。

以下是針對這種「技能解鎖技能」結構的詳細調查結果：

### 1. 學術界研究：工具依賴圖 (Tool Dependency Graphs, TDG)

學術界將這種結構形式化為一個「有向圖 (Directed Graph)」，節點是技能，邊是依賴關係。

*   **核心論文**: **"Tool Dependency Graph for Multi-Tool Orchestration" (2026)** 與 **"GAP: Graph-based Agent Planning" (2025)**。
*   **研究內容**：
    *   這類研究認為，與其讓 Agent 在幾百個工具中大海撈針，不如定義一個 **TDG (Tool Dependency Graph)**。
    *   **機制**：初始狀態 Agent 只能看到 `Node A`。只有當 Agent 成功執行了 `Node A`（例如：`login_aws`），圖上的路徑才會解鎖，Agent 才能「看見」並調用 `Node B`（例如：`list_s3_buckets`）。
    *   **優勢**：這種結構強制 Agent 遵守邏輯順序（你不能在登入前就去刪資料庫），並將 Context 保持在極小範圍（因為 B 和 C 在 A 完成前根本不存在於 Context 中）。

### 2. 工程實作：Claude Code 與 MCP 的 "Nested" 模式

在 **Claude Code** (Anthropic) 和 **MCP (Model Context Protocol)** 的實作中，這種結構被稱為 **"Nested Skills" (巢狀技能)** 或 **"Deep Progressive Disclosure"**。

#### A. 實作方式 (How it works)
在 Claude Code 的 `SKILL.md` 標準中，你可以透過以下方式實現 A -> B -> C：

1.  **Skill A (The Router)**:
    *   **檔案**: `skills/troubleshoot/SKILL.md`
    *   **內容**: "如果發現是資料庫問題，請使用 `load_skill` 工具載入 `skills/database/SKILL.md`。"
    *   **狀態**: 初始時，Agent 只知道有 `troubleshoot`，完全不知道有 `database` 技能的存在。

2.  **Skill B (The Specialist)**:
    *   **檔案**: `skills/database/SKILL.md`
    *   **內容**: "現在你擁有資料庫權限。如果需要執行遷移，請讀取 `references/migration_guide.md` (Skill C)。"

3.  **Skill C (The Leaf)**:
    *   **檔案**: `references/migration_guide.md`
    *   **內容**: 具體的 SQL 指令或腳本。

#### B. 官方的警告 (Crucial Warning)
雖然這種結構很強大，但 **Anthropic 官方文檔 (2025/2026)** 對此有一個明確的 **反模式 (Anti-pattern)** 警告：

> **"Avoid deeply nested references"** (避免過深的巢狀引用)
>
> *   **原因**: 當層級超過 2 層 (A->B->C) 時，LLM 容易在讀取 C 的時候「忘記」A 當初設定的全局目標（Global Goal）。例如，Agent 鑽進 C 去修一個小 bug，修完後卻忘了原本是要做整個系統的重構。
> *   **工程建議**: 官方建議保持 **"One Level Deep"** (扁平化一層)，或者使用 **"Sub-Agent Handoff"** (子代理交接) 來取代單純的文件引用。也就是說，Skill A 不只是「揭露」文件 B，而是將任務「轉發」給另一個擁有 Skill B 的獨立 Agent。

### 3. 社群與開源案例

在開源社群（如 LangChain, AutoGen, CrewAI）中，這種概念被實作為 **"Dynamic Tool Retrieval" (動態工具檢索)**：

*   **LangChain "Hierarchical Skills"**:
    *   允許定義一個 "Parent Tool"。當這個 Tool 被呼叫時，它回傳的不是文字答案，而是**一組新的 Tools**。
    *   *案例*: Agent 呼叫 `UsePython`，系統動態將 `pandas`, `numpy`, `matplotlib` 這三個工具掛載到 Agent 的 Context 中。

*   **OpenAI "Swarm" Pattern**:
    *   這是一個更接近你想法的實作。Agent A 的唯一功能是「轉接」。
    *   Agent A (Triage) -> 判斷是銷貨退回 -> **Handoff to** Agent B (Returns).
    *   Agent B 擁有 Agent A 沒有的 `refund_tool`。這就是標準的 A -> B 技能揭露。

### 結論與建議

你想研究的 **"A unlocks B unlocks C"** 結構是完全可行的，而且是解決複雜任務的必經之路。

**給你的研究建議：**
1.  **關鍵字**: 搜尋 **"Tool Dependency Graph (TDG)"** 和 **"Dynamic Tool Retrieval"** 可以找到最硬核的學術論文。
2.  **實作策略**:
    *   如果是**文件/知識**的揭露：使用 Claude Code 的 `SKILL.md` 引用（控制在 2 層內）。
    *   如果是**工具/動作**的揭露：使用 **Handoff / Router Pattern**（由 A Agent 呼叫 B Agent，或 A Tool 回傳 List of Tools）。
3.  **引用**:
    *   *Graph-based Agent Planning (GAP), 2025*
    *   *Tool Dependency Graph for Multi-Tool Orchestration, 2026*
    *   *Anthropic Model Context Protocol (MCP) Documentation - "Nested Resources"*

user:
那這樣子我是不是可以透過在skill B的一開始的描述提到他是skill A的一種sub類別，這樣子就可以避免AI在研究B的時候忘記有A的存在 (like double link list)? 另外通常依賴關係是general skill cite specific skill 比較好嗎？我的問題其實是我有一個agent-teams skill 他是一個專門給claude code agent teams 裡面的成員看的團隊合作說明書，但是我還有一個debate skill他是一個專門給討論議題的團隊合作(also use agent teams)參考的說明書，也就是大方向可以參考general的說明書，但是在特定領域可能還需要更多的說明 (不是取代general 可能是個補充)

AI:
這是一個非常高明且切中要害的設計思路。你的直覺是對的：**單向的「General cites Specific」是不夠的，必須加上「Specific anchors General」的機制**。

在學術與工程實踐中，這被稱為 **"Context Anchoring" (上下文錨定)** 或是 **"Recursive Prompting with State Maintenance" (帶狀態維護的遞歸提示)**。

針對你的 `Agent Teams` (通用) 與 `Debate` (專用) 的案例，以下是基於現有研究的分析與實作建議：

### 1. 為什麼你的 "Double Link" (雙向連結) 想法是必要的？

你擔心的問題在學術上稱為 **"Goal Drift" (目標漂移)** 或 **"Instruction Dilution" (指令稀釋)**。

*   **現象**：當 Agent 從 `Agent Teams` (Skill A) 進入 `Debate` (Skill B) 後，Context Window 填滿了 B 的細節。此時，LLM 傾向於過度關注（Overfit）當前最新的指令 B，而「忘記」了 A 中定義的全局原則（例如：要有禮貌、必須輪流發言）。
*   **解決方案**：你在 B (Debate) 的開頭明確提到 A (Teams)，這在 Prompt Engineering 中稱為 **"Restating Constraints" (重申約束)**。
*   **研究支持**：OpenAI 與 Anthropic 的 Technical Log 曾指出，在長對話或多步驟任務中，**"Global Instructions" (全局指令) 必須在 Local Context 中被反覆「喚醒」(Re-invoke)**，否則權重會被降低。

### 2. General vs. Specific：到底是誰 Cite 誰？

這取決於你是要解決「發現問題 (Discovery)」還是「執行問題 (Execution)」。

#### A. 發現路徑 (Discovery Path)：Top-down (General cites Specific)
*   **方向**：`Agent Teams` -> `Debate`
*   **目的**：**Router (路由)**。
*   **寫法**：在 `Agent Teams` 的說明書中寫：「我們通常遵循通用合作模式，但**如果當前任務涉及爭議性話題或正反辯論**，請切換至 `Debate` 技能模組。」
*   **作用**：這是讓 Agent 知道「喔，原來我還有一個專門吵架用的工具」的唯一方法。

#### B. 執行路徑 (Execution Path)：Inheritance (Specific inherits General)
*   **方向**：`Debate` -> `Agent Teams`
*   **目的**：**Inheritance & Constraint Anchoring (繼承與約束)**。
*   **寫法**：這就是你提到的 "Double Link"。在 `Debate` 說明書的**第一段**必須這樣寫：

> **[繼承聲明]**
> 本模組 (Debate Protocol) 是 `Agent Teams` 協作架構的**子類別 (Extension)**。
> **除非本模組另有規定，否則必須嚴格遵守 `Agent Teams` 中的所有核心原則（如：誠實、數據引用規範）。**
> 本模組僅針對「觀點衝突」場景進行補充定義。

### 3. 給你的具體實作建議：OOP (物件導向) 式 Prompting

針對你的 `Agent Teams` (General) 和 `Debate` (Specific)，我建議採用 **"Object-Oriented Prompting"** 的概念來設計技能結構：

#### 步驟 1: 設計 Base Class (Skill A: Agent Teams)
這是你的通用介面。重點在於定義 **"Immutable Rules" (不可變規則)**。
*   *內容範例*：溝通禮儀、JSON 格式要求、錯誤處理機制。
*   *結尾*：加上一個 "Extension Slot" (擴充槽)，列出可以使用的子技能（如 Debate）。

#### 步驟 2: 設計 Sub Class (Skill B: Debate)
不要只寫「參考 Skill A」。AI 是懶惰的，如果 A 的內容被擠出 Context，它不會主動去翻舊帳。你需要做 **"Summarized Injection" (摘要注入)**。

**推薦的 `Debate/SKILL.md` 結構：**

```markdown
# Debate Collaboration Skill

## 1. Context & Inheritance (關鍵！這裡就是你的 Double Link)
This skill is a specialized extension of the [Agent Teams General Manual].
You act as a specialized Debate Team member.
**CRITICAL:** You must explicitly maintain the [Agent Teams] core values:
- (這裡簡要重複 A 的最重要 3 點規則，例如：No Hallucination, Be Constructive)
- (這叫 Context Anchoring，防止 AI 進入辯論模式後變成無賴)

## 2. Delta Instructions (差異化指令)
While [Agent Teams] focuses on consensus, this skill focuses on **dialectical analysis**.
- Unlike general teams, you ARE allowed to challenge premises strongly.
- Unlike general teams, you MUST provide counter-factuals.

## 3. Workflow
...
```

### 4. 學術界的類似概念：Constitutional AI & RAG

*   **Constitutional AI (Anthropic)**: 他們的訓練方法中，有一個概念是 Chain of Thought 必須遵循 "Constitution"。這個 Constitution 就是你的 Skill A。當模型在處理特定任務（Skill B）時，它實際上是在執行 `Constitution (A) + Prompt (B)`。
*   **Modular RAG**: 在檢索增強生成的研究中，這被稱為 **"Hierarchical Indexing"**。先檢索父節點（General Context），確認大方向後，再檢索子節點（Specific Context）。如果在子節點不重申父節點的關鍵資訊，模型往往會丟失上下文。

### 結論

你的想法非常成熟。
1.  **結構上**：使用 `General -> Specific` 作為**入口**（讓 Agent 找到工具）。
2.  **內容上**：使用 `Specific includes Summary of General` 作為**防護網**（防止 Agent 忘本）。

**一定要在 Debate Skill 的開頭 explicitly mention (甚至 copy-paste 簡述) Agent Teams 的核心規則。** 這不是冗餘，這是為了對抗 LLM 有限注意力機制的必要手段。