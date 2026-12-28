做 [Apple UI Craft](https://github.com/qiaoxun08/apple-ui-craft-skill) 时，我把面板转了 3°，结果连字也歪了。后来[去掉了旋转](https://github.com/qiaoxun08/apple-ui-craft-skill/commit/1b541186d9f7d8d4666467cd41e417c2749ee327)，把这段 CSS 留在了[回归测试](https://github.com/qiaoxun08/apple-ui-craft-skill/blob/main/tests/ui-craft-audit.test.mjs#L41-L44)里。

[图书馆系统](https://github.com/qiaoxun08/library-management-system)里有个重复还书的测试。馆里有 3 本书，借走 1 本，然后[把这本书还两次](https://github.com/qiaoxun08/library-management-system/blob/main/library-system/src/test/java/com/library/integration/BorrowingFlowIntegrationTest.java#L147-L160)。库存得是 3，不能凭空多出第 4 本。

还有座用 Canvas 画的[小城](https://qiaoxun08.github.io/micro-city-sim/)。按 `5` 下暴雨，按 `1` 放晴。
