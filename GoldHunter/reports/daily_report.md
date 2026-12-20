# 黄金大跌风险日报

- 日期：2026-12-18
- 黄金大跌风险：**橙色**（大跌风险明显升高）
- Gold Crash Risk Score：**39.9 / 100**
- 一句话判断：未来10-30个交易日出现较大回撤的风险明显升高。

## 主要压力来源

- 黄金价格跌破 MA50
- 黄金价格跌破 MA100
- 黄金价格跌破 MA200
- 黄金较60日高点回撤 -10.63%
- GLD近20个交易日持仓下降 2.92 吨
- GLD近60个交易日持仓下降 33.51 吨

## 模块分数

| 模块 | 模块分 | 权重 | 贡献 | 核心信号 |
| --- | --- | --- | --- | --- |
| 实际利率与美元压力 | 29.6 | 30% | 8.9 | 暂无明显恶化 |
| 黄金价格结构 | 87.3 | 25% | 21.8 | 黄金价格跌破 MA50；黄金价格跌破 MA100 |
| ETF资金流压力 | 34.7 | 15% | 5.2 | GLD近20个交易日持仓下降 2.92 吨；GLD近60个交易日持仓下降 33.51 吨 |
| CFTC持仓拥挤与反转 | 16.0 | 15% | 2.4 | 暂无明显恶化 |
| 美元流动性与抛售压力 | 15.6 | 10% | 1.6 | 暂无明显恶化 |
| 事件风险 | 0.0 | 5% | 0.0 | 暂无明显恶化 |

## 核心指标快照

| 指标 | 最新值 |
| --- | --- |
| GLD官方收盘价 | 339.19 |
| MA50 / MA100 / MA200 | 346.60 / 365.57 / 377.53 |
| 60日高点回撤 | -10.63% |
| 10年实际利率 | 2.81% |
| 10年实际利率20日变化 | 2.00bp |
| 美元指数20日涨幅 | 0.95% |
| GLD持仓 | 1,024.96 吨 |
| GLD近20日持仓变化 | -2.92 吨 |
| CFTC Managed Money净多头 | 107,629.00 张 |
| 高收益债利差 | 3.89% |
| VIX | 23.77 |

## 触发的风险规则

- 黄色规则：至少两个早期压力信号同时出现。
- 橙色规则：至少三个较大回撤风险信号同时出现。

## 暂未恶化的部分

- 10年实际利率20日变化 2bp，未达到快速上行阈值
- 美元指数20日涨幅 0.95%，未明显走强
- Managed Money净多头分位 40%，拥挤度不极端
- Managed Money净多头近4周变化 6.1%
- 高收益债利差未快速扩大
- VIX未明显飙升
- 事件日历暂未接入；CPI、PCE、FOMC、NFP仍需人工关注

## 判断

未来10-30个交易日出现较大回撤的风险明显升高，建议进入防守观察状态。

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
- hy_oas: FRED BAMLH0A0HYM2 抓取失败：HTTP Error 403: Forbidden
- vix: FRED VIXCLS 抓取失败：HTTP Error 403: Forbidden
- nfci: FRED NFCI 抓取失败：HTTP Error 403: Forbidden
- sofr: FRED SOFR 抓取失败：HTTP Error 403: Forbidden
- iorb: FRED IORB 抓取失败：HTTP Error 403: Forbidden
- reserves: FRED WRESBAL 抓取失败：HTTP Error 403: Forbidden
