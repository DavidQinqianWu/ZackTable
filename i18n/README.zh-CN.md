<p align="center">
  <img src="../Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>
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

德语里，*zack!* *【tsak】* 就是「嗖的一下，搞定了！」⚡

找一张表也该这么快。按下 **⌘P**，敲几个字母，*zack!* 你要的表就在眼前。

**ZackTable** 是一款轻量的 Mac 原生 PostgreSQL 客户端，专注于只读查询。我用 SwiftUI 和 AppKit 做了一个清爽的界面，希望你看着舒服，用着顺手。应用界面支持英语和德语。

- ⌨️ **那一列到底叫 `created_at` 还是 `created_on`？** 写 SQL 时，编辑器会根据你的数据库提示表名和列名。想对比两次查询的结果？新开一个标签页，上一条 SQL 还在原处。
- 🔒 **查询直达你的数据库。** 远程连接会验证服务器身份，查询在只读事务中运行。无需 ZackTable 账号，没有使用情况追踪，也没有常驻后台的辅助程序。
- 🧹 **你的 Mac，你说了算。** 选择 **Use Without Saving**，新的查询历史就只留在内存里。想保存，也可以自己选文件夹。卸载前打开 **Settings → Prepare for Uninstall…**，就能查看并删除你选中的工作区和偏好设置。

![ZackTable 中的 PostgreSQL 表结构、两张表的关联查询和示例结果](../Images/Preview.png)

## 一起打磨 ZackTable

💡 **你的第一次贡献，可能就一句话。**

我是一名生活在德国的开发者。我的 AI 编程助手会写 Swift，可我从没听它抱怨过「就查个数据，非得点五下吗？」要是你也这么想，咱们就有得聊了。😉

我最喜欢开源社区的地方，就是每天用工具的人也能一起设计它。ZackTable 的源码虽然是私有的，讨论却向每个人开放。像下面这样一句话，就是一份贡献。

> 「我在订单里点一下 `customer_id`，能不能直接跳到这位客户的记录？」

用你最顺手的语言[来聊聊你的想法](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas)。不用写代码，也不用提交 Pull Request。

> 🎁 **如果我采纳了你的建议，你就可以终身免费使用 ZackTable**，和付费用户一样获得后续更新。

如果 Apple 允许将兑换码用于这项计划，等 ZackTable 在 Mac App Store 上架后，我会私下把兑换码发给你。具体发放方式会在上架前确认。

<details>
<summary><strong>从提出建议到免费获得 ZackTable</strong></summary>

1. **说说哪里不顺手。** 你当时想做什么？哪一步耽误了时间？你希望怎么改？如果已经有人提过，直接在原帖里补充你的例子就好。
2. **在原帖里看进展。** 采纳建议后，我会回复你，告诉你我打算怎么改。等改动发布，我会回来写明版本号和体验步骤。
3. **领取完整版。** 如果收到兑换码，请在有效期内[到 Mac App Store 兑换](https://support.apple.com/zh-cn/guide/app-store/fir075860b0c/mac)。无需购买、评分或撰写评论。

</details>

**这里的帖子是公开的。** 请用虚构数据举例，发图前也记得检查截图。请勿公开密码、连接字符串、客户资料或工作区文件。
