# Spoke 阅读总结

> 基于 `src/spoke/Spoke.sol` 及相关库/接口的代码阅读整理。

## Spoke 是什么

- **定位**：Spoke 是「**风险与仓位层**」合约，管理储备（reserve）配置、用户仓位、健康因子与清算策略。
- **与 Hub 分工**：Spoke **不持有 underlying**；用户操作经 Spoke 记账后，由 Spoke 调用 Hub 的 `add` / `remove` / `draw` / `restore` / `refreshPremium` 完成资金流动。
- **多 Hub**：一个 Spoke 可通过 `addReserve` 关联多个 Hub；每个 reserve 记录 `(hub, assetId)` 映射。
- **部署形态**：逻辑在抽象合约 `Spoke`；生产部署用 `SpokeInstance`（可升级代理 + `initialize`）。

## 合约结构

### 继承树（`Spoke`）

| 父合约                     | 职责                                                       |
| -------------------------- | ---------------------------------------------------------- |
| `ISpoke`                   | 对外 API、struct、event、error                             |
| `SpokeStorage`             | 全部 storage 布局 + `__gap[50]`                            |
| `AccessManagedUpgradeable` | `restricted` → `AccessManager`                             |
| `IntentConsumer`           | EIP-712 签名 intent（如 `setUserPositionManagersWithSig`） |
| `Multicall`                | 批量调用                                                   |
| `ExtSload`                 | 外部读 storage slot                                        |
| `ReentrancyGuardTransient` | 用户操作 `nonReentrant`                                    |

### Instance 模式

| 合约                        | 继承                | 构造函数 immutable                  | `initialize`                   |
| --------------------------- | ------------------- | ----------------------------------- | ------------------------------ |
| `SpokeInstance`             | `Spoke`             | `ORACLE`, `MAX_USER_RESERVES_LIMIT` | `AccessManaged` + 默认清算配置 |
| `TreasurySpokeInstance`     | `TreasurySpoke`     | 无                                  | `Ownable` 两步确认             |
| `TokenizationSpokeInstance` | `TokenizationSpoke` | `HUB`, `ASSET_ID`                   | ERC20 share 名称/符号          |

- 实现合约 `constructor` 里 `_disableInitializers()`；仅代理地址可 `initialize`。
- `ORACLE`、`MAX_USER_RESERVES_LIMIT` 为 **immutable**，升级实现合约时不可改。

## Storage 布局（`SpokeStorage`）

- **`_reserveCount`**：已上架 reserve 数量。
- **`_liquidationConfig`**：全局清算参数（`targetHealthFactor` 等）。
- **`_reserves[reserveId]`**：储备元数据（hub、assetId、flags、collateralRisk 等）。
- **`_dynamicConfig[reserveId][key]`**：动态风控配置（`collateralFactor`、清算 bonus 等），按 key 版本化。
- **`_hubAssetIdToReserveId[hub][assetId]`**：Hub 资产到 reserveId 的映射。
- **`_userPositions[user][reserveId]`**：用户仓位（`suppliedShares`、`drawnShares`、`premiumShares` 等）。
- **`_positionStatus[user]`**：bitmap（哪些 reserve 在借/当抵押）+ 账户级 `riskPremium`。
- **`_positionManager[manager]`**：第三方代操授权（`active` + per-user `approval`）。

## 储备（Reserve）模型

### `Reserve` 关键字段

- **`hub` / `assetId` / `underlying` / `decimals`**：与 Hub 资产的绑定关系。
- **`collateralRisk`**（BPS）：资产风险等级，用于计算账户 **`riskPremium`**（借款溢价），**不参与 HF**。
- **`flags`**（`ReserveFlags`）：`paused`、`frozen`、`borrowable`、`receiveSharesEnabled`。
- **`dynamicConfigKey`**：当前生效的动态配置版本号。

### 静态 vs 动态配置

| 类型 | 结构体                 | 典型字段                                                    | 版本化                        |
| ---- | ---------------------- | ----------------------------------------------------------- | ----------------------------- |
| 静态 | `ReserveConfig`        | `collateralRisk`、`paused`、`frozen`、`borrowable`          | 否（就地更新）                |
| 动态 | `DynamicReserveConfig` | `collateralFactor`、`maxLiquidationBonus`、`liquidationFee` | 是（`dynamicConfigKey` 递增） |

- 用户仓位有 **`userPosition.dynamicConfigKey`**，锁定借/抵押时生效的 CF 等；`refreshConfig=true` 时刷新到 reserve 最新 key。
- **`collateralFactor`**（BPS）：单资产抵押折扣，决定 **有效借贷能力** 与 **HF**。
- **`collateralRisk`**（BPS）：单资产风险标签，决定 **riskPremium** 加权。

### 上架流程（双向许可）

1. **Spoke Admin**：`spoke.addReserve(hub, assetId, priceSource, config, dynamicConfig)`（`SPOKE_ADMIN_ROLE`）。
2. **Hub Admin**：`hub.addSpoke(assetId, spoke, spokeConfig)`（`HUB_ADMIN_ROLE`）。

仅完成 ① 时 Hub 侧 `spoke.active` 默认为 false，用户 `supply`/`borrow` 会在 Hub 校验失败。Spoke 的 `addReserve` 只校验 Hub 上 asset 存在，**不校验** Spoke 是否已在 Hub 登记。

## 用户侧调用关系图

> 范围：用户 / 清算人 / Position Manager **调用 Spoke 代理地址** 的路径（不含 Spoke Admin 治理入口）。

### 总览

```mermaid
flowchart TB
    subgraph callers [调用方]
        U[用户 EOA / 合约钱包]
        PM[Position Manager\nGiver / Taker / Gateway]
        L[清算人 Liquidator]
    end

    subgraph spoke [Spoke 代理]
        S[Spoke.sol 用户 API]
        MC[Multicall\n批量调用]
        PMauth[onlyPositionManager]
        HF[_processUserAccountData\nHF / riskPremium]
        LL[LiquidationLogic]
    end

    subgraph external [外部依赖]
        H[Hub\nadd/remove/draw/restore/refreshPremium]
        O[AaveOracle\ngetReservePrice]
        ERC20[underlying ERC20]
    end

    U --> S
    U --> MC
    PM --> S
    L --> S
    MC --> S

    S --> PMauth
    S --> HF
    S --> LL
    S --> H
    S --> O
    S --> ERC20
    LL --> H
    LL --> O
```

**要点**：Spoke **不持币**；`supply`/`repay` 由 `msg.sender` 经 Spoke `transferFrom` 到 Hub；`withdraw`/`borrow` 由 Hub 转给 `msg.sender`。

---

### 调用方分类

| 调用方               | 典型入口                                                                                       | 鉴权                                                               |
| -------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| **用户本人**         | `supply` / `withdraw` / `borrow` / `repay` / `setUsingAsCollateral`，`onBehalfOf = msg.sender` | `onlyPositionManager`（本人即通过）                                |
| **Position Manager** | 同上，`onBehalfOf = 用户`                                                                      | Spoke Admin 启用 `active` + 用户 `setUserPositionManager(approve)` |
| **清算人**           | `liquidationCall(...)`                                                                         | 无仓位归属要求；要求被清算用户 HF < 1                              |
| **Keeper / 用户**    | `updateUserRiskPremium` / `updateUserDynamicConfig`                                            | position manager 或 AccessManager                                  |
| **任意**             | `permitReserve`                                                                                | 帮 `onBehalfOf` 对 underlying 做 ERC20 Permit（可选前置）          |
| **任意**             | `multicall([...])`                                                                             | 单笔 tx 内顺序执行多个 Spoke 调用                                  |

**经 Gateway 间接调用 Spoke**（非 Spoke 本体，但属用户侧常见路径）：

| 合约                   | 作用                                                               |
| ---------------------- | ------------------------------------------------------------------ |
| `SignatureGateway`     | EIP-712 签名后 `supplyWithSig` / `borrowWithSig` 等 → 内部调 Spoke |
| `NativeTokenGateway`   | `supplyNative` / `borrowNative` 等：wrap ETH → 再调 Spoke          |
| `GiverPositionManager` | `supplyOnBehalfOf` / `repayOnBehalfOf`                             |
| `TakerPositionManager` | `borrowOnBehalfOf` / `withdrawOnBehalfOf`                          |

---

### 核心写操作调用链

#### 1. `supply(reserveId, amount, onBehalfOf)`

```mermaid
sequenceDiagram
    actor Caller as msg.sender
    participant Spoke
    participant ERC20 as underlying
    participant Hub

    Caller->>Spoke: supply(reserveId, amount, onBehalfOf)
    Note over Spoke: nonReentrant<br/>onlyPositionManager(onBehalfOf)<br/>_validateSupply (非 paused/frozen)
    Spoke->>ERC20: transferFrom(Caller, Hub, amount)
    Spoke->>Hub: add(assetId, amount)
    Note over Hub: accrue → 铸 addedShares<br/>liquidity += amount
    Hub-->>Spoke: suppliedShares
    Note over Spoke: _userPositions[onBehalfOf].suppliedShares +=
    Spoke-->>Caller: (suppliedShares, amount)
```

**前置**：`approve(Spoke, amount)` 或先 `permitReserve`。

---

#### 2. `withdraw(reserveId, amount, onBehalfOf)`

```mermaid
sequenceDiagram
    actor Caller as msg.sender
    participant Spoke
    participant Hub
    participant HF as _refreshAndValidateUserAccountData

    Caller->>Spoke: withdraw(reserveId, amount, onBehalfOf)
    Note over Spoke: _validateWithdraw (非 paused)
    Spoke->>Hub: previewRemoveByShares(suppliedShares)
    Spoke->>Hub: remove(assetId, withdrawnAmount, Caller)
    Note over Hub: 烧 addedShares → transfer underlying 给 Caller
    Note over Spoke: suppliedShares -=

    alt 该 reserve 正作抵押
        Spoke->>HF: 重算 HF
        Note over HF: 要求 HF >= 1.0
        Spoke->>Spoke: _notifyRiskPremiumUpdate
        Spoke->>Hub: refreshPremium (每个借款 reserve)
    end
    Spoke-->>Caller: (withdrawnShares, withdrawnAmount)
```

---

#### 3. `borrow(reserveId, amount, onBehalfOf)`

```mermaid
sequenceDiagram
    actor Caller as msg.sender
    participant Spoke
    participant Hub
    participant O as Oracle
    participant HF as _refreshAndValidateUserAccountData

    Caller->>Spoke: borrow(reserveId, amount, onBehalfOf)
    Note over Spoke: _validateBorrow (非 paused/frozen, borrowable)
    Spoke->>Hub: draw(assetId, amount, Caller)
    Note over Hub: accrue → 增 drawnShares<br/>liquidity -= amount → transfer 给 Caller
    Note over Spoke: drawnShares +=<br/>bitmap setBorrowing

    Spoke->>O: getReservePrice (via HF 计算)
    Spoke->>HF: 重算 HF + riskPremium
    Note over HF: 要求 HF >= 1.0
    Spoke->>Spoke: _notifyRiskPremiumUpdate
    loop 每个借款 reserve
        Spoke->>Hub: refreshPremium(assetId, premiumDelta)
    end
    Spoke-->>Caller: (drawnShares, amount)
```

**前置**：已有抵押且 `setUsingAsCollateral(true)`，否则 HF 不足会 revert。

---

#### 4. `repay(reserveId, amount, onBehalfOf)`

```mermaid
sequenceDiagram
    actor Caller as msg.sender
    participant Spoke
    participant ERC20 as underlying
    participant Hub

    Caller->>Spoke: repay(reserveId, amount, onBehalfOf)
    Note over Spoke: _validateRepay (非 paused)
    Spoke->>Hub: getAssetDrawnIndex(assetId)
    Note over Spoke: calculateRestoreAmount<br/>拆分 drawn + premium 债务
    Spoke->>ERC20: transferFrom(Caller, Hub, totalDebtRestored)
    Spoke->>Hub: restore(assetId, drawnAmount, premiumDelta)
    Note over Hub: 减 drawnShares / 应用 premiumDelta<br/>liquidity += 还款
    Note over Spoke: drawnShares -=<br/>若 drawnShares==0 → clear borrowing bit
    Spoke-->>Caller: (restoredShares, totalDebtRestored)
```

---

#### 5. `setUsingAsCollateral(reserveId, usingAsCollateral, onBehalfOf)`

```mermaid
sequenceDiagram
    actor Caller as msg.sender
    participant Spoke
    participant HF as _refreshAndValidateUserAccountData

    Caller->>Spoke: setUsingAsCollateral(reserveId, flag, onBehalfOf)
    Note over Spoke: _validateSetUsingAsCollateral<br/>开启时检查 frozen + 抵押种类上限

    alt usingAsCollateral = true
        Note over Spoke: _refreshDynamicConfig<br/>锁定最新 dynamicConfigKey
    else usingAsCollateral = false
        Spoke->>HF: 重算 HF (须 >= 1)
        Spoke->>Spoke: _notifyRiskPremiumUpdate → Hub.refreshPremium
    end
```

---

#### 6. `liquidationCall(...)`（清算人）

```mermaid
sequenceDiagram
    actor L as 清算人
    participant Spoke
    participant LL as LiquidationLogic
    participant Hub
    participant O as Oracle

    L->>Spoke: liquidationCall(collReserveId, debtReserveId, user, debtToCover, receiveShares)
    Spoke->>O: getReservePrice
    Spoke->>Spoke: _calculateUserAccountData(user)
    Spoke->>LL: liquidateUser(...)
    Note over LL: HF < 1 校验<br/>计算清算抵押/债务数量

    LL->>Hub: remove / draw / restore (抵押侧与债务侧)
    Note over Spoke: 更新 user/supplied/drawn/bitmap

    alt 清算后仍资不抵债
        LL->>Hub: reportDeficit
    else
        Spoke->>Spoke: _notifyRiskPremiumUpdate
    end
```

---

### 只读查询（用户 / 前端）

| 函数                                                          | 用途                            |
| ------------------------------------------------------------- | ------------------------------- |
| `getUserAccountData(user)`                                    | HF、总抵押、总债务、riskPremium |
| `getUserSuppliedAssets(reserveId, user)`                      | 存款折合 underlying             |
| `getUserDebt` / `getUserTotalDebt`                            | 基础债 + premium                |
| `getUserPosition`                                             | shares 明细                     |
| `getUserReserveStatus`                                        | 是否借/是否抵押（bitmap）       |
| `getReserve` / `getReserveConfig` / `getDynamicReserveConfig` | 储备参数                        |
| `getLiquidationBonus`                                         | 清算激励估算                    |

均 **不修改状态**（`getUserAccountData` 内部会触发 oracle 读价，但不写 storage）。

---

### 典型用户路径（组合）

```mermaid
flowchart LR
    A[approve / permitReserve] --> B[supply]
    B --> C[setUsingAsCollateral true]
    C --> D[borrow]
    D --> E{操作}
    E --> F[repay]
    E --> G[withdraw 抵押]
    E --> H[setUsingAsCollateral false]

    I[HF < 1] --> J[liquidationCall 清算人]
```

**Multicall 示例**（一笔 tx）：

```
multicall([
  permitReserve(...),           // 可选
  supply(wethId, amt, user),
  setUsingAsCollateral(wethId, true, user),
  borrow(daiId, amt, user)
])
```

---

### Spoke 用户 API 速查表

| 分类     | 函数                      | 调 Hub                       | 校验 HF      | 同步 premium      |
| -------- | ------------------------- | ---------------------------- | ------------ | ----------------- |
| 存款     | `supply`                  | `add`                        | 否           | 否                |
| 提款     | `withdraw`                | `remove`                     | 仅当抵押中   | 可能              |
| 借款     | `borrow`                  | `draw`                       | 是           | 是                |
| 还款     | `repay`                   | `restore`                    | 否           | 通过 premiumDelta |
| 抵押开关 | `setUsingAsCollateral`    | 否                           | 仅当关闭抵押 | 关闭时            |
| 清算     | `liquidationCall`         | remove/restore/reportDeficit | 清算前 HF<1  | 成功时            |
| 刷新     | `updateUserRiskPremium`   | `refreshPremium`             | 否           | 是                |
| 刷新     | `updateUserDynamicConfig` | `refreshPremium`             | 是           | 是                |
| 授权     | `setUserPositionManager`  | 否                           | 否           | 否                |
| 授权     | `permitReserve`           | 否                           | 否           | 否                |

## 用户操作主流程

### 通用约定：`onBehalfOf` 与资金方向

- **`onBehalfOf`**：仓位归属（记在 `_userPositions[onBehalfOf]`）。
- **`msg.sender`**：调用者；须为 `onBehalfOf` 本人或已授权 **Position Manager**（`onlyPositionManager`）。
- **资金流向始终跟 `msg.sender`**，不跟 `onBehalfOf`：

| 操作       | 扣款方       | 收款方       | 记账对象     |
| ---------- | ------------ | ------------ | ------------ |
| `supply`   | `msg.sender` | Hub          | `onBehalfOf` |
| `withdraw` | Hub          | `msg.sender` | `onBehalfOf` |
| `borrow`   | Hub          | `msg.sender` | `onBehalfOf` |
| `repay`    | `msg.sender` | Hub          | `onBehalfOf` |

### 供给端

- **`supply(reserveId, amount, onBehalfOf)`**
  - 校验：非 `paused`、非 `frozen`。
  - `transferFrom(msg.sender, hub, amount)` → `hub.add(assetId, amount)` → `suppliedShares +=`。

- **`withdraw(reserveId, amount, onBehalfOf)`**
  - 校验：非 `paused`（**`frozen` 仍可 withdraw**）。
  - `withdrawnAmount = min(amount, previewRemoveByShares(suppliedShares))`；`amount` 超大表示全额提。
  - `hub.remove(assetId, amount, msg.sender)` → `suppliedShares -=`。
  - 若该 reserve **正作抵押**：`_refreshAndValidateUserAccountData` → **HF 必须 ≥ 1.0**。

### 借款端

- **`borrow(reserveId, amount, onBehalfOf)`**
  - 校验：非 `paused`、非 `frozen`、`borrowable`。
  - `hub.draw(assetId, amount, msg.sender)` → `drawnShares +=`；首次借该 reserve 时检查 `MAX_USER_RESERVES_LIMIT` 并置 borrowing 位。
  - 末尾：`_refreshAndValidateUserAccountData`（**HF ≥ 1**）→ `_notifyRiskPremiumUpdate`。

- **`repay(reserveId, amount, onBehalfOf)`**
  - 校验：非 `paused`。
  - `calculateRestoreAmount` 拆分 **drawn 债务** 与 **premium 债务**；用户支付 `drawn + premium` 到 Hub。
  - `hub.restore(drawnAmount, premiumDelta)`；`drawnShares -=`；若 `drawnShares == 0` 清除 borrowing 位。

### 抵押开关

- **`setUsingAsCollateral(reserveId, usingAsCollateral, onBehalfOf)`**
  - 开启：刷新该 reserve 的 `dynamicConfigKey` 到最新。
  - 关闭：重算 HF（须 ≥ 1）并 `_notifyRiskPremiumUpdate`。
  - 仅 `supply` 不够；必须显式开启才参与 HF / riskPremium 计算。

### 清算

- **`liquidationCall(collateralReserveId, debtReserveId, user, debtToCover, receiveShares)`**
  - 委托 `LiquidationLogic.liquidateUser`（传入 `_liquidationConfig`、oracle、`UserAccountData` 等）。
  - 若清算后用户仍资不抵债 → `notifyReportDeficit`（Hub `reportDeficit`）。
  - 否则重算 `riskPremium` 并 `_notifyRiskPremiumUpdate`。

### 仓位维护（keeper / 用户）

- **`updateUserRiskPremium(onBehalfOf)`**：重算 riskPremium 并同步 premium 账；不强制 HF（调用方可为 position manager 或 admin）。
- **`updateUserDynamicConfig(onBehalfOf)`**：`refreshConfig=true` 刷新用户动态配置 + HF 校验 + premium 同步。

## 账户数据与风控（`_processUserAccountData`）

### 输出：`UserAccountData`

- **`healthFactor`**（WAD，1e18 = 1.00）：无债务时为 `type(uint256).max`。
- **`avgCollateralFactor`**（WAD）：按抵押品美元价值加权的平均 CF。
- **`totalCollateralValue`**：抵押品总市值（**未乘 CF**）。
- **`totalDebtValueRay`**：债务总市值（drawn + premium，RAY 精度）。
- **`riskPremium`**（BPS）：账户借款风险溢价。
- **`activeCollateralCount` / `borrowCount`**。

### 健康因子

遍历用户 bitmap 中 **作抵押** 且 `collateralFactor > 0` 且有 `suppliedShares` 的 reserve：

\[
\text{有效抵押} = \sum_i (CF_i \times Value_i)
\]

\[
HF = \frac{\sum_i (CF_i \times Value_i)}{TotalDebt} \quad (\text{WAD})
\]

- 抵押价值：`previewRemoveByShares` → `toValue`（对用户取整偏保守）。
- 债务：`drawnShares × drawnIndex + premiumDebtRay` → `toValue`（全精度）。

写操作后通过 `_refreshAndValidateUserAccountData` 要求 **HF ≥ `HEALTH_FACTOR_LIQUIDATION_THRESHOLD`（1.0）**。

### 风险溢价（`riskPremium`）

与 HF 并行计算，使用 **`collateralRisk`**（非 `collateralFactor`）：

1. 收集作抵押 reserve 的 `(collateralRisk, value)`。
2. 按 **risk 升序、value 降序** 排序（`KeyValueList`）。
3. 用抵押价值依次「覆盖」总债务，加权平均得到 `riskPremium`。

含义：债务优先由低风险抵押背书；需动用高风险抵押时，溢价上升。

### `refreshConfig` 参数

| 值      | 行为                                                                                   |
| ------- | -------------------------------------------------------------------------------------- |
| `true`  | 将用户 `dynamicConfigKey` 更新为 reserve 最新 key；用于 borrow/withdraw(抵押) 等写操作 |
| `false` | 用用户已锁定 key；用于清算前只读计算                                                   |

## Premium 同步（`_notifyRiskPremiumUpdate`）

当抵押组合或债务变化导致 `riskPremium` 改变时：

1. 写入 `positionStatus.riskPremium`。
2. 遍历用户所有 **borrowing** reserve。
3. 对每个 reserve：`calculatePremiumDelta`（目标 `premiumShares ≈ drawnShares × riskPremium`）。
4. **`hub.refreshPremium(assetId, premiumDelta)`**（无转账，`restoredPremiumRay` 必须为 0）。
5. `userPosition.applyPremiumDelta`。

Hub 校验：`premiumAfter == premiumBefore`（调档瞬间溢价债务不跳变）；之后随 `drawnIndex` 增长，溢价累积加快。

触发入口：`borrow`、`withdraw`(抵押)、`setUsingAsCollateral(false)`、清算成功、`updateUserRiskPremium`、`updateUserDynamicConfig`。

## 用户债务记账

### `UserPosition` 份额字段

| 字段                                 | 含义                                                         |
| ------------------------------------ | ------------------------------------------------------------ |
| `suppliedShares`                     | 存款份额（对应 Hub `addedShares`）                           |
| `drawnShares`                        | 基础借款份额；实际欠款 = `drawnShares × drawnIndex`          |
| `premiumShares` / `premiumOffsetRay` | 风险溢价债务；`premiumDebt = premiumShares × index − offset` |

### 借款总成本（直觉）

- **基础利息**：Hub `drawnRate` → `drawnIndex` 增长（池子利用率利率）。
- **风险溢价**：`riskPremium` → `premiumShares`（抵押组合决定，经 `refreshPremium` 落地）。

## Position Manager

- **治理**：`updatePositionManager(manager, active)`（Spoke Admin 启用合约）。
- **用户**：`setUserPositionManager(manager, approve)` 或 EIP-712 `setUserPositionManagersWithSig`。
- **校验**：`msg.sender == onBehalfOf` 或 `manager.active && manager.approval[user]`。

用于智能钱包、聚合器、自动化策略等代操场景。

## 权限与治理

- Spoke 管理入口多为 `restricted`（`AccessManager`）：
  - `addReserve`、`updateReserveConfig`、`addDynamicReserveConfig`、`updateDynamicReserveConfig`
  - `updateLiquidationConfig`、`updateReservePriceSource`、`updatePositionManager`
- Hub 侧 spoke 额度（`addCap`/`drawCap`/`active`/`halted`）由 **Hub Admin** 控制，与 Spoke Admin 分离。
- 系统安全边界：**双边白名单（Hub addSpoke + Spoke addReserve）+ HF/CF 风控 + Hub drawCap**。

## Spoke 变体

| 变体                    | 用途                    | 说明                                                        |
| ----------------------- | ----------------------- | ----------------------------------------------------------- |
| **`SpokeInstance`**     | 主借贷 Spoke            | 完整 `Spoke` 逻辑 + 代理部署                                |
| **`TreasurySpoke`**     | 协议金库 / fee receiver | 单 owner；直接对 Hub `add`/`remove`；常作 Hub `feeReceiver` |
| **`TokenizationSpoke`** | ERC4626 包装            | 单 Hub 单资产；将 Hub 份额代币化                            |

详见：`hub-fee-receiver-treasury-spoke.md`（fee receiver 与 TreasurySpoke 绑定）。

## 与 Hub 对照（速查）

| 维度     | Hub                        | Spoke                            |
| -------- | -------------------------- | -------------------------------- |
| 持币     | 是（流动性池）             | 否                               |
| 抵押校验 | 无                         | 有（HF、CF）                     |
| 用户账本 | spoke 级汇总               | 用户级仓位 + bitmap              |
| 利率     | `drawnRate` / `drawnIndex` | 不直接定利率；同步 `riskPremium` |
| 接入许可 | `addSpoke`                 | `addReserve`                     |

## 相关笔记

- Hub 总览：`hub-summary.md`
- Fee receiver / TreasurySpoke：`hub-fee-receiver-treasury-spoke.md`
