# 《水草液肥配方》— 60×40×40 RO 水草缸液肥控制台 & 配方库

一个 **AI 原生、数据与视图解耦、零构建部署** 的水草缸液肥知识库与交互式网页杂志，支持在 **V5.1（Codex 100 mL 试配版）** 与 **V4.1（方案 B 500 mL 独立分瓶正式版）** 之间自由切换与对照。

**在线访问**：https://jy125131.github.io/aqua-artisan-hub/
**仓库**：https://github.com/jy125131/aqua-artisan-hub

## 特性
- **AI Agent 互通架构**：所有配方参数结构化存放在 `data/recipes.json`，配合 `AGENTS.md` 约束，Codex / Gemini / Claude Code 均可直接读写、评审或迭代配方。
- **杂志级响应式界面**：深森林绿植物志美学（支持明暗主题与 `@media print` 杂志级 PDF 打印）。
- **内置草缸实用工具**：
  - 换水 RO 钙镁矿化实时计算器（支持 V5.1 USGS 干粉法 & V4.1 3:1 液态 5A/5B 法）
  - EC / TDS 漂移监控报警器（自动计算 ΔEC / ΔTDS 并匹配换水红线）
  - 每周施肥与换水打卡清单（`localStorage` 持久化）
  - 南美叉柱花专项症状交互排查矩阵
  - 一键复制 **Agent 交接上下文（JSON + 水质参数）**
- **3D 瓶子卡片**：每瓶静态高清海报图，双击打开全屏 3D 模型查看细节（`models/bottle_*.gltf`）。

## 部署（已上线）
本仓库已部署到 GitHub Pages（`main` 分支 `/ (root)`），访问 https://jy125131.github.io/aqua-artisan-hub/ 即可；在手机浏览器中点 **“添加到主屏幕”** 可像原生 App 一样使用。

本地维护：

```bash
git clone https://github.com/jy125131/aqua-artisan-hub.git
cd aqua-artisan-hub
# 改完后推送，Pages 约 30–60 秒更新
git add .
git commit -m "update"
git push origin main
```

零构建纯静态：不要引入打包构建工具；`data/recipes.json` 为单一数据源，改配方时同步页面内嵌的降级快照。
