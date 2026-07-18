<div align="center">

# Aurora BG Toolkit

**Production-grade, reproducible test harness for measuring Amazon Aurora MySQL downtime during Blue/Green switchover, Failover, and Reboot — full IaC, 5-cluster parallel, ±10 ms precision (v17, 100 Hz sampling), ~$5 per run.**

[![CI](https://github.com/aws-samples/sample-aurora-bg-downtime-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/aws-samples/sample-aurora-bg-downtime-toolkit/actions/workflows/ci.yml)
[![License: MIT-0](https://img.shields.io/badge/License-MIT--0-yellow.svg)](LICENSE)
[![Java 17](https://img.shields.io/badge/Java-17-orange.svg?logo=openjdk&logoColor=white)](https://openjdk.org/projects/jdk/17/)
[![CDK 2.x](https://img.shields.io/badge/AWS%20CDK-2.x-FF9900.svg?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cdk/)
[![Aurora MySQL](https://img.shields.io/badge/Aurora%20MySQL-3.10.4-2997ff.svg?logo=amazonaws&logoColor=white)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraMySQLReleaseNotes/)
[![JDBC Wrapper](https://img.shields.io/badge/aws--advanced--jdbc--wrapper-4.0.1-30d158.svg)](https://github.com/awslabs/aws-advanced-jdbc-wrapper)
[![HikariCP](https://img.shields.io/badge/HikariCP-4.0.3-bf5af2.svg)](https://github.com/brettwooldridge/HikariCP)
[![Measurements](https://img.shields.io/badge/measurements-377-brightgreen.svg)](#-optimization-journey-v9--v17)

</div>

![Architecture](svg/architecture.svg)

<div align="center"><sub><b>The headline:</b> with a properly-sized reader replica, rebooting the Aurora writer triggers a cluster auto-failover and the JDBC wrapper transparently follows — application-visible downtime is <b>≤ 30 ms</b>.</sub></div>

---

## ⚡ TL;DR

Measured on the production topology — `r7g.8xlarge` writer + `r7g.2xlarge` reader, 4000 TPS, v17 100 Hz sampling:

| Scenario | P50 | P95 | Max | What sets the floor |
|---|---|---|---|---|
| 🔵🟢 **Blue/Green switchover** | **3.7 s** | 5.3 s | 5.4 s | 4 s `SuspendConnectRouting` (BG plugin, hardcoded) |
| 🔀 **Failover** | **11.6 s** | 15.3 s | 16.0 s | RDS control-plane pace |
| ♻️ **Reboot writer** | **20 ms** | 28 ms | 30 ms | Cluster auto-failover (reader promoted) |

> **Reboot depends on the reader replica.** Reader-class ladder: `t3.medium` 190 ms → `r7g.large` 30 ms → `r7g.2xlarge` 10–20 ms. **With no reader at all, reboot degrades to ~6.6 s** — production must never run writer-only.

<div align="center">

[Quick Start](#-quick-start) ·
[Optimal Config](#-optimal-config-v11) ·
[Results at a Glance](#-results-at-a-glance) ·
[Optimization Journey](#-optimization-journey-v9--v17) ·
[Why These Parameters](#-why-these-parameters) ·
[**📑 Final Report**](docs/FINAL-REPORT.md) ·
[Reports](docs/REPORTS) ·
[Dashboard](dashboard/index.html)

</div>

---

## 🎯 What / Why / How

**What** — A one-command harness that spins up real Aurora infrastructure, drives it through Blue/Green switchover, failover, and reboot while a JDBC client hammers it under production-like load, measures the exact application-visible downtime at 100 Hz, renders a dashboard + report, and tears everything down. ~2 h wall-clock, ~$5 AWS.

**Why** — AWS customers routinely report **30–60 second blackouts during Aurora MySQL Blue/Green switchovers** (versus the documented 3–5 seconds). The root cause is almost always JDBC client misconfiguration interacting with DNS caching and connection-pool behavior — not the database itself. This toolkit lets you reproduce the pain, prove the fix, and measure the residual floor with rigorous statistics.

**How** — CDK deploys a network stack, 5 Aurora clusters, and a client runner. A Python orchestrator runs the 5 clusters in parallel, each cycling through BG + failover + reboot rounds. A Java client (aws-advanced-jdbc-wrapper + HikariCP) runs a mixed read/write workload and emits high-frequency `STATS` lines; downtime is the `write_ok=0` gap.

<details>
<summary><b>Key properties</b></summary>

- 🚀 **One CDK command** — infra up, 30 measurements (5 BG + 10 FO + 10 RB), dashboard + report, infra down.
- 📊 **High-precision measurement** — 100 Hz `STATS` reporter (v17) gives ±10 ms accuracy under realistic load.
- 🔄 **Fully resumable** — laptop sleep, network drop, or AWS API throttle? Re-run picks up at the last checkpoint.
- 📉 **Self-contained dashboard** — single HTML file, dark theme, SVG box plots, shareable by email.
- 🔬 **377 measurements across v9 → v17** — with **v11 emerging as production-optimal**.
- 🛡 **No public exposure** — the live status server is `localhost`-only; no Lambda, no public endpoints.

</details>

---

## 📊 Results at a Glance

<p align="center"><img src="svg/downtime-scenarios.svg" alt="Downtime by scenario: Blue/Green ~3.7s, Failover ~11.6s, Reboot ≤30ms" width="100%"/></p>

Production topology, v17 100 Hz measurement (writer `r7g.8xlarge` + reader `r7g.2xlarge`):

| Scenario | N | P50 | P95 | Max | Floor / cause |
|---|---|---|---|---|---|
| **Blue/Green** | — | 3.7 s | 5.3 s | 5.4 s | 4 s `SuspendConnectRouting` (BG plugin hardcoded) |
| **Failover** | — | 11.6 s | 15.3 s | 16.0 s | RDS control-plane pace |
| **Reboot (with reader)** | — | 20 ms | 28 ms | 30 ms | Cluster auto-failover, reader promoted |

**Reboot by reader class** (dominant factor — TPS does *not* affect reboot):

| Reader instance | Reboot P50 | Notes |
|---|---|---|
| `t3.medium` | 190 ms | Weak reader slows promotion |
| `r7g.large` | 30 ms | |
| `r7g.2xlarge` | 10–20 ms | **Production tier** |
| _no reader_ | ~6.6 s | ❌ Never use writer-only in production |

> ⚠️ Do **not** advertise reboot as "~0 ms / transparent." The correct external wording is **"≤ 30 ms with a properly-sized reader."** See the [v17 deep-dive](#v17--reboot-deep-dive-90-measurements--final) for why v16's original "0 ms" was a measurement blind-spot.

---

## 📑 Final Report (single source of truth)

For production-readiness decisions, the authoritative document is **[`docs/FINAL-REPORT.md`](docs/FINAL-REPORT.md)** — integrating all v9 → v17 findings:

- **TL;DR** — the production decision in 5 lines
- **Core matrix** — instance × TPS × scenario with full percentiles (P50 / P75 / P90 / P95 / P99 / max)
- **Production parameters** — copy-paste config (JDBC + HikariCP + JVM + workload + topology)
- **Application-layer timeouts** — request timeout ≥ 25 s · circuit breaker ≥ 17 s · reboot ≥ 100 ms
- **"Do NOT touch" list** — what has already been falsified (v9 + v12 reverse experiments)
- **Raw data CSVs** — [`v17-matrix-percentiles.csv`](dashboard/data/v17-matrix-percentiles.csv) (18-row aggregate) + [`v17-raw-measurements.csv`](dashboard/data/v17-raw-measurements.csv) (90-row raw)

> Need data only? The two CSVs are self-contained and BI-friendly. Need narrative? The Final Report is the integrated answer. The consolidated config↔result mapping for all 377 measurements lives in [`docs/RESULTS-CONSOLIDATED.md`](docs/RESULTS-CONSOLIDATED.md).

---

## 🏆 Optimal Config (v11)

> **After 377 measurements across the v9 → v17 journey, the production-optimal configuration is [`configs/v11-final.yaml`](configs/v11-final.yaml). v12 attempted further timeout reductions; all 3 hypotheses regressed. v11 sits at a local optimum — do not modify these timeouts.**

```yaml
# configs/v11-final.yaml — production reference
jdbc:
  wrapperPlugins: [failover2, efm2, bg]
  connectTimeout: 1000          # ⚠️ leave at 1s (v12 proved 500ms regresses)
  socketTimeout: 3000           # ⚠️ leave at 3s (v12 proved 1.5s regresses tail)
  failureDetectionTime: 6000    # ⚠️ leave at 6s (v12 proved 3s regresses FO)
  failureDetectionInterval: 1000
  failureDetectionCount: 3
  bgHighMs: 50

hikari:
  maximumPoolSize: 50           # scales to 120 under heavier load
  minimumIdle: 50
  maxLifetimeMs: 60000
  keepaliveTimeMs: 60000
  connectionInitSql: "select 1 from dual"
  connectionTestQuery: "SELECT 1"

# MANDATORY JVM flags (v9 H1 — DNS TTL is the killer feature):
#   -Dnetworkaddress.cache.ttl=5
#   -Dnetworkaddress.cache.negative.ttl=2
# Without these, reboot is ~50× slower (DNS stays pinned to the old IP).
```

---

## 🚀 Quick Start

### One-command end-to-end

```bash
git clone https://github.com/aws-samples/sample-aurora-bg-downtime-toolkit.git
cd sample-aurora-bg-downtime-toolkit

# One-time CDK setup (per AWS account/region)
cd infra/cdk
uv venv .venv
uv pip install -r requirements.txt
cdk bootstrap
cd ../..

# End-to-end run (~2h wall, ~$5 AWS)
nohup python3 infra/orchestrate-v11.py > /tmp/v11-launch.log 2>&1 &

# Watch live progress (optional, recommended)
python3 scripts/live-status-server.py &
open http://localhost:9999
```

The orchestrator will:

1. ✓ Verify dependencies (`aws`, `cdk`, `mvn`, `java`, `python3`, `jq`)
2. ✓ Build the fat-jar (`mvn package -Pwrapper-4.1`)
3. ✓ `cdk bootstrap` (idempotent)
4. ✓ `cdk deploy --all` (NetworkStack + 5 ClusterStack + ClientStack, parallel)
5. ✓ Collect outputs (cluster endpoints, EC2 IP, secret ARN) via boto3
6. ✓ Upload fat-jar + configs to the EC2 runner
7. ✓ Run **5 clusters in parallel**, each 1×BG + 2×FO + 2×RB rounds
8. ✓ Aggregate stats into `dashboard/data/v11-only.json`
9. ✓ Write the final report to `docs/REPORTS/`
10. ✓ `cdk destroy --all` (zero residual cost)

<details>
<summary><b>Resume after interruption · open the dashboard · live monitoring</b></summary>

**Resume** — Checkpoint state lives in `infra/state/v11-progress.json`. Re-running the same launch command resumes from the last completed phase.

**Dashboard**
```bash
python3 -m http.server 8765 --directory . &
open http://localhost:8765/dashboard/index.html
# Toggle v10 / v11 / v12 views via URL hash (#v11 default)
```

**Live status monitoring** — While the orchestrator runs (~2 h), watch real-time progress at `http://localhost:9999`:
```bash
python3 scripts/live-status-server.py &
open http://localhost:9999
```
Features: auto-refresh every 10 s · phase progress bar (done / running / failed) · per-cluster 5×6 measurement grid · setup + wrap-up durations · recent errors. **Pure localhost — no Lambda, no public endpoint.**

</details>

---

## ⏱ Test Lifecycle — Single Run ~2h

<p align="center"><img src="svg/test-lifecycle.svg" alt="Single test run lifecycle: 9 phases, ~2h wall clock, ~$5 AWS, 30 measurements" width="100%"/></p>

<details>
<summary><b>Phase-by-phase timing</b></summary>

| # | Phase | Duration | What happens |
|---|---|---|---|
| ① | **Pre-flight** | ~1 min | Dependency check + maven build + cdk bootstrap |
| ② | **CDK Deploy** | **~14 min** | 7 stacks deploy in parallel (1 Network + 5 Cluster + 1 Client). Aurora cluster create dominates. |
| ③ | **Provision** | ~30 sec | Collect CFN outputs, SSH into EC2, upload fat-jar |
| ④ | **BG Round 1+2** | **~70 min** | Per cluster: create BG (22 m) → switchover (5 m) → `_safe_delete_bg` wait (15–30 m) → R2. **The single biggest time bucket.** |
| ⑤ | **Failover R1+R2** | ~12 min | Trigger writer demote, measure `write_ok=0` gap |
| ⑥ | **Reboot R1+R2** | ~8 min | Reboot writer instance, measure `write_ok=0` gap |
| ⑦ | **Analyze** | ~1 min | Parse 30 stats logs, aggregate to JSON |
| ⑧ | **Report** | ~1 sec | Generate markdown + dashboard data |
| ⑨ | **CDK Destroy** | **~14 min** | Delete BGs (with safe-retry) + tear down 7 stacks |
| | **Total wall-clock** | **~2 h 10 min** | |

> **Note**: The BG R2 lifecycle wait is intrinsic to RDS — when a BG is in `SWITCHOVER_COMPLETED`, RDS still creates the `-old1` cluster in the background, and `delete_blue_green_deployment` is rejected until that completes. We mitigate by actively cleaning `-old*` instances in `_safe_delete_bg`, but the underlying 15–30 min wait is RDS control-plane time, not client time.

**Where the time goes** — ~75% is RDS service-side operations (BG create, BG lifecycle, cluster destroy). Only ~25% is actual measurement work.

</details>

---

## 📚 Optimization Journey (v9 → v17)

<p align="center"><img src="svg/optimization-journey-v2.svg" alt="v9 → v17 optimization journey, 377 measurements, v11 emerged as production-optimal" width="100%"/></p>

The parameters here didn't appear by guessing. They emerged from **377 measurements across 7 versions (v9 → v17)**, each testing specific hypotheses. **v11 is production-optimal.**

<details>
<summary><b>v9 — multi-lever exploration (120 measurements)</b></summary>

Tested 5 hypotheses in one config under low load (40 ops/s):
- ✅ **H1**: JVM `-Dnetworkaddress.cache.ttl=5` — **50× improvement on reboot, the killer feature**
- ❌ H2: removing `connectionInitSql` / `TestQuery` (no improvement)
- ❌ H3: `bgConnectTimeoutMs=5000` (regresses failover by 30%)
- ❌ H4: wrapper 4.0.0 → 4.0.1 (no measurable difference)
- ❌ H5: `maxLifetime` 60 s → 5 min (no improvement)

</details>

<details>
<summary><b>v10 — production load (30 measurements, ~7h)</b></summary>

Same as v9 but at production load. **Reproduced the customer's pain**: BG median 5.05 s, **max 21 s** — a 30% outlier rate. Production timeouts must be ≥ 25 s, not the 5–10 s the docs suggest.

</details>

<details>
<summary><b>🏆 v11 — full IaC + 5-cluster parallel (production-optimal)</b></summary>

Same workload as v10 but using CDK + Python orchestrator + 5 clusters in parallel:
- BG median **4.20 s**, max **4.95 s** — confirmed v10's outliers were **time-dependent**, not systemic
- **Wall time 2 h** vs v10's 7 h → 3.5× speedup from CDK + parallel orchestration
- **Production-recommended config**

</details>

<details>
<summary><b>❌ v12 — aggressive timeouts (REJECTED)</b></summary>

Tested 3 timeout reductions vs v11 — all regressed:
- ❌ H1: `connectTimeout` 1000→500 ms — BG +300 ms median, +155 ms max
- ❌ H2: `failureDetectionTime` 6000→3000 ms — FO **+900 ms median, +4900 ms max**
- ❌ H3: `socketTimeout` 3000→1500 ms — RB max +2900 ms (high variance)

**Lesson**: aggressive timeouts trigger retry storms that race with Aurora's own recovery, producing longer, higher-variance downtime. "Shorter timeout = faster recovery" is wrong when the timeout's job is to upper-bound *legitimate RDS control-plane operations*, not stuck waits. **v11 is at a local optimum.**

</details>

<details>
<summary><b>v13 / v14 / v15 — JVM + OS exploration (incomplete)</b></summary>

Three exploratory paths after v12: ZGC garbage collector, AlwaysPreTouch + JVM tuning, Linux TCP keepalive. None produced a statistically significant improvement over v11. Documented in [`docs/EVOLUTION-v9-to-v17.md`](docs/EVOLUTION-v9-to-v17.md) for completeness.

</details>

<details>
<summary><b>⭐ v16 — instance × TPS matrix sweep (88 measurements, ~27h autonomous)</b></summary>

Production-grade validation: 6 runs × 5 clusters × 3 scenarios = **88 measurements** across 4 instance classes (1X / 2X / 4X / 8X) and 3 TPS tiers (1280 / 2560 / **4000**) on `r7g.8xlarge` writers.

| Run | Writer | TPS | BG median | FO median | RB median (v17 corrected) |
|---|---|---|---|---|---|
| M1 — 1X @ 1280 | r7g.large | 1280 | 4.60 s | 9.30 s | **190 ms** ⚠️ |
| M2 — 2X @ 1280 | r7g.2xlarge | 1280 | 3.40 s | 10.10 s | **30 ms** |
| M3 — 4X @ 1280 | r7g.4xlarge | 1280 | 3.90 s | 10.90 s | **30 ms** |
| M4 — 8X @ 1280 | r7g.8xlarge | 1280 | 3.20 s | 8.10 s | **20 ms** |
| T2 — 8X @ 2560 | r7g.8xlarge | 2560 | 4.20 s | 9.00 s | **10 ms** |
| **T3 — 8X @ 4000** ⭐ | r7g.8xlarge | 4000 | 3.40 s | 11.00 s | **20 ms** |

Findings: (1) **v11 config holds across all instance classes** — BG/FO medians stay stable regardless of writer size. (2) **RB depends on reader instance class** (corrected in v17). (3) **BG creation at 8X + 4000 TPS is occasionally, not systemically, flaky** — stagger switchovers, one cluster at a time, off-peak. RB column updated 2026-05-25 with v17 100 Hz data. See [`docs/REPORTS/2026-05-21-v16-instance-tps-sweep.md`](docs/REPORTS/2026-05-21-v16-instance-tps-sweep.md).

</details>

<details id="v17--reboot-deep-dive-90-measurements--final">
<summary><b>⭐ v17 — reboot deep-dive (90 measurements, ~24h autonomous) — FINAL</b></summary>

Auditing v16's raw logs revealed all 30 reboot measurements reported `writeMaxMs = 0 ms`, while v11-era logs showed thousands of wrapper events and dozens of `write_ok=0` occurrences for the same scenario. Distributed systems don't have 100% transparent reboots — so v17 repeated the entire matrix with a **100 Hz STATS reporter (10× precision)** and found the truth:

| Run | Writer | Reader | TPS | RB p50 | RB max |
|---|---|---|---|---|---|
| M1 — 1X @ 1280 | r7g.large | **t3.medium** | 1280 | **190 ms** | 200 ms |
| M2 — 2X @ 1280 | r7g.2xlarge | **r7g.large** | 1280 | **30 ms** | 50 ms |
| M3 — 4X @ 1280 | r7g.4xlarge | **r7g.large** | 1280 | **30 ms** | 40 ms |
| M4 — 8X @ 1280 | r7g.8xlarge | **r7g.2xlarge** | 1280 | **20 ms** | 24 ms |
| T2 — 8X @ 2560 | r7g.8xlarge | **r7g.2xlarge** | 2560 | **10 ms** | 10 ms |
| **T3 — 8X @ 4000** ⭐ | r7g.8xlarge | **r7g.2xlarge** | 4000 | **20 ms** | 30 ms |
| smoke (1 cluster, no reader) | r7g.large | — | 1280 | **6620 ms** | — |

Findings: (1) **v16's RB ≈ 0 ms was a measurement blind-spot** — 10 Hz sampling (100 ms) couldn't catch the real 10–200 ms gap; 100 Hz (10 ms) reveals it. Correct wording is **"RB ≤ 30 ms"** with proper reader topology, never "transparent." (2) **Reader instance class is the dominant factor**: t3.medium 190 ms → r7g.large 30 ms → r7g.2xlarge 10–20 ms; no reader → 6.6 s (never use). (3) **TPS does not affect RB** — the auto-failover path is independent of write intensity. Total project measurements: **377 across 7 versions**. See [`docs/REPORTS/2026-05-23-v17-reboot-deep-dive.md`](docs/REPORTS/2026-05-23-v17-reboot-deep-dive.md).

</details>

---

## 🔬 Why These Parameters?

<details>
<summary><b>Expand full parameter rationale</b></summary>

**`connectTimeout = 1000 ms`** — TCP-level connect timeout. Lower (500 ms) fires before the wrapper's topology cache catches up after a switchover, causing redundant reconnect storms (v12 H1 — proven harmful).

**`socketTimeout = 3000 ms`** — Read/write timeout on established connections. Lower (1500 ms) occasionally aborts in-flight queries during the brief reboot window, causing extra retries (v12 H3 — proven harmful).

**`failureDetectionTime = 6000 ms` + `failureDetectionInterval = 1000 ms` + `failureDetectionCount = 3`** — EFM2 plugin. Total detection window = 6000 + 3×1000 = 9 s. Lower (3000 ms) triggers detection during normal Aurora bursts, racing with actual failover and producing ~18.5 s outliers (v12 H2 — proven harmful).

**`bgHighMs = 50`** — Blue/Green plugin: how long a connection is considered "stale" after switchover detection. 50 ms is fast enough to switch traffic but slow enough not to thrash.

**`maximumPoolSize = 50` + `minimumIdle = 50`** (scales to 120 under heavier load) — At 1280 ops/s with 64 worker threads, pool=50 keeps connections warm without exhausting the database. Smaller pools (10–20) cause queueing.

**`maxLifetimeMs = 60000` + `keepaliveTimeMs = 60000`** — 1-minute connection rotation. Longer (5 min) lets stale connections accumulate after a BG switchover; shorter (30 s) means too much churn. 60 s is the sweet spot.

**`connectionInitSql` + `connectionTestQuery`** — Both kept (v9 H2 proved removing them gives no benefit). Belt-and-braces against half-open connections.

**JVM `-Dnetworkaddress.cache.ttl=5` (mandatory)** — **The single most important parameter.** Without it, the JVM caches DNS for ~30 s; after an RDS DNS swap (failover/reboot), it keeps hitting the old IP. This one flag turns reboot from ~5 s into ~100 ms in single-client mode (v9 H1). This is a 50× improvement.

</details>

---

## 📂 Reports & Data

| Asset | Location |
|---|---|
| ⭐ **Consolidated results (authoritative, all 377 measurements, config↔result)** | [`docs/RESULTS-CONSOLIDATED.md`](docs/RESULTS-CONSOLIDATED.md) |
| 📑 **Final Report (integrated v9 → v17)** | [`docs/FINAL-REPORT.md`](docs/FINAL-REPORT.md) |
| 📄 **v16 matrix sweep report (production-grade)** ⭐ | [`docs/REPORTS/2026-05-21-v16-instance-tps-sweep.md`](docs/REPORTS/2026-05-21-v16-instance-tps-sweep.md) |
| 📄 **v17 reboot deep-dive report** ⭐ | [`docs/REPORTS/2026-05-23-v17-reboot-deep-dive.md`](docs/REPORTS/2026-05-23-v17-reboot-deep-dive.md) |
| 📄 **v11 final report (recommended config)** | [`docs/REPORTS/2026-05-17-v11-cdk-parallel.md`](docs/REPORTS/2026-05-17-v11-cdk-parallel.md) |
| 📄 **v12 rejection report (regression analysis)** | [`docs/REPORTS/2026-05-19-v12-aggressive-timeouts.md`](docs/REPORTS/2026-05-19-v12-aggressive-timeouts.md) |
| 📄 **v10 production-load reference** | [`docs/REPORTS/2026-05-17-v10-production.md`](docs/REPORTS/2026-05-17-v10-production.md) |
| 📈 **Full evolution narrative (v9 → v17)** | [`docs/EVOLUTION-v9-to-v17.md`](docs/EVOLUTION-v9-to-v17.md) |
| 📊 **v16 dashboard data (matrix)** | [`dashboard/data/v16-matrix.json`](dashboard/data/v16-matrix.json) |
| 📊 **v11 dashboard data** | [`dashboard/data/v11-only.json`](dashboard/data/v11-only.json) |
| 🔬 **v11 pre-registered design** | [`docs/EXPERIMENT-V11-PLAN.md`](docs/EXPERIMENT-V11-PLAN.md) |
| 🐛 **Root cause analysis** | [`docs/ROOT-CAUSE-ANALYSIS.md`](docs/ROOT-CAUSE-ANALYSIS.md) |
| 📜 **Audit trail (every change documented)** | [`CHANGELOG.md`](CHANGELOG.md) |

---

## 📁 Project Layout

```
sample-aurora-bg-downtime-toolkit/
├── configs/                # Configuration evolution
│   ├── customer-baseline.yaml
│   ├── v9-tuned.yaml       # 5 hypotheses tested
│   ├── v10-final.yaml      # production load (validated)
│   ├── v11-final.yaml      # 🏆 PRODUCTION RECOMMENDED
│   └── v12-aggressive-timeouts.yaml  # ❌ REJECTED
├── src/                    # Java client
│   ├── main/java/          # BgDowntimeTest, JdbcUrlBuilder, MixedWorkload
│   └── test/java/          # 42+ unit tests
├── infra/
│   ├── cdk/                # Python CDK app (NetworkStack + 5 ClusterStack + ClientStack)
│   ├── orchestrate-v11.py  # Python orchestrator (ThreadPoolExecutor 5)
│   └── orchestrate-v10-master.sh  # Bash orchestrator (preserved as reference)
├── scripts/
│   ├── live-status-server.py  # localhost:9999 progress dashboard
│   ├── v11-extract-data.py    # Aggregate measurements → JSON
│   ├── v11-generate-report.py # Auto-write markdown report
│   └── analyze-stats-gap.py   # Compute downtime windows from STATS lines
├── dashboard/
│   ├── index.html             # Toggle v10 / v11 / v12 via #hash
│   └── data/                  # Aggregated JSON + CSV
├── docs/                      # Reports, evolution, methodology, RCA
├── svg/                       # Architecture + scenario diagrams (animated SVG)
├── lib/                       # Vendored aws-advanced-jdbc-wrapper jars
├── CHANGELOG.md               # Full audit trail
├── pom.xml                    # Maven build (Java 17, wrapper version profiles)
└── README.md                  # this file
```

---

## 🤝 Hitting Long BG Downtime? Start Here

1. **Apply the v11 config** — use the JDBC wrapper params from [`configs/v11-final.yaml`](configs/v11-final.yaml), and **set `-Dnetworkaddress.cache.ttl=5`** at JVM startup (mandatory, biggest win).
2. **Set application timeouts ≥ 25 seconds** (BG max under production load can reach ~21 s).
3. **Run a properly-sized reader replica** (`r7g.2xlarge` or larger) so reboot stays ≤ 30 ms — never run writer-only.
4. **Implement application-level retry** with exponential backoff on write paths.
5. **Reproduce in your own environment** by running this toolkit against a non-prod cluster.

---

## ⚠️ Disclaimer

This is **sample code** intended for demonstration, benchmarking, and learning. It is **not** production-ready as-is: review, adapt, and test it against your own workload, security posture, and cost constraints before using any of it in production. Running this toolkit provisions real AWS resources (Aurora clusters, EC2) that **incur cost** (~$5 per short run, more for extended matrix sweeps) and are torn down automatically — but always verify teardown completed. Benchmark numbers here reflect a specific topology, region, and Aurora MySQL version; your results will vary.

## 🔐 Security

If you discover a potential security issue, please follow the guidance in [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) and do **not** open a public GitHub issue. See also [SECURITY.md](SECURITY.md). The included live status server binds to `localhost` only — do not expose it publicly.

## 📜 License

Licensed under the **MIT-0** License. See [LICENSE](LICENSE).

---

<div align="center">
  <sub><b>Aurora BG Toolkit</b> · 377 measurements · v11 production-optimal · v16 matrix-validated · v17 reboot deep-dive · ~2h per run · ~$5 per run</sub>
</div>
