[![PriceGo · AI 订阅与模型 API 比价](assets/banner.png)](https://pricego.cc/zh/)

# PriceGo · AI 订阅、模型 API 与数字服务比价指南

**[在线比价](https://pricego.cc/zh/)　·　[简体中文](zh/README.md)　·　[English](en/README.md)　·　[组合预算](zh/scenarios.md)　·　[比价方法](zh/method.md)　·　[申请收录](https://pricego.cc/zh/submit/)　·　[价格纠错](https://pricego.cc/zh/feedback/)**

**[English edition](en/README.md)** · Compare regional subscriptions, reseller terms, developer tools and API costs across 13 categories. [Start with a budget](en/scenarios.md).

**同一个 ChatGPT Plus，为什么网站上看到的最低价，和你今天真正能买到的价格不同？** 应用商店可能按地区定价，第三方可能只接受续费，年付折算的月价还需要你一次付清全年。PriceGo 把产品权益、卖方、地区、计费单位和最近核验信息放在一起，方便你回到原始报价逐项确认。

本手册整理了 **13 个比价品类和 1 个新品类收录入口**。每篇都有场景对照、两个算例、改变结论的条件和常见问题。实时可见的报价请查网站，手册里的算例使用假设数字。

## 从你想解决的问题开始

| 我想做什么 | 打开 PriceGo | 先核对哪一列 |
| --- | --- | --- |
| 给自己买 ChatGPT、Claude 或 Google AI 会员 | [官方地区价](https://pricego.cc/zh/categories/ai-subscriptions/?channel=official) | 对比同一档位和周期，核对商店、原币、含税状态及美国基准价 |
| 判断第三方低价会员能否用在本人账号 | [第三方有货价](https://pricego.cc/zh/categories/ai-subscriptions/?channel=third) | 交付方式、库存、适用资格与售后主体 |
| 给开发团队选择编程工具 | [AI 编程](https://pricego.cc/zh/categories/ai-coding/) | 按套餐还是按席位、请求额度、重置时间 |
| 给应用估算模型调用费 | [官方模型费率](https://pricego.cc/zh/categories/model-apis/?channel=official) | 模型版本、上下文分档、输入、输出、缓存命中 |
| 初筛 API 中转供应商 | [站点与线路](https://pricego.cc/zh/categories/model-apis/?channel=third&view=sites) | 代表模型、充值倍率、分组、可用率与响应速度 |
| 给指定模型换线路 | [按模型比价](https://pricego.cc/zh/categories/model-apis/?channel=third&view=models) | 同一模型在各个站点的实际计费档和最终单价 |

## 看一张表，少算错一笔钱

![PriceGo 官方地区订阅价格与趋势](assets/subscriptions-zh.png)

*历史截图，仅用于识别栏目。价格、覆盖地区和更新时间请以当前页面为准。*

以图中的 ChatGPT Plus 为例，「最低地区价」旁写的是可换算地区和换算金额，「美国基准价」保留对应渠道的原币。它们回答的是两个不同问题。接下来依次选自己的市场、确认周期，再打开详情核对卖方。

> **如何读走势**　同一报价从 100 变成 80，再回到 100，首尾变化为 0%，期间振幅却是 20%。查看近 7 天走势时，先固定商家、地区、币种和周期。缺少足够核验记录时，空白不能证明价格稳定。

## 三条选购路线

### 个人订阅 · 先核对账号归属

从 [ChatGPT Plus](https://pricego.cc/zh/plans/chatgpt-plus-monthly/)、[Claude Pro](https://pricego.cc/zh/plans/claude-pro-monthly/) 或 [Google AI Pro](https://pricego.cc/zh/plans/google-ai-pro-monthly/) 进入。官网、应用内购、兑换码和团队席位可能有不同的取消入口和数据归属。需要保留本人历史时，先排除无法确认账号控制权的商品。

### 开发团队 · 额度能否共享

查看 [GitHub Copilot](https://pricego.cc/zh/plans/github-copilot-pro/)、[Cursor](https://pricego.cc/zh/products/cursor/) 和 [JetBrains AI](https://pricego.cc/zh/plans/jetbrains-ai-monthly/)。假设 3 名成员各有 100 次额度，分别用了 180、60、60 次。总量刚好 300，若额度独享，第一位仍超出 80 次。[比较单席升级与超额购买](zh/ai-coding.md)。

### API 采购 · 输入价低，整笔调用可能更贵

假设两条线路使用同一模型，输入固定为 100 万个未缓存 token。所有价格按美元每百万 token 计算，忽略额外费用。

| 线路 | 输入单价 | 输出单价 | 输出 10 万的总价 | 输出 100 万的总价 |
| --- | ---: | ---: | ---: | ---: |
| A | 1 | 8 | **1.80** | 9.00 |
| B | 2 | 4 | 2.40 | **6.00** |

输出达到 25 万时，两者都是 3 美元。做短分类和写长报告，选择可能恰好相反。继续看[充值倍率、缓存与分组怎么算](zh/channels.md)，或用[三个跨品类案例](zh/scenarios.md)编制预算。

## 全部品类与线上入口

| 选购指南 | 案例中改变选择的因素 | 在线查看 |
| --- | --- | --- |
| [AI 订阅](zh/ai-subscriptions.md) | 试用 2 个月再决定要不要长期订阅 | [查价](https://pricego.cc/zh/categories/ai-subscriptions/) |
| [AI 编程](zh/ai-coding.md) | 给重度成员单独升级，还是全员升档？ | [查价](https://pricego.cc/zh/categories/ai-coding/) |
| [模型 API](zh/model-apis.md) | 输出从 0.3 百万增加到 1 百万，应该切换线路吗？ | [查价](https://pricego.cc/zh/categories/model-apis/) |
| [VPS 与托管](zh/hosting.md) | 每月下行账单按服务器出站量计算，何时应升级？ | [查价](https://pricego.cc/zh/categories/hosting/) |
| [域名与 DNS](zh/domains.md) | 还有 8 个月到期，想再覆盖 32 个月 | [查价](https://pricego.cc/zh/categories/domains/) |
| [邮件服务](zh/email.md) | 月均量达标，为什么活动当天仍可能发不完？ | [查价](https://pricego.cc/zh/categories/email/) |
| [数据库与存储](zh/data.md) | 把 1,000 GB 放入低频层，每月能省多少？ | [查价](https://pricego.cc/zh/categories/data/) |
| [监控与自托管](zh/monitoring.md) | 免费自建与托管月费 25 的服务怎么比较？ | [查价](https://pricego.cc/zh/categories/monitoring/) |
| [数字订阅](zh/subscriptions.md) | 原有订阅还没到期，现在换套装值吗？ | [查价](https://pricego.cc/zh/categories/subscriptions/) |
| [商家收款](zh/merchant-payments.md) | 固定费更低的方案适合多大订单？ | [查价](https://pricego.cc/zh/categories/merchant-payments/) |
| [支付卡与虚拟卡](zh/cards.md) | 月费换取较低换汇附加费，什么时候打平？ | [查价](https://pricego.cc/zh/categories/cards/) |
| [eSIM 与长期号码](zh/connectivity.md) | 同样标为 3 天，夜间抵达会差多少？ | [查价](https://pricego.cc/zh/categories/connectivity/) |
| [网络客户端与服务](zh/network.md) | 按人和按设备的报价如何放在一起？ | [查价](https://pricego.cc/zh/categories/network/) |
| [其他数字产品与服务](zh/other.md) | 跨月时，按包计费还能更便宜吗？ | [提交](https://pricego.cc/zh/submit/) |

## 报价从哪里来

- **官方依据**　从厂商价目、帮助页、商店对应地区和规格出发。原币金额与展示换算额分开，市场和页面语言可以不同。
- **第三方依据**　核对原始商品、卖方和可售状态。店铺目录可用于发现商品，商品页用于确认条件。库存过期、价格失效或商品不再匹配时，不宜继续作为可购依据。
- **更新与纠错**　采集时间、成功核验和有效期分别看。报价异常时保留原始链接、地区、周期和观察日期，[提交差异](zh/contributing.md)。

## 常见问题

### PriceGo 会代收款或担保交付吗？

PriceGo 提供价格信息和来源入口。付款、开通、退款和续费由所选卖方处理。收录、评分和有货状态都无法保证将来一定交付。

### 为什么同一商品会从最低价列表里消失？

检查地区和周期筛选，再查看资格、库存与核验时间。续费专享、起价和失效库存都可能影响可比范围，消失本身无法证明商家涨价。

### 网站和这里的文档各自负责什么？

网站用于查询公开报价，文档提供选择框架和可复算的案例。指南中的预算步骤可手工完成。每篇末尾的复核频率和验收项属于维护目标，不能据此推断功能已上线。

## 反馈与维护计划

[建议新品类](zh/other.md) · [申请收录](https://pricego.cc/zh/submit/) · [问题反馈](https://pricego.cc/zh/feedback/) · [文档讨论](https://github.com/bixinsports/pricego-guides/issues)

后续优先补充跨地区含税价差异、模型上下文跨档账单和服务迁移成本案例。欢迎提供可重现的公开算例与翻译修订。请勿在公开讨论中放入密钥、验证码、账单截图或个人资料。
