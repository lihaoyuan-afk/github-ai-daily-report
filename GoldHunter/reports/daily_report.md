# 黄金大跌风险日报

- 日期：2026-12-18
- 黄金大跌风险：**黄色**（压力开始上升）
- Gold Crash Risk Score：**36.9 / 100**
- 一句话判断：黄金大跌风险开始上升，需要观察是否进一步跌破关键均线。

## 主要压力来源

- 黄金价格跌破 MA50
- 黄金价格跌破 MA100
- 黄金价格跌破 MA200
- 黄金较60日高点回撤 -12.00%
- GLD近60个交易日持仓下降 19.27 吨

## 模块分数

| 模块 | 模块分 | 权重 | 贡献 | 核心信号 |
| --- | --- | --- | --- | --- |
| 实际利率与美元压力 | 29.6 | 30% | 8.9 | 暂无明显恶化 |
| 黄金价格结构 | 90.2 | 25% | 22.6 | 黄金价格跌破 MA50；黄金价格跌破 MA100 |
| ETF资金流压力 | 14.8 | 15% | 2.2 | GLD近60个交易日持仓下降 19.27 吨 |
| CFTC持仓拥挤与反转 | 15.0 | 15% | 2.2 | 暂无明显恶化 |
| 美元流动性与抛售压力 | 9.6 | 10% | 1.0 | 暂无明显恶化 |
| 事件风险 | 0.0 | 5% | 0.0 | 暂无明显恶化 |

## 核心指标快照

| 指标 | 最新值 |
| --- | --- |
| GLD官方收盘价 | 333.99 |
| MA50 / MA100 / MA200 | 346.50 / 365.52 / 377.50 |
| 60日高点回撤 | -12.00% |
| 10年实际利率 | 2.81% |
| 10年实际利率20日变化 | 2.00bp |
| 美元指数20日涨幅 | 0.95% |
| GLD持仓 | 1,039.20 吨 |
| GLD近20日持仓变化 | 11.32 吨 |
| CFTC Managed Money净多头 | 106,910.00 张 |
| 高收益债利差 | 3.71% |
| VIX | 23.77 |

## 触发的风险规则

- 暂未触发黄色/橙色/红色组合规则。

## 暂未恶化的部分

- 10年实际利率20日变化 2bp，未达到快速上行阈值
- 美元指数20日涨幅 0.95%，未明显走强
- GLD近20个交易日持仓增加 11.32 吨
- Managed Money净多头分位 38%，拥挤度不极端
- Managed Money净多头近4周变化 5.4%
- 高收益债利差未快速扩大
- VIX未明显飙升
- 事件日历暂未接入；CPI、PCE、FOMC、NFP仍需人工关注

## 判断

大跌风险开始上升，但仍需观察是否跌破更长期均线，以及ETF/CFTC是否继续恶化。

## 数据源说明

- GLD价格与持仓：SPDR Gold Shares 官方 Historical Archive。
- 实际利率、2年/10年美债、美元指数、VIX、高收益债利差、NFCI、SOFR、IORB、准备金：FRED 官方公开序列。
- CFTC持仓：CFTC Disaggregated Futures Only，COMEX Gold Managed Money。
- ICE DXY、LBMA金价、CME实时行情通常需要授权；本系统优先使用可自动化抓取的官方公开源。
- 本报告是风险雷达，不预测明天涨跌，也不构成投资建议。

## 数据抓取提示

- real_yield_10y: FRED DFII10 抓取失败：HTTP Error 403: Forbidden
- us2y_yield: FRED DGS2 抓取失败：HTTP Error 403: Forbidden
- us10y_yield: FRED DGS10 抓取失败：HTTP Error 403: Forbidden
- dollar_index: FRED DTWEXBGS 抓取失败：HTTP Error 403: Forbidden
- vix: FRED VIXCLS 抓取失败：HTTP Error 403: Forbidden
- nfci: FRED NFCI 抓取失败：HTTP Error 403: Forbidden
- iorb: FRED IORB 抓取失败：HTTP Error 403: Forbidden
- reserves: FRED WRESBAL 抓取失败：HTTP Error 403: Forbidden
