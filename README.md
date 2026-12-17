# 标盾 · 西藏投标作战系统

一个**纯静态、零依赖、可离线**的单页应用。给做「西藏工程投标代写标书」这门生意的人用：从项目考察、一单到底十步、筑基 50 天训练、话术模板，到资源库、报价测算器和后台流水线，全在一个页面里。

不需要服务器、不需要数据库、不需要登录、不请求任何第三方脚本或字体。上传到 GitHub Pages 就能用自己的网址打开，手机还能"添加到主屏幕"当 App 用。

![预览](assets/preview.png)

---

## 一、这个仓库里有什么（GitHub 需要哪些文件）

| 文件 / 目录 | 作用 | 是否必须 |
|---|---|---|
| `index.html` | **整个系统**。所有页面、样式、脚本、数据都在这一个文件里（约 340 KB） | **必须**，GitHub Pages 只认它 |
| `icons/` | 图标：浏览器标签页图标、iOS / Android 添加到主屏的图标 | 建议，缺了网页能开但没图标 |
| `manifest.webmanifest` | 让手机能"添加到主屏幕"，全屏打开、没有浏览器地址栏 | 建议，做 App 体验要有 |
| `sw.js` | Service Worker，离线缓存。断网能开，第二次打开几乎秒开 | 建议 |
| `.nojekyll` | 空文件，告诉 GitHub Pages 不要用 Jekyll 处理站点 | 强烈建议，避免构建异常 |
| `404.html` | 访问不存在的路径时显示的页面，2 秒后自动回首页 | 可选 |
| `README.md` | 仓库首页说明（就是本文件） | 建议 |
| `LICENSE` | 授权协议（MIT，可商用、可改） | 可选 |
| `assets/preview.png` | 上面那张预览图，只给 README 用 | 可选，不影响网站运行 |
| `.gitignore` | 忽略 `.DS_Store`、`*.zip` 等没用的文件 | 可选 |

**结论：真正跑起来只需要 `index.html` 一个文件。** 其余都是"装了更好用"。但要拿到完整效果（手机图标、离线、不报 404），请把除 `assets/` 与本文件外的所有内容一起上传，并且**保持目录结构不变**：

```
标盾（仓库根目录）
├── index.html
├── 404.html
├── manifest.webmanifest
├── sw.js
├── .nojekyll
├── .gitignore
├── README.md
├── LICENSE
├── icons/
│   ├── favicon.png
│   ├── icon-192.png
│   ├── icon-512.png
│   └── apple-touch-icon.png
└── assets/
    └── preview.png
```

> 注意：`icons/` 是文件夹，上传时要连文件夹一起传，不能只传里面的图片再散放在根目录，否则图标 404。

---

## 二、上传到 GitHub 并上线（三选一）

### 方式 A · 网页拖拽（不用装任何软件，推荐第一次用）

1. 登录 GitHub，右上角 **+ → New repository**。
2. 填仓库名，例如 `biaodun`；可见性选 **Public**（免费账号的 Pages 只能公开仓库）；**不要**勾选 Add a README，直接 **Create repository**。
3. 进入空仓库页，点 **uploading an existing file**。
4. 把本文件夹里的**所有内容**（含 `icons` 文件夹、`.nojekyll`）整体拖进上传框；等文件列表出现后，底部点 **Commit changes**。
   - `.nojekyll` 是隐藏文件，部分系统看不到：在文件管理器里按 `Cmd + Shift + .`（macOS）或开启"显示隐藏文件"（Windows）即可。
   - 也可以先建好仓库，再用 GitHub Desktop 把整个文件夹拖进去，一步到位。
5. 点仓库 **Settings → Pages**：
   - **Source** 选 `Deploy from a branch`
   - **Branch** 选 `main`，目录选 `/ (root)`，点 **Save**
6. 等 1–2 分钟刷新页面，顶部会出现网址：

   ```
   https://<你的用户名>.github.io/biaodun/
   ```

   打开就是完整系统。手机浏览器打开后，用"添加到主屏幕"就能当 App。

### 方式 B · GitHub Desktop

1. 安装 GitHub Desktop，登录账号。
2. **File → Add local repository** 选中本文件夹；如果提示不是仓库，选 **create a repository**，名字填 `biaodun`，然后 **Publish repository**（取消勾选 Keep this code private）。
3. 发布后在网页端按方式 A 的第 5、6 步打开 Pages。

### 方式 C · 命令行（熟悉 git 的话最快）

```bash
cd 标盾-GitHub仓库
git init
git add .
git commit -m "init: 标盾投标作战系统"
git branch -M main
git remote add origin https://github.com/<你的用户名>/biaodun.git
git push -u origin main
```

推送后同样去 **Settings → Pages** 打开 `main / (root)`。

---

## 三、绑自己的域名（可选，但建议）

GitHub 给的 `xxx.github.io` 在国内访问不稳定，正式对外用建议绑自己的域名：

1. 在域名服务商加解析：
   - 根域名（`biaodun.com`）：加 4 条 `A` 记录指向 `185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`
   - 或子域名（`app.biaodun.com`）：加一条 `CNAME` 指向 `<你的用户名>.github.io`
2. 仓库 **Settings → Pages → Custom domain** 填域名，Save。
3. 等证书签发（几分钟到几小时），勾上 **Enforce HTTPS**。
4. 想更快更稳，可以在域名前套一层 Cloudflare（免费），开启代理和缓存。

> 绑了自定义域名后，仓库里会多一个 `CNAME` 文件，**不要删**。

---

## 四、以后怎么更新

1. 改 `index.html`（或整个替换成新版本），提交到 `main`，Pages 一分钟内自动更新。
2. **顺手把 `sw.js` 第一行的 `VERSION` 改一下**（例如 `biaodun-v2` → `biaodun-v3`）。不改的话，老用户可能因为缓存一直看到旧版。
3. 用户端如果还是旧的：手机下拉刷新一次，或关掉页面重新打开；电脑上 `Ctrl/Cmd + Shift + R` 强制刷新。

---

## 五、数据存在哪（重要）

- 所有录入的内容（在跟的单子、勾选进度、报价参数）都存在**当前浏览器本地**（localStorage），不上传服务器，换设备不同步。
- **换域名、换浏览器、清缓存都会丢**。请定期用右上角「导出」存一份 JSON 备份；换环境后用「导入」还原。
- 想多人共用一份数据，需要后端和账号体系——这一版是单机版，故意不做。

---

## 六、本地预览 / 常见问题

**本地预览**（不要直接双击打开，`file://` 下 Service Worker 和 manifest 不生效）：

```bash
cd 标盾-GitHub仓库
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

**打开是空白页？** 一般是文件没传全或路径被改。确认 `index.html` 在仓库根目录，`icons/` 是文件夹而不是散图。

**图标不显示？** 确认 `icons/` 里四个文件都在，文件名大小写一致（GitHub Pages 区分大小写）。

**手机装不上？** iPhone 用 Safari「分享 → 添加到主屏幕」；Android 用 Chrome「菜单 → 安装应用 / 添加到主屏幕」。必须通过 https 访问。

**Pages 一直 404？** 检查 Settings → Pages 的分支是不是 `main`、目录是不是 `/ (root)`；新建仓库默认分支可能叫 `master`。

**页面能开但样式乱？** 大概率是 `sw.js` 缓存了旧版本，把 `VERSION` 改一下重新提交。

---

## 七、说明

- 内容是给从业者用的操作手册与方法论，涉及金额、比例、时间线均为行业参考值，具体项目一律以招标文件与现行法规为准。
- 系统内对"评标分值构成""区内/区外中标占比"等数据的引用，请在正式对外使用前按最新文件复核。
- 授权：MIT，可自用、可改、可商用；转载或二次分发请保留本说明。
