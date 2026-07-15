# Aurora Blue/Green 停机测试 — 权威统一结果（Consolidated Results）

> **本文档是 v9→v17 全部 377 个真实测量的权威汇总。**
> 配置 ↔ 结果一一对应，按 `writer机型 × reader机型 × TPS × 场景` 四维统计。
> 数据来源：`dashboard/data/v16-matrix-percentiles.csv`、`v17-matrix-percentiles.csv`（真实测量，非估算）。
>
> 生成日期：2026-06-01 | 数据截止：v17（2026-05-25）

---

## 0. 一句话结论

| 场景 | 最优结果 | 决定因素 | 客户端可优化空间 |
|------|---------|---------|----------------|
| **Reboot** | **10–20 ms**（p50） | **reader 机型**（最强信号） | 已榨干，靠基础设施 |
| **Blue/Green 切换** | **~3.3–3.7 s**（p50 floor） | 服务端 BG 插件 4s 宽限窗 | 已触底，客户端无能为力 |
| **Failover** | **~8–12 s**（p50） | 服务端控制面（检测+选举+DNS） | ~95% 已达极限，剩 1–2s |

**核心洞察**：v11 客户端参数已是「可辩护的局部最优」。真正的 reboot 速度杠杆是 **reader 实例规格**，不是 JDBC 参数。

---

## 1. 测量方法（精度声明）

| 维度 | 规格 |
|------|------|
| STATS 采样精度 | **100 Hz（±10 ms）** — v17 用此精度，是权威数据 |
| 每格样本数 | **n=5**（5 个并行 Aurora 集群，各 1 轮） |
| 场景 | Blue/Green 切换、Failover、Reboot（3 种） |
| 指标 | 客户端观测停机 = `max(writeMaxMs, readMaxMs)`（ms） |
| 客户端配置 | v11-final（生产推荐）+ TPS 档位调 pool/threads |

> ⚠️ **v16 的 reboot 数据（RB≈0ms）是 10Hz 测量伪影，已废弃。** 本文档 reboot 一律采用 v17（100Hz）数据。BG/FO 上 v16 与 v17 高度吻合（误差 <±25%），互为印证。

---

## 2. 权威统计主表（配置 ↔ 结果）

每行 = 一个 `(writer × reader × TPS × 场景)` 格子，n=5，单位 ms。

### TPS 1280（机型臂 — 4 种 writer 全覆盖）

| writer | reader | 场景 | n | p50 | p95 | max | stdev | 对应 config |
|--------|--------|------|---|-----|-----|-----|-------|------------|
| r7g.large | t3.medium | BG切换 | 5 | 4140 | 5298 | 5340 | 558 | `v17-tps1280.yaml` |
| r7g.large | t3.medium | Failover | 5 | 9560 | 10996 | 11280 | 1167 | `v17-tps1280.yaml` |
| r7g.large | t3.medium | **Reboot** | 5 | **190** | 198 | 200 | 29 | `v17-tps1280.yaml` |
| r7g.2xlarge | r7g.large | BG切换 | 5 | 3880 | 4620 | 4630 | 466 | `v17-tps1280.yaml` |
| r7g.2xlarge | r7g.large | Failover | 5 | 8720 | 11892 | 12000 | 2152 | `v17-tps1280.yaml` |
| r7g.2xlarge | r7g.large | **Reboot** | 5 | **30** | 48 | 50 | 10 | `v17-tps1280.yaml` |
| r7g.4xlarge | r7g.large | BG切换 | 5 | 3772 | 4410 | 4420 | 357 | `v17-tps1280.yaml` |
| r7g.4xlarge | r7g.large | Failover | 5 | 8480 | 8920 | 8940 | 734 | `v17-tps1280.yaml` |
| r7g.4xlarge | r7g.large | **Reboot** | 5 | **30** | 40 | 40 | 4 | `v17-tps1280.yaml` |
| r7g.8xlarge | r7g.2xlarge | BG切换 | 5 | 3370 | 4254 | 4261 | 452 | `v17-tps1280.yaml` |
| r7g.8xlarge | r7g.2xlarge | Failover | 5 | 8140 | 14368 | 15240 | 2807 | `v17-tps1280.yaml` |
| r7g.8xlarge | r7g.2xlarge | **Reboot** | 5 | **20** | 23 | 24 | 1 | `v17-tps1280.yaml` |

### TPS 2560 / 4000（TPS 臂 — 仅 r7g.8xlarge）

| writer | reader | TPS | 场景 | n | p50 | p95 | max | stdev | 对应 config |
|--------|--------|-----|------|---|-----|-----|-----|-------|------------|
| r7g.8xlarge | r7g.2xlarge | 2560 | BG切换 | 5 | 3821 | 4622 | 4655 | 501 | `v17-tps2560.yaml` |
| r7g.8xlarge | r7g.2xlarge | 2560 | Failover | 5 | 11040 | 15130 | 16100 | 2846 | `v17-tps2560.yaml` |
| r7g.8xlarge | r7g.2xlarge | 2560 | **Reboot** | 5 | **10** | 10 | 10 | 0 | `v17-tps2560.yaml` |
| r7g.8xlarge | r7g.2xlarge | 4000 | BG切换 | 5 | 3715 | 5250 | 5431 | 716 | `v17-tps4000.yaml` |
| r7g.8xlarge | r7g.2xlarge | 4000 | Failover | 5 | 11590 | 15300 | 15990 | 2424 | `v17-tps4000.yaml` |
| r7g.8xlarge | r7g.2xlarge | 4000 | **Reboot** | 5 | **20** | 28 | 30 | 6 | `v17-tps4000.yaml` |

---

## 3. 三大规律（数据驱动）

### 规律 1：Reboot 速度由 **reader 机型**决定（最强信号）

| reader 机型 | Reboot p50 | 相对 t3.medium |
|------------|-----------|---------------|
| t3.medium | 190 ms | 1× （基准） |
| r7g.large | 30 ms | **6× 更快** |
| r7g.2xlarge | 10–20 ms | **10–19× 更快** |

> **生产建议**：å®¢æ·生产环境 reader 用 **r7g.2xlarge 及以上**，reboot 停机可压到 10–20 ms。这是比任何 JDBC 调参都大的杠杆。

### 规律 2：Blue/Green 切换有 ~3.3–3.7s 服务端硬底

所有机型 BG p50 都落在 3370–4140 ms，**与 writer 规格基本无关**。根因是 BG 插件硬编码的 4s `SuspendConnectRouting` 宽限窗 —— 客户端优化打不破。生产配置 reboot timeout 应 **≥ 100ms**（有 reader）。

### 规律 3：Failover ~8–12s 且方差巨大，服务端主导

FO p50 在 8140–11590 ms，stdev 高达 2152–2846 ms（p95 冲到 15–16s）。这是 RDS 控制面时间（故障检测 6s + writer 选举 + DNS 传播）主导，客户端最多再省 1–2s。**应用须配置 failover 重试覆盖此窗口。**

---

## 4. 矩阵覆盖度（L 形稀疏矩阵）

每格含 BG/FO/RB × n=5。

| writer \ TPS | 1280 | 2560 | 4000 |
|-------------|------|------|------|
| r7g.large | ✅ | ❌ 空缺 | ❌ 空缺 |
| r7g.2xlarge | ✅ | ❌ 空缺 | ❌ 空缺 |
| r7g.4xlarge | ✅ | ❌ 空缺 | ❌ 空缺 |
| r7g.8xlarge | ✅ | ✅ | ✅ |

**已填 6/12 格，空缺 6 格。** 机型臂（4机型@1280）+ TPS臂（8xlarge@3档），共用 M4 角点。

### 未来补测优先级（阶段2 候选，按 ROI）

| 优先级 | 补测格子 | 价值 | 估算成本 |
|--------|---------|------|---------|
| 🥇 高 | r7g.2xlarge @ 2560/4000 | 验证生产推荐机型在高负载下的表现 | ~$10-22 |
| 🥈 中 | r7g.4xlarge @ 2560/4000 | 补全中端机型 TPS 曲线 | ~$10-22 |
| 🥉 低 | r7g.large @ 2560/4000 | 小机型高负载边界（T3 在 8X 已见 BG 脆弱） | ~$10-22 |

> 补满 6 格后矩阵变矩形，未来「加新机型」才真正等于「加一行」。

---

## 5. 待澄清的开放维度（诚实声明）

1. **reader 未独立扫描** — reader 规格与 writer 绑定测试（M1=t3.medium, M2/M3=r7g.large, M4+=r7g.2xlarge），未做正交。8X writer × t3.medium reader 等组合从未测。
2. **机型仅 r7g（Graviton3）** — 无 r6g / r8g / x86（r6i/r7i）数据。换族是新轴，非加行。
3. **timeout 参数只测了向下方向** — connectTimeout/socketTimeout 仅各测 1 个更低点（更差），向上（1500–5000）未扫，不能证明 v11 在峰值。
4. **同 AZ 测试** — 所有测试同 AZ；å®¢æ·生产跨 3 AZ，跨 AZ 网络分区 failover 未测。

---

## 6. 数据溯源

| 数据集 | 文件 | 用途 |
|--------|------|------|
| v17 原始测量 | `dashboard/data/v17-raw-measurements.csv`（90 行） | reboot 权威 + BG/FO |
| v17 分位统计 | `dashboard/data/v17-matrix-percentiles.csv` | 本文档主表来源 |
| v16 原始测量 | `dashboard/data/v16-raw-measurements.csv`（88 行） | BG/FO 佐证（reboot 已废弃） |
| v11 基线报告 | `docs/REPORTS/2026-05-17-v11-cdk-parallel.md` | 单机型基线 |
| 演进全史 | `docs/EVOLUTION-v9-to-v17.md` | v9→v17 调参历程 |

**项目总计**：377 个真实测量，~$370 AWS 花费，7 个版本，10 天。
