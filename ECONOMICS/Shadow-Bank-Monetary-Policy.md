# Shadow Bank Monetary Policy & Harberger Tax Specification (v1.0)
## 影子銀行貨幣政策與哈伯格稅自動分配演算法規格書

**Version:** 1.0  
**Status:** Foundational / Active  
**Repository Path:** `SWC/ECONOMICS/Shadow-Bank-Monetary-Policy.md`  
**Architecture Alignment:** MIN (Verification) → TY (Logic Crystal & TC) → SWC (Shadow Bank & Financial Cosmology)  
**Core Motto:** *Build What Should Continue.*

---

## 1. Purpose & Monetary Philosophy（核心目的與貨幣哲學）

傳統法幣體系常因政治干預導致無節制印鈔（惡性通膨），而早期加密貨幣則因總量死板（如固定上限）導致隨著生態擴張出現嚴重通貨緊縮與資產囤積。

**Shadow Bank（影子銀行）** 是 `SWC` 文明的演算法中央銀行，其核心使命是維持 **`Civilization Coin (CC)`** 的購買力穩定與高速流通。本規範確立兩大貨幣鐵律：
1. **價值錨定原則（Proof of Civilization Value）**：`CC` 不憑空鑄造，亦不單純錨定無意義的雜湊算力（PoW），而是**嚴格錨定經 `TY` 系統驗證並通過滯後連帶責任期（Lagged Liability）的 `Logic Crystal` 文明資產增量**。
2. **反囤積流動原則（Anti-Hoarding Velocity）**：透過**哈伯格稅（Harberger Tax）**與算力消耗燃燒機制，迫使稀缺核心空間與資本持續流動，並將稅收自動導流至 `Post-Scarcity Baseline`（全民基本生存保障金庫），實現「向稀缺租金徵稅、補貼全民底線」的經濟閉環。

---

## 2. Shadow Bank Monetary Flow Architecture（貨幣循環與演算法架構圖）

```text
┌────────────────────────────────────────────────────────────────────┐
│                    MINTING ENGINE (貨幣鑄造引擎)                     │
│  [Logic Crystal 驗收通過 + 180天鎖倉期滿] ──► 依據 SWC 外部性係數鑄造 CC │
└────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                 ┌─────────────────────────────────┐
                 │     Civilization Coin (CC)      │
                 │       (全網流通經濟血液)          │
                 └─────────────────────────────────┘
                        │                   │
       ┌────────────────┘                   └────────────────┐
       ▼                                                     ▼
┌──────────────────────────────┐            ┌──────────────────────────────┐
│   BURNING ENGINE (銷毀引擎)   │            │ HARBERGER TAX (哈伯格稅引擎) │
│ • 超額算力配額消耗 (100% 燃燒)│            │ • 核心空間持有者自訂價格並繳稅  │
│ • TC 違約罰沒連帶銷毀         │            │ • 稅收自動注入 Reserve Balance │
└──────────────────────────────┘            └──────────────────────────────┘
                                                             │
                                                             ▼
                                            ┌──────────────────────────────┐
                                            │ Post-Scarcity Baseline Pool  │
                                            │  (全民基本生存保障金庫撥付)    │
                                            └──────────────────────────────┘
```

---

## 3. Civilization Coin (CC) Minting & Burning Algorithms（鑄造與銷毀演算法）

### 3.1 價值證明鑄造機制（Proof-of-Crystal Minting）
`Shadow Bank` 僅在以下兩個條件同時滿足時，觸發 `CC` 的增發鑄造：
1. 某項建設、科研或美學提案（`Logic Crystal`）已完成雙軌驗收（AI 硬指標 ＋ 公民盲測軟指標）。
2. 該水晶已順利度過 `TY` 規定的 **`Lagged Liability`（滯後連帶責任鎖倉期）**，確認無長期負面外部性。

**單一水晶鑄造公式（Minting Formula）：**

$$\Delta \text{CC}_{\text{mint}} = B_{\text{base}} \times M_{\text{risk}} \times S_{\text{swc}} \times \left(1 + \ln(1 + \text{TC}_{\text{executor}})\right)$$

*   $B_{\text{base}}$：該任務在 `MIN` 階段核定的基礎預算基準值。
*   $M_{\text{risk}}$：`Host Routing Engine` 賦予的任務難度與風險乘數（通常介於 $1.0$ 至 $2.5$）。
*   $S_{\text{swc}}$：`SWC` 文明外部性評分係數（$0.8 \le S_{\text{swc}} \le 1.5$，對生態與長期文明越有益者乘數越高）。
*   $\text{TC}_{\text{executor}}$：執行者當時質押的 `Trust Credit` 淨值（採用自然對數 $\ln$ 設計，既獎勵高信用者，又防止超級巨鯨獲得無限指數暴利）。

### 3.2 動態銷毀與通縮平衡機制（Thermodynamic Burning）
為對沖新增發的 `CC` 並防止通膨，系統內建三個自動化銷毀水龍頭（Sinks）：
1. **算力熱力學燃燒（Compute Burn）**：公民或 AI 代理在 Track B 市場購買「超額算力配額憑證」所支付的 `CC`，其中 **80% 直接永久銷毀（Burn）**，20% 撥入物理伺服器能源維護基金。
2. **違約連帶銷毀（Slashing Burn）**：當執行者在鎖倉期內被判定「指標異化」或惡意違約時，除沒收鎖倉的 `TC` 外，其預存保證金中的等值 `CC` 將被同步銷毀，作為對文明資源浪費的貨幣補償。
3. **動態利率調節（Algorithmic Reserve Rate）**：當全網物價指數（CPI，以標準算力單位與熱門空間租金為籃子計算）在 30 天內上漲超過 $2\%$ 時，`Shadow Bank` 自動調升 `Reserve Balance`（儲備金庫）的定存鎖倉利率，吸引市場游資回流鎖定。

---

## 4. Harberger Tax Auto-Allocation Algorithm（哈伯格稅自動分配演算法）

針對虛擬世界中具備高度注意力與商業價值的稀缺核心空間（如創世零號城中央廣場、核心數據樞紐），`SWC` 廢除永久產權，全面實施**哈伯格稅（Harberger Tax）**，確保「價高者得、能者居之、稅收全民共享」。

### 4.1 運作雙規則（Dual Rules of Harberger Property）
1. **自我定價（Self-Assessed Valuation, $V_i$）**：核心空間的當前持有者必須在鏈上公開為該空間設定一個買斷價格 $V_i$。
2. **強制流動性（Always-For-Sale）**：任何其他擁有合法 `DGID` 且達到最低 `TC` 門檻的公民，隨時可以無條件支付 $V_i$ 買下該空間的使用權，原持有者不得拒絕。
   * *博弈制衡*：若持有者把價格 $V_i$ 標得太高以防被買走，就必須繳納極高的稅金；若標得太低以避稅，隨時會被他人低價收購。迫使持有者永遠誠實報出「真實心理價值」。

### 4.2 稅率計算與自動分潤演算法（Tax Calculation & Routing）
系統按區塊時間（每小時結算一次）從持有者的 `CC` 預繳保證金帳戶中自動扣除稅款：

$$\text{Tax}_{i, t} = V_i \times \tau_{\text{base}} \times \left(1 - \gamma \cdot A_{\text{swc}}\right)$$

*   $\tau_{\text{base}}$：基礎年化哈伯格稅率（預設為 $12\%$，按小時微額扣除）。
*   $A_{\text{swc}}$：該空間的「公共美學與文化開放度評分」（由 `SWC/AESTHETICS` 節點與公民盲測評定，$0 \le A_{\text{swc}} \le 1$）。
*   $\gamma$：美學減免係數（預設 $0.5$）。**若持有者在核心地段建造免費開放的美術館、圖書館或公共公園，最高可享 50% 的哈伯格稅減免；若純粹用於封閉式商業廣告，則需繳納全額稅率。**

### 4.3 稅收自動分配管線（Auto-Allocation Pipeline）
`Shadow Bank` 收集到的每一筆哈伯格稅，無需經過人類官僚審批，直接由智能合約按以下比例即時路由分配：

| 分配比例 | 目標金庫 / 帳戶 | 用途說明 |
| :--- | :--- | :--- |
| **60%** | **`Post-Scarcity Baseline Pool`**<br>*(全民基本生存保障金庫)* | 直接轉化為全網公民每日的免費「基礎存在算力（BEC）」與標準空間維護費，實現「向核心地租徵稅、補貼全民生存」。 |
| **25%** | **`Dynamic Bounty Reserve`**<br>*(荷蘭式動態懸賞儲備池)* | 用於補貼 `TY` 系統中無人認領的高難度「硬骨頭基礎建設任務」，加速城市底層升級。 |
| **15%** | **`Omega Governance & Jury Fund`**<br>*(公民陪審團激勵基金)* | 用於發放微額 `CC` 津貼給參與「軟指標盲測驗收」的隨機抽籤公民陪審團，確保監督機制長期活躍。 |

---

## 5. Emergency Circuit Breaker（貨幣與經濟熔斷護欄）

為防範極端金融攻擊（如閃電貸操縱空間價格、或外部算力價格劇烈波動），`Shadow Bank` 內建三級自動熔斷機制：
1. **價格冷卻期（Cooldown Window）**：核心空間每次被強制買斷後，自動進入 **72 小時保護期**，期間不可被再次強制收購，保障經營者的穩定建設窗口。
2. **流動性枯竭保護（Reserve Floor Guard）**：當 `Shadow Bank` 的公共儲備金率（`Reserve Balance` / 全網 Track A 30日基礎算力總成本）低於 $150\%$ 安全水位時，系統自動啟動「緊縮模式」——暫停非必要商業空間擴張，並將哈伯格稅撥入 `Baseline Pool` 的比例臨時上調至 $80\%$。
3. **跨主機金融審計（Host Financial Audit）**：由 `MIN` 與 `TY` 的多模型 AI 審計節點每週對全網貨幣流通速度與基尼係數（Gini Coefficient）進行健康度掃描，若財富集中度突破憲政警戒線，自動向 `Omega Governance` 提交稅率微調提案。
