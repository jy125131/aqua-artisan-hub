# 《水草液肥配方》— 60×40×40 RO 水草缸液肥控制台 & 配方库

一个 **AI 原生、数据与视图解耦、零构建部署** 的水草缸液肥知识库与交互式网页杂志，支持在 **V5.1（Codex 100 mL 试配版）** 与 **V4.1（方案 B 500 mL 独立分瓶正式版）** 之间自由切换与对照。

## 特性
- **AI Agent 互通架构**：所有配方参数结构化存放在 `data/recipes.json`，配合 `AGENTS.md` 约束，Codex / Gemini / Claude Code 均可直接读写、评审或迭代配方。
- **杂志级响应式界面**：深森林绿植物志美学（支持明暗主题与 `@media print` 杂志级 PDF 打印）。
- **内置草缸实用工具**：
  - 换水 RO 钙镁矿化实时计算器（支持 V5.1 USGS 干粉法 & V4.1 3:1 液态 5A/5B 法）
  - EC / TDS 漂移监控报警器（自动计算 ΔEC / ΔTDS 并匹配换水红线）
  - 每周施肥与换水打卡清单（`localStorage` 持久化）
  - 南美叉柱花专项症状交互排查矩阵
  - 一键复制 **Agent 交接上下文（JSON + 水质参数）**

## 60 秒部署到 GitHub Pages
1. 在 GitHub 新建一个仓库（如 `aqua-artisan-hub`，Public 或支持 Pages 的仓库）。
2. 将本目录所有文件推送到 `main` 分支：
   ```bash
   git init
   git add .
   git commit -m "init: 水草液肥配方 V5.1 + V4.1"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/aqua-artisan-hub.git
   git push -u origin main
   ```
3. 打开仓库 **Settings → Pages → Build and deployment**：
   - Source 选择 `Deploy from a branch`
   - Branch 选择 `main`，目录选择 `/ (root)`，点击 **Save**。
4. 约 30–60 秒后访问 `https://<你的用户名>.github.io/aqua-artisan-hub/`，在手机浏览器中点 **“添加到主屏幕”** 即可像原生 App 一样使用。
