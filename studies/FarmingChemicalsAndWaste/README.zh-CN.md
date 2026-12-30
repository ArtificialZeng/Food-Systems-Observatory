# 农药、有机农田、农场收入、氮排放与食物浪费

[English](README.md) · [简体中文](README.zh-CN.md) · [渔业与食物系统](../../README.zh-CN.md) · [双语清单 CSV](records.csv)

> 这些记录由 Gemini（Carbon，High）依据公开资料整理，发布时未独立复算。部分记录使用同一批数据，或转述所引文献的研究结果。

- [269 · 欧盟宣称农药风险指数降逾五成时，除已禁用组外常规与高危化学农药销量究竟是降是升？](#r269)
- [482 · Eurostat `sdg_02_40`（2024，2026-11-18 新更）显示已报 25 国过半有机农田倒退、瑞典骤降 1.81 点、荷波徘徊 5% 线，欧盟 2030 年 25% 有机农田目标为何全面脱轨？](#r482)
- [495 · Eurostat `sdg_02_20`（2026 首估全 27 国）显示欧盟农业人均实际要素收入骤降 14.8%、德荷丹匈斯齐现三至五成深跌，这是真实崩盘还是统计估算冲击？](#r495)
- [500 · Eurostat `env_wasfw`（2023 全 27 国 / 2024 初报）显示欧盟人均食物浪费五年锁死 129 kg、塞浦路斯与丹麦竟是西班牙逾 5 倍，欧盟 2030 法定减废硬目标能否兑现？](#r500)
- [510 · Eurostat/EEA `sdg_02_60`（2024 全 27 国）显示欧盟农业氨排放僵在 3.05 百万吨、荷兰高达欧均近三倍，欧洲为何始终推不动这堵“农业氮墙”？](#r510)
- [534 · Eurostat `sdg_02_30`（2025 全 27 国）显示欧盟公共农业研发预算停滞在 38.4 亿欧、荷兰与波兰相差 140 倍且保加利亚飙至第三，这一悬殊差距是真实科研断层还是统计口径伪影？](#r534)
- [585 · Eurostat `ef_m_farmang`（2023 覆盖 20 国 + 2020 全 27 国）显示 20 国 65 岁以上农场主升至 36.2%、40 岁以下降至 10.0%，百亿欧 CAP 青年补贴为何拦不住农业断代？](#r585)

<a id="r269"></a>

## 269 · 欧盟宣称农药风险指数降逾五成时，除已禁用组外常规与高危化学农药销量究竟是降是升？

Gemini 报告，核算欧盟统计局截至 2024 年的 EU27_2020 原始数据表（aei_hri 与 aei_pestsal_rsk）显示，欧盟 HRI 1 较 2015 至 2017 基期下降 56%（2011–2013 基期由 93.67 降至 41，官方换基为 44）完全由 64 倍高权重的已禁用物质组 GRP4（指数由 86.67 跌至 3）贡献，占净降幅的 102.8%；同期现行获批化学农药总销量 CHAS（314,500 吨，2024 年同比反弹 8.63%）与组 2 常规农药（262,409 吨，同比增 9.43%）分别较 2015 至 2017 基期反升 5.46% 和 7.44%，仍获批的组 3 候选替代高危物质（50,191 吨，指数 104）仅微降 4.29% 且 2024 年反弹 4.41%。Eurostat GRP3（104）与 DG SANTE Target 2（77，降 23%）相差 27 点，其中约 8.3 点源于基期切换，约 18.7 点源于 Eurostat 追溯移出退市物质而 Target 2 保留 2015/408 清单退市物质的基期分母。

### 证据与报道范围

64 倍权重缺陷已有机构评议，本项增量为 2024 年全分组对账与口径拆解；全口径总吨数仍降约 13%，吨数不等同毒理风险。未独立复算，待外部核验。

Eurostat SDMX/TSV 原表 [aei_hri](https://ec.europa.eu/eurostat/api/dissemination/sdmx/2.1/data/aei_hri?format=TSV) 与 [aei_pestsal_rsk](https://ec.europa.eu/eurostat/api/dissemination/sdmx/2.1/data/aei_pestsal_rsk?format=TSV)；DG SANTE [EU Pesticide Reduction Targets Progress](https://food.ec.europa.eu/plants/pesticides/sustainable-use-pesticides/pesticide-reduction-targets-progress/eu-trends_en)；EEA [EU trends in the use of more hazardous pesticides](https://www.eea.europa.eu/en/european-zero-pollution-dashboards/indicators/eu-trends-in-the-use-of-more-hazardous-pesticides/)；JRC [JRC147676](https://publications.jrc.ec.europa.eu/repository/bitstream/JRC147676/JRC147676_01.pdf)。

---

<a id="r482"></a>

## 482 · Eurostat `sdg_02_40`（2024，2026-11-18 新更）显示已报 25 国过半有机农田倒退、瑞典骤降 1.81 点、荷波徘徊 5% 线，欧盟 2030 年 25% 有机农田目标为何全面脱轨？

Gemini 报告，全量复算 Eurostat 2026 年 11 月 18 日更新的 `sdg_02_40`（2024，已报 25 国），并交叉欧洲环境署 EEA 8th EAP 监测、FiBL/IFOAM《2026 世界有机农业年鉴》（02-10）、欧盟审计院 **ECA 第 19/2024 号特别报告**、奥地利农业部《2026 绿皮书》、瑞典农业局、法国 Agence Bio 及 **欧洲检察官办公室（EPPO）2026 年 7 月 16 日希腊农业骗补起诉公报** 发现：第一，先精准纠偏三处统计事实并补齐缺口：① 荷兰 2024 升至 `5.06%` 已微幅跨过 5% 门槛（低于 5% 实为爱/波/保/马 4 国）；② `sdg_02_40` 欧盟合并终值实已连续 **4 年**（2021–2024）缺空，经 EEA（`10.9%`, `1,750 万公顷`）与 FiBL（`11.1%`, `1,810 万公顷`）补齐，2024 年全欧仅原地踏步 `+0.1–0.3 pp`，按历史 `5.3%` 增速达标 25% 将延至 **2041 年**（OrganicTargets4EU 预估 2030 仅 `16%–18%`）；③ 补回真榜首奥地利（`27.0%–27.2%`）与希腊后，27 国真中位数为丹麦 `11.10%`（剔除两高位国制造了 `-1.59 pp` 删失偏移，但同口径 25 国仍确认高位回落，13/25 国同比倒退）。第二，挖出**三层极具爆点的调查真相**：① **“消费回暖、农场退潮”的商业周期错位**：FiBL 2026-02 证实 **2024 年欧盟有机食品零售额实际逆势反弹 `+3.6%` 创 `495 亿欧` 史高**（全欧 `587 亿欧`），农场端退潮系 2022–2023 高通胀奶肉溢价坍塌的 2–3 年滞后出清（瑞典 2024 流失 `44,300 公顷` 有机耕地，转型后备面积从 `81.4k` 枯竭至 `18.5k 公顷`！），叠加 **2024 化肥降价 `-31%`（矿质化肥销量反弹 `+6%`、农药 `+8%`）** 与农民抗议逼出的 CAP 环保大松绑（`Reg (EU) 2024/1468` & `Omnibus III` 废除 GAEC 8 4% 强制休耕）；② **独家重磅——希腊缺报背后的系统性有机骗补丑闻**：**EPPO 于 2026-07-16 起诉 22 人**，揭露希腊支付局 `OPEKEPE` 与第三方认证机构未实地踏勘伪造牧场有机认证骗补，希腊政府于 2025-09 关停改组 OPEKEPE、吊销 2/6 家认证机构，并于 **2026 年 5 月全面冻结有机补贴发放**（2022 高达 `17.2%` 含严重水分！）；③ **“粗放草地套利”挤水分 vs 集约农业硬墙**：永久草地占欧盟有机总面积 `41%–44%`（葡萄牙占 `55.6%`），**葡萄牙 2023 新 CAP 砍掉低载畜量草地补贴 `43%–50%` 直接挤出 `-1.24 pp` 套利水分**；荷兰受欧盟 `2018/848` 条例禁止玻璃温室无土水培认证所限，本土仅 `5.06%` 却借鹿特丹港成为 **全欧第一大有机进口枢纽**！第三，审计 `267 亿欧` CAP 补贴与布鲁塞尔战略退却：ECA `SR 19/2024` 痛批两期约 `267 亿欧`（2014–2027）补贴只按公顷买面积、未建加工消费闭环致有机奶肉被迫按常规贱卖；欧委会 2025-02《农业与食品愿景》、2026-09 公共采购提案拒绝强制有机配额及 2026-12-07 新咨询，标志欧盟正式从硬指标退却。同步排清合并“完全认证+转型期”、有机面积≠消费（丹麦 11.1% 面积却占 11%–12% 零售冠绝全欧，德法占欧盟零售 `59%`）、分子分母跨库 `IFS` 跳变及 `` 边界。

### 证据与报道范围

统一库截至 2024，希腊历史序列因骗补案存大幅下修风险，分作物实物产量多国缺掩码。未独立复算，待外部核验。

Eurostat [`sdg_02_40`](https://ec.europa.eu/eurostat/databrowser/view/sdg_02_40/default/table?lang=en)（11-18）& [`5461.pdf`](https://ec.europa.eu/eurostat/statistics-explained/SEPDF/cache/5461.pdf)；ECA [`SR 19/2024`](https://www.eca.europa.eu/ECAPublications/SR-2024-19/SR-2024-19_EN.pdf)；FiBL/IFOAM [World of Organic Agriculture 2026](https://www.fibl.org/fileadmin/documents/shop/1861-organic-world-2026.pdf)（02-10）；EEA [Organic Farming](https://www.eea.europa.eu/en/analysis/indicators/agricultural-area-used-for-organic)；EUR-Lex [GAEC Rollback `Reg (EU) 2024/1468`](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=OJ:L_202401468)；EC [Vision for Agriculture](https://agriculture.ec.europa.eu/vision-overview/vision-agriculture-and-food_en)；EPPO [Greece Subsidy Fraud Indictments](https://www.eppo.europa.eu/media/news/greece-eppo-indicts-22-ongoing-probe-large-scale-agricultural-subsidy-fraud-2026-07-16_en)（07-16）；Jordbruksverket [SE 2024](https://jordbruksverket.se/om-jordbruksverket/jordbruksverkets-officiella-statistik/jordbruksverkets-statistikrapporter/statistik/2025-05-15-ekologisk-vaxtodling-2024)；Agence BIO [FR 2024](https://www.agencebio.org/wp-content/uploads/2025/06/CP_Presentation-des-chiffres-du-bio2024_Agence-BIO.pdf)；BMLUK [Grüner Bericht 2026](https://www.bmluk.gv.at/dam/jcr:5964ffe4-10ab-4879-b872-e61c9cb8e306/gruener_bericht_2026.pdf)。

---

<a id="r495"></a>

## 495 · Eurostat `sdg_02_20`（2026 首估全 27 国）显示欧盟农业人均实际要素收入骤降 14.8%、德荷丹匈斯齐现三至五成深跌，这是真实崩盘还是统计估算冲击？

Gemini 报告，全量复算 Eurostat 2026 年 12 月 16 日发布的《2026 年农业经济账户首次估算》公报（`ddn-20261216-4`, `sdg_02_20`/`aact_eaa06`），并交叉 **DG AGRI《2026 秋季短期展望》与 12 月 14 日 EU-Mercosur 首份监测报告、法（INSEE `IP 2142`）、德（Destatis/BMEL）、荷（CBS）、匈（KSH）、斯（SURS）五国统计局 11–12 月公报及 2028–2034 MFF 方案** 发现：第一，**验真 `-14.8%` 官方首估并精准拆分“70% 实体冲击 + 30% 基数与首估放大”**：① 算术精确闭合——实际要素总收入 `-15.8%`（总产值 `-3.3%`、中间投入反涨 `+3.2%` 致 GVA `-11.4%`）除以劳动投入 `-1.2%` 精确得 `-14.78%`（`-14.8%`）；补正斯洛文尼亚官方未取整值 `-49.9%`、被导语遗漏的比利时（`-39.2%`）与奥地利（`-36.5%`），以及丹麦对斯洛文尼亚 `14.70 倍`（对罗马尼亚 `10.98 倍`）的真实配对；② **三重实体主因**：西北欧乳猪价格自 2025 高位跳水（德生猪跌 `~17%`、法原奶跌 `8.8%–9.4%`、斯原奶跌超 `20%`，CBS 12-17 确认荷兰农业总收入跌 `32.7%` 至 `73 亿欧` 创 1995 来最大跌幅）、2026 夏旱重创中欧（欧盟谷物减产 `9.6%` 至 `2.62 亿吨`，玉米 `-20%`、匈牙利量跌 `11%` + 价跌 `8.4%`、斯洛文尼亚饲草 `-38%`），以及 **2026-01-01 欧盟 CBAM 正式进入氮肥征费期**叠加上行气价推高农资成本（德 10 月涨 `+8.3%`、斯化肥涨超 `+20%`）；③ **一举证伪“南共市关税致跌”**：协定 2026-05-01 临时适用以来，DG AGRI 12-14 首份监测报告证实敏感农产品无破坏性进口激增（欧盟水果对南共市出口反增 `+30%`！）；④ 11 月封账的首估未纳 Q4 植物价反弹（德 10 月植物价 `+21.4%`）与年末抗旱急补，可能局部放大跌幅。第二，**揭示比要素收入惨烈得多的“高杠杆纯利穿仓”与十年退农幻觉**：① `sdg_02_20` 仅是要素收入（未扣雇工薪资、地租与银行利息），**匈牙利统计局 KSH 12 月 4 日首估披露：该国要素收入跌 `-48.7%` 的背后，农业净创业收入（纯利）竟同比暴跌 `-115.7%`、全行业整体陷入净亏损！**② **十一年零增长真相**：2015–2026 欧盟农业劳动生产率表面增长 `+24.2%`，拆开分子分母实则实际要素总收入微跌 `-0.2%`，全部增长竟来自 **`-19.7%` 农业劳动力退出（逾 300 万小农消失）**；③ 东西欧 `11–15 倍` 鸿沟源自罗马尼亚 `90.2%` 农场不足 5 公顷 vs 丹麦公司化大农场、荷兰合作社产业链（直补仅占收入 `5.5%` vs 爱沙尼亚 `89.5%`）及 CAP 约 `80%` 直补流向 `20%` 大农场。第三，精准绑定 **2028–2034 新 MFF 农业预算肉搏战**（欧委会拟把 CAP 塞入 `8,650 亿欧` 超级基金、专款从 `3,866 亿欧` 压至 `3,000 亿欧` 实际缩水近三成；11-21 理事会主席科斯塔 `1.582 万亿欧` 压减妥协触发 11-26 布鲁塞尔大抗议），并纠偏原线索 EAA 二估时间表（按 `Reg (EU) 2022/590` 已改为**次年 5 月中旬**而非 1 月！）、PPS 物价未校准与 `` 纳入逆势大涨 `+17.1%` 保加利亚提示。

### 证据与报道范围

2026 属 11 月截期首估（`e`），2027 年 5 月二估存修正空间，全欧 27 国净创业收入细项与 FADN 微观分层待补。未独立复算，待外部核验。

Eurostat [`ddn-20261216-4`](https://ec.europa.eu/eurostat/web/products-eurostat-news/w/ddn-20261216-4)（12-16）、[`sdg_02_20`](https://ec.europa.eu/eurostat/databrowser/view/sdg_02_20/default/table)、[`aact_eaa06`](https://ec.europa.eu/eurostat/databrowser/product/view/aact_eaa06) & [Farms Statistics](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Farms_and_farmland_in_the_European_Union_-_statistics)；DG AGRI [Short-Term Outlook Autumn 2026](https://agriculture.ec.europa.eu/data-and-analysis/markets/outlook/short-term_en) & [EU-Mercosur First Monitoring](https://agriculture.ec.europa.eu/media/news/eu-mercosur-commissions-first-monitoring-report-finds-no-disruptive-market-developments-sensitive-2026-12-14_en)（12-14）；INSEE [`Insee Première 2142`](https://www.insee.fr/en/statistiques/9211306)（12-16）；Destatis [`PD26_433`](https://www.destatis.de/DE/Presse/Pressemitteilungen/2026/12/PD26_433_61211.html)（12-11）；KSH [Hungary 2026 First Estimate](https://www.ksh.hu/en/first-releases/mgt/emgt26.html)（12-04）；SURS [Slovenia 2026](https://www.stat.si/StatWeb/es/News/Index/14664)（11-30）；EC [MFF 2028–2034](https://commission.europa.eu/strategy-and-policy/eu-budget/long-term-eu-budget/eu-budget-2028-2034_en) & EP [`PE 783.511`](https://www.europarl.europa.eu/RegData/etudes/STUD/2026/783511/CASP_STU(2026)783511_EN.pdf)；EUR-Lex [`Reg (EU) 2022/590`](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L:2022:114:FULL)。

---

<a id="r500"></a>

## 500 · Eurostat `env_wasfw`（2023 全 27 国 / 2024 初报）显示欧盟人均食物浪费五年锁死 129 kg、塞浦路斯与丹麦竟是西班牙逾 5 倍，欧盟 2030 法定减废硬目标能否兑现？

Gemini 报告，全量复算 Eurostat 2026 年 9 月 28–29 日更新的法定食物浪费库（`env_wasfw`, `ddn-20260929-1`），并交叉 **欧委会 9 月 29 日《2026 食物浪费呈报质量报告》、《修订版废弃物框架指令 (EU) 2025/1892》、西班牙《反食物浪费法 Ley 1/2025》、法国 `Garot/AGEC` 法及欧洲议会日期标签立法追踪库** 发现：第一，**五处精准纠偏一举击穿“5.5 倍国民浪费道德鸿沟”幻觉**：① 澄清 `53.5%` 系家庭占浪费总量比重（全供应链浪费约占欧盟食品供应量 `9%`，绝非“扔掉一半粮食”）；② **锁定西班牙 `(dp)` 定义硬伤**：原线索混用 2023（`26 kg`）与 2024（`24 kg`），而欧委会 2026-09-29 质量报告明确点名**西班牙家庭日记抽样排除了果皮、骨头等不可食用部分（仅此一项即削去家庭鲜重 `40%–50%`！）**；③ **丹麦加工端实为 `124 kg/人`（占总浪费 `47.5%`, 为欧均 `5.17 倍`）**而非 `104 kg`，反映食品出口强国把外销肉乳鱼加工废料全摊给本国 595 万人口；**塞浦路斯（`286 → 295 kg`）非家庭端占 `73.6%`**，系逾 `400 万` 国际游客厨余摊入百万常住人口（单看家庭端前三实为罗 `103`/葡 `101–105`/意 `98–103`）；④ 抓出重大方法学剧变反例——**立陶宛单年暴跌 `-52.8%`（`144 → 68 kg`，家庭 `-57.0%`）**与斯洛伐克 `-25.8%`，坐实各国抽样称重系数仍在剧烈变动！第二，**审计《指令 (EU) 2025/1892》精准法条与“绕开家庭端绝无可能达标”的残酷算术**：① 核定指令于 `2025-09-26` 刊宪、`10-16` 生效、转化大限 **`2027 年 6 月 17 日`**，确立 2030 年较 `2021–2023` 均值加工端 `-10%`、下游三端合并 `-30%`（并设第 `9a(5)` 条 2021 前早行动基准豁免与第 `9a(6)` 条 **`2027-10-17` 旅游修正系数**防小国吃亏）；② **残酷算术**：2024 欧盟加工端不降反升 **`+8.7%`（`23 → 25 kg`，实需砍 `17.2%`）**，下游合计 `94 kg`——**即便零售（`10 kg`）与餐饮（`15 kg`）全部腰斩 `50%`，家庭端（`69 kg`）仍须硬砍 `-23.4%` 才能达标！**③ **抓商超易、进厨房难**：法国 `Garot/AGEC` 与西班牙 **`Ley 1/2025`（2026-04 强制执行、最高罚 `50 万欧`）**重锤全砸 B 端，而唯一能撬动冰箱 `~10%` 浪费的欧盟**“最佳赏味期（Best before）”日期标签改革（`Reg 1169/2011`）截至 2026 年底仍完全搁置在“已宣布未提交”**！第三，解释食品通胀涨三成为何家庭厨余纹丝不动停在 `69 kg`：奥地利精测 `69 kg` 中 **`46.4%`（`32 kg`）为刚性骨皮不可食用底座**（可食 `37 kg ≈ 400 欧/人·年`），通胀致居民减少下馆子在家做饭反而把餐馆骨皮转移进了家庭垃圾桶；欧洲最大临期平台 **Too Good To Go 全年全球挽救 `1.57 亿份` 折重不足欧盟 `5,790 万吨` 的 `0.27%`**！同步排清 2024 欧盟 `129 kg` 系缺失德/罗/保（占欧盟近四分之一人口）的插补值 `(i)` 及澄清 `env_wasfw` 无 EA 聚合行。

### 证据与报道范围

2024 欧盟值缺德罗保三国属插补 `(i)` 待 2027-09 修订，漏计下水道液态倾倒，缺全欧统一可食/不可食拆分表。未独立复算，待外部核验。

Eurostat [`ddn-20260929-1`](https://ec.europa.eu/eurostat/web/products-eurostat-news/w/ddn-20260929-1)（09-29）、[`env_wasfw`](https://ec.europa.eu/eurostat/databrowser/view/env_wasfw/default/table?lang=en) & [Statistics Explained PDF](https://ec.europa.eu/eurostat/statistics-explained/SEPDF/cache/110448.pdf)；EC DG SANTE [Food Waste 2026 Data Collection](https://food.ec.europa.eu/document/download/1cde583b-38fb-4975-95e9-2d4a73ef0d8b_en)（09-29）；EUR-Lex [`Directive (EU) 2025/1892`](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=OJ:L_202501892) & [Waste Law Summary](https://eur-lex.europa.eu/EN/legal-content/summary/eu-waste-management-law.html)；BOE Spain [`Ley 1/2025` `BOE-A-2025-6597`](https://www.boe.es/buscar/act.php?id=BOE-A-2025-6597)；EP Legislative Train [Date Marking Revision](https://www.europarl.europa.eu/legislative-train/theme-a-european-green-deal/file-revision-of-eu-rules-on-date-marking-(-use-by-and-best-before-dates)。

---

<a id="r510"></a>

## 510 · Eurostat/EEA `sdg_02_60`（2024 全 27 国）显示欧盟农业氨排放僵在 3.05 百万吨、荷兰高达欧均近三倍，欧洲为何始终推不动这堵“农业氮墙”？

Gemini 报告，全量复算 Eurostat 2026 年 12 月 11 日更新版 `sdg_02_60`（2024 全 27 国，农业占全欧总氨排逾 `94%`），并交叉 **EEA 2026 年 7 月 NEC 履约公报、欧委会 12 月 7 日《第五次清洁空气展望 COM(2026) 649》、工业排放实施决定 `(EU) 2026/2260`（10-08）、荷兰 RVO 2026-04 淘汰缺陷牛舍公告、荷兰众议院 12 月新氮法投票及丹麦气候委员会 11-26 审计** 发现：第一，**四处精准校准并一举识破“九年缓降 `-13.4%`”背后的周期假象**：① 统一对齐 NEC 法定 2005 基期（2005–2024 `NH3 -18%` 对比 `SO2 -86%`、`NOx -54%`），纠偏丹麦 `22.1` 仅排第 11、单位强度反升实达 `6` 国（非 3 国）；② **震撼时间切分**：2015–2024 九年全欧减少 `0.47 Mt` 中，**高达 `42.6%`（`0.20 Mt`）竟集中发生在 2022 年单年（俄乌气价与氮肥暴涨导致农民被动少施肥！）**，气价回落后 **2022–2024 两年总减幅骤缩至不足 `-0.7%`（实质停摆！）**。第二，**NEC 指令违约头号黑榜与法/西/德三巨头分化**：① EEA 2026-07 证实 2024 年有 `4` 国（匈、拉、葡、瑞）违约 2020–2029 `NH3` 上限（五大污染物违约最多！）；更严峻的是 **欧委会 12-07《第五次清洁空气展望》GAINS 基准模型预警：多达 `19/27` 个成员国将违约 2030 `NH3` 法定上限**（即便穷尽全部技术潜力仍有 `13` 国不达标，2030 年 `69%` 欧盟生态系统与 `60%` Natura 2000 仍陷富营养化超载！）；② 对比“氨排三巨头”（占全欧 `45.6%`）：德国（`417 kt`, `-29.0%`）靠法院罚单倒逼强制脲酶抑制剂与生猪萎缩，法国（`542 kt` 第 1）因最大牛群+高尿素无强制令停滞，西班牙（`431 kt` 跃居第 2）猪群破 `3,400 万` 靠 `Ecogan` 数字模型回溯重算才账面达标！第三，**直击荷兰宪政僵局、布鲁塞尔牛群豁免与“假低排放牛舍”丑闻**：① **荷兰（`53.6 kg/ha`）非但未解套反而陷入更深僵局**：右翼内阁砍农村基金（`250 亿 → 50 亿欧`）后遭司法双杀——`2024-12-18` 最高行政法院溯及 2020 废除内部抵消，`2025-01-22` 海牙法院判绿色和平胜诉勒令 **2030 年前 `50%` 保护区达标**（违者罚 `1,000 万欧`）；牧场买断 `1,576` 申请至 2026 底仅 **`360` 家物理清拆销证**，欧盟粪肥豁免于 2026 终结；新任 Jetten 少数派内阁虽于 **2026-12 众议院 `98–52` 惊险通过新氮法**（转向 2035 源头减排 `42%–46%`），但参议院仍差 `16` 席且直撞法院 2030 判决；比利时弗拉芒更在 `2026-11-05` 将安特卫普 `INEOS Project One` 石化氮案提请欧盟法院裁决；② **布鲁塞尔屈服**：`IED 2.0 (EU) 2024/1785` 彻底豁免全部牛群，`Implementing Decision (EU) 2026/2260`（10-08）把猪禽限值推迟至 **`2030–2032` 年**，第 `73(3)` 条牛群评估明年底（12-31）届满仍零立法提案！反例丹麦《绿色三方协议》虽首创畜牧碳税，但**丹麦气候委员会 2026-11-26 审计预警其 2030 仍有 `1.4 Mt CO2e` 缺口**；③ **纸面减排系数暴雷**：荷兰 CBS/WLR 证实逾两成认证“低排放牛舍地板”实际不减氨，政府已于 **2026 年 4 月 3 日刊宪强制分批废止四类缺陷地板系数**（`2027-01`/`2030-01` 退市）！同步排清无地畜牧进口饲料 UAA 分母畸变、6% 非农氨逃逸、`RENURE` 2026 新规“污染转移（`NH3 → N2O/NO3-`）”及 `` 面积加权提示。

### 证据与报道范围

清单滞后两年且模型绝对值存 ±30% 误差，IED 牛群评估 12-31 文本与荷兰新氮法参院闯关存跨年变数。未独立复算，待外部核验。

Eurostat [`sdg_02_60`](https://ec.europa.eu/eurostat/databrowser/bookmark/518edbf5-c253-402e-81b9-718c1a26502a?lang=en&createdAt=2026-03-19T09:33:42Z)（12-11）；EEA [NEC 2026 Reporting Status](https://www.eea.europa.eu/en/analysis/publications/air-pollution-in-europe-2026-reporting-status-under-the-nec-directive)（07-01）& [Zero Pollution 2026](https://www.eea.europa.eu/en/analysis/publications/zero-pollution-monitoring-and-outlook-2026/zero-pollution-monitoring_report_th-01-26-055-en-n.pdf/@@download/file)（12-11）；EC [Fifth Clean Air Outlook `COM(2026) 649`](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=COM:2026:649:FIN)（12-07）；EUR-Lex [`Directive (EU) 2024/1785` IED 2.0](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202401785) & [`Implementing Decision (EU) 2026/2260`](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=OJ:L_202602260)（10-16）；RVO Netherlands [Phasing Out Defective Barn Floors](https://www.rvo.nl/onderwerpen/innovatieve-stalsystemen/uitfaseren-emissiearme-stalsystemen)（04-14）& Raad van State [`ECLI:NL:RVS:2024:3569`](https://uitspraken.rechtspraak.nl/details?id=ECLI:NL:RVS:2024:3569)；Thünen-Institut [NH3 Germany](https://www.thuenen.de/en/thuenen-topics/climate-and-air/emission-inventories-accounting-for-climate-protection/emissions-of-ammonia-from-agriculture)；Klimarådet [Denmark Green Tripartite Audit](https://klimaraadet.dk/en/analysis/climate-target-green-tripartite-agreement)（11-26）。

---

<a id="r534"></a>

## 534 · Eurostat `sdg_02_30`（2025 全 27 国）显示欧盟公共农业研发预算停滞在 38.4 亿欧、荷兰与波兰相差 140 倍且保加利亚飙至第三，这一悬殊差距是真实科研断层还是统计口径伪影？

Gemini 报告，全量复算 Eurostat 2026-09-25 更新的 `sdg_02_30` / `gba_nabsfin07`，并交叉 **Eurostat 波兰/保加利亚 SIMS 国家元数据（`gba_simsgb_pl` / `gba_simsgb_bg`）、保加利亚 NSI 2026-06-30 公报与财政部 2026-09 决算报告、瑞典 SCB 2026-12-09 终值公报、欧洲议会 2026-06-17 NGT 立法档案及欧委会《农业与食品愿景》** 发现：第一，**诚实降级并彻底排雷“140 倍差距”与“保加利亚奇迹”两大口径伪影**：① 纠偏原线索十年总预算名义增幅应为 **`+47.48%`**（`+44.07%` 实为人均增幅），且剔除十年 `25%–30%` 累计通胀后欧盟公共农研购买力实际停滞甚至微缩（2022–2025 尤为明显）；② **波兰 `0.2 €/人` 谷底官方实锤证伪**：表 1 显示波兰 2020→2021 单年暴跌 `-97%`（`3.8 → 0.1 €/人`），Eurostat 官方元数据 `gba_simsgb_pl` 明确证实系波兰高教改革后主要拨款机构变更分类，将农大与院所法定经费大规模转入 **`NABS12/13`（高校综合拨款 GUF）**；法（INRAE 年预算超 `€10 亿` 但多由科教部主管）/意同样受 `NABS12/13` 分流压低；③ **保加利亚飙升至全欧第 3（`18.1 €/人`, `116.5 M€`）系初值科目跳变**：保 NSI 2026-06-30 公报证其全行业 GBARD 为 `€303.66M`（其中 `54.6%` 属 GUF），保财政部 2026-09 决算证其农业科学院常规预算仅约 **`€45.3M`**，若再叠加 `€116.5M` NABS08 已占全国研发 `93%`，大概率系一次性欧盟配套/复苏基建专项划入初版预算。第二，**锚定真新闻：€550 亿 CAP 补贴 vs 停滞公共农研，叠加 `2026-06-17` 欧盟基因编辑（NGT）历史性破局**：① 荷兰（`28.1 €`, 瓦赫宁根 `WUR`/Foodvalley）与丹麦（`20.4 €`, 奥胡斯大学/SEGES）凭借“政府定向拨款 + 枢纽院所 + 种业/酶制剂巨头”公私协同（PPP）实现高显性投入与高转化；② 欧盟共同农业政策（CAP）年均支出约 `€550 亿`，成员国公共农研 `€38.4 亿` 叠加上层 `Horizon Europe` 集群 6（2021–2027 共 `€89.52 亿`、年均 `~€12.8 亿`）仍凸显重输血轻造血惯性；③ **核实 2026 上半年重大立法破局**：继理事会 `2026-04-21` 通过一读立场后，**欧洲议会于 `2026-06-17` 正式批准《新基因组技术（NGT）植物条例》**，终结自 2001 年起长达 25 年的制度捆绑——等同常规育种的 `NGT-1`（`<=20` 处修饰）豁免 GMO 环评与终端食品标签，但**强制排除耐除草剂与自产杀虫性状、保留种子标签与有机农业全禁、并设专利透明披露与农民留种权**，短期田间商业化自由度仍明显落后于美/巴/中。第三，**排清 GBARD 五大统计暗礁**：GBARD 测度预算意愿而非实际执行与私人企业研发（不含拜耳/巴斯夫/先正达及种业巨头 `BERD`；瑞典 SCB `2026-12-09` 终值较初值下调农业 GBARD `-16.03%`）、`NABS08` vs `GUF` 不可直比、剔除欧委会超国家资金、现价通胀幻觉及 `` 纳入保加利亚异常高值提示。

### 证据与报道范围

各国高校综合拨款中农学占比缺统一拆解，保加利亚异常增量明细待查，2025 初值存修订敞口且不含私人企业研发。未独立复算，待外部核验。

Eurostat [`gba_nabsfin07`](https://ec.europa.eu/eurostat/databrowser/view/gba_nabsfin07/default/table?lang=en)（09-25）、[Poland Metadata `gba_simsgb_pl`](https://ec.europa.eu/eurostat/cache/metadata/EN/gba_simsgb_pl.htm)、[Bulgaria Metadata `gba_simsgb_bg`](https://ec.europa.eu/eurostat/cache/metadata/EN/gba_simsgb_bg.htm) & [GBARD ESMS](https://ec.europa.eu/eurostat/cache/metadata/en/gba_esms.htm)；NSI Bulgaria [GBARD 2025](https://www.nsi.bg/en/announcement/government-budget-allocations-for-r-d-gbard-2025-9068)（06-30）& Ministry of Finance [Budget 2025 Execution](https://www.minfin.bg/upload/65172/Doklad+-+izpulnenie+-+budget+2025.pdf)（09 月）；European Parliament [NGT Plants Regulation Legislative Train](https://www.europarl.europa.eu/legislative-train/theme-sustaining-our-quality-of-life-food-security-water-and-nature/file-plants-produced-by-certain-new-genomic-techniques)（06-17 通过，12-13 更新）；EC DG AGRI [Vision for Agriculture and Food](https://agriculture.ec.europa.eu/vision-overview/vision-agriculture-and-food_en)；SCB Sweden [GBARD 2025 Final](https://www.scb.se/en/finding-statistics/statistics-by-subject-area/research-and-the-digital-society/research-and-development/government-budget-allocations-for-rd/pong/statistical-news/government-budget-allocations-for-rd-2025---final-data/)（12-09）。

---

<a id="r585"></a>

## 585 · Eurostat `ef_m_farmang`（2023 覆盖 20 国 + 2020 全 27 国）显示 20 国 65 岁以上农场主升至 36.2%、40 岁以下降至 10.0%，百亿欧 CAP 青年补贴为何拦不住农业断代？

Gemini 报告，全量复算 Eurostat 2026-12-17 更新的 `ef_m_farmang` 并交叉 **欧洲议会 `PE 776.007`（2026）与 `EPRS 789311`（05-28）、欧委会《农业代际更新战略 COM(2025) 872》（2025-10-23）与 `DG AGRI 分析简报第 11 期`、欧洲审计院 `SR 10/2017`、Eurostat 农地价格库 `apri_lprc`（2026-01-28）与德国 `Destatis`** 发现：第一，**一举扫清“青年农场主跌破一成”三大统计陷阱**：① **揪出 `TOTAL` vs `ABVTH` 双轨调查框（`Reg 2018/1091`）**：Eurostat 默认门槛以上主框 `ABVTH` 已完整覆盖 **2023 年全部 27 国（`613.8 万` 户）**，全盟 `<40` 岁占比实仍约 **`11%`（`~96 万` 户）**，并非跌破一成；② **揭穿“罗马尼亚单一权重幻觉”**：在 20 国 `TOTAL` 样本中，罗马尼亚一国（`285.9 万` 户、户均仅 `4.4 ha`）独占 `61.16%` 户数与 `70.38%` 老年农场主，剔除罗马尼亚后其余 19 国 `65+` 骤降至 `27.6%`、`<40` 升至 `13.6%`；③ **纠偏波兰误判**：缺报 `TOTAL` 的波兰（`130 万` 户）实为全欧第三年轻农业国（`65+` 仅 `13.7%`、`<40` 高达 `21.0%` = `27.3 万` 青年！）。第二，**证实“户数老龄化 vs 耕地集中”反转，并锁定爱/葡/匈真锁死反例**：20 国中 `<40` 岁青年虽仅占 `10.0%` 户数，**却控制 `18.5%` 耕地（户均 `36.82 ha` = 老年 `8.55 ha` 的 `4.31 倍`），总控地面积已反超人数多 3.6 倍的 `65+` 群体（`15.5%`）**，且仅占 `5%` 的非家庭/法人农场贡献全盟 `40.5%` 标准产值；真正面临商业农地代际锁死的是**爱尔兰（`65+` 锁死 `35.5%` 农地、老年户均 `34.6 ha`！）**、葡萄牙（`34.0%`）与匈牙利（`29.0%`）。第三，**解剖天价农地高墙、CAP“按亩养老”逆向激励与女性权属腰斩**：① `apri_lprc`（`01-28`）证欧盟耕地价 2024 再涨 `+6.1%`，**荷兰高达 `€91,154/ha`（买座平均 35.7 ha 农场光地价超 `€325 万`！）**、德国巴伐利亚/北威州 `€8.7–9.15 万/ha`（农租回报仅 `0.9%–1.6%` 远输光伏租地 `€3–5k/ha`）；② CAP 每年 `€380 亿` 第一支柱直补无年龄上限且不挂钩交班，沦为南欧/东欧老农补充养老金（反观法定交班换全额退休金的奥地利 `65+` 仅 `6.8%`、法国 `11.4%`）；欧委会 `2025-10` 提出的 `COM(2025) 872`（拟将 2028 后青年预算由 `3%` 翻倍至 `6%`）属**非立法战略**，难触成员国土地/继承/养老金硬骨头；③ 女性虽管理 `28.4%` `ABVTH` 农场却仅控 `17.2%` 农地与 `14.9%` 产值（波罗的海高女性比系男性早亡丧偶微地，奥地利 `35.7%` 源自 `BSVG` 配偶领养老金变更登记）；同步量化 `` 保加利亚并入仅微扰 `-0.14 pp`。

### 证据与报道范围

受年末 Eurostat 维护影响 2023 分年龄 SO_EUR 与 NAP 精确残差待补核，正式图表宜切换 ABVTH 全 27 国口径。未独立复算，待外部核验。

Eurostat [`ef_m_farmang`](https://ec.europa.eu/eurostat/databrowser/view/ef_m_farmang/default/table?lang=en)（12-17）& [`ddn-20260128-2` Land Prices](https://ec.europa.eu/eurostat/web/products-eurostat-news/w/ddn-20260128-2)；EC [`COM(2025) 872` Generational Renewal](https://data.consilium.europa.eu/doc/document/ST-14410-2025-INIT/en/pdf)（2025-10-23）& `DG AGRI Analytical Brief 11`（2025-11-12）；EP [`PE 776.007`](https://www.europarl.europa.eu/RegData/etudes/STUD/2026/776007/CASP_STU(2026)776007_EN.pdf)（2026）& [`EPRS 789311` Women in Agriculture](https://research.europarl.europa.eu/EPRS_BRI(2026)789311)（05-28）；ECA `SR 10/2017`；EUR-Lex `Reg (EU) 2018/1091`；Destatis。
