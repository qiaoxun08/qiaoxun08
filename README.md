![qiaoxun08 · Developer tools, AI agent guardrails, and interactive web apps](assets/bridge.png)

我喜欢从一个能亲手试的小问题开始写代码。比如，**你的 SQLite 备份能打开，但里面引用的照片还在吗？** 或者，**AI 两分钟写完的前端页面，在手机上哪颗按钮被挤掉了？**

[打开晴天的小城](https://qiaoxun08.github.io/micro-city-sim/?lang=zh&seed=42&weather=clear&time=12&intensity=1&density=46)，按 `5` 或点「风暴」，看看右下角的限速。按 `1` 放晴。

[Traffic sandbox](https://qiaoxun08.github.io/micro-city-sim/?lang=en&seed=42&weather=clear&time=12&intensity=1&density=46) · [Review a form](https://qiaoxun08.github.io/paperform-studio/?lang=en&demo=1) · [Tune a sprite](https://qiaoxun08.github.io/scroll-sprite/?lang=en#playground) · [Compare interfaces](https://qiaoxun08.github.io/apple-ui-craft-skill/?lang=en#proof)

## 开发者工具与 Agent 基础设施（CLI / MCP / Skill）

- [**readme-replay**](https://github.com/qiaoxun08/readme-replay)　网页版 Charm VHS：用 Playwright 虚拟时钟录出零掉帧 README 动图（强制体积预算）、CI 漂移门禁与带片头卡的宣传 MP4。
- [**ui-preflight**](https://github.com/qiaoxun08/ui-preflight)　专治 AI 生成的前端半成品：CLI + Stdio MCP Server + Skill，真浏览器抓横向溢出（不误报裁切背景）、中文按钮截断、吸顶挡锚点、对比度、Tab 焦点与减弱动效，输出标红截图。
- [**mcp-action-guard**](https://github.com/qiaoxun08/mcp-action-guard)　零依赖 MCP / Agent 安全包装层：幂等防重放、并发锁、摘要绑定 Dry-run、敏感字段脱敏、白名单安全 CLI 与 SHA-256 软删除回滚。
- [**sqlite-restore-drill**](https://github.com/qiaoxun08/sqlite-restore-drill)　零依赖 Node 22+ 备份演练 CLI：WAL 安全快照（`VACUUM INTO`），在隔离临时目录同时校验数据库完整性、`-wal` 回放与本地附件一致性。

## 可以直接打开试的交互作品与本地工具

- [**Paperform Studio**](https://github.com/qiaoxun08/paperform-studio)　v0.2.0 扩展为 **5 套文档模板**（问卷 / 报销发票 / 实验记录单 / 报名表 / 成绩单），聚焦表格行联动高亮原图区域，支持 `Alt+L` / `Ctrl+Enter` 快捷键与批量导出 Excel。[立即试校对](https://qiaoxun08.github.io/paperform-studio/?lang=zh&demo=1)。
- [**Micro City Sim**](https://github.com/qiaoxun08/micro-city-sim)　[给同一座城换个雪夜](https://qiaoxun08.github.io/micro-city-sim/?lang=zh&seed=42&weather=snow&time=21&intensity=1&density=46)。复制场景链接，就能和朋友从同一个路口开局。
- [**Scroll Sprite**](https://github.com/qiaoxun08/scroll-sprite)　[打开调参面板](https://qiaoxun08.github.io/scroll-sprite/?lang=zh#playground)，选「小幽灵」，把阻尼从 26 改成 8，点「快滚」。调好手感后，复制带参数的 React 组件。
- [**Web Design Playbook**](https://github.com/qiaoxun08/web-design-playbook)　用一个能下载 CSV 的[离线小页面](https://github.com/qiaoxun08/web-design-playbook/blob/main/examples/review.html)练习首页评审。附 Agent Skill 和命令行检查脚本。

## 两个我想留在测试里的问题

**面板歪 3°，字也会歪。** 做 [Apple UI Craft Skill](https://github.com/qiaoxun08/apple-ui-craft-skill) 时，我把整个面板转了 3°。后来[去掉了旋转](https://github.com/qiaoxun08/apple-ui-craft-skill/commit/1b541186d9f7d8d4666467cd41e417c2749ee327)，把这段 CSS 留在了[回归测试](https://github.com/qiaoxun08/apple-ui-craft-skill/blob/main/tests/ui-craft-audit.test.mjs#L41-L44)里。[拖动分隔线看对比](https://qiaoxun08.github.io/apple-ui-craft-skill/?lang=zh#proof)。

**同一本书还两次，能多出一本吗？** [高校图书馆管理系统](https://github.com/qiaoxun08/library-management-system)里，馆员把最后一册借了出去。我写了个[用 H2 就能跑的测试](https://github.com/qiaoxun08/library-management-system/blob/main/library-system/src/test/java/com/library/integration/DemoCirculationIntegrationTest.java)，让第二位读者再借一次，然后连续还两次。最后库存必须还是 1。

如果其中一个工具帮你省下了时间，欢迎给它点个 Star。遇到问题或想要新功能，欢迎带着复现步骤提 Issue。
