# Hub 阅读总结

> 基于 `src/hub/Hub.sol` 及相关库/接口的代码阅读整理。

## Hub 是什么

- **定位**：Hub 是一个“资产级资金池 + 账本（ledger）”合约，管理多个 `assetId`（每个对应一个 underlying）。
- **参与者模型**：参与者是被登记的 **spoke 地址**（可为合约或 EOA）。Hub 对 spoke 发放/回收流动性并记账。
- **风险模型**：更像 **授信池（credit lines）**，借款不依赖抵押，而依赖治理配置的 `drawCap`、开关与权限。

## 资产（`IHub.Asset`）关键字段

- **`liquidity`**：Hub 内闲置可用余额（能提现/可借的那部分）。
- **`swept`**：被 `reinvestmentController` 划出去的余额（账上仍属于资产规模，但不在闲置流动性）。
- **`addedShares`**：供给端总 shares（LP 份额）。
- **`drawnShares`**：借款端总 shares（债务份额）。
- **`drawnIndex`**：债务指数（随时间按 `drawnRate` 增长）；用于把 `drawnShares` 变成“含利息欠款”。
- **`drawnRate`**：当前借款利率（由 `irStrategy` 根据利用率计算）。
- **`realizedFees` + `unrealizedFees`**：协议抽成（最终通过 `mintFeeShares` 铸给 `feeReceiver` spoke）。
- **`deficitRay`**：坏账（RAY 精度），由 `reportDeficit` 产生、由 `eliminateDeficit` 用 addedShares 兜底消除。
- **`premiumShares/premiumOffsetRay`**：premium（附加欠款）在资产维度的汇总账。
- **`feeReceiver`**：手续费接收者（在系统里也是一个 spoke 地址）。

## Spoke（`SpokeData` / `SpokeConfig`）模型

- spoke 是 Hub 账本里的“账户单位”。每个 `assetId` 下，每个 spoke 有：
  - **仓位数据**：`addedShares`、`drawnShares`、`premiumShares/offset`、`deficitRay` 等
  - **配置数据（`SpokeConfig`）**：`addCap`、`drawCap`、`riskPremiumThreshold`、`active`、`halted`
- **`feeReceiver` 也是 spoke**：默认被加为 spoke，并设置 `addCap=MAX`、`drawCap=0`（只收 fees，不借款）。

## 资金流主流程（Hub 主要外部函数）

### 供给端

- **`add(assetId, amount)`**
  - 先 `asset.accrue()`，再 `_validateAdd`
  - **余额对账**：Hub 不 `transferFrom`，要求 underlying 已先转入 Hub；校验 `balanceOf(hub) >= asset.liquidity + amount`
  - 铸 `addedShares`（向下取整），并 `asset.liquidity += amount`

- **`remove(assetId, amount, to)`**
  - 先 `asset.accrue()`，再 `_validateRemove`
  - 要求 `amount <= asset.liquidity`
  - 烧 `addedShares`（向上取整），`asset.liquidity -= amount`，转 underlying 给 `to`

### 借款端

- **`draw(assetId, amount, to)`**
  - 先 `asset.accrue()`，再 `_validateDraw`
  - 要求 `amount <= asset.liquidity`
  - **授信约束**：`drawCap` 按 `owed + amount + deficit` 口径限制（`owed = drawn + premium`）
  - 增加 `drawnShares`，`asset.liquidity -= amount`，转 underlying 给 `to`

- **`restore(assetId, drawnAmount, premiumDelta)`**
  - 先 `asset.accrue()`，再 `_validateRestore`（不能还多、spoke 开关检查）
  - 减少 `drawnShares`（按 `drawnAmount` 向下折算 shares）
  - `_applyPremiumDelta(...)` 更新 premium 账
  - **余额对账**：要求先把 `drawnAmount + premiumAmount` 转回 Hub，再 `asset.liquidity += ...`

### 坏账

- **`reportDeficit(assetId, drawnAmount, premiumDelta)`**
  - 表示“这段债还不上了”
  - 先减少 `drawnShares`，再应用 premium delta
  - 将 `drawnShares * drawnIndex + restoredPremiumRay` 计入 `deficitRay`（全局 + spoke）

- **`eliminateDeficit(assetId, amount, spoke)`**（`restricted`）
  - 由兜底方（`msg.sender` spoke）用自己的 `addedShares` 覆盖 `coveredSpoke` 的坏账
  - 烧兜底方 `addedShares`（向上取整），减少全局与被覆盖 spoke 的 `deficitRay`
  - **前提**：兜底方必须先有足够 `addedShares`（通常来自 `add` 或 `transferShares` 或 fee 铸造）。

## 利率策略（`IBasicInterestRateStrategy` / `AssetInterestRateStrategy`）

- `irStrategy` 按 **`assetId`** 存参数，因此：
  - **同一 Hub 内可复用同一个策略实例**（不同 `assetId` 对应不同 data）
  - `AssetInterestRateStrategy` 绑定 `HUB`（`msg.sender` 必须是 Hub），因此 **跨 Hub 不能复用同一个实例**
- 利用率（strategy 内）：
  - \(u = drawn / (liquidity + drawn + swept)\)
  - `optimalUsageRatio` 是拐点（范围 1%～99%），拐点前后两段线性增速由 `rateGrowthBefore/AfterOptimal` 控制。
- **含利息欠款口径**：`drawnShares * drawnIndex`（或 `rayMulUp`）即“含利息增长后的 drawn 债务”。

## Premium（附加欠款）机制

- **用途（直觉）**：在统一资产利率之外，对特定 spoke 施加“附加欠款/风险溢价”，影响：
  - spoke 的 `owed = drawn + premium` → 影响 `drawCap`
  - 全局 `aggregatedOwed` → 影响 LP 净值口径
- 公式：
  - \(premiumRay = premiumShares \cdot drawnIndex - premiumOffsetRay\)
- Premium 的更新入口（由 spoke 提交 `PremiumDelta` 驱动）：
  - `restore` / `reportDeficit` / `refreshPremium`
- Hub 校验保证自洽：
  - `premiumAfter + restoredPremiumRay == premiumBefore`（因此一次调用内 premium 欠款不能凭空增大；`refreshPremium` 还要求 `restoredPremiumRay==0`）
- `_applyPremiumDelta` 会对 **asset 汇总**与 **spoke 局部**两份 premium 账各应用一次 delta，确保全局与局部一致。

## sweep / reclaim（再投资口径）

- **`sweep(assetId, amount)`**
  - 仅 `reinvestmentController` 可调用
  - `asset.liquidity -= amount; asset.swept += amount;` 并转 underlying 给 controller
- **`reclaim(assetId, amount)`**
  - 仅 `reinvestmentController` 可调用
  - 要求资金已先转回 Hub（`balanceOf` 对账），然后 `asset.liquidity += amount; asset.swept -= amount;`
  - `amount` 不能超过 `asset.swept`（否则下溢）

> 备注：在 `Hub.sol` 内，`reclaim` 的语义是“把 swept 余额迁回 liquidity”。外部策略收益如何入账，需要结合 reinvestment controller 的具体实现/流程进一步确认。

## 权限与治理（中心化风险来源）

- 关键管理入口多为 `restricted`（受 `AccessManager` 控制，支持 delay/schedule）：
  - `addAsset`、`updateAssetConfig`、`addSpoke`、`updateSpokeConfig`、`setInterestRateData`、`mintFeeShares`、`eliminateDeficit` 等
- 由于 Hub 不做抵押校验，**系统安全边界在“谁能成为 spoke + 给多大 drawCap + 是否可紧急 halt/active”**。

## 相关笔记

- Fee receiver / TreasurySpoke：`hub-fee-receiver-treasury-spoke.md`
