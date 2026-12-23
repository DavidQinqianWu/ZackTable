<p align="center">
  <img src="../Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">为 Mac 打造的原生只读 PostgreSQL 客户端。</p>
<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <strong>简体中文</strong> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.es.md">Español</a>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>提个建议</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">问个问题</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">报告问题</a>
</p>

德语里，形容一件事眨眼间就办好了，可以说一声 *zack!* *【tsak】*。再加上数据库里的表（*table*），就有了 **ZackTable**。按下 **⌘P**，敲几个字母，*zack!* 一下就找到那张表了。

我是一名生活在德国的独立开发者。有时候写代码，我只想看一眼数据库，确认那一列到底叫 `created_at` 还是 `created_on`，然后就回去接着写。受 [TablePlus](https://tableplus.com/) 启发，我用 Swift、SwiftUI 和 AppKit 做了这个轻量的 Mac 应用。

写 SQL 时，编辑器会根据当前数据库提示表名和列名。你可以打开多个标签页对比查询结果，也可以自己决定要不要把查询历史保存在 Mac 上。应用界面支持英语和德语。

## 一起打磨 ZackTable

有了 AI 编程助手，我可以更快地把想法做出来。你每天重复几十遍的操作，有没有哪一步要点五下，其实点一下就够了？欢迎来 [GitHub Discussions](https://github.com/ZackTableApp/ZackTable/discussions) 说说你的想法。几句话就够了，不用写代码，也不用提交 Pull Request。

> **如果我采纳了你的建议，你就可以终身免费使用 ZackTable。**
>
> 如果 Apple 允许将兑换码用于这项计划，等 ZackTable 在 Mac App Store 上架后，我会私下把兑换码发给你。你可以免费下载完整版，和付费用户一样获得后续更新。

<details>
<summary><strong>从提出建议到免费获得 ZackTable</strong></summary>

### 怎么提建议？

用你习惯的语言在 [Ideas 分区](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas) 发帖，告诉我你想做什么，哪一步耽误了时间，你希望它怎么改。如果已经有人提过，直接在原帖里补充你的例子就好。

> 我经常把 `users AS u` 和 `orders AS o` 关联起来查。能不能输入 `u.` 时只提示 `users` 的列，输入 `o.` 时只提示 `orders` 的列？这样我就不用在两张表的列里来回找了。

### 提交之后呢？

采纳建议后，我会在原帖回复，告诉你我打算怎么改。等改动发布，我会回到帖子里，写明版本号和体验步骤。

我会在上架前确认具体发放方式。如果你收到兑换码，请在有效期内[到 Mac App Store 兑换](https://support.apple.com/zh-cn/guide/app-store/fir075860b0c/mac)。无需购买、评分或撰写评论。

</details>

![ZackTable 中的 PostgreSQL 表结构、两张表的关联查询和示例结果](../Images/Preview.png)

这里是 ZackTable 的公开社区，应用源码保存在私有仓库中。

**请保护好你的数据。** 举例时请使用虚构数据，发图前也请检查截图。请勿公开密码、数据库连接字符串、客户资料或工作区文件。
