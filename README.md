# 英译中

一个只做一件事的小页面：**把 Bing 翻译的「英译中」页面直接嵌入进来**，不自研翻译能力。

- 线上地址：<https://wkeeli.cn/translate/>（全站 SSO 保护）
- 源码仓库：<https://github.com/wzqfwanj/en-zh-translator>
- 页面外壳：Vue 3 + Vite，黑白极简灰调模板（来自 `开发约束/前端约束/组件_页面整体布局`）
- 内容区：一个指向 `https://cn.bing.com/translator?from=en&to=zh-Hans` 的 `<iframe>`
- 翻译、语言切换、朗读、短语本、翻译工具等全部功能由 Bing 页面自身提供

![桌面预览](preview.png)

## 本地运行

```bash
npm install
npm run dev       # http://127.0.0.1:5173
npm run build     # 产物在 dist/
npm run preview   # 预览 dist
```

`dist/` 是纯静态站点，任意静态服务器（nginx、`python -m http.server` 等）都能托管；本次不需要 Python 后端。

## 实现说明

| 项目 | 内容 |
| --- | --- |
| 嵌入地址 | `https://cn.bing.com/translator?from=en&to=zh-Hans` |
| 嵌入方式 | 原生 `<iframe>`，无自研翻译逻辑 |
| 尺寸 | `height: clamp(560px, 78vh, 900px)`，宽度 `100%` |
| 宽度策略 | 视口 ≥1250px 时容器 1250px（iframe≈1208px），走 Bing 桌面排版；否则回到模板的 760px 窄栏（iframe≈720px），走 Bing 窄屏排版 |
| 外壳文案 | `<h1>英译中</h1>` + 副标题 + 来源说明 / 新窗口链接 |
| 交互 | 无自研交互；输入、翻译、复制、朗读均在 iframe 内完成 |

两条宽度规则的原因：Bing 桌面页面的 `body` 有 `min-width: 1204px`，iframe 若落在 800–1204px 区间，Bing 既不用窄屏排版、又放不下桌面排版，会出现内部横向滚动（右侧被裁）。所以要么给到 ≥1204px，要么落到 <800px，中间不留空档。

Bing 的翻译页没有设置 `X-Frame-Options`，CSP 里也没有 `frame-ancestors`，因此可以直接被 iframe 引用。实测（Chrome 158，普通 UA）：在嵌入的 iframe 内输入英文，`ttranslatev3` 返回 200，输出「你好，世界，这是对嵌入式翻译器的测试。」

## 与模板约束的偏差（重要）

模板 `AGENTS.md` 的验收清单里有一条「Network 面板没有外部请求」。**本页无法满足**：嵌入 Bing 页面必然会向 `cn.bing.com` 及其静态资源域名发起请求，这是「直接嵌入第三方页面」这一需求本身决定的，不是多余的依赖。

其余约束均遵守：单套灰色主题、无主题切换、无 UI 组件库 / CSS 框架 / CDN / 外链字体 / 外链图标、`<h1>` 与 `<title>` 为系统名、副标题说明用途、沿用 560px 断点、375px 宽度下无横向滚动。

## 部署

- 线上地址：<https://wkeeli.cn/translate/>（走 wkeeli.cn 全站 SSO，未登录会跳到登录页，等价于账号密码访问）
- 托管：阿里云公网机 Caddy，静态目录 `/opt/translate`
- 已在服务列表 <https://wkeeli.cn/lst/> 的「应用」分组登记（名称「英译中」）
- 路由与 CSP 片段：`deploy/Caddyfile.snippet`（插入 `wkeeli.cn { ... }` 块内，放在兜底 `reverse_proxy localhost:5000` 之前）
- 全站 CSP 默认是 `frame-src 'self'`，会直接拦掉 Bing 的 iframe；`/translate/*` 单独覆盖了一条 CSP，把 `frame-src` 放开到 `https://cn.bing.com https://*.bing.com`。**这是上线后能否翻译的关键，改动 Caddy 时不要丢。**

更新线上文件：

```bash
npm run build
scp -r dist/* aliyun:/opt/translate/
```

## 已知限制

- 必须联网，且依赖 Bing 站点可访问（国内网络下 `cn.bing.com` 可用）。
- 浏览器若禁用第三方 Cookie 或拦截第三方 iframe，嵌入页可能无法翻译；页面顶部提供了「在新窗口打开」兜底入口。
- iframe 内 Bing 自身的顶栏、搜索框、页脚无法隐藏或改造（跨域），属于被嵌页面的一部分；Bing 页脚是 `position: fixed`，会贴在 iframe 底部、在窗口很矮时可能盖住一部分内容。
- 页面高度按 `78vh` 估算，若浏览器窗口特别矮（<720px），整页会出现少量纵向滚动，iframe 内部也会独立滚动。
