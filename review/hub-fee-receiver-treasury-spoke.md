# 将 Hub 的 fee receiver 设为 TreasurySpoke（TreasurySpokeInstance）

本文说明如何把某个 Hub 资产上的 **`feeReceiver`** 配置为金库 Spoke：链上实际使用的是 **可升级代理合约的地址**；实现合约为 **`TreasurySpokeInstance`**（继承 `TreasurySpoke`）。测试与配置里常写作 `address(treasurySpoke)`，即 **代理地址**，而非仅“实现合约类名”本身。

## 角色关系

| 组件                      | 作用                                                                                                                                                 |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Hub `feeReceiver`**     | 每个 `assetId` 上的一个 **Spoke 地址**；协议把流动性费（`liquidityFee`）累积后，通过 `mintFeeShares` 等形式记为该地址在 Hub 上的 **`addedShares`**。 |
| **TreasurySpoke**         | 专门用作金库的 Spoke：**单用户（owner）** 控制，可把 Hub 上的头寸视为“供应资产”，并通过 `withdraw` 取回底层代币、`supply` 再存回 Hub。               |
| **TreasurySpokeInstance** | `TreasurySpoke` 的具体实现合约，用于部署在代理后面。                                                                                                 |

源码参考：`src/spoke/TreasurySpoke.sol`、`src/spoke/instances/TreasurySpokeInstance.sol`。

## 部署顺序（与测试基线一致）

测试里在 `Base.t.sol` 的 `deployFixtures` 中典型做法：

1. 部署 **`TreasurySpokeInstance`** 作为实现。
2. 通过 **`DeployUtils.proxify`** 部署代理，并在初始化时调用 **`TreasurySpokeInstance.initialize(treasuryAdmin)`**，得到 **`ITreasurySpoke` 代理地址**。
3. 该 **代理地址** 即后续作为 **`feeReceiver`** 传入 Hub 的地址。

要点：`feeReceiver` 必须是 **Hub 调用时能作为 `msg.sender` 参与 Hub 逻辑** 的合约地址；金库使用代理地址即可。

## 在 Hub 上绑定 fee receiver

### 方式 A：`addAsset` 时直接指定

创建资产时第三个参数即为 `feeReceiver`，应传入 **Treasury 代理地址**（与测试 `configureTokenList` 中一致）：

- `hub.addAsset(underlying, decimals, address(treasurySpoke), irStrategy, irData)`

Hub 会把该地址 **注册为该资产下的 Spoke**，并套用 fee receiver 的默认 Spoke 配置（最大 `addCap`、`drawCap == 0` 等），见 `Hub._addFeeReceiver`。

### 方式 B：已有资产上修改 receiver

通过 **`Hub.updateAssetConfig`**（需 AccessManager 授权），或经 **`HubConfigurator.updateFeeReceiver` / `updateFeeConfig`**（configurator 侧 `restricted`），把 `AssetConfig.feeReceiver` 设为 Treasury 代理地址。

`HubConfigurator.updateFeeReceiver` 会读取当前配置，仅替换 `feeReceiver` 后调用 `hub.updateAssetConfig`（`irData` 为空表示不更换利率策略），见 `src/hub/HubConfigurator.sol`。

**更换 receiver 时** Hub 会：先对 **旧** `feeReceiver` 尝试 `_mintFeeShares`；将 **旧** fee receiver 的 Spoke 额度配置清零（保留其 `active` / `halted`）；再为 **新** 地址执行 `_addFeeReceiver`（新地址 **不能** 已是该资产下列出的 Spoke，否则会 `SpokeAlreadyListed`）。

## 费率与其它配置

- **`liquidityFee`**：BPS，为 0 时不产生未实现费用。测试里常在 `addAsset` 之后单独 `updateAssetConfig` 写入 `liquidityFee` 与再次确认 `feeReceiver`（见 `Base.t.sol` 中 `configureTokenList`）。
- **`mintFeeShares`**：需具备 Hub 上对应 **restricted** 权限的角色调用；把 `realizedFees` 按当前份额价铸成 **`addedShares`** 记入 **当前** `feeReceiver` Spoke。若 fee receiver Spoke **`active == false`**，铸造会 revert。

## feeReceiver 如何收取手续费

fee receiver **不会**在每次计息时自动收到 ERC20 转账；手续费先在 Hub 内以 **资产单位** 记账，再经 **铸份额** 记到 fee receiver 的 Spoke，最后由金库（或其它控制该地址的主体）**`remove` 提现** 才变成钱包里的底层代币。整体可分四步理解。

### 1. 费用从哪来（计息 + BPS）

当 `liquidityFee > 0` 且 `drawnIndex` 随时间增长时，Hub 按 **`liquidityFee`（BPS）** 从「聚合债务规模」的增加额里切出一部分作为协议费。聚合债务包含 drawn、premium 与 deficit 等（见 `AssetLogic._calculateAggregatedOwedRay` 与 `getUnrealizedFees`）。

实现上：

- **`getUnrealizedFees(drawnIndex)`**：用当前指数相对 **上次落库的 `drawnIndex`** 算出「聚合应付」增加了多少资产单位，再 **`percentMulDown(liquidityFee)`** 得到本次应计费用。
- **`accrue()`**（在几乎所有会改状态的操作前执行）：把未实现费用累加进 **`realizedFees`**，并更新 `drawnIndex` / 时间戳（见 `AssetLogic.accrue`）。

因此：**只要有借贷计息、`liquidityFee` 非零，费用会持续在账上累积**；无需 fee receiver 主动调用 Hub 也会在别人 `add` / `draw` / `restore` 等交互时顺带 `accrue`。

### 2. 为何暂时“看不见”链上余额（份额定价）

`totalAddedAssets` 的计算会 **减去** `realizedFees` 与当前 **`getUnrealizedFees`**，使已计提、尚未铸给 receiver 的费用 **不计入** 存款人的份额净值，避免 LP 被动稀释；等铸给 fee receiver 后再通过份额会计对齐。

查询累计费用（含未实现）可用 **`hub.getAssetAccruedFees(assetId)`**（`realizedFees + getUnrealizedFees(当前指数)`）。

### 3. 记到 feeReceiver 名下：`mintFeeShares`

有权限者调用 **`hub.mintFeeShares(assetId)`** 时，内部 **`_mintFeeShares`** 会：

1. 取 **`realizedFees`**（资产数量），按 **`toAddedSharesDown`** 换成 **`addedShares`**（向下取整）；
2. 若换得的份额为 **0**（费用尚不足 1 个最小份额单位），则 **整笔不铸、不消耗费用**，直接返回 0；
3. 否则：**全局 `asset.addedShares` 与 `_spokes[assetId][feeReceiver].addedShares` 同量增加**，并 **`realizedFees = 0`**，发出 **`MintFeeShares`** 事件。

至此，手续费从「协议应得资产数」变成了 **feeReceiver 地址在 Hub 上的存款份额**，仍 **不是** 已转到金库合约余额的 ERC20；金库合约若需动用，要走下一步。

### 4. 其它进入 feeReceiver 的路径：`payFeeShares`

任意已注册的 Spoke 可调用 **`hub.payFeeShares(assetId, shares)`**，把自己名下的 **`addedShares`** 转给 **当前** `asset.feeReceiver` 对应 Spoke（事件为 **`TransferShares`**）。接口语义上可用于清算费等 **一次性** 把份额拨给金库，与 `liquidityFee` 计息无关。

### 5. 变成可转走的底层代币：Treasury `withdraw`

fee receiver 为 **`TreasurySpoke`** 时，由 **owner** 调用 **`withdraw(hub, underlying, amount)`**，内部 **`hub.remove(..., amount, msg.sender)`**，Hub 把 **underlying** 转给 **owner**（见 `TreasurySpoke.withdraw`）。因此：

| 阶段                        | fee receiver 拿到的是什么                                     |
| --------------------------- | ------------------------------------------------------------- |
| 计息后、`mintFeeShares` 前  | 仅协议负债（`realizedFees` / 未实现费用），无 ERC20 进金库    |
| `mintFeeShares` 后          | Hub 上该地址的 **`addedShares` / `getSpokeAddedAssets`** 增加 |
| `TreasurySpoke.withdraw` 后 | owner 收到 **underlying** ERC20                               |

运营上常见顺序：**定期或有权限者调用 `mintFeeShares`** → **金库 owner `withdraw`**；测试辅助见 **`_withdrawLiquidityFees`**（`tests/setup/BaseHelpers.sol`）。

## 金库侧：如何动用累积费用

`TreasurySpoke` 的 **`withdraw(hub, underlying, amount)`** 会：

1. 解析 `assetId = hub.getAssetId(underlying)`；
2. 可取数量不超过 `hub.getSpokeAddedAssets(assetId, address(this))`；
3. 调用 **`hub.remove(assetId, amount, msg.sender)`**，将底层代币转到 **owner**（`msg.sender` 为 owner 时即为 owner 收款）。

典型测试辅助流程（见 `tests/setup/BaseHelpers.sol` 的 `_withdrawLiquidityFees`）：

1. 由有权限的账户调用 **`hub.mintFeeShares(assetId)`**（若有可铸份额）；
2. 读取 `hub.getSpokeAddedAssets(assetId, treasurySpoke)`；
3. **`vm.prank(treasuryAdmin)`** 调用 **`treasurySpoke.withdraw(hub, underlying, amount)`**。

金库也可 **`supply` / `supplySkimmed`** 向 Hub 追加存款（仅 owner），便于再投资。

## 运维检查清单

1. **链上配置的 `feeReceiver` 是 Treasury 的代理地址**，实现可为 `TreasurySpokeInstance`。
2. **不要将 fee receiver 对应 Spoke 设为 `active = false`**，否则 **`mintFeeShares`**（含更换 receiver 前的内部铸造）可能失败。
3. **更换 `feeReceiver`** 前确认旧地址上费用与运营预期；旧地址的 **add/draw cap 会被置零**。
4. 若使用 **HubConfigurator**，需为调用方配置 **`HUB_CONFIGURATOR_ROLE`** 等，且 configurator 依赖的 **Hub 管理权限** 已授予（测试见 `setUpHubConfiguratorRoles`）。

## 代码索引

| 主题                                                        | 位置                                                      |
| ----------------------------------------------------------- | --------------------------------------------------------- |
| Treasury 逻辑                                               | `src/spoke/TreasurySpoke.sol`                             |
| 实现合约                                                    | `src/spoke/instances/TreasurySpokeInstance.sol`           |
| Fee receiver + Spoke 默认配置 / `mintFeeShares`             | `src/hub/Hub.sol`                                         |
| 费用计提、`accrue`、`totalAddedAssets`、`getUnrealizedFees` | `src/hub/libraries/AssetLogic.sol`                        |
| Configurator 更新 fee receiver                              | `src/hub/HubConfigurator.sol`                             |
| 测试：部署代理 + `addAsset`/`updateAssetConfig`             | `tests/setup/Base.t.sol`                                  |
| 测试：Configurator 更新 receiver                            | `tests/contracts/hub/configurator/HubConfigurator.t.sol`  |
| 测试：提现费用辅助                                          | `tests/setup/BaseHelpers.sol`（`_withdrawLiquidityFees`） |

## 相关笔记

- Hub 总览：`hub-summary.md`（与本目录下其它 `hub-*.md` 命名一致）
