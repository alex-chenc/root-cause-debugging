<p align="right">
  <a href="./README.md">English</a> | <a href="./README_zh.md">中文</a>
</p>

# Root Cause Debugging Skill

## 为什么需要这个 Skill

在使用 AI 修复 Bug 时，一个常见的问题是：AI 一看到报错行、失败的测试或有问题的函数，往往就开始改代码。

这样做很容易只修了表面症状，而不是真正的根因。结果：

- 当前的错误可能消失了，但真正的问题依然存在。
- 一个 Bug 被绕过，却又引入了新的 Bug。
- AI 可能只是吞掉异常，把问题藏起来。
- AI 可能为了通过测试而改动业务逻辑。
- AI 可能因为没有追踪完整的调用链而改错了地方。

这就是 `root-cause-debugging` Skill 存在的意义。

它的目的不是让 AI 改代码更快，而是让 AI 先理解 Bug 是怎么发生的，追踪相关调用链，基于业务逻辑分析根因，然后再做最小必要的修复。
