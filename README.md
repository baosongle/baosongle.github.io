# baosongle.github.io

个人 GitHub Pages 站点，托管本地大模型评测的技术报告。

站点首页：<https://baosongle.github.io/>

## 评测方法（四份报告一致）

- **数据**：HFE 公开集 112 题 / 28 题族 / 20 个能力子类，每题独立采样 6 次
- **判分**：官方 `LME_JUDGE_TEMPLATE`，OpenCode Go / DeepSeek V4.1 Flash（非官方 judge）
- **复核**：能形式化的题目（约束校验、序列提取、句数标点）用脚本判定，其余由 Kimi K3.1 Pro 独立重判，人工裁定争议项
- **口径**：非官方判定，不可与 Kaggle 官方榜单直接比较

## 四份报告

### 1. Inkling-2-Mini SQ-15

<https://baosongle.github.io/reports/inkling-sq15-hfe.html>

| 指标 | 修正后 | 原始判定 |
|---|---|---|
| Family pass⁴ | **25.48%** | 21.90% |
| pass@1 | **73.72%** | 72.82% |
| Family pass@4 | **99.97%** | 99.89% |
| Reliability Gap | **74.49pp** | 77.99pp |

性能：输出 2,085,621 token，35.4 tok/s，TTFT 15.3 s，延迟 均值 87 s / p95 232 s，模型阶段 16.2 小时。审核改判 8 条。

### 2. Inkling-2-Mini SQ-10

<https://baosongle.github.io/reports/inkling-sq10-hfe.html>

| 指标 | 修正后 | 原始判定 |
|---|---|---|
| Family pass⁴ | **24.29%** | 21.51% |
| pass@1 | **70.57%** | 69.67% |
| Family pass@4 | **100.00%** | 99.89% |
| Reliability Gap | **75.71pp** | 78.49pp |

性能：输出 2,411,687 token，37.5 tok/s，TTFT 15.3 s，延迟 均值 93 s / p95 227 s，模型阶段 17.3 小时。审核改判 8 条。

### 3. Qwen-3.8-Flash-Next Swift-IQ2-XS

<https://baosongle.github.io/reports/qwen-3.8-flash-next-swift-iq2-xs-hfe.html>

| 指标 | 修正后 | 原始判定 |
|---|---|---|
| Family pass⁴ | **14.39%** | 12.41% |
| pass@1 | **66.32%** | 65.26% |
| Family pass@4 | **99.98%** | 99.98% |
| Reliability Gap | **85.60pp** | 87.58pp |

性能：输出 1,994,125 token，**60.9 tok/s**，**TTFT 0.6 s**，延迟 均值 49 s / p95 186 s，模型阶段 9.3 小时。审核改判 9 条。

### 4. GLM-5.3-Flash

<https://baosongle.github.io/reports/glm53flash-hfe.html>

| 指标 | 修正后 | 原始判定 |
|---|---|---|
| Family pass⁴ | **17.32%** | 15.20% |
| pass@1 | **72.62%** | 72.62% |
| Family pass@4 | **100.00%** | 100.00% |
| Reliability Gap | **82.68pp** | 84.80pp |

**手动作答**：题目以文档分发给 ZCode 会话，六次独立会话作答，回收 JSONL 后判分；
672 条中有 1 条未作答（Task 61/7172e02f 第 6 次），按官方规则记 0 分。规则校验改判 2 条。
无逐请求计时与 token usage，因此不提供吞吐与延迟数据。

## 横向对比

| | SQ-15 | SQ-10 | Qwen Swift | GLM-5.3-Flash |
|---|---|---|---|---|
| Family pass⁴ | **25.48%** | 24.29% | 14.39% | 17.32% |
| pass@1 | **73.72%** | 70.57% | 66.32% | 72.62% |
| Family pass@4 | 99.97% | **100.00%** | 99.98% | **100.00%** |
| Reliability Gap | **74.49pp** | 75.71pp | 85.60pp | 82.68pp |
| 吞吐 | 35.4 tok/s | 37.5 tok/s | **60.9 tok/s** | 手动作答，无数据 |
| TTFT | 15.3 s | 15.3 s | **0.6 s** | 手动作答，无数据 |
| 模型阶段 | 16.2 h | 17.3 h | **9.3 h** | 手动作答，无数据 |

- SQ-15 与 SQ-10 的可靠性几乎相同（差 1.19pp，置信区间高度重叠），SQ-15 单次正确率高 3.15pp。
- Qwen-3.8-Flash-Next Swift-IQ2-XS 明显更快（TTFT 快 25 倍），但可靠性只有前两者的一半左右，Gap 高达 85.6pp——典型的「能解但解不稳」。
- GLM-5.3-Flash 的 pass@1（72.62%）接近 SQ-15，但 28 个族里 16 个族完全失败、只有 4 个族满分，失败是「确定性」的而非随机抖动。
- 四者共同的形态：Family pass@4 接近 100%（至少解出一次），Family pass⁴ 只有 14%–25%（每次都答对），可靠性缺口 74–86pp。

## 目录结构

```text
.
├── index.html                      # 首页：四张报告卡 + 22 行前沿模型对比表
├── .nojekyll
└── reports/
    ├── inkling-sq15-hfe.html
    ├── inkling-sq10-hfe.html
    └── qwen-3.8-flash-next-swift-iq2-xs-hfe.html
```

## 与前沿模型的对比

首页与三份报告的 §09 都收录 HFE 技术报告表 4（18 个前沿与快速模型，544 题 / 136 题族），
并把本地三个模型插入同一张表、按 family pass⁴ 排序、绿色高亮。

官方面板使用完整私有集与 Gemini 3.1 Pro 判分，本次是公开集 112 题 + 非官方 judge + 交叉审核，
口径不同，该表只用于量级定位，**不能当作榜单排名**。

## 本地预览

报告是自包含的静态 HTML，直接双击打开即可；如需本地起服务：

```powershell
python -m http.server 8000
```

## 发布方式

仓库为 GitHub Pages 用户站（`baosongle.github.io`），`main` 分支根目录即发布根目录：
提交并推送到 `main` 后，GitHub 会自动更新站点（通常 1 分钟内生效）。
