# fmcg-price-watch

面向中国市场快消品（饮料、乳品、个护、家清、纸品、零食等）的网上比价与价格观测 skill。

默认关注天猫/淘宝、京东、拼多多，以及用户指定的超市或品牌站。比价时按同规格核对，并分开记录挂牌价、券后价、会员价、满减条件和单位价。

## 这个 skill 做什么

- 一次性跨平台比价
- 维护观察清单，记录价格变化
- 按品类做小范围价格扫描

它优先使用公开商品目录和商品页，不会绕过登录、验证码或站点访问限制。部分国内电商页面可能会拦截自动读取，这时应把来源标记为无法获取，而不是编造价格。

## 如何使用

1. 把本仓库中的 `SKILL.md` 作为 Cursor / Grok Bot skill 使用（本账号里已安装同名 skill `fmcg-price-watch`）。
2. 需要盯某个商品时，提供商品名、规格或商品链接；需要持续观测时，再设定时提醒。
3. 配套 bot「价观」可直接处理这类请求。

## 相关开源项目（可选，不是本 skill 的依赖）

- [changedetection.io](https://github.com/dgtlmoon/changedetection.io)：自建网页变更监测，适合盯已有商品链接
- [Kumagt/price-monitor](https://github.com/Kumagt/price-monitor)：面向国内平台的 agent skill，使用前需自行配置密钥
- [OfficialSpicrawl/price-tracker](https://github.com/OfficialSpicrawl/price-tracker)：通用页面价格跟踪，更适合有结构化数据的海外商品页

## 注意事项

抓取或频繁访问电商网站可能不符合其使用条款。请以公开可读取的页面和你自己授权的数据源为主，避免高频爬取。
