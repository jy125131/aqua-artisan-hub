# AGENTS.md — 《水草液肥配方》多 Agent 协同协议

本仓库用于承载 60×40×40 cm（75 L 实水）RO 水草缸的液肥配方、化学计量规范与交互式网页控制台（GitHub Pages）。设计目标是 **AI 原生友好（Single Source of Truth）**，让不同 AI Agent（Codex、Gemini、Claude Code 等）能够零歧义读写配方数据与前端页面。

## 1. 仓库结构与单一数据源（SSOT）
- `data/recipes.json`：**核心单一数据源**。所有版本配方、克数、投加计划、RO 矿化系数、EC/TDS 规则、症状排查和原料升级表均在此维护。
- `index.html`：零构建静态交互式控制台（GitHub Pages 入口）。运行时优先通过 `fetch('./data/recipes.json')` 加载最新数据，并保留一份内嵌降级快照（`FALLBACK_DATA`）以支持本地 `file://` 直接双击打开。
- `docs/*.md`：供人类阅读或快速引用的纯 Markdown 归档说明。

## 2. Agent 修改规范（必读）
1. **改配方只动数据，不硬编码进 UI**：
   - 新增版本（如 `v5_2` 或 `v6_0`）或调整克数/投加量时，优先编辑 `data/recipes.json`，并同步更新 `index.html` 中的 `FALLBACK_DATA` 与对应的 `docs/*.md`。
   - 保持 `recipes.json` 的 JSON 合法性（UTF-8、无尾逗号、数值字段为 Number 类型以供计算器调用）。
2. **改页面视觉或交互工具只动 `index.html`**：
   - 坚持 **零构建（Zero-Build）单文件 HTML/CSS/Vanilla JS** 架构，禁止引入需要 `npm run build` 才能部署的复杂打包链，保证任意 GitHub Pages 推送后 30 秒内生效。
   - 必须保留 `@media print` 样式，确保页面支持一键打印/导出杂志级 PDF。
3. **化学安全红线（严禁违反的物理化学不变量）**：
   - 严禁将 `CaCl₂·2H₂O` 与任何硫酸盐（`MgSO₄·7H₂O`、`K₂SO₄`）配入同一浓缩瓶（防 CaSO₄ 沉淀）。
   - 严禁向 `CaCl₂·2H₂O` 浓缩液中加入柠檬酸（防难溶柠檬酸钙沉淀）。
   - 磷源严禁替换为碱性 `K₂HPO₄`，必须保持弱酸性 `KH₂PO₄`。
   - 严禁在含黑壳虾的缸体配方中主动加入硫酸铜（CuSO₄）。
   - 任何单瓶用量 `< 0.10 g` 的微量盐必须提供二次稀释计量液配法，严禁建议用 0.01 g 秤直称。
4. **Commit 规范**：
   - 配方数据变更：`recipe(v5.2): ...`
   - 网页排版与交互变更：`ui: ...`
   - 实测水质日志更新：`log(2026-12-xx): ...`
