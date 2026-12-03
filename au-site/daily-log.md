
## 2026-12-03 — Mobile perf P0（已上线）

- 实测后实施：#5/#125/#157/#41/#15 snippet 优化；WC 会话清理 + 产品对象缓存。
- 效果：首页流量 ~2349KB→~1070KB；商品 CLS 0.84→0；主图 eager+high；dashicons/`au_wd_css`/非结账 sensorsdata 去掉。
- UX 抽查：首页 hero 切换、商品页结构、Add to cart→1 item 正常。
- 详见 `au-site/mobile-perf-p0-report.md`

## 2026-12-03 — Mobile perf P1（已上线）

- SGO：Emoji / HTML minify / Web Fonts / Browser Caching / CSS minify+combine+preload / JS minify + Defer；Combine JS 与 Memcached 未开。
- 结账保护：async/combine JS exclude 33 handles + Snippet #424；#15 改为 preg_replace_callback（商品页 200）。
- 回归：加购侧栏、/cart/、/checkout/ billing+支付方式正常；CSS DOM 收束到 2–3；CLS 保持 0。
- 详见 `au-site/mobile-perf-p1-report.md`
