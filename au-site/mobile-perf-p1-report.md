# AU 站点手机端性能 P1（已上线）

日期：2026-12-03（Asia/Shanghai）  
站点：`https://auigetvapeshop.com`  
原则：**不改 URL / H1 / 正文结构 / 商品名**；只动 SiteGround Optimizer 与安全排除，并修 P0 遗留 PHP 风险。

## 改了什么

### SiteGround Speed Optimizer（Frontend / Caching）

| 选项 | 状态 | 说明 |
|---|---|---|
| Disable Emojis | ON | 去掉前台 emoji 脚本/样式 |
| Optimize HTML | ON | HTML minify |
| Optimize Web Fonts | ON | 字体加载优化 |
| Browser Caching | ON | 静态资源浏览器缓存头 |
| Optimize CSS | ON | CSS minify |
| Combine CSS | ON | 合并 CSS |
| Preload Combined CSS | ON | 预加载合并后的 CSS |
| Optimize JavaScript | ON | JS minify |
| Defer Render-blocking JS | ON | 游客端 defer |
| Combine JavaScript | **OFF** | 有意不开，避免与 Woo/Woodmart 冲突 |
| Memcached | **OFF** | 主机面板未开 Memcached，SGO 无法连接 |

### 异步 JS 排除（结账安全）

- 通过 SGO REST `PUT /exclude/async-javascript-exclude` 写入 33 个 handle（含 `jquery*`、`woocommerce`、`wc-cart`、`wc-checkout`、`wc-cart-fragments`、`selectWoo`、支付相关、`woodmart-theme` 等）。
- 同步写入 `combine-javascript-exclude`（即使 Combine JS 关闭，预留保护）。
- 新增 Code Snippet **#424** `AU SGO exclusions P1 1203`：`sgo_js_async_exclude` / `sgo_javascript_combine_exclude` / `sgo_css_combine_exclude` 兜底。

说明：WooCommerce 11 自身会对部分脚本打 `data-wp-strategy="defer"`；这与 SGO defer 是两套机制。排除列表主要约束 SGO 的 `siteground-async` 打标。

### P0 热修（同轮）

- Snippet **#15**：商品画廊 `preg_replace(..., function...)` 在 PHP 8 下 fatal → 改为 `preg_replace_callback`。修完后商品页 HTTP **200**（此前会出现 500 头但内容偶发仍输出）。

### 缓存

- 每次开关变更后执行 SG Purge Cache。

## 实测结果（手机 390×844，Android UA）

### 结构指标（相对 P0）

| 指标 | P0 后 | P1 后 |
|---|---:|---:|
| 首页 CSS `<link>` DOM | 约 65+（未合并） | **2–3**（含 1 条 `siteground-optimizer-combined-css-*.css` + Elementor mobile + child） |
| CLS（home / product / shop） | ~0 | **0**（保持） |
| 商品主图 | eager + fetchpriority=high | 保持 |
| 商品页 HTTP | 曾 500（#15） | **200** |

### 加载抽样

- Slow 4G + 4×CPU（游客、sgcaptcha 预热后）：首页 FCP ~1.2s 量级（`p1-final-verify`）；CSS 已合并；transfer 视缓存命中波动。
- 缓存 HIT 抽样（`p1-verify.json`）：home LCP ~1.16s（hero-01），product LCP ~0.49s（主图 eager）。
- sgcaptcha 偶发 202 会干扰冷启动 LCP 观测；以预热会话 + 功能回归为准。

### 结账链路回归（必须过）

| 步骤 | 结果 |
|---|---|
| 商品页 ADD TO CART | 侧栏打开，显示 IGET BAR PRO ×1 / $44.90 |
| `/cart/` | 有商品文案；可见 Proceed to checkout |
| `/checkout/` | Billing 表单、Place order、3 个支付方式；正文含商品 |
| PHP fatal / 横滑溢出 | 未发现 |

证据截图：`/opt/cursor/artifacts/mobile-perf-p1/final-*.png`  
演示视频：`/opt/cursor/artifacts/au-mobile-perf-p1-demo.mp4`  
JSON：`au-site/mobile-perf-p1-*.json`

## 有意不做

- **Combine JS**：未开。
- **Memcached**：主机未启用，跳过。
- **Hero 手机宽度 WebP（~780px）**：留给下一轮资源优化。
- 未改 URL / H1 / 商品名 / SEO 正文结构。

## 建议下一轮（P2）

1. 为 `au-hero-01/02/03` 产出手机宽度 WebP，降低 LCP 字节。
2. 主机面板开启 Memcached 后再开 SGO Memcached。
3. 评估 Chaty / 非关键第三方在首屏的延迟加载。
4. 若后续再开 Combine JS，必须先扩 exclude 并做完整下单回归。
