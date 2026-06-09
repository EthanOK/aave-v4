# Aave V4 协议 Review（`main` 分支）

> 范围：`main` @ `1e8de863`（`src/hub/`、`src/spoke/`、关键 libraries）  
> 方法：架构梳理 + 信任边界分析 + 经济不变量核对 + 已知设计取舍  
> 说明：工作区无相对 `main` 的 diff，Automated bugbot/security 子代理因空 diff 未启动；本文为人工协议 review。

---

## 1. 架构结论（一句话）

**Hub = 流动性账本 + 授信池；Spoke = 抵押风控 + 用户仓位。**  
安全不靠在 Hub 内验抵押，而靠在 **「谁能成为 spoke + 额度 + Spoke 侧 HF」** 三层治理与技术约束的组合。

---

## 2. 核心不变量（官方 + 代码）

来自 `docs/overview.md`，Hub 侧应维护：

1. 全局 `drawnShares` == 各 spoke `drawnShares` 之和
2. Hub `added` 资产 ≥ 各 spoke `added` 之和（份额换算）
3. 全局 `addedShares` == 各 spoke `addedShares` 之和
4. 供给份额价格、`drawnIndex` 单调不降

Spoke 侧关键约束：

- 写操作后 HF ≥ 1.0（`HEALTH_FACTOR_LIQUIDATION_THRESHOLD`）
- `premiumRayAfter + restoredPremiumRay == premiumRayBefore`（Hub premium 调整自洽）
- 清算仅当 HF < 1 且抵押已启用、`collateralFactor > 0`

---

## 3. 信任边界

```mermaid
flowchart LR
    Gov["Governor / AccessManager"]
    Hub["Hub\n授信 + 流动性"]
    Spoke["Spoke\nHF + 仓位"]
    User["用户"]

    Gov -->|addSpoke, drawCap, halt| Hub
    Gov -->|addReserve, CF, oracle| Spoke
    User --> Spoke
    Spoke -->|add/draw/restore/refreshPremium| Hub
```

| 角色                  | 信任假设                                                                      |
| --------------------- | ----------------------------------------------------------------------------- |
| **Hub Admin**         | 只给可信 Spoke `addSpoke`；`drawCap`/`active`/`halted` 配置正确               |
| **Spoke Admin**       | `addReserve`、CF/collateralRisk、预言机源配置正确                             |
| **已登记 Spoke 合约** | 调用 Hub 时 `msg.sender` 即 spoke 地址；恶意/有漏洞 Spoke 可在 cap 内抽流动性 |
| **Oracle**            | 每 Spoke 独立、`ORACLE` immutable；错误价格 → HF/清算失真                     |
| **Governor**          | `eliminateDeficit`、`mintFeeShares`、紧急停机                                 |

**要点**：Hub **不验证** 用户是否有抵押；抵押逻辑全在 Spoke。

---

## 4. Findings

### High — 运营/治理类（非单点代码 bug，但属主风险）

| ID  | 问题                            | 位置/机制                                                                                            | 建议                                                                                           |
| --- | ------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| H-1 | **双边接入可单配**              | `Spoke.addReserve` 不检查 `hub.isSpokeListed`；仅 `addReserve` 未 `addSpoke` 时用户操作在 Hub revert | 部署 checklist：每个 `(hub, assetId, spoke)` 必须双向配置；监控 `AddReserve` / `AddSpoke` 配对 |
| H-2 | **Hub 授信模型**                | 已登记 Spoke 可在 `drawCap` 内 `draw`，Hub 无抵押校验                                                | 仅接入审计过的 Spoke；`drawCap` 按链/资产审慎设置；异常 draw 监控                              |
| H-3 | **坏账吸收**                    | `eliminateDeficit` 烧 LP `addedShares` 消 `deficitRay`，无外部注资                                   | 明确社会化为产品设计；治理需有 deficit 监控与兜底流程                                          |
| H-4 | **Oracle 不可升级（Spoke 级）** | `ORACLE` immutable                                                                                   | 预言机失效需换 Spoke 实现/新部署；多 Spoke 隔离降低 blast radius                               |

### Medium — 设计取舍 / 需知情

| ID  | 问题                             | 说明                                                                                        |
| --- | -------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| M-1 | **动态配置滞后**                 | 用户 `dynamicConfigKey` 可锁定旧 `collateralFactor`；`refreshConfig=false` 的只读路径不刷新 | 降 LTV 治理后依赖用户 `borrow`/`withdraw`/清算等触发刷新；可考虑 keeper `updateUserDynamicConfig` |
| M-2 | **riskPremium 与基础利率解耦**   | `getDrawnRate` 不用 premium；溢价靠 `premiumShares` + index                                 | 文档/前端需区分「基础 APY」与「risk premium 成本」                                                |
| M-3 | **`halted` 不对称**              | Hub：`halted` 阻止 add/remove/draw 等；`refreshPremium` 仍允许                              | 有意设计（仓位调价）；需知 halted 不能停 premium 结构更新                                         |
| M-4 | **`addReserve` 与 Hub 登记解耦** | Spoke 可先上架 reserve，Hub 未登记前无法实际用                                              | 测试/脚本易漏 `addSpoke`；见 H-1                                                                  |
| M-5 | **TreasurySpoke 中心化**         | `feeReceiver` 常为 TreasurySpoke；`onlyOwner` 提币                                          | 与 v3 Collector 类似；owner 密钥为托管重点                                                        |

### Low — 边界与体验

| ID  | 问题                                   | 说明                                                          |
| --- | -------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------- |
| L-1 | **零借款池存款无借贷利息**             | `drawnShares==0` 时 `drawnIndex` 不涨                         | 纯 supply 在零利用率下无 borrow-side yield；符合设计                |
| L-2 | **取整对用户不利**                     | 抵押 `previewRemoveByShares` down、债务全精度、清算 dust 规则 | 有利于协议；前端应展示「最大可提/可清算」                           |
| L-3 | **`MAX_USER_RESERVES_LIMIT` 默认 128** | 可配 1~65535；65535=无 cap                                    | 与 v3 不同（v3 池子 128 硬顶）；部署文档应写明选用值                |
| L-4 | **Multicall + 签名 intent**            | Spoke 继承 `Multicall`、`IntentConsumer`                      | 依赖 `nonReentrant` 与受信组件；不支持 callback token（文档已声明） |

### Info — 正向设计

| ID  | 亮点                                                           |
| --- | -------------------------------------------------------------- |
| I-1 | Hub-Spoke 账本分层清晰：份额在 Hub，仓位/HF 在 Spoke           |
| I-2 | Premium delta 守恒校验（`InvalidPremiumChange`）防止无还款调账 |
| I-3 | `PositionStatusMap` 分桶位图，遍历活跃 reserve 省 gas          |
| I-4 | 清算 `LiquidationLogic` 独立库，dust/self-liquidation 校验完整 |
| I-5 | `ReentrancyGuardTransient` + Hub 无 callback 假设，攻击面可控  |
| I-6 | `AccessManager` + Config Engine 委托调用链，治理权限可编排     |

---

## 5. Hub 专项

| 模块              | Review 结论                                                        |
| ----------------- | ------------------------------------------------------------------ |
| `add`/`remove`    | 先 `accrue`；余额对账 `balanceOf >= liquidity`；份额取整方向正确   |
| `draw`/`restore`  | `drawCap` 按 `owed + deficit`；restore 防还多                      |
| `reportDeficit`   | 坏账计入 `deficitRay`；与清算链路衔接                              |
| `refreshPremium`  | 仅调账不转账；`restoredPremiumRay==0`；`riskPremiumThreshold` 上限 |
| `sweep`/`reclaim` | 仅 `reinvestmentController`；swept 计入 `totalAddedAssets`         |
| 利率              | 利用率 \(u = drawn/(liquidity+drawn+swept)\)；premium 不进 IR      |

详见：`review/hub-summary.md`

---

## 6. Spoke 专项

| 模块                      | Review 结论                                           |
| ------------------------- | ----------------------------------------------------- |
| `supply`/`withdraw`       | 币经 `msg.sender`；`frozen` 仅禁 supply 不禁 withdraw |
| `borrow`/`repay`          | 末尾 HF 校验 + `_notifyRiskPremiumUpdate`             |
| `_processUserAccountData` | HF 用 CF；riskPremium 用 collateralRisk 覆盖排序      |
| `setUsingAsCollateral`    | 种类上限；开抵押刷新 dynamic key                      |
| `liquidationCall`         | HF<1；可 `receiveShares`；资不抵债 → `reportDeficit`  |
| 位图                      | 128 reserve/bucket；与 v3 不同，池子 reserve 数可扩展 |

详见：`review/spoke-summary.md`（含 **用户侧 Spoke 调用关系图** 与时序图）

---

## 7. 与 Aave v3 差异（Review 视角）

| 维度         | v3                   | v4（main）                                                 |
| ------------ | -------------------- | ---------------------------------------------------------- |
| 池子结构     | 单 Pool              | Hub + 多 Spoke                                             |
| 最大 reserve | 128 硬编码           | Spoke 无 128 硬顶；用户种类 `MAX_USER_RESERVES_LIMIT` 可配 |
| 借款定价     | 主要利用率           | 利用率 + **riskPremium（抵押组合）**                       |
| 坏账         | 储备 factor / 拍卖等 | Hub `deficitRay` + `eliminateDeficit` 烧 LP 份额           |
| 升级         | Pool 可升级          | Spoke 可升级；Hub 设计偏 immutable                         |

---

## 8. 测试与形式化

- `main` 上测试覆盖较全（`tests/contracts/hub`、`tests/contracts/spoke`、gas、升级等）。
- 远程分支存在 `certora` 相关 CI，**当前 `main` 工作区无 `.spec` 文件**；形式化验证需对照官方审计/Certora 分支。

**建议本地验证**：

```bash
forge test -vvv
make coverage   # 若 Makefile 可用
```

---

## 9. 部署/治理 Checklist

- [ ] 每个 Spoke：`addReserve` 与 Hub `addSpoke` 成对完成
- [ ] `drawCap` / `addCap` 按链与资产设置，非生产 Spoke 不设 `MAX`
- [ ] `riskPremiumThreshold` 与 Spoke 风险模型一致
- [ ] Oracle 源与 reserve `priceSource` 对齐；Spoke `ORACLE` 地址确认
- [ ] `feeReceiver` TreasurySpoke owner 多签/托管
- [ ] `MAX_USER_RESERVES_LIMIT` 部署值文档化（默认 128）
- [ ] 降 CF 治理后监控未刷新 `dynamicConfigKey` 的仓位
- [ ] `eliminateDeficit` 角色与 deficit 监控告警

---

## 10. 总结

| 维度              | 评级（协议设计成熟度） | 说明                               |
| ----------------- | ---------------------- | ---------------------------------- |
| 架构清晰度        | 强                     | Hub/Spoke 职责分离明确             |
| 链上风控（Spoke） | 强                     | HF、清算、premium 守恒完整         |
| 治理/中心化风险   | 需持续关注             | 授信 Spoke + cap + oracle 为信任根 |
| 运营复杂度        | 中高                   | 双向接入、动态配置、premium 同步   |

**未发现「单函数明显可被未授权用户盗币」类逻辑漏洞**；主要风险集中在 **治理配置错误、恶意/有漏洞 Spoke 在授信额度内抽流动性、oracle/坏账社会化的系统性假设**——与官方 overview 一致，属预期信任模型而非实现疏漏。

---

## 相关文档

- `review/hub-summary.md`
- `review/spoke-summary.md`（用户侧调用关系图、supply/withdraw/borrow/repay/清算时序图）
- `review/hub-fee-receiver-treasury-spoke.md`
- `docs/overview.md`
