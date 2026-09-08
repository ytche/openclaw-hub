# Cron 任务失败调查与解决方案

> 调查时间: 2026-09-08 | 调查人: 闲云

---

## 一、三个任务失败原因

### 1. 每日晚间事务回顾（ccc5caf8）

| 项目 | 内容 |
|------|------|
| **最近失败** | 9/6 22:00、9/7 22:00，连续 3 次 |
| **错误信息** | `cron: job execution timed out` |
| **timeout 配置** | `timeoutSeconds: 120`（2 分钟） |
| **根因** | 任务需读取多个文件（血糖/体重/血压/TODO），再做多步推理生成晚报，120 秒不够用 |
| **佐证** | 较早成功的那次（9/4）实际跑了 39 秒，是任务较轻的日子；失败均在任务较重的日子 |

### 2. 每周六TODO梳理（eb2476ec）

| 项目 | 内容 |
|------|------|
| **最近失败** | 8/16、8/23，连续 2 次 |
| **错误信息** | `cron: job execution timed out` |
| **timeout 配置** | `timeoutSeconds: 120`（2 分钟） |
| **根因** | 同上，需读取 TODO.md + 分析整理 + 生成报告，120 秒不够 |
| **佐证** | 成功的那次（8/9、8/24）跑了 35 秒；失败的跑满 120 秒被强制终止 |

### 3. 收盘复盘凝光（64e80e23）

| 项目 | 内容 |
|------|------|
| **最近失败** | 9/3、9/4、9/7，连续 3 次 |
| **错误信息** | `⚠️ ✉️ Message failed` |
| **根因** | **任务执行完全成功**（summary 正常生成），但**推送飞书消息时失败** |
| **佐证** | JSONL 日志显示 `delivered: true`，summary 内容完整，仅最后一步 announce 失败 |
| **可能原因** | 飞书 announce 推送偶发失败（可能是 API 限速或网络抖动），导致整个任务被标记为 error |

---

## 二、OpenClaw 现有「重试」机制

> recurring jobs now use exponential retry backoff after consecutive errors (30s → 1m → 5m → 15m → 60m), then return to normal schedule after the next successful run.

**含义**：任务失败后，**下一个排定的执行时间会往后延迟**，而不是立即重跑本次失败的任务。

**实际效果**：9/7 22:00 任务超时失败 → 下一个 22:00 被延迟（最多 60 分钟） → 9/8 22:00 还是要等，没有「补跑 9/7 那次」。

**结论**：✅ 有失败计数、✅ 有告警配置、✅ 可手动重跑，但 ❌ **没有真正的自动 retry**。

---

## 三、解决方案

### 方案 A：ccc5caf8 和 eb2476ec — 调大 timeout

```bash
openclaw cron edit ccc5caf8 --timeout-seconds 300
openclaw cron edit eb2476ec --timeout-seconds 300
```

**预期效果**：任务有足够时间完成文件读取 + 推理 + 生成报告，不再 timeout。风险极低。

### 方案 B：64e80e23 — 开启 best-effort-deliver

```bash
openclaw cron edit 64e80e23 --best-effort-deliver
```

**预期效果**：任务执行成功后，即使飞书 announce 推送失败，也不会把任务标为 error。

### 方案 C：配置 failure-alert 兜底

```bash
openclaw cron edit 64e80e23 --failure-alert --failure-alert-after 1
```

---

## 四、推荐行动（按优先级）

| 优先级 | 操作 | 理由 |
|--------|------|------|
| **P0** | `openclaw cron edit ccc5caf8 --timeout-seconds 300` | 立即解决每日晚报超时问题 |
| **P0** | `openclaw cron edit eb2476ec --timeout-seconds 300` | 立即解决每周六TODO超时问题 |
| **P1** | `openclaw cron edit 64e80e23 --best-effort-deliver` | 解决 announce 偶发失败导致任务被误标为 error |
| **P2** | `openclaw cron edit 64e80e23 --failure-alert --failure-alert-after 1` | 配置告警，防止真正的执行失败被漏掉 |

---

## 五、待主人确认

请回复确认：
1. 是否同意执行 P0 操作（调大两个 timeout 到 300s）？
2. 64e80e23 是用 `--best-effort-deliver`（容忍 announce 失败）还是先调查 announce 失败原因？

确认后我立即执行。
