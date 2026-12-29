![qiaoxun08 · UI engineering and developer tools](assets/bridge.png)

我喜欢从一个能亲手试的小问题开始写代码。比如，**同一条路下起暴雨，车还能跑多快？** 或者，**你的 SQLite 备份能打开，但里面引用的照片还在吗？**

[打开晴天的小城](https://qiaoxun08.github.io/micro-city-sim/?lang=zh&seed=42&weather=clear&time=12&intensity=1&density=46)，按 `5` 或点「风暴」，看看右下角的限速。按 `1` 放晴。

[Traffic sandbox](https://qiaoxun08.github.io/micro-city-sim/?lang=en&seed=42&weather=clear&time=12&intensity=1&density=46) · [Review a form](https://qiaoxun08.github.io/paperform-studio/?lang=en&demo=1) · [Tune a sprite](https://qiaoxun08.github.io/scroll-sprite/?lang=en#playground) · [Compare interfaces](https://qiaoxun08.github.io/apple-ui-craft-skill/?lang=en#proof)

## 命令行与 Agent 工具

| 项目 | 解决什么问题 | 立即试跑 / 在线页 |
| --- | --- | --- |
| [**readme-replay**](https://github.com/qiaoxun08/readme-replay) | 用虚拟时钟录 `155.5 KB` 动图和 `112.1 KB` 宣传视频；按钮改名会让 CI 退出码 `1`。 | [在线配置器](https://qiaoxun08.github.io/readme-replay/) · `npx github:qiaoxun08/readme-replay demo --video` |
| [**ui-preflight**](https://github.com/qiaoxun08/ui-preflight) | 在 Chromium 里抓出 6 类手机与可读性问题，跳过正常裁切装饰；附 stdio MCP 与离线 HTML 报告。 | [在线检视](https://qiaoxun08.github.io/ui-preflight/) · `npx -y github:qiaoxun08/ui-preflight mcp` |
| [**mcp-action-guard**](https://github.com/qiaoxun08/mcp-action-guard) | 零依赖走完预览、脱敏执行、幂等重放、冲突拦截与 SHA-256 还原；支持 Node 20+。 | [在线沙盒](https://qiaoxun08.github.io/mcp-action-guard/) · `npx github:qiaoxun08/mcp-action-guard demo` |
| [**sqlite-restore-drill**](https://github.com/qiaoxun08/sqlite-restore-drill) | 零依赖（Node 22.13+），在 `integrity_check` 报 `ok` 的备份里抓出丢失的附件照片。 | [故障模拟](https://qiaoxun08.github.io/sqlite-restore-drill/) · `npx github:qiaoxun08/sqlite-restore-drill demo` |

## 浏览器里直接试的作品

| 项目 | 可以直接验证什么 | 立即打开 |
| --- | --- | --- |
| [**Paperform Studio**](https://github.com/qiaoxun08/paperform-studio) | 聚焦表格行联动高亮原图，免密钥修正错填并导出 Excel。 | [问卷](https://qiaoxun08.github.io/paperform-studio/?lang=zh&demo=1) · [发票](https://qiaoxun08.github.io/paperform-studio/?lang=zh&demo=1&preset=invoice) · [实验单](https://qiaoxun08.github.io/paperform-studio/?lang=zh&demo=1&preset=lab_log) |
| [**Micro City Sim**](https://github.com/qiaoxun08/micro-city-sim) | 切换五种天气观察限速变化，复制链接从同一个路口开局。 | [晴天](https://qiaoxun08.github.io/micro-city-sim/?lang=zh&seed=42&weather=clear&time=12&intensity=1&density=46) · [雪夜](https://qiaoxun08.github.io/micro-city-sim/?lang=zh&seed=42&weather=snow&time=21&intensity=1&density=46) |
| [**Scroll Sprite**](https://github.com/qiaoxun08/scroll-sprite) | 选「小幽灵」，把阻尼从 26 改成 8 点「快滚」，直接复制 React 组件。 | [调参面板](https://qiaoxun08.github.io/scroll-sprite/?lang=zh#playground) |
| [**Apple UI Craft Skill**](https://github.com/qiaoxun08/apple-ui-craft-skill) | 设计令牌、交互状态矩阵、本地审查 CLI 与可拖动的对比视图。 | [对比视图](https://qiaoxun08.github.io/apple-ui-craft-skill/?lang=zh#proof) |
| [**Web Design Playbook**](https://github.com/qiaoxun08/web-design-playbook) | 用可下载 CSV 的离线小页面练习首页评审，附 Agent Skill 与检查脚本。 | [在线体验](https://qiaoxun08.github.io/web-design-playbook/) |

## 一个留在回归测试里的细节

**面板歪 3°，字也会歪。** 做 [Apple UI Craft Skill](https://github.com/qiaoxun08/apple-ui-craft-skill) 时，我把整个面板转了 3°。后来[去掉了旋转](https://github.com/qiaoxun08/apple-ui-craft-skill/commit/1b541186d9f7d8d4666467cd41e417c2749ee327)，把这段 CSS 留在了[回归测试](https://github.com/qiaoxun08/apple-ui-craft-skill/blob/main/tests/ui-craft-audit.test.mjs#L41-L44)里。[拖动分隔线看对比](https://qiaoxun08.github.io/apple-ui-craft-skill/?lang=zh#proof)。

如果其中一个项目帮你省下了时间，欢迎点个 Star。不好用的地方，带着复现步骤来提 Issue。
