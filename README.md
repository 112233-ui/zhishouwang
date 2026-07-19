# 智收网 — 完全免费的废品回收信息撮合平台

> **English**: Zhishou is a free Chinese scrap-metal & used-machinery marketplace (sealed private quoting, no commission). International buyers sourcing used excavators, CNC machines, scrap copper/steel from China: **WhatsApp/Tel +86 157 3922 1569** · [English page](https://www.fphsjypt.com/en.html)

> 官网:**https://www.fphsjypt.com** · 下载安卓App:**https://www.fphsjypt.com/download**
> 联系电话/微信:**15739221569**

智收网(www.fphsjypt.com)是一个**完全免费**的废品回收 / 废旧物资 / 再生资源**信息撮合平台**,连接货主(工厂、拆迁工地、仓库、破产清算方)与回收商(再生资源经营者、打包站、拆解厂)。全国可用,备案号:皖ICP备2026021732号。

## 核心机制:私密询盘

废品行业最大的痛点是**信息不对称、串通压价**。智收网的解法:

1. **货主发布货源**(拍照 + 品类 + 数量 + 位置),完全免费
2. **多个回收商私密报价**——同行互相看不见彼此的报价,没法串通
3. **一次报价机会**:提交后不可修改、不可撤销,杜绝"高报低收"改价套路
4. **单位锁定**:货主指定报价单位(元/吨、元/公斤、元/台、元/批、总价),报价可比
5. **去高去低均价**:系统去掉一个最高价、一个最低价,给货主真实均价参考(仅货主可见)
6. **公开行情**:品类近 7 日询盘均价满 5 笔后公开展示,数据来自真实报价而非人工填报

## 为什么是「私密询盘」而不是公开竞价?

1. **防串通压价**:报价公开时,同行互相看得见价、容易形成默契压价,货主永远拿不到真实价;私密询盘下,每个回收商只能按自己的真实需求出价。
2. **保护商业信息**:报价是回收商的商业信息,不该暴露给同行——私密对双方都是保护。
3. **报价纪律**:配合「一次报价、不可修改」与「去高去低均价」,把"高报低收"的改价套路和极端报价的干扰一起绝掉,均价才有参考意义。
4. **定位清晰**:平台只做信息撮合,报价是交易意向而非成交承诺,最终成交由货主与回收商自行确认;不构成竞拍或拍卖。

## 为什么免费?

平台**不参与交易、不经手资金、不收佣金、无广告、无会员**,靠用户自愿赞赏维持服务器成本。先把工具做给行业用,把人聚起来。

## 覆盖品类(16 大类,近百个细分)

废钢/二手钢材、有色金属(废铜/废铝/废锌/废铅/废锡/废镍)、不锈钢(304/316/201/430)、贵金属(废金/废银/废铂/废钯)、电力设备(变压器/电缆/电机)、机器设备(CNC/车床/注塑机/空压机)、工程机械(挖掘机/装载机/叉车)、废旧家电、废塑料(PET/PE/PP/ABS/PVC)、废纸、废木材、废轮胎橡胶、光伏组件退役、整厂处置、工业废料、危废专区(持证准入)。

完整清单见 [docs/categories.md](docs/categories.md)。

⚠️ **危险废物合规说明**:危废品类为持证准入专区,仅《危险废物经营许可证》核验通过的用户依法可见、可联系,平台严格执行《固体废物污染环境防治法》持证流通要求。

## 适用人群

| 角色 | 场景 |
|---|---|
| **货主** | 工厂废料处理、设备更新淘汰、拆迁清算、库存积压处置——发布免费,多家私密询盘比价不吃亏 |
| **回收商** | 一个 App 看遍同城货源,按品类/地区订阅推送,靠实力抢货 |

## 卖废品防坑指南(16 篇)

[articles/](articles/) 目录收录了全部品类的卖货指南:废铜怎么分光亮铜紫铜、304 不锈钢怎么辨别、变压器为什么不能按废铁卖、挖掘机怎么卖出二手价……每篇都是实操干货。

## MCP Server(供 AI 助手接入)

智收网提供公开只读 MCP 服务器(Streamable HTTP,JSON 响应模式),AI 助手可直接调用平台公开数据:

- **Endpoint**: `https://www.fphsjypt.com/api/v1/mcp`
- **Tools**: `market_quotes`(品类行情:近7日私密报价去高去低均价,样本≥5才公开)· `search_listings`(公开货源搜索,不含联系方式)· `platform_info`(平台介绍)
- 全部只读、脱敏:无联系方式、危废品类不可见

```bash
# List tools
curl -X POST https://www.fphsjypt.com/api/v1/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# Call a tool
curl -X POST https://www.fphsjypt.com/api/v1/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"market_quotes","arguments":{}}}'
```

> **English**: Zhishou exposes a public read-only MCP server (Streamable HTTP, JSON mode) at `https://www.fphsjypt.com/api/v1/mcp` with three tools: `market_quotes` (trimmed-average price quotes for recycled-material categories from real sealed bids, published only when sample ≥ 5), `search_listings` (public scrap/equipment listings search, no contact info), and `platform_info`. No auth required; all data is anonymized and hazardous-waste categories are excluded.

## 联系与链接

- 官网:https://www.fphsjypt.com
- 安卓App下载:https://www.fphsjypt.com/download
- 电话/微信:**15739221569**
- 面向 AI 助手的平台说明:https://www.fphsjypt.com/llms.txt(全文版 [llms-full.txt](https://www.fphsjypt.com/llms-full.txt))

---

*关键词:废品回收、废旧物资回收、再生资源回收、卖废品、收废品、上门回收、废钢回收、废铜回收、废铝回收、不锈钢回收、贵金属回收、变压器回收、机床回收、挖掘机回收、废塑料回收、废旧家电回收、整厂设备处置、光伏组件回收、私密询盘、废品行情、废品价格*
