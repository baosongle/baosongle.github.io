# baosongle.github.io

个人 GitHub Pages 站点，托管本地大模型评测的技术报告。

站点首页：<https://baosongle.github.io/>

## 报告

两份报告使用同一套方法：HFE 公开集 112 题 / 28 题族，每题独立采样 6 次，
判分用官方 `LME_JUDGE_TEMPLATE`（OpenCode Go / DeepSeek V4.1 Flash），
再经规则脚本与 Kimi K3.1 Pro 双重复核，人工裁定争议项。

### 1. Inkling-2-Mini SQ-15

- **在线地址**：<https://baosongle.github.io/reports/inkling-sq15-hfe.html>
- **核心结果**：

  | 指标 | 修正后 | 原始判定 |
  |---|---|---|
  | Family pass⁴（可靠性下限） | **25.48%** | 21.90% |
  | pass@1 | **73.72%** | 72.82% |
  | Family pass@4（能力上限） | **99.97%** | 99.89% |
  | Reliability Gap | **74.49pp** | 77.99pp |

- **性能**：输出 2,085,621 token，35.4 tok/s，TTFT 均值 15.3 s，单请求延迟 均值 87 s / p95 232 s，模型阶段 16.2 小时
- **判分审核**：8 条改判（7 条漏判、1 条误判）

### 2. Inkling-2-Mini SQ-10

- **在线地址**：<https://baosongle.github.io/reports/inkling-sq10-hfe.html>
- **核心结果**：

  | 指标 | 修正后 | 原始判定 |
  |---|---|---|
  | Family pass⁴（可靠性下限） | **24.29%** | 21.51% |
  | pass@1 | **70.57%** | 69.67% |
  | Family pass@4（能力上限） | **100.00%** | 99.89% |
  | Reliability Gap | **75.71pp** | 78.49pp |

- **性能**：输出 2,411,687 token，37.5 tok/s，TTFT 均值 15.3 s，单请求延迟 均值 93 s / p95 227 s，模型阶段 17.3 小时
- **判分审核**：8 条改判（7 条漏判、1 条误判）

### 两个模型的对比

| | SQ-15 | SQ-10 |
|---|---|---|
| Family pass⁴ | 25.48% | 24.29% |
| pass@1 | 73.72% | 70.57% |
| Family pass@4 | 99.97% | 100.00% |
| Reliability Gap | 74.49pp | 75.71pp |
| 每族满分 | 6 / 28 | 6 / 28 |

主指标仅差 1.19pp，置信区间高度重叠——在 112 题公开集上两者可靠性无法区分；
SQ-15 的单次正确率高 3.15pp，说明它每次作答更准，但没能多拿下整族。

## 目录结构

```text
.
├── index.html                      # 站点首页：两张报告卡 + 前沿模型对比表
├── .nojekyll                       # 关闭 Jekyll，按静态文件原样发布
└── reports/
    ├── inkling-sq15-hfe.html       # SQ-15 技术报告（12 页）
    └── inkling-sq10-hfe.html       # SQ-10 技术报告（12 页）
```

## 与前沿模型的对比

首页与两份报告的 §09 都收录了 HFE 技术报告表 4（18 个前沿与快速模型，544 题 / 136 题族），
并把本次两个模型插入同一张表、按 family pass⁴ 排序、绿色高亮。

**注意**：官方面板使用完整私有集与 Gemini 3.1 Pro 判分，本次是公开集 112 题 + 非官方 judge，
口径不同，该表只用于量级定位，不能当作榜单排名。

## 本地预览

报告是自包含的静态 HTML，直接双击打开即可；如需本地起服务：

```powershell
python -m http.server 8000
# 浏览器访问 http://127.0.0.1:8000/
```

## 发布方式

仓库为 GitHub Pages 用户站（`baosongle.github.io`），`main` 分支根目录即发布根目录：
提交并推送到 `main` 后，GitHub 会自动更新站点（通常 1 分钟内生效）。
