# 索引

一些离线优先的小工具与数据实验：本地运行，数据不出本机，每项都写了边界。

## 工具

| 仓库 | 一句话 |
|---|---|
| [jdreport](https://github.com/x6a2/jdreport) | 后台导出 → 可核对的事实包与 HTML 报告（170 个测试） |
| [product-shot](https://github.com/x6a2/product-shot) | 白底产品图 → 多场景/多角度商品图，文案像素级合成 |
| [ecom-snapshot-kit](https://github.com/x6a2/ecom-snapshot-kit) | 快照采集的通用框架（已冻结，留作参考） |

## 数据实验

| 仓库 | 一句话 |
|---|---|
| [the-limits-of-a-map](https://github.com/x6a2/the-limits-of-a-map) | 同一份数据画六次，看地图装得下什么、装不下什么 |
| [data-eng-lab](https://github.com/x6a2/data-eng-lab) | SQL / Python 练习与离线数仓实验 |

## 内部工具（私有，不公开）

- `product-monitor` — 竞品监控：浏览器扩展采集 + 本地入库 + 快照对比 + 预警
- `sku-image-grabber` — 商品颜色图批量抓取与打包
- `wordscan` — 商品图 OCR 违规词扫描

以上均已落地到真实业务场景使用。

---

工具由 AI agent 按我定的需求与验收标准实现；我负责需求、验收、上线，以及出问题时定位到哪一层。
