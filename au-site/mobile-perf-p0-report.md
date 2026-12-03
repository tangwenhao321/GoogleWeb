# AU 站点手机端性能 P0（已上线）

日期：2026-12-03（Asia/Shanghai）  
站点：`https://auigetvapeshop.com`  
原则：**不改 URL / H1 / 正文结构 / 商品名**；只改加载顺序、占位与后台无用写入。

## 改了什么

### Code Snippets（已生效）
| ID | 名称 | 改动 |
|---|---|---|
| #5 | AU IGET launch helpers | `update_option` 仅在值变化时写入 |
| #125 | disable age/cookie/promo popups | 同上；不再每次请求 `woodmart_clear_theme_settings_cache()` |
| #157 | local Jost fonts | 停止把主题 CSS 改写成 `/?au_wd_css=1`；改为静态 `xts-theme_settings*.css` + 一次性 `font-display:swap` |
| #41 | hero carousel JS | 第 2/3 张 slide 用 `data-bg`，切换时再挂 `background-image` |
| #15 | performance helpers | 取消强制提前加载 hero-02/03；商品主图 `eager`+`fetchpriority=high`；画廊 `aspect-ratio:1/1` + 去 `opacity:0`；游客卸载 dashicons；`sensorsdata` 仅 cart/checkout；详情图补 lazy |

### WooCommerce 后台
- 开启：**空值时清除客户会话**
- 开启：**缓存产品对象**

### 缓存
- 改完后执行 SG Purge Cache

## 前后对比（手机 390×844，游客，禁浏览器缓存）

| 指标 | 改前 | 改后 |
|---|---:|---:|
| 首页总流量 | ~2349 KB | ~1070 KB |
| 首页首屏 hero 图 | 3 张（163+209+466 KB） | **仅 1 张**（163 KB）；02/03 延迟 |
| 首页 4G LCP | 9.3 s | **~5.5 s** |
| 商品页主图 | `loading=lazy` | `eager` + `fetchpriority=high` |
| 商品页 CLS | **0.839** | **0.000**（Wi‑Fi 复测） |
| IGET 分类 CLS | 0.099–0.340 | **0.002** |
| 游客 dashicons | 有（阻塞 ~34KB） | **无** |
| `/?au_wd_css=1` | 每页动态 CSS | **无**（回静态主题 CSS） |
| sensorsdata.js | 商品/分类页也加载 | **非 cart/checkout 不加载** |

## 结构 / UX 抽查
- 首页 hero 下一张可切换，文案与按钮仍在
- 商品页标题 / 价格 / Add to cart 正常
- 实际点击 **ADD TO CART** → 购物车变为 **1 item**，侧栏正常
- 无 PHP fatal / 无横滑溢出

## 未做（有意保留，避免破坏）
- 未开 SG/Woodmart **Combine CSS/JS**（易与现有 snippet 冲突）
- 未停用 Slider Revolution / Chaty 插件本体（前台资源本已 dequeue；需你确认业务后再停用）
- 未压缩重编码 hero-01 本体（仍可后续做手机端 780px 变体）

## 建议下一轮（P1）
1. 给 `au-hero-01/02/03` 出手机宽度 WebP（约 780px）
2. 单独测结账页后再考虑 Defer JS
3. 主机侧确认 OPcache / Memcached 是否可开
