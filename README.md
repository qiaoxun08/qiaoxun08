![qiaoxun08 · UI engineering and developer tools](assets/bridge.png)

我喜欢从一个能亲手试的小问题开始写代码。比如，**同一条路下起暴雨，车还能跑多快？** 或者，**你的 SQLite 备份能打开，但里面引用的照片还在吗？**

[打开晴天的小城](https://qiaoxun08.github.io/micro-city-sim/?lang=zh&seed=42&weather=clear&time=12&intensity=1&density=46)，按 `5` 或点「风暴」，看看右下角的限速。按 `1` 放晴。

[Traffic sandbox](https://qiaoxun08.github.io/micro-city-sim/?lang=en&seed=42&weather=clear&time=12&intensity=1&density=46) · [Review a form](https://qiaoxun08.github.io/paperform-studio/?lang=en&demo=1) · [Tune a sprite](https://qiaoxun08.github.io/scroll-sprite/?lang=en#playground) · [Compare interfaces](https://qiaoxun08.github.io/apple-ui-craft-skill/?lang=en#proof)

## 可以直接拿来跑的小工具

- [**readme-replay**](https://github.com/qiaoxun08/readme-replay)　跑一句 `npx github:qiaoxun08/readme-replay demo --video`，看它用虚拟时钟录出 `155 KB` 动图和 `112 KB` 宣传视频；按钮改名会让 CI 直接报错。
- [**ui-preflight**](https://github.com/qiaoxun08/ui-preflight)　用 Chromium 检查 [broken.html](https://github.com/qiaoxun08/ui-preflight/blob/main/examples/broken.html)，一次抓出 6 类手机/可读性问题，但不误报裁切背景。附 stdio MCP 与离线 HTML 报告。
- [**mcp-action-guard**](https://github.com/qiaoxun08/mcp-action-guard)　跑一句 `npx github:qiaoxun08/mcp-action-guard demo`，走完预览、删文件、幂等重放、冲突拦截和 SHA-256 还原。零依赖，带可运行 MCP 示例服务。
- [**sqlite-restore-drill**](https://github.com/qiaoxun08/sqlite-restore-drill)　跑一句 `npx github:qiaoxun08/sqlite-restore-drill demo`，看 `integrity_check` 报 `ok` 的备份里怎么抓出丢失的照片。零依赖，Node 22.13+ 直接跑。

## 可以直接打开试的交互作品

- [**Paperform Studio**](https://github.com/qiaoxun08/paperform-studio)　[改错问卷](https://qiaoxun08.github.io/paperform-studio/?lang=zh&demo=1) · [改错发票](https://qiaoxun08.github.io/paperform-studio/?lang=zh&demo=1&preset=invoice) · [改错实验单](https://qiaoxun08.github.io/paperform-studio/?lang=zh&demo=1&preset=lab_log)。聚焦表格行联动高亮原图，免密钥导出 Excel。
- [**Micro City Sim**](https://github.com/qiaoxun08/micro-city-sim)　[给同一座城换个雪夜](https://qiaoxun08.github.io/micro-city-sim/?lang=zh&seed=42&weather=snow&time=21&intensity=1&density=46)。复制场景链接，就能和朋友从同一个路口开局。
- [**Scroll Sprite**](https://github.com/qiaoxun08/scroll-sprite)　[打开调参面板](https://qiaoxun08.github.io/scroll-sprite/?lang=zh#playground)，选「小幽灵」，把阻尼从 26 改成 8，点「快滚」。调好后直接复制 React 组件。
- [**Web Design Playbook**](https://github.com/qiaoxun08/web-design-playbook)　用一个能下载 CSV 的[离线小页面](https://github.com/qiaoxun08/web-design-playbook/blob/main/examples/review.html)练习首页评审。附 Agent Skill 和命令行检查脚本。

## 一个我想留在测试里的问题

**面板歪 3°，字也会歪。** 做 [Apple UI Craft Skill](https://github.com/qiaoxun08/apple-ui-craft-skill) 时，我把整个面板转了 3°。后来[去掉了旋转](https://github.com/qiaoxun08/apple-ui-craft-skill/commit/1b541186d9f7d8d4666467cd41e417c2749ee327)，把这段 CSS 留在了[回归测试](https://github.com/qiaoxun08/apple-ui-craft-skill/blob/main/tests/ui-craft-audit.test.mjs#L41-L44)里。[拖动分隔线看对比](https://qiaoxun08.github.io/apple-ui-craft-skill/?lang=zh#proof)。

如果其中一个项目帮你省下了时间，欢迎点个 Star。不好用的地方，带着复现步骤来提 Issue。
