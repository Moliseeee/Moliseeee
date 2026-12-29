<div align="center">

# 🍀 茉莉花猹 · Molise

**北京交通大学 · 交通运输 × 信息与计算科学 · 双学位在读**

*Beijing Jiaotong University · Transportation Engineering & Information and Computing Science*

[个人博客](https://www.molise.top)　·　[充电站规划](https://github.com/Moliseeee/Charge-me-maybe)　·　[量化研究](https://github.com/Moliseeee/quant)　·　[校园工具](#校园工具)

*Dum spiro, spero.*

</div>

我喜欢把生活里的问题写成可以验证的模型。比如，隔着一条河，地图上最近的充电站，开车过去也最近吗？再比如，一个选股因子在过去几年表现不错，换一段行情还管用吗？

我主要用 Python 做交通建模和 A 股量化研究，偶尔也写些自己和同学每天都能用上的小工具。

## 充电站应该建在哪儿？

**[Charge-me-maybe](https://github.com/Moliseeee/Charge-me-maybe)**　·　OpenStreetMap / GeoPandas / HiGHS / Unreal Engine 5

我和队友在莫斯科算例中，用道路网络估算车程，再结合电网容量，从 3,305 个候选场地中选出 **199 个站点**。在 18 分钟可达的规划情景下，方案配置了 347 台双枪设备。哈尔滨算例则把需求估算、选址和分期建设串了起来。

<a href="https://github.com/Moliseeee/Charge-me-maybe/tree/main/demos/moscow-station-sim"><img src="https://raw.githubusercontent.com/Moliseeee/Charge-me-maybe/main/demos/moscow-station-sim/docs/images/interactive-gather.png" width="49%" alt="莫斯科各片区的充电需求汇聚到一座站点"></a>
<a href="https://github.com/Moliseeee/Charge-me-maybe/tree/main/demos/moscow-station-sim"><img src="https://raw.githubusercontent.com/Moliseeee/Charge-me-maybe/main/demos/moscow-station-sim/docs/images/interactive-station.png" width="49%" alt="同一站点的设备和充电接口"></a>

[查看部署地图](https://github.com/Moliseeee/Charge-me-maybe/blob/main/docs/moscow-charging-plan/03_图表/deployment_map.png) · [阅读论文](https://github.com/Moliseeee/Charge-me-maybe/blob/main/docs/moscow-charging-plan/02_论文源码/MOS_论文_v11.4_合并终版.pdf) · [查看交互演示](https://github.com/Moliseeee/Charge-me-maybe/tree/main/demos/moscow-station-sim)

## 选股因子能经得住样本外检验吗？

**[quant](https://github.com/Moliseeee/quant)**　·　Python / pandas / Tushare / AKShare / JoinQuant

我从五因子组合开始，把信号生成和次日成交分开，再把涨跌停、停牌和交易成本放回回测里。一个值得记录的结果是，扩展到 19 个因子后，聚宽回测的累计收益提高了，夏普比率却下降了。这也是我把回撤和分年度结果一起放进报告的原因。

[回测引擎](https://github.com/Moliseeee/quant/tree/main/src/quant/backtest) · [因子检验](https://github.com/Moliseeee/quant/blob/main/data/output/factor_report.md) · [聚宽回测报告](https://github.com/Moliseeee/quant/blob/main/reference/joinquant/backtest_report.md)

## 日常工具

- **[NineCollage](https://github.com/Moliseeee/nine-collage)**　把横图、竖图和带文字的截图排成九宫格。文字多的图片分到更大的版面，发之前可以先看总览。
- **[AstrBot 消息审核](https://github.com/Moliseeee/astrbot-plugin-review-mode)**　让模型先拟一条回复，按小时汇总待审消息，再由我决定发送、改写或跳过。

### 校园工具

[北交大课表](https://github.com/Moliseeee/bjtu-timetable) · [普通班课表](https://github.com/Moliseeee/bjtu-timetable-freshman) · [2027 春选课提醒](https://github.com/Moliseeee/personal-reminders)

把课表订阅到日历里，也可以把补退选时间加进 Apple 提醒事项。都是非官方整理，使用前请核对自己的课程和学校通知。

<details>
<summary><strong>关于我 · About me</strong></summary>

我在准备 2028 年北大金融专硕考试，也喜欢研究微信机器人和 AI 辅助编程。

*I study transportation and computing at Beijing Jiaotong University. My projects range from EV charging networks and factor backtesting to photo layouts and calendar tools.*

**常用工具**　Python、SQL、LaTeX、GeoPandas、SCIP、COPT、SQLite、AstrBot

**竞赛经历**

- 🥈 MathorCup 高校数学建模挑战赛 · 全国二等奖 / *National 2nd Prize*
- 🥇 北京交通大学数学建模竞赛 · 校级一等奖 / *University 1st Prize*
- 🥉 中国国际大学生创新大赛 · 全国铜奖 / *National Bronze*
- 🥈 北交大证券模拟大赛 · 二等奖 / *2nd Prize, Securities Simulation*

</details>

---

<div align="center">

*E quindi uscimmo a riveder le stelle.*

我们从那儿走出去，重新见到了群星。  
—— 但丁《神曲·地狱篇》

</div>
