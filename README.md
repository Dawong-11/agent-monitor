# 京东投放 Agent 运行监测看板

- 线上地址：https://agent-monitor-git.pages.dev/ （Cloudflare Pages 项目 `agent-monitor-git`，连接本仓库 `main` 自动部署）
- 用途：京东投放团队 9 个 Agent 的运行监测看板（能力项、任务数量、执行质量、全流程流畅度、评级与时间线）。
- 数据：`data/YYYY-MM-DD.json` + `data/weekly/` + `data/monthly/`；所有数据内嵌进单文件 `index.html`，页面按日期切换。
- 维护：京东投放调度 Agent（LC-7023 / LC-7024 任务）；发布使用 Skill「京东投放Agent运行监测与评分」的 `dashboard/publish_agent_monitor.mjs`。
- 独立性：本仓库与 Cloudflare Pages 项目仅服务 Agent 运行监测看板，不与 jzt-dashboard / monitor.html / aips-dashboard / member-dashboard 混用。
- 页面 `noindex,nofollow`，不含预算/费用/GMV/ROI 等敏感原始数字。
