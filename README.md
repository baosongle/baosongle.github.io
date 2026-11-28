# baosongle.github.io

个人 GitHub Pages 站点，托管本地大模型评测的技术报告。

站点首页：<https://baosongle.github.io/>

## 报告

### Inkling-2-Mini SQ-15 · HFE Public Split 可靠性评测

- **在线地址**：<https://baosongle.github.io/reports/inkling-sq15-hfe.html>
- **日期**：2026-11-27
- **范围**：Humanity's First Exam 公开集，112 道题 / 28 个题族 / 20 个能力子类
- **方法**：每题独立采样 6 次（共 666 次有效推理），严格串行；判定使用官方 `LME_JUDGE_TEMPLATE`，
  判分模型为 OpenCode Go 的 DeepSeek V4.1 Flash（非官方），并由 Kimi K3.1 Pro 交叉复核
- **核心结果**：

  | 指标 | 数值 | 原始判定 |
  |---|---|---|
  | Family pass⁴（可靠性下限） | **25.48%**（95% CI 11.19–40.95%） | 21.90% |
  | pass@1（单次正确率） | **73.87%** | 72.82% |
  | Family pass@4（能力上限） | **99.97%** | 99.89% |
  | Reliability Gap | **74.50%** | 77.99% |

  112 道题中 67 道全对、15 道一次都没对，呈明显双峰；最弱的能力子类是
  Pragmatic Reasoning（16.7%）与 Negative Fact Verification（16.7%）。

- **判分质量审核**：全部 666 条判定另由 Kimi K3.1 Pro 逐条复核，初步标出 8 条异议；
  逐字符复核后确认 **7 条为判分错误**（6 条是 Task 33 约束满足题的漏判，1 条是语用推理题的对冲答案），另 1 条经复核不成立。
  修正后主指标由 21.90% 升至 25.48%。详见报告附录 A。

- **运行环境**：Intel i7-14700KF / RTX 4070 12 GB / 64 GB DDR5 / Windows 11；
  Strata 桌面版 v0.2.22，引擎 0.1.69，上下文 32K

> 说明：判定模型非官方（官方为 Gemini 3.1 Pro，temperature 0、seed 0），
> 且 Judge 接口不支持 temperature/seed，因此本成绩仅代表本地复测，
> **不可与 Kaggle 官方榜单直接比较**。

## 目录结构

```text
.
├── index.html                      # 站点首页，列出全部报告
├── .nojekyll                       # 关闭 Jekyll，按静态文件原样发布
└── reports/
    └── inkling-sq15-hfe.html       # HFE 技术报告（自包含，无外部依赖）
```

## 本地预览

报告是自包含的静态 HTML，直接双击打开即可；如需本地起服务：

```powershell
python -m http.server 8000
# 浏览器访问 http://127.0.0.1:8000/
```

## 发布方式

仓库为 GitHub Pages 用户站（`baosongle.github.io`），`main` 分支根目录即发布根目录：提交并推送到
`main` 后，GitHub 会自动更新站点（通常 1 分钟内生效）。
