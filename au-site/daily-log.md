
## 2026-12-03 — Mobile perf P0（已上线）

- 实测后实施：#5/#125/#157/#41/#15 snippet 优化；WC 会话清理 + 产品对象缓存。
- 效果：首页流量 ~2349KB→~1070KB；商品 CLS 0.84→0；主图 eager+high；dashicons/`au_wd_css`/非结账 sensorsdata 去掉。
- UX 抽查：首页 hero 切换、商品页结构、Add to cart→1 item 正常。
- 详见 `au-site/mobile-perf-p0-report.md`
