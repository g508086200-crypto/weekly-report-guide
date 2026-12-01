# 周报协作系统 · 操作指南与权限说明

> **本仓库是《周报协作 · 操作指南与权限说明》的唯一真源。**

## 线上地址（固定，永不变）

| 环境 | 地址 |
|---|---|
| 生产 | https://report.lmsfashionstudio.com/guide |
| test-lms | https://report-test.lmsfashionstudio.com/guide |

系统右上角的 **📖 指南** 按钮指向这个地址（在新标签页打开）。
**收藏这个链接即可**，无论指南更新多少次，地址都不变。

## 怎么更新指南

1. 改 `guide.html`（本仓库根目录，单文件、内容与截图全内嵌）
2. 提交并 push 到 `main`
3. GitHub Actions 自动把新内容**覆盖**到线上 R2 的同一个 key

```bash
git pull
# 编辑 guide.html
git add guide.html
git commit -m "docs: 更新操作指南"
git push
```

push 后 Actions 会自动跑；也可以在 Actions 页面 **手动触发**，选择目标环境（`test-lms` / `prod` / `both`）。

- **push 自动触发** ⇒ **test-lms 与生产一起发**（改一次，两个环境的固定地址同时换新）
- **手动触发** ⇒ 可只发其中一个环境（用于「先在 test-lms 验证，再发生产」）

> 🔴 **推送前请确认 `guide.html` 是完整可用的**：工作流会做健全性检查
> （必须含 `<!DOCTYPE html>` 与 `</html>`），坏文件不会被发上去。

### ⚠️ 一次性配置（仓库已配好，只需确认 Token）

仓库 Secrets（**Settings → Secrets and variables → Actions**）：

| 名称 | 值 | 状态 |
|---|---|---|
| `CLOUDFLARE_ACCOUNT_ID` | `a03a8257ade01e85f217e1235d77e068` | ✅ 已配置 |
| `CLOUDFLARE_API_TOKEN` | Cloudflare API Token（需 R2 读写权限） | 🔴 **待配置** |

**Token 的创建方式**（Cloudflare 后台 → My Profile → API Tokens → Create Token → Edit Cloudflare Workers）：

| 项 | 值 |
|---|---|
| Permissions | `Workers R2 Storage` → **Read & Write** |
| Account Resources | Include → 你的账号 `Admin@lmsfashionstudio.com's Account` |
| Zone Resources | 不需要（R2 不绑 Zone） |


## 内容是怎么来的

指南由主仓库 `weekly-report` 的构建脚本生成（截图来自线上真实界面，自动 base64 内嵌）：

```bash
# 在 weekly-report 仓库里
node tools/shoot-guide-shots.mjs     # 采集实时截图（可选 · 只改文字可跳过）
node tools/build-guide.mjs           # 生成单文件 guide.html
```

生成后把 `guide.html` 复制到本仓库提交即可。

## 常见问题

**Q：更新后线上没变？**
A：① 看 Actions 是否成功；② 浏览器刷新（线上是 `cache-control: private, no-cache` ⇒ 每次回源校验，不会拿到旧缓存）。

**Q：能不能直接改网页上的文字，不想碰代码？**
A：暂时不行 —— `guide.html` 是构建产物，直接改会被下次构建覆盖。长期可以接一个可视化编辑器。

**Q：为什么不用 GitHub Pages 直接托管？**
A：① GitHub raw 把 `.html` 返回为 `text/plain` + `nosniff` ⇒ 浏览器会当纯文本下载，必须由服务端代理并修正 Content-Type；② 指南含真实业务界面截图（组织架构、组名、人名）⇒ 不适合完全公开托管在 Pages；③ R2 在 Worker 内网直连 ⇒ 更快更稳。
