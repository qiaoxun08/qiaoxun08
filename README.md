![qiaoxun08 · UI engineering and full-stack development](assets/bridge.png)

我喜欢从一个能亲手试的小问题开始写代码。比如，**同一条路下起暴雨，车还能跑多快？**

[打开晴天的小城](https://qiaoxun08.github.io/micro-city-sim/?lang=zh&seed=42&weather=clear&time=12&intensity=1&density=46)，按 `5` 或点「风暴」，看看右下角的限速。按 `1` 放晴。路网没变，每辆车还得看前车和红绿灯。

[Traffic sandbox](https://qiaoxun08.github.io/micro-city-sim/?lang=en&seed=42&weather=clear&time=12&intensity=1&density=46) · [Review a form](https://qiaoxun08.github.io/paperform-studio/?lang=en&demo=1) · [Tune a sprite](https://qiaoxun08.github.io/scroll-sprite/?lang=en#playground) · [Compare interfaces](https://qiaoxun08.github.io/apple-ui-craft-skill/?lang=en#proof)

## 可以直接拿来用

- [**Paperform Studio**](https://github.com/qiaoxun08/paperform-studio)　[改一份错填的问卷](https://qiaoxun08.github.io/paperform-studio/?lang=zh&demo=1)，再手填一份，一起导出 Excel。两步都不需要 API Key。
- [**Scroll Sprite**](https://github.com/qiaoxun08/scroll-sprite)　[打开调参面板](https://qiaoxun08.github.io/scroll-sprite/?lang=zh#playground)，选「小幽灵」，把阻尼从 26 改成 8，点「快滚」。调好手感后，复制带这组参数的 React 组件。
- [**Micro City Sim**](https://github.com/qiaoxun08/micro-city-sim)　[给同一座城换个雪夜](https://qiaoxun08.github.io/micro-city-sim/?lang=zh&seed=42&weather=snow&time=21&intensity=1&density=46)。复制场景链接，就能和朋友从同一个路口开局。
- [**Web Design Playbook**](https://github.com/qiaoxun08/web-design-playbook)　用一个能下载 CSV 的[离线小页面](https://github.com/qiaoxun08/web-design-playbook/blob/main/examples/review.html)练习首页评审。附 Agent Skill 和命令行检查脚本。

## 两个我想留在测试里的问题

**面板歪 3°，字也会歪。** 做 [Apple UI Craft Skill](https://github.com/qiaoxun08/apple-ui-craft-skill) 时，我把整个面板转了 3°。后来[去掉了旋转](https://github.com/qiaoxun08/apple-ui-craft-skill/commit/1b541186d9f7d8d4666467cd41e417c2749ee327)，把这段 CSS 留在了[回归测试](https://github.com/qiaoxun08/apple-ui-craft-skill/blob/main/tests/ui-craft-audit.test.mjs#L41-L44)里。[拖动分隔线看对比](https://qiaoxun08.github.io/apple-ui-craft-skill/?lang=zh#proof)。

**同一本书还两次，能多出一本吗？** [高校图书馆管理系统](https://github.com/qiaoxun08/library-management-system)里，馆员把最后一册借了出去。我写了个[用 H2 就能跑的测试](https://github.com/qiaoxun08/library-management-system/blob/main/library-system/src/test/java/com/library/integration/DemoCirculationIntegrationTest.java)，让第二位读者再借一次，然后连续还两次。最后库存必须还是 1。

如果你把其中一个项目用在了自己的页面或课程里，欢迎给它点个 Star。遇到不好用的地方，也欢迎带着复现步骤来提 Issue。
