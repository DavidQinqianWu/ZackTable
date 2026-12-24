<p align="center">
  <img src="Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">
  <strong>AI writes the code. You verify the data.</strong><br>
  A native Mac database client for the AI coding era.
</p>
<p align="center">
  <strong>English</strong> ·
  <a href="i18n/README.de.md">Deutsch</a> ·
  <a href="i18n/README.zh-CN.md">简体中文</a> ·
  <a href="i18n/README.fr.md">Français</a> ·
  <a href="i18n/README.es.md">Español</a>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>Share an idea</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">Ask a question</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">Report a bug</a>
</p>

In German, *zack!* *【tsak】* means “just like that!”

Your coding assistant says the ticket is closed. Is it? Press **⌘P**, type a few letters, and *zack!* There’s your table. Check the status, then look up the notes. Are both still there?

**ZackTable** is a lightweight PostgreSQL client for Mac. I built it with SwiftUI and AppKit for a clean, native interface that’s quick to navigate and easy on the eyes. The app is available in English and German.

- ⌨️ **Was it `created_at` or `created_on`?** The SQL editor suggests tables and columns from your database as you type. Open another tab to compare results without losing your first query.
- 🔒 **Your queries go straight to your database.** Remote connections verify the server’s identity, and queries run in read-only transactions. No ZackTable account, no analytics, no background helper.
- ✏️ **Found a wrong value? Fix it right there.** Double-click a cell in any table with a primary key. Nothing is written until you press **⌘S**, review the changes and confirm. Remote databases start locked, and you unlock them for changes with Touch ID or your Mac password.
- 🧹 **Your Mac, your rules.** Choose **Use Without Saving** to keep new query history in memory, or pick a folder for your workspace. Before uninstalling, open **Settings → Prepare for Uninstall…** to review and remove selected workspaces and preferences.

![ZackTable in split view: a query joining two tables with its results on the left, the orders table on the right, all with sample data](Images/Preview.png)

<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>

## Why I built ZackTable

I wanted to know where my queries went and what a database app left on my Mac. I built ZackTable so you can check both.

**Where do my queries go?** ZackTable sends SQL directly to the PostgreSQL server you choose. It sends no SQL or results to me, and I can’t watch your queries through the app. Your database server may keep its own logs.

**What stays on my Mac?** A saved workspace stores connection details and submitted SQL in plain text, including failed queries. It also keeps a change log of your edits and imports, including the old and new values of edited cells. It excludes query results and the database password field. Open **Settings → Local Data → Show in Finder** to inspect the file. Server logs, backups and synced copies may outlast your local history.

**Check it yourself.** Create a saved test workspace and run `SELECT 6 * 7` on a test database. Use a network monitor to see which servers ZackTable contacts. Inspect the workspace file. The history contains the expression. The result `42` appears in the grid, with no result row saved in the file.

## Let’s build ZackTable together

💡 **Your first contribution could be one sentence.**

I’m a developer living in Germany. My AI coding assistant can write Swift, but it’s never sighed and said, “Do I really have to click that five times?” You probably have. 😉

What I love about open source is that anyone can help shape the tools they use. ZackTable’s source code is private, but the conversation is open.

> “Could I click `customer_id` on an order and jump straight to that customer?”

[Share your idea](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas) in any language. No code or pull request needed.

> 🎁 **If I adopt your idea, you’ll get free lifetime access to ZackTable**, including the same updates as paying customers.

If Apple allows promo codes for this program, I’ll send yours privately when ZackTable launches on the Mac App Store. I’ll confirm the delivery method before launch.

<details>
<summary><strong>From your first suggestion to your free copy</strong></summary>

1. **Tell me what slowed you down.** What were you trying to do? How would you like it to work? If someone has already suggested it, add your example to their thread.
2. **Follow the idea.** If I adopt it, I’ll reply in the thread with what I plan to change. When it ships, I’ll come back with the version number and steps to try it.
3. **Get the full app.** If you receive a code, [redeem it in the Mac App Store](https://support.apple.com/guide/app-store/redeem-a-gift-card-or-download-code-fir075860b0c/mac) before it expires. No purchase, rating or review is required.

</details>

**Keep private data out of public posts.** Use fictional examples and check screenshots before sharing them. Leave out passwords, connection strings, customer data and workspace files.

<p align="center"><strong>Code fast. Check faster. Zack! ⚡</strong></p>
