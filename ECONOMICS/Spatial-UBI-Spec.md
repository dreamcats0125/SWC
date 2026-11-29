 Spatial UBI & Personal Floor Area Quota Specification (v1.0)

全民空間基本保障與個人可支配容積規格書
Version: 1.0
Status: Foundational / Active
Repository Path: SWC/ECONOMICS/Spatial-UBI-Spec.md
Architecture Alignment: MIN (Spatial Carrying Audit) → TY (Spatial Custody & Lifecycle) → SWC (DGID Spatial UBI & Harberger Tax)
Core Motto: Space Is a Birthright. Build What Should Continue.
1. Purpose & Spatial Philosophy（核心目的與空間哲學）
在物理都市與高擬真數位文明中，傳統空間產權制度將「建築容積（Floor Area Ratio, FAR）」永久綁定於土地所有權之上，導致少數地主與資本巨頭壟斷空間開發紅利，迫使新生代公民耗盡畢生勞動力償還空間租金（居住奴役）。
本規範確立「容積人權化（Spatial Birthright）」與「物理承載動態平衡（Carrying Capacity Equilibrium）」兩大憲政鐵律：
出生即賦權（Birthright Spatial Quota）：空間發展權（容積）不再無償贈予土地持有者，而是作為憲政基本人權，自公民完成 Class H DGID 註冊起無條件配發，並隨生命週期「生增死銷」，徹底斬斷跨世代空間囤積。
區位熱力學調節（Location Thermodynamic Exchange）：為防止全網公民將容積集中兌換於少數核心蛋黃區導致基礎設施崩潰，系統引入基於即時能源、交通與算力負載的「區位兌換匯率（Location Exchange Rate, \(E_{z}\)）」，以演算法自動引導人口與建築密度向最永續的區位流動。
2. Spatial UBI Architecture（空間基本保障三層架構圖）
ASCII
┌────────────────────────────────────────────────────────────────────┐
│  1. CITIZEN BIRTHRIGHT (Class H DGID 空間人權帳戶)                 │
│     • 出生自動鑄造不可轉讓之「個人基準容積配額 (PFAQ)」             │
│     • 離世自動註銷回收，回歸公共空間容積池 (Zero-Inheritance)      │
└────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼  [ 依區位承載係數 Ez 動態換算 ]
┌────────────────────────────────────────────────────────────────────┐
│  2. TY SPATIAL CUSTODY (建築容積託管合約與流動池)                  │
│     • 個人容積注入「建築託管池 (Building Custody Contract)」       │
│     • 解決「人走樓在」物理矛盾：遷出自動釋放，新住戶無縫接替       │
└────────────────────────────────────────────────────────────────────┘
                                  │
                 ┌────────────────┴────────────────┐
                 ▼                                 ▼
┌─────────────────────────────────┐ ┌─────────────────────────────────┐
│  Track A: 憲政基本居住層        │ │  Track B: 商業與超額空間市場    │
│  • 基準容積內免徵空間持有稅     │ │  • 超越 PFAQ 之面積須向市場租用 │
│  • 嚴禁轉售與抵押，杜絕低價收購 │ │  • 核心商業區適用哈伯格稅       │
└─────────────────────
3. Personal Floor Area Quota (PFAQ) Rules（個人可支配容積細則）
凡通過真人唯一性驗證（ZKP-PoP）的 Class H DGID 公民，自啟用起即獲得終身有效的個人空間信用額度（自主 AI 代理 Class A DGID 不享有此配額）：
基準配額鑄造（Base Quota Minting）：
每位 Class H 公民獲配標準化基準空間單位 \(Q_{\text{base}} = 100 \text{ SSU}\)（Standard Spatial Units，標準空間當量）。
不可轉讓與防掠奪鎖定（Anti-Predation Lock）：
承襲 Post-Scarcity Baseline 鐵律，PFAQ 屬於「憲政使用權」而非金融商品，嚴禁永久出售、贈與或作為債務抵押，從法理上杜絕資本財團趁弱勢家庭急需現金時低價收購其終身居住權。
閒置收益權（Idle Yield Routing）：若公民暫無自住需求（如跨區旅居），可將未使用的 SSU 委託給 Shadow Bank 公共社宅池，按月領取以 Civilization Coin (CC) 計價的基準租金補貼，且容積本金永遠鎖定於個人名下。
生增死銷新陳代謝（Lifecycle Mint & Burn）：
當公民生命週期結束並經多重預言機確認後，其名下 PFAQ 自動銷毀（Burn），使社會總法定容積與真實人口規模永遠保持 1:1 動態平衡，消除少子化下的過度開發與鬼城現象。
4. Location Exchange Rate Algorithm（區位兌換匯率演算法）
為解決物理空間中「蛋黃區擠兌、偏鄉荒廢」的結構性矛盾，實體建築面積（\(A_{\text{physical}}\)，單位：平方公尺）與個人空間當量（SSU）的兌換比例，由 MIN 層根據該地理網格（Zone z）的即時環境承載力動態計算：
\(A_{\text{physical}}=Q_{\text{staked}}\times E_{z}\)
其中，區位兌換匯率 \(E_{z}\) 由以下公式決定：
\(E_{z}=E_{\text{base}}\times \left(\frac{C_{\text{max},z}}{C_{\text{current},z}}\right)^{\beta }\times \left(1+\delta \cdot G_{\text{infra},z}\right)\)
\(E_{\text{base}}\)：全網基準兌換率（預設 1 SSU = 0.5 m²，即 100 SSU 在標準區位可兌換 50 m² 實體居住空間）。
\(C_{\text{max}, z} / C_{\text{current}, z}\)：區域物理承載比率（該區水電、交通與散熱上限 \(C_{\text{max},z}\) 除以當前實際人口與算力負載 \(C_{\text{current},z}\)）。
高密度核心區：當負載逼近上限時，\(E_{z}\) 大幅下降（例如 100 SSU 僅能兌換 18 m² 精緻微宅），抑制過度集中。
低密度發展區：當環境承載餘裕充足時，\(E_{z}\) 自動放大（例如 100 SSU 可兌換 75 m² 寬敞住宅），吸引人口與創作者自然擴散。
β：擁擠敏感度指數（預設 β = 1.2）。
\(G_{\text{infra},z}\)：該區域近期透過 Logic Crystal 完成的綠色基礎建設與大眾運輸升級評分（獎勵積極升級基建的社區）。
5. Building Custody Contract（建築託管與「人走樓在」解決方案）
為解決「實體建築物壽命長達數十年，但住戶頻繁遷徙或生死更替」的物理與產權矛盾，所有實體建物均由 TY 層的 Building Custody Contract（建築容積託管合約） 進行動態撮合：
建商角色重構（Builders as Assemblers）：
土地本身僅具備極低的基礎生態容積（例如 30%）。開發商若要興建高層住宅，必須向未來住戶預先聚合足夠的 PFAQ 額度，並支付營建工料與設計費用。建築物售價僅反映「建造成本＋合理設計利潤」，徹底剝離土地容積暴利。
動態進出與無縫替換（Dynamic Check-in / Check-out）：
住戶入住時，將個人 SSU 質押進該建築的託管合約中，系統即免除該面積的空間持有稅（Track A 保護）。
住戶搬離或離世時，其 SSU 自動解質押並釋出物理空間；新入住者只需質押自己的 SSU 即可無縫接管該居住權，並按建築折舊曲線向原建造方或前手支付「物理建物殘值（不含地價容積）」。
容積赤字自動轉軌（Deficit Auto-Conversion）：
若某棟建築因人口嚴重外流，導致住戶質押的 SSU 總量低於建物實際物理容積，建築管理方必須在 Track B 市場 租用商業容積憑證並繳納哈伯格稅以填補赤字；若無力支付，該閒置樓層將由 Shadow Bank 接管並強制轉型為公共圖書館、托育中心或創作者工坊。
6. Spatial UBI Custody Schema Example（空間託管資料結構草案）
json
{
  "custody_contract_id": "TY-SPC-2026-TPE04-088",
  "zone_id": "ZONE-TPE-04",
  "location_metrics": {
    "carrying_capacity_ratio": 0.88,
    "infra_upgrade_score": 1.15,
    "effective_exchange_rate_ez": 0.36
  },
  "unit_allocation": {
    "physical_area_sqm": 36.0,
    "required_ssu": 100.0,
    "occupant_dgid": "DGID-H-0x71C9...",
    "staked_ssu": 100.0,
    "track_b_deficit_ssu": 0.0
  },
  
"financial_settlement": {
    "building_depreciated_value_cc": 45000,
    "track_a_tax_exempt": true,
    "harberger_tax_due_cc": 0.0
  }
}
