# GOAL ANCHOR — 租屋媒合主線收斂

> 類型：living goal anchor（由 `/goal` 指令讀取並更新進度）
> 建立：2026-06-09 ｜ 範圍：租屋主線 off-chain 媒合閉環收斂
> 治理依據：`Project_Rules.md`、`docs/開發規劃書.md`、`docs/第六階段架構定稿：可信房屋媒合平台.md`、最新 `dev_log/`
> 路徑選擇：方案 A（閉環優先、由淺到深串接）— 經使用者 2026-06-09 核可

---

## 北極星（North Star）

讓**物件 ↔ 需求可被真正配對**，並走完 **預約看房 → 案件追蹤（off-chain）** 的可跑閉環。
收斂目標不是堆功能，而是把已經厚實的供給側（`properties` + `listing_rent_details`）與需求側（`tenant_profiles` + `tenant_requirements`）真正接成一條 KYC→角色→物件→需求→配對→預約→案件 的可驗證主線。

完成定義（Definition of Done）：一位 OWNER 與一位 TENANT 能在系統內，從刊登/登需求 → 被配對 → 預約看房 → 建立案件 → 推進至結案，全程 off-chain 可跑通且有驗證證據。

## 全局定位（對照 `docs/開發規劃書.md` Gate Roadmap，2026-12-06 整理）

- **已完成**：第一階段（2026-04）、Gate 1A 角色憑證啟用、Gate 1B 權限切換（PR #69，2026-06-23 合併）。
- **本錨點 S1–S4**：進 Gate 2 之前，先把租屋主線 off-chain 媒合閉環跑通（方案 A）。開發規劃書未明載 S1–S4 與 Gate 的對應，此為依現況整理的理解。
- **S4 完成後**：依 Gate Roadmap 進 Gate 2 Property On-chain → Gate 3 Agency → Gate 4 Case On-chain → Gate 5 Stake → Gate 6 Production Readiness。

---

## 🧱 底層 Table 治理（最高約束，每個階段都必須先過這關）

> 使用者明確要求：**底層 table 要仔細評估，不可亂開；同一類底層基礎資料用同一張表。**

動 DB 前的強制檢查：
1. 先盤點現有 base table，確認這類資料是否已有主表。
2. 同類資料**一律複用既有主表**（必要時擴欄/改外鍵指向），**禁止**為了租/售或子情境另開平行表。
3. 衍生資料（查詢快取、配對結果）優先用 query 解決，不輕易建表；要建也標明為 derived，不是 base。
4. 每個階段的 table 決策需在本錨點與該階段 spec 內寫明「複用 / 擴欄 / 新建」與理由，並同步更新 `docs/database/relational-database-spec.*`。

**各階段預先 table 評估（待實作時驗證後定案）：**

> 2026-12-06 表名同步：PR #62（物件生命週期）後物件主表為單數 `property`，租屋刊登為 `rental_listing`（`property_id → property(id)`）；舊 `properties` 已 rename 為 `customer`；`listing_appointments` 已 rename 為 `viewing_appointments`（commit `15a5a09e`）。以下以現行表名為準。

- **S1 預約看房**（已定案）：複用預約主表（現名 `viewing_appointments`），`property_id → property(id)`，`listing_id` 已移除；**未**新開 `rent_appointments`。
- **S2 配對**：配對是對既有表（`property`/`rental_listing` × `tenant_requirements`/`tenant_requirement_districts`）的 **query**，**預設不建任何新表**；若需結果快取，僅建 derived 表並標明。**開工前必過**：`listing_rent_details`（仍掛舊 `listings`）與 `rental_listing` 疑似同類資料平行兩表，需先判定哪張是租屋刊登主表、另一張是否 legacy 退場。
- **S3 案件**：「案件」為全新資料類別 → 建**單一** `cases` base table，**租屋與買賣共用同一張**（以 type 區分），對齊架構定稿統一狀態機；不得拆 `rent_cases` / `sale_cases`。

---

## 階段與目標 / 驗證事項

> 進度標記：`[ ]` 未開始 ｜ `[~]` 進行中 ｜ `[x]` 完成（附驗證證據連結/commit）
> 每階段一律走：feature branch（先問使用者）→ spec → plan → TDD 實作 → 驗證 → dev_log → 繁中總結。

### 階段 S1：預約看房接通新租屋物件　狀態：[~]（已於 2026-06-23 經 PR #79 合併 main；手動端到端待跑）

**目標事項**
- [x] 調查確認 `listing_appointments` 綁舊 `listings`、新 `/rent/:id` 無預約 UI → 屬「接線」非修復。
- [x] `/rent/:id` 詳情頁可由登入者發起預約看房，預約綁 `property`（單數表）/ 租屋刊登（`RentDetailPage` 預約區塊 + `appointmentApi`）。
- [x] 屋主端可看到並確認/取消該物件的預約（`MyPropertiesPage` + `PropertyAppointments` 元件）。
- [x] 預約狀態與既有狀態機一致（PENDING→CONFIRMED→VIEWED→INTERESTED，任意→CANCELLED）。
- [ ] 手動驗證前置：正常註冊需走 Email OTP → 手機 OTP → KYC 證件 → 綁錢包，再申請並啟用 OWNER/TENANT 憑證，現有 demo 屋主也無法登入。規劃建立 dev-only seed：兩個可登入測試帳號（OWNER、TENANT，憑證已啟用）＋一筆 ACTIVE 租屋刊登，並一併修正 `infra/init/15-demo-properties.sql` 執行順序 bug。開工前先確認：(a) 測試帳號能否以 `POST /api/auth/login` 密碼登入；(b) 直接寫入 `user_credentials` 是否足以通過 Gate 1B 檢查、不需鏈上 mint。

**驗證事項**
- [x] `go test ./...` PASS（含 appointment service 7 測試）、`go build`、`gofmt` 乾淨。
- [x] `npm run lint` + `npm run build` 0 errors。
- [ ] 手動端到端：TENANT 在 `/rent/:id` 預約 → OWNER 端看到並確認（**待使用者於 running env 驗證**）。前置：Gate 1B（PR #69）後刊登需 OWNER、預約需 TENANT 憑證已啟用；全新 volume 的 demo 物件因 `infra/init/15-demo-properties.sql` 執行順序 bug 為 0 筆（見 `dev_log/2026-06-11.md`），需先修 seed 或手動建物件。
- [x] 無孤兒舊表參照：退場舊 `listing` 預約 handler/service/route 與 `ListingDetailPage` 預約 UI、`listingApi` 失效函式。
- [x] table 決策符合治理（複用 `listing_appointments`、加 `property_id`、唯一索引排除 CANCELLED）；`docs/database/relational-database-spec.md` 不存在，已記註待補。

### 階段 S2：雙向配對查詢　狀態：[ ]

**目標事項**
- [ ] 開工前置：table 治理判定 `listing_rent_details`（掛舊 `listings`）與 `rental_listing` 何者為租屋刊登主表、另一張是否 legacy 退場。需求側配對欄位已由 `infra/init/13-tenant-requirement-matching.sql` 建好（坪數、房數、衛浴、最短租期、開伙等 + `tenant_requirement_districts`），主要工作是 query 與畫面。
- [ ] 需求側：`/requirements/:id` 或我的需求頁顯示「符合的物件」清單。
- [ ] 物件側：物件頁顯示「符合的租客需求」清單。
- [ ] 配對條件用已對齊欄位：租金、坪數、房數、衛浴、希望區域、傢俱設備需求。
- [ ] 配對為 query/service，預設不新增 base table。

**驗證事項**
- [ ] 配對 service / SQL 單元測試 PASS（含邊界：未指定條件視為不限）。
- [ ] 給定樣本資料，配對結果正確（符合/不符合各驗一筆）。
- [ ] `npm run lint` + `npm run build` 0 errors。
- [ ] 確認未違反 table 治理（無多餘新表）。

### 階段 S3：off-chain 案件狀態機　狀態：[ ]

**目標事項**
- [ ] 建立**單一** `cases` base table（租/售共用，type 區分），對齊架構定稿狀態機。
- [ ] 狀態機 `OPEN → MATCHED → SIGN → CLOSED`（+ `CANCELLED` / `DISPUTED`）。
- [ ] 與 S1 預約、S2 配對銜接：由配對/預約結果可建立案件並推進。
- [ ] 提供建立/查詢/推進案件的 API。

**驗證事項**
- [ ] 狀態轉移單元測試 PASS；非法轉移被擋（回 422 而非 500）。
- [ ] `go test ./...` PASS、gofmt 乾淨。
- [ ] 端到端：配對 → 建案 → 推進 → 結案。
- [ ] `cases` 為單一主表，租售未拆表；DB spec 已更新。

### 階段 S4：端到端串接驗證 + 文件/dev_log 收斂　狀態：[ ]

**目標事項**
- [ ] 完整跑一遍：KYC → 角色啟用 → 物件刊登 → 登需求 → 配對 → 預約 → 案件 → 結案。
- [ ] 補齊/修正 `docs/開發規劃書.md`、`docs/database/relational-database-spec.*` 與本主線相關規格。
- [ ] 補齊缺失的上位文件漂移：`docs/開發規劃書.md` 仍寫 Gate 1B 未啟用、property 模組非主線；`docs/superpowers/specs/2026-04-22-platform-mainline-gate-roadmap-design.md` 不存在；`docs/database/relational-database-spec.*` 不存在。

**驗證事項**
- [ ] 全鏈路手動跑通，留存證據（截圖/操作紀錄）。
- [ ] `go test ./...` + `npm run lint` + `npm run build` 全 PASS。
- [ ] `git diff --check`、文件與實作一致、無未完成標記與舊名漂移。
- [ ] dev_log 完整記錄各階段決策與驗證。

---

## 支線事項（不擋主線）

- [ ] 本機 `main` 有未 push 的 commit；push 前須先 `venom unbootstrap` 並確認無猛毒受管區塊（forbidden 地板 `rule-symbiote-release-001`），且本 repo 慣例走 PR。
- [ ] 12 個 dependabot PR（#81–#92）待處理；tailwind 3→4、setup-go／setup-node 為大版本，需個別評估。
- [ ] `go-service/internal/bootstrap/router.go` 的 CORS `localhost:5174` 留在本機未提交（使用者決定暫留）。

---

## 進度快照（由 /goal 更新）

| 階段 | 狀態 | 最近更新 | 證據 |
|------|------|----------|------|
| S1 預約看房接通 | [~] 已合併 main；手動 e2e 待跑 | 2026-12-06 | PR #79 merge `610c2c61`（2026-06-23）；改名 `viewing_appointments` `15a5a09e` |
| S2 雙向配對 | [ ] 未開始 | — | — |
| S3 案件狀態機 | [ ] 未開始 | — | — |
| S4 端到端 + 文件 | [ ] 未開始 | — | — |

**目前指針**：S1 收尾 —— ① 確認測試帳號可行性（密碼登入、憑證直寫）→ ② 建 dev seed 並修 demo seed bug → ③ 跑手動端到端。勾完 S1 後進 S2，S2 開工前先解 `listing_rent_details` vs `rental_listing` 的 table 治理問題。

---

## 變更紀錄

- 2026-06-09：建立錨點；方案 A 與 S1–S4 切分經使用者核可；加入底層 table 治理為最高約束。錨點置於 `docs/superpowers/goals/`（`/docs/*` ignore 下唯一被追蹤的可放路徑）。
- 2026-06-10：S1 程式碼完成（subagent-driven，10 commits）。`listing_appointments` 改 property-based、新 `appointment` 模組（service+dto+handler，7 單元測試）、退場舊 listing 預約接線、前端租客/屋主預約 UI。後端 build/test/gofmt + 前端 lint/build 全綠。手動 e2e 待使用者跑；未 push。
- 2026-06-23（補記）：S1 經 PR #79 合併 main；同日 `15a5a09e` 將 `listing_appointments` rename 為 `viewing_appointments`。另合併 PR #62（`property`/`rental_listing`/`sale_listing` 新 schema）與 PR #69（Gate 1B 憑證閘）。錨點當時未同步。
- 2026-12-06：同步錨點至現況——S1 標為已合併、table 評估改用現行表名、標出 S1 手動 e2e 前置條件與 S2 開工前的 `listing_rent_details`/`rental_listing` 平行表問題。S2–S4 仍未開始。治理依據維持 `Project_Rules.md`（撤回 2026-06-27 改指 `AGENTS.md` 投影的變更，原因見 `dev_log/2026-12-06.md`）。
- 2026-12-06（規劃）：寫入全局定位（對照 Gate Roadmap）、S1 手動驗證前置任務（dev seed 測試帳號 + 修 demo seed）、S2 開工前置、S4 具體文件漂移清單、支線事項，並細化目前指針。
