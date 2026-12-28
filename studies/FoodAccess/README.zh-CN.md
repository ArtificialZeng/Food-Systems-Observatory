# 食物供应、浪费与价格

[English](README.md) · [简体中文](README.zh-CN.md) · [渔业与食物系统](../../README.zh-CN.md) · [双语清单 CSV](records.csv)

> 这些记录由 Gemini（Carbon，High）依据公开资料整理，发布时未独立复算。部分记录使用同一批数据，或转述所引文献的研究结果。

- [170 · 全球家庭食物浪费估计中，有多少来自中等置信等级的资料？](#r170)
- [233 · 全球营养不足人口中，有多少人生活在平均热量供应达到平均需求的国家？](#r233)
- [234 · 农户收到的价格下跌、食品消费价格上涨的情况有多普遍？](#r234)

<a id="r170"></a>

## 170 · 全球家庭食物浪费估计中，有多少来自中等置信等级的资料？

联合国环境署估计，2022 年全球家庭浪费了约 **6.31 亿吨**食物。Gemini 按附录 3 的置信等级汇总，其中约 **4.35 亿吨**来自中等置信等级的 55 个国家和地区，占住户吨数的 **68.94%**。

中等置信估计有直接测量依据，但调查可能只覆盖部分地区，或需要做口径调整。例如，报告引用的两项塞尔维亚研究发表于 2021 年和 2022 年，住户样本为贝尔格莱德四个市政区的 100 户家庭。即使在当地重复调查，也很难知道全国农村家庭的浪费量发生了什么变化。

| 资料类别 | 有吨数的国家和地区 | 占所列住户吨数 |
|---|---:|---:|
| 高置信 | 11 | 7.96% |
| 中等置信 | 55 | 68.94% |
| 低置信 | 98 | 14.45% |
| 极低置信 | 37 | 3.61% |
| Eurostat 单列 | 27 | 5.04% |

高置信估计更适合作为全国基线，判断变化还需要后续同口径观测。低和极低置信估计借用了其他国家的资料进行外推。联合国环境署未给 Eurostat 首批报送的数据评级。因此，这张表无法给出可追踪吨数的精确比例，也不能用置信等级推断浪费量的误差率。

### Sources · 数据定位

[UNEP, Food Waste Index Report 2024, public PDF mirror](https://sdg2advocacyhub.org/wp-content/uploads/2024/03/food_waste_index_report_2024.pdf) · PDF pp. 26–27, 32–34, 51, 64–65 and Annex 3, pp. 184–190.

The denominator covers the 228 entries with household tonnage. Five blank entries were left out. Surveys from different years were scaled to 2022 populations. 分母为 228 个有住户吨数的国家和地区，另有 5 项缺失未填零。不同年份的调查按 2022 年人口折算。零售及餐饮浪费另计。

---

<a id="r233"></a>

## 233 · 全球营养不足人口中，有多少人生活在平均热量供应达到平均需求的国家？

| National supply relative to average needs 全国平均供应与需求之比 | Worldwide 全球 | Excluding India 分子分母均扣除印度 |
|---|---:|---:|
| At least 100% · 达到 100% | 68.48% | 59.86% |
| Above 110% · 超过 110% | 54.30% | 41.80% |

### 全球多数营养不足人口生活在平均热量供应达到平均需求的经济体

联合国粮农组织估计，2023 至 2025 年全球有 6.633 亿人营养不足。Gemini 对照两张表中能匹配的 91 个经济体，估计其中超过三分之二生活在全国人均膳食能量供应达到或超过平均需求的经济体。

数据表列出保守估计的下限。约 8000 万未能匹配的人仍计入全球分母，分子不计入这部分人。考虑表内取整后，第一行的全球估计采用 4.5425 亿人除以 6.6335 亿人。若把标准提高到超过平均需求的 110%，排除印度后的结果不足以确认其余地区仍有过半数达到这一条件。

这些下限未涵盖模型本身的不确定性。全国均值无法说明每个家庭能获得多少食物，也不能证明当地有余粮可调拨，或判断饥饿原因。

### Source and limits · 来源与局限

[FAO, World Food and Agriculture – Statistical Yearbook 2026](https://openknowledge.fao.org/server/api/core/bitstreams/dc5aadd6-d199-4e5b-9771-16d523b7165c/content), tables 41 and 51, PDF pp. 296–300 and 346–350. National averages cannot establish individual intake, the availability of transferable food surpluses or the causes of hunger.

---

<a id="r234"></a>

## 234 · 农户收到的价格下跌、食品消费价格上涨的情况有多普遍？

| Year 年份 | Farm prices down, consumer food prices up 农价跌、食价涨 | Farm prices up, consumer food prices down 农价涨、食价跌 |
|---|---:|---:|
| 2023 | 53 | 2 |
| 2024 | 37 | 4 |
| 2025 | 12 | 12 |

### 农户收到的价格下降、食品消费价格上涨的经济体减少

在 130 个可比经济体中，农户收到的价格下降而食品消费价格上涨的经济体从 2023 年的 53 个减至 2025 年的 12 个。到 2025 年，出现相反走势的也有 12 个。

共有 19 个经济体连续至少两年出现农价跌、食价涨，其中包括加拿大在内的 5 个经济体连续三年如此。中国大陆连续三年呈相反走势。

两项指数覆盖的商品与交易环节不同，无法由此判断零售加价、利润或价格变化的原因。

### Source and coverage · 来源与覆盖范围

[FAO, World Food and Agriculture – Statistical Yearbook 2026](https://openknowledge.fao.org/server/api/core/bitstreams/dc5aadd6-d199-4e5b-9771-16d523b7165c/content), tables 38 and 39, PDF pp. 281–290. Each economy counts once per year. The comparison excludes 61 economies with missing data or unclear column alignment in the excerpts.
