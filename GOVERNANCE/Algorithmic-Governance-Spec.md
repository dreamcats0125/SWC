# Algorithmic Constitutional Governance Specification (v1.0)
## 演算法憲政與信用自治治理規格書

**Version:** 1.0  
**Status:** Draft / Foundational  
**Architecture Alignment:** MIN (Direction) → TY (Continuity) → SWC (Civilization)  
**Core Motto:** *Build What Should Continue.*

---

## 1. Purpose & Core Philosophy（核心目的與哲學）

傳統民主選舉與早期 DAO 治理普遍面臨「短期主義（四年輪替內耗）」、「空頭支票（邏輯斷裂）」、「巨鯨寡頭壟斷」以及「指標異化（Goodhart's Law）」四大系統性病灶。

本規格書定義了一套 **「演算法擬定菜單（MIN）＋ 強制路由排程（TY）＋ 信用延遲結算（TC）＋ 文明護欄與公民陪審（SWC）」** 的混合治理作業系統。系統將治理權力拆解為「價值方向（人類主權）」與「執行與仲裁（AI 理性）」，確保文明在極致效率下仍保有長期永續與人性溫度。

---

## 2. System Architecture（三層架構分工）

```text
[Citizen Value Sliders & Needs] (公民價值滑桿與痛點輸入)
               │
               ▼
┌──────────────────────────────┐
│  1. MIN Layer (方向與理性層)  │ ──► 邏輯壓力測試、生成互斥可行政策菜單 (Logic Crystal)
└──────────────────────────────┘
               │
               ▼
┌──────────────────────────────┐
│  2. TY Layer (連續性與執行層) │ ──► Host Routing 強制順位排程、TC 質押、延遲連帶責任
└──────────────────────────────┘
               │
               ▼
┌──────────────────────────────┐
│  3. SWC Layer (文明與驗收層)  │ ──► Omega 憲政護欄、外部性審查、隨機公民盲測陪審團
└──────────────────────────────┘
```

---

## 3. Lifecycle & Execution Pipeline（治理生命週期與執行管線）

### Phase 1: 價值錨定與菜單生成（MIN Decision Loop）
1. **價值權重滑桿（Value Sliders）**：
   * 公民定期透過 `DGID`（數位治理身分）與二次方投票（Quadratic Voting），設定 `SWC` 文明憲章的宏觀資源權重（例如：`經濟效率` vs. `環境永續` vs. `社會福利公平`）。
2. **互斥政策套餐生成（AI Policy Menu）**：
   * `MIN` 串接即時財政預算、法規庫與空間資源數據，在**100% 收支平衡且合憲**的前提下，生成 3 至 4 套代表不同價值取向的「標準化施政藍圖」。
   * 所有通過邏輯與財政壓力測試的提案模組，正式鑄造為 **`Logic Crystal`** 並寫入 `Crystal Ledger`。無法通過驗證的空頭支票標記為 `Logic Tear` 並予以剔除。

### Phase 2: 強制執行順位與動態激勵（TY Host Routing）
1. **全局最優排程（Strict Execution Ordering）**：
   * 由 `TY` 的 **`Host Routing Engine`** 依據基礎建設依賴關係、風險係數與社會緊急度，鎖定各 `Logic Crystal` 的**強制執行順位**。執行者無權「挑軟柿子吃」或跳過基礎建設。
2. **荷蘭式動態懸賞（Dynamic Bounty）**：
   * 針對排程中難度極高、風險較大的核心任務，系統不採用強迫徵召，而是自動啟動動態懸賞機制：隨時間推移調高該任務的 `Civilization Coin (CC)` 經濟報酬與 `Trust Credit (TC)` 信用乘數，直至具備對應能力的執行者主動接單並質押 TC。

### Phase 3: 雙軌驗收與延遲結算（Anti-Goodhart & Lagged Liability）
為防止執行者採取極端手段「表面達標」或將問題推給下一順位，驗收採用雙軌制與延遲結算：
1. **硬指標驗收（AI Arbitration Court）**：
   * 由多節點交叉驗證的 `Host Governance`（如 Gemini、Claude、OpenAI 等開源審計節點）比對客觀數據、預算執行率與合規性。
2. **軟指標驗收（隨機公民盲測陪審團）**：
   * 系統透過密碼學可驗證隨機抽籤（VRF），從受該政策直接影響的公民中選出匿名陪審團，進行無政治標籤的體感滿意度盲測。**硬指標與軟指標必須同時及格，任務方算完成。**
3. **滯後連帶責任（Lagged Liability）**：
   * 任務驗收通過當下，僅釋放 **50% 基礎 TC**；其餘 **50% 獎勵 TC 強制鎖倉 6 至 12 個月**。若鎖倉期間該領域的 `SWC` 長期指標出現惡化（如結構性負債或民怨反彈），系統將自動扣減鎖倉 TC。
4. **連續性修復協議（Recovery Protocol）**：
   * 若遇外部黑天鵝事件或不可抗力，執行者可觸發 `Recovery Protocol`，提交數據佐證並進行 `Crystal Fusion`（政策路徑演化），經多節點仲裁核准後免除惡意跳票扣分。

---

## 4. Governance Roles & Anti-Oligarchy（角色制衡與防寡頭機制）

為防止高 TC 積分者形成永久技術官僚寡頭，系統採用「資格門檻＋隨機／民主擾動」的雙重驗證機制：

* **執行者（Execution Agents / Nodes）**：
  * 高度標準化之行政、預算撥付與調度由開源自動化智能合約與 AI Agent 執行；複雜人際協調與跨領域專案由質押高 `TC` 的人類專案團隊認領。
* **人類價值監察官（Human Value Ombudsmen）**：
  * **資格池篩選**：僅歷史 `TC` 積分排名前 5%（達指定 `Crystal Tier`）的公民具備候選資格。
  * **最終產生方式**：從高 TC 候選池中，透過**加權隨機抽籤（Weighted Sortition）**或**公民投票**產生。監察官負責在 AI 遇到倫理兩難或突發危機時進行價值校準，任期屆滿強制輪替，且設有 TC 時間衰減機制（TC Decay）以維持生態系新陳代謝。

---

## 5. Data Schema Example（政見／任務水晶資料結構草案）

```json
{
  "crystal_id": "LC-2026-TPE-0042",
  "domain": "Urban_Infrastructure",
  "origin_layer": "MIN_Decision_Loop",
  "execution_priority_rank": 1,
  "status": "ACTIVE_EXECUTION",
  "validation": {
    "budget_balanced": true,
    "legal_compliance": true,
    "swc_externality_score": 0.92
  },
  "staking_and_bounty": {
    "executor_id": "DGID-0x89A4...",
    "staked_tc": 500,
    "bounty_cc": 120000,
    "risk_multiplier": 1.5
  },
  "settlement_policy": {
    "immediate_tc_release_ratio": 0.5,
    "lagged_liability_lock_days": 180,
    "soft_metric_jury_size": 100,
    "required_approval_threshold": 0.75
  }
}
```
