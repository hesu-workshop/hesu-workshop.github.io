# 禾溯工坊 · 官网

纯静态站点。没有构建步骤、没有框架、没有 npm 依赖 —— 打开 `index.html` 就能看。
这不是技术保守，是因为这个站要活十年：十年里能跑的前提，是它没有需要升级的依赖。

```
site/
├── index.html                 首页（五块内容 + 联系表单）
├── brand.html                 品牌规范（可对外分享的那一版）
├── 404.html                   自定义 404
├── favicon.ico
├── assets/
│   ├── tokens.css             ★ 唯一真源：颜色 / 字体 / 组件样式
│   ├── og.png                 社交分享卡 1200×630
│   └── logo/
│       ├── mark-mask.png      ★ 标志形状（纯 alpha，无颜色）
│       ├── lockup-h-mask.png  ★ 横版组合形状
│       ├── seal-mask.png      ★ 印章形状
│       ├── mark.png 等        位图成品（印刷、投稿、发群里用）
│       └── favicon-*.png
├── data/projects.json         作品数据源
└── .github/workflows/deploy.yml
```

## 本地预览

站点用 `file://` 打开也基本能用，但 **mask 素材在 `file://` 下会被浏览器拦截**（跨源限制），
所以请起一个本地服务：

```bash
cd site
python3 -m http.server 8080
# 浏览器打开 http://localhost:8080
```

改完 `tokens.css` 刷新即可，不需要重新构建。

## 这套代码的三个关键约定

**1. 颜色只有一个来源。**
`assets/tokens.css` 定义全部颜色变量，`index.html` 和 `brand.html` 都引它。
想在页面上加一个新色，先在这里加变量 —— 不要在 `<style>` 里写死 hex。
理由很简单：规范页和实现在两份文件里各写一遍颜色，三个月后必然不一致，然后没人再信规范。

**2. 标志用 CSS mask 上色，不贴 PNG。**
位图 logo 自带宣纸底，放进深色主题会在页面上露出一块米色方块 ——
这正好违反 `brand.html` 里「深色底不能直接放绿色版」那一条。

所以标志拆成两半：

```html
<span class="mk mk-mark" role="img" aria-label="禾溯工坊标志"></span>
```

- 形状来自 `mark-mask.png`（**RGBA，形状在 alpha 通道里**，RGB 全黑）
- 颜色来自 `--mark` 变量，浅色主题是黛青 `#2F4F43`，深色主题自动变浅黛 `#8FB3A4`

一套素材覆盖四种用法（浅底 / 深底 / 反白 / 印章），且不会出现「改了一版忘改另一版」。

**两个踩过的坑，写在这里省得再踩一次：**

- mask 图必须存 **RGBA**。PIL 的 `L` 模式 PNG 没有 alpha 通道，浏览器拿到一张
  全部不透明的图，CSS mask 等于没生效，整个元素被底色填满成一块实心方块。
  必须 `putalpha()` 之后再存。
- 横版 mask 的尺寸要用 `height` + `width: calc(h * 1293/546)` 显式算。
  用 `aspect-ratio` 配 `width: auto` 拿不到比例 —— 块级元素会横向拉伸填满。
- 横版 mask **不能紧贴裁剪**。`trim(0.0)` 会让最外侧笔画落在画布边界上，
  缩到 30px 高（缩放比约 0.055）时，1–2px 的撇尖与水纹外圈被插值抹掉。
  `build_masks.py` 里改成了 `trim(..., 0.06)`。**正方形 mask（mark / seal）不受影响，
  它们的画布尺寸是设计好的，不要动。**

**3. 16–32px 换主体，不换简化方式。**
16px 一共只有 256 个像素。主标志是 1:1.76 的细长禾穗，缩到这个尺寸时
穗宽只剩 4–5px，芒刺必然糊成一根竖棍。试过三版「简化图形」（金点+弧、
裁上部、像素网格重画），16px 下全部读不出来。

所以小尺寸直接换符号：用「禾」字本身。它只有五笔，是最简单的字形之一，
也是品牌名的首字；字形轮廓从 STHeiti 的 `glyf` 表导出成真矢量
（`assets/logo/he-glyph.svg`），不是描边位图，任何尺寸都干净。

| 尺寸 | 用什么 | 文件 |
| --- | --- | --- |
| 16 / 32px | 禾字符号（矢量 mask） | `favicon-16.png`, `favicon-32.png`, `he-glyph.svg` |
| 48px 起 | 完整禾穗 | `favicon-48/180/512.png` |
| 页头 / 页脚 | 完整禾穗，32px / 34px | `mark-mask.png` |

页头曾在「禾字符号」和「完整禾穗」之间取过一次禾字符号，结果「禾」和
紧接着的「禾溯工坊」首字重复，像打错字。所以页头用禾穗，只有 favicon 用禾字。

**4. 数据与展示分离。**
作品列表的数据在 `data/projects.json`。目前首页是静态渲染的（改内容要改 HTML），
`projects.json` 先作为单一真源存在，由 Actions 校验结构。
以后若要改成前端读取 JSON 生成卡片，数据结构不用再动。

## 联系表单（FormSubmit，需一次激活）

表单 POST 到 `https://formsubmit.co/ajax/hefenghugo@gmail.com`，页面不跳转。

**上线后必须做一次激活，否则收不到任何留言：**

1. 打开官网，在表单里随便填一条提交
2. `hefenghugo@gmail.com` 会收到一封 **「Activate Form」** 邮件
3. 点开里面的链接即生效

激活前提交的内容不会丢——FormSubmit 保留 30 天并在激活后补投。

### 为什么选 FormSubmit 而不是 Web3Forms

| | FormSubmit | Web3Forms |
|---|---|---|
| 需要注册/拿 key | 不需要 | 需要，且要邮箱验证 |
| 条数 | 不限 | 250 条/月 |
| 后台 | 无 | 有（30 天） |

只有一个人接咨询，条数远到不了 250，且不需要后台——选少一道手续的那个。

### 代码里规避的三个坑

**1. `{"success":"false"}` 是字符串。**
AJAX 失败时 FormSubmit 也返回 HTTP 200，body 是 `{"success":"false"}`。
`"false"` 是非空字符串，`if (res.success)` 会判为真 —— 明明没发出去却显示「发送成功」。
所以代码里一律用 `=== 'true'` 严格比较。

**2. 关掉 reCAPTCHA，改用蜜罐。**
FormSubmit 默认挂 Google reCAPTCHA。国内网络下 reCAPTCHA 常加载失败，
会让整个表单不可用。这里设 `_captcha=false`，用 `_honey` 蜜罐字段防机器人 ——
B 端咨询被刷的概率，远低于验证码加载失败造成的损失。

代价：**`_autoresponse` 自动回复随之失效**（FormSubmit 明确说关了验证码或用 AJAX 时都不生效）。
所以成功提示写在页面上，让访客当场看到，而不是等一封可能进垃圾箱的自动回信。

**3. 表单挂了要有退路。**
失败时不是弹一句「失败」就完事 —— 会显示一个「改用邮件发送」链接，
把访客已经填的内容拼成 mailto 草稿。**填过的字不能白填。**

### 已做的测试

用 jsdom 在真实 DOM 上跑了 6 个场景、13 条断言，全部通过：

| 场景 | 断言 |
|---|---|
| 正常成功 | 显示「已收到」，不显示降级入口 |
| 未激活 | 不误报成功，提示未激活，降级入口出现且带上已填内容 |
| 一般失败 | 不误报成功，降级入口出现 |
| 网络异常 | 不误报成功，按钮恢复可用 |
| 蜜罐被填 | 不发请求 |
| 必填为空 | 不发请求 |

**未能验证的**：真实提交（我这边出口 IP 被 Cloudflare 拦，返回 521）。
激活那一步只能你本人做一次，做完建议自己发一条测试确认收到。


## 部署到 GitHub Pages

前提：仓库叫 `hesu-workshop.github.io`（用户/组织主页仓库），Pages 会自动开启。
若用别的仓库名，需在 Settings → Pages 里手动把 Source 设为 **GitHub Actions**。

```bash
cd site
git init -b main
git add -A
git commit -m "site: 官网骨架 + 品牌规范页"
git remote add origin git@github.com:hesu-workshop/hesu-workshop.github.io.git
git push -u origin main
```

**推之前先确认一件事**：workflow 文件需要 `workflow` scope 才能推送，否则会被 GitHub 拒收
（报 `refusing to allow an OAuth App to create or update workflow`）。补权限：

```bash
gh auth refresh -s workflow
```

推上去后，Actions 会自动跑「校验 → 发布」。第一次跑约 40 秒，
站点出现在 `https://hesu-workshop.github.io/`。

**流水线做什么**：

| 阶段 | 检查什么 | 失败就 |
| --- | --- | --- |
| verify | `projects.json` 结构合法；`published` 条目必须有链接 | 不发布 |
| verify | 三个页面引用的本地图片/CSS 是否都存在 | 不发布 |
| deploy | 只打包站点文件（排除 `.github`、README） | — |

第二条是专门为了防「改了文件名忘了改引用」——这种错误在本地看着正常，上线 404。

## 颜色与可读性

`tokens.css` 里的每个文字色都按 WCAG 2.1 实测过，不是估的：

| 用途 | 颜色 | 比值 | 结论 |
| --- | --- | --- | --- |
| 正文 | `#1C2420` / `#F6F1E7` | 14.10 | AAA |
| 主标志 | `#2F4F43` / `#F6F1E7` | 8.04 | AAA |
| 次要文字 | `#5E6B63` / `#F6F1E7` | 4.96 | AA |
| 栏目标签（`--fg-faint`） | `#63706A` / `#F6F1E7` | 4.60 | AA |
| 印章 | `#9C3A2E` / `#F6F1E7` | 6.10 | AA |
| 熟金 | `#9C7B3C` / `#F6F1E7` | 3.51 | **仅装饰** |

`--fg-faint` 原来是 `#8B958E`，实测只有 **2.75:1** —— 恰好用在 12px 的栏目
小标题上，是最该看清的地方却最看不清。改成 `#63706A`（4.60:1）后仍保留
「比正文弱一档」的层次，但过了 AA 线。

熟金 `#9C7B3C` 只有 3.51:1，所以规范里明令「不能用于正文」。
它在页面上只做序号、分隔线、印章描边这类装饰，这个用法是对的。

## 改内容时的检查清单

- 改颜色 → 只改 `tokens.css` 的变量，两个页面自动同步
- 加作品 → 改 `index.html` 的 `#works` 段，同时补 `data/projects.json`（否则校验会提醒你数据不一致）
- 换标志 → 重新生成三个 `*-mask.png`，不要改 CSS
- 加页面 → 记得进 `deploy.yml` 的资源检查列表，和 `_site` 的 `cp` 列表

## 重新生成图片素材

标志的 mask 和 OG 卡都由脚本生成，脚本在上级目录：

```bash
cd ../hesu/logo-ai
python3 build_masks.py     # 生成 mark-mask / lockup-h-mask / seal-mask / og.png
python3 build_app.py       # 重新生成整套位图成品（改了配色才需要）
```

`build_masks.py` 里的白点是**从图片四角量出来的**，不是硬编码 255 —— 因为宣纸底色是
`(246,241,231)`，min 通道 231 而非 255；当成 255 处理会让整张图蒙一层灰雾。

## 后续可扩展的方向

- **表单收集**。现在是 `mailto:` 兜底；接入托管表单服务后可做到不跳出本站。
- **作品数据驱动渲染**。当作品数量超过 6 个时，把 `projects.json` 接成前端数据源。
- **品牌资产下载页**。对外提供矢量素材包，减少逐个索取的成本。
- **自定义域**。绑定后 `canonical` 与 `og:image` 需同步替换为新域名。