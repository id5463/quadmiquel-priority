# QuadMiquel 形式化证明 · 公开时间戳与核验包（Priority Timestamp Package）

本仓库为 [`id5463/quadmiquel`](https://github.com/id5463/quadmiquel) 最新形式化证明的公开时间戳记录：**完全四边形的 Lean 4 形式化**，覆盖 Miquel 点、Steiner 圆、Simson 线、Steiner 平行线，以及最新的 **Steiner 16 心定理**。

- 提交：`a020ca21c9b9e2dd21cd41e4a99c8b947c223105`（2026-12-11T20:28:30Z）
- 验证：在仓库锁定的工具链（Lean `v4.33.1` + Mathlib `0df444a`，见 `lean-toolchain` / `lake-manifest.json`）下，GitHub Actions 构建通过，`gate.sh` 门禁以 **PASS (112 declarations, standard axioms only)** 通过。
- CI 运行：[actions/runs/48869172352](https://github.com/id5463/quadmiquel/actions/runs/48869172352)

## 本包内容

| 文件 | 说明 |
|---|---|
| `quadmiquel-src-a020ca2.tar.gz` | 该提交的完整源码快照（`git archive`，SHA-256 见 `sha256sums.txt`） |
| `sha256sums.txt` / `source-sha256.txt` | 快照与逐文件校验和 |
| `gate-ci.log` | CI 中 `gate.sh` 完整输出：112 条 `#print axioms` 报告 + `PASS` 行 |
| `ci-run-48869172352.log` | CI 原始日志（GitHub 服务器生成） |
| `*.ots` | OpenTimestamps 时间戳（当前为公共日历的 Merkle 待定证明；升级获得比特币区块锚定后更新） |
| `README.md` | 本文件 |

## 核验方法

```sh
# 1. 校验源码快照完整性
sha256sum -c sha256sums.txt

# 2. 重建并运行门禁（需要 elan + Lean v4.33.1）
git clone https://github.com/id5463/quadmiquel && cd quadmiquel
git checkout a020ca21c9b9e2dd21cd41e4a99c8b947c223105
lake exe cache get && lake build && ./gate.sh   # 期望：PASS (112 declarations, standard axioms only)

# 3. 校验 OpenTimestamps（升级到比特币后）
ots verify quadmiquel-src-a020ca2.tar.gz.ots
ots verify sha256sums.txt.ots
ots verify gate-ci.log.ots
```

## 时间戳层级

1. **GitHub 服务器时间**：提交 `a020ca21` 的推送、CI 运行（2026-12-11T20:28:33Z 起）均由 GitHub 端记录，无法在事后伪造。
2. **OpenTimestamps**：`*.ots` 由 4 家独立公共日历（alice/bob.btc.calendar.opentimestamps.org、finney.calendar.eternitywall.com 等）在当天接收，Merkle 提交后进入比特币交易池等待出块。
3. **比特币区块锚定**（升级中）：日历出块后，执行 `ots upgrade *.ots` 即可将证明升级为比特币区块头锚定，任何人可用本地节点或 `ots verify` 独立核验。

> 注：以上是“证明存在时间”的证据。时间戳证明的是**本包哈希在给定时刻已存在**；证明本身的有效性由 Lean 内核检查（`gate.sh`）保证。

## 数学内容

- `QuadMiquel.miquel`：完全四边形的四个外接圆共点（Miquel 点）
- `QuadMiquel.steiner_circle`：四个外心与 Miquel 点共圆（Steiner 圆）
- `QuadMiquel.simson`：从 Miquel 点向四线作垂线的垂足共线（Simson 线）
- `QuadMiquel.steiner_parallel_line`：Simson 线 ∥ 四个垂心所在直线（Steiner 平行线）
- `QuadMiquel.Steiner16`（新增）：Steiner 16 心定理 —— 四个三角形（各去掉一条线）的 16 个三切心落在 8 个圆上，分为 𝒜/ℬ 两族，两族圆两两正交，两族圆心分别在两条互相垂直的直线上；`tritangentCenter_equidist` 给出等距刻画
- Layer 14（纯 Mathlib 重述）与 Layer 15（经典表述覆盖 `cov_*`）

## 许可

源码与文档沿用原仓库许可：代码 Apache-2.0，文档 CC BY 4.0。
