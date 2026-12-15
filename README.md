# MarketVIX A 股研究 · Agent Skill 与 API

通过 [MarketVIX Skill](skills/marketvix-a-share/SKILL.md)、Remote MCP 或 REST API 查询 A 股日频收盘数据和历史财报估值。

**免费查询**可查各模块最新发布的交易日、按简称或代码查股票，以及查看收盘指数和涨跌家数。

| 深度工具 | 一次调用能查到什么 |
| --- | --- |
| 个股财报估值 `get_stock_valuation` | 按行业和盈利阶段选用同业 PB/ROE、周期 PE、现金流折现（DCF）等模型，返回估值区间与中枢、各模型权重和取舍理由、可比同业及财报风险提示。 |
| 市场快照 `get_market_snapshot` | 三大指数的期权隐含波动率与实际波动率、期限结构、认沽／认购比（PCR），以及股指期货基差、席位和两融变化。 |
| 收盘复盘 `get_close_review` | 主要指数表现、市场涨跌家数与广度历史分位、涨跌停和连板梯队、11 个行业的轮动与成交集中度。 |
| 国债与宽基估值 `get_macro_rates_valuation` | 3 个月至 30 年的国债收益率曲线、期限利差、近 20 日股债表现，以及四个宽基指数的 PE、PB 和换手率。 |

MarketVIX provides end-of-day A-share market data and company-specific valuation ranges, including model weights, selection rationale and financial risk flags.

## 从零连接：无需 Key 的免费试用

用 Cursor 新建空项目，在项目的 `.cursor/mcp.json` 写入以下配置。在 MCP 设置里启用 `marketvix`（如有信任提示，先核对域名）。Cherry Studio 用户可新建 MCP 服务器，选择 **Streamable HTTP**，URL 填同一地址，不填请求头。

```json
{
  "mcpServers": {
    "marketvix": { "url": "https://marketvix.org/mcp" }
  }
}
```

连接后应发现 **7 个工具**。第一次可以问：“仅调用免费的 `get_market_status`，告诉我最新已发布数据的日期，不调用深度工具。”另外两个免费工具为 `search_a_share_stock` 和 `get_market_pulse_preview`。

### 十分钟体验 · 核对大小盘隐波差

按[接入说明](https://marketvix.org/agents?src=github)连接后，试着问「只用免费的工具，查最新复盘日的沪深 300 年化隐含波动率。中证 1000 的隐含波动率比它高还是低，相差多少个百分点？请给出交易日。」

也可以运行[免费 Node.js 示例](https://github.com/ibizzzaaaa/marketvix-a-share-close/tree/main/examples/marketvix-pulse)，无需账号或密钥。对照[大小盘隐波差专题](https://marketvix.org/topics/size-spread?src=github)时，先确认交易日相同，再比较读数。

## 账号配额与按次购买

- 深度工具：`get_market_snapshot`（市场快照）、`get_close_review`（收盘复盘）、`get_stock_valuation`（个股估值）、`get_macro_rates_valuation`（国债曲线与宽基估值）。已验证邮箱的免费用户与 Pro 会员可在 [官网 Agent 页](https://marketvix.org/agents) 创建 Key，在客户端的**私有请求头**配置 `Authorization: Bearer <个人 Key>`。不要将真实 Key 放进聊天、仓库或分享的配置文件。
- 验证邮箱后免费版每日 2 次深度查询，Pro 每日 20 次，其中个股估值最多 10 次。MCP 的 OAuth、个人 Key 与 REST 调用共享账号额度，北京时间零点重置。
- 免费账号当前有效 Key 少于 2 个时可新增，Pro 最多 5 个。降级后已有 Key 仍可使用、轮换和吊销。
- 如需按次购买，须先得到用户同意，改走 REST 的支付宝 HTTP 402 流程。详见 [Skill 使用说明](skills/marketvix-a-share/README.md)和[字段参考](skills/marketvix-a-share/references/api-schema.md)。

## 分享配置前保护你的 Key

上面的匿名配置可以分享。使用个人 Key 时，把真实 Key 保存在客户端私有设置或本机密钥管理器中；不要把带有真实 `Authorization` 请求头的 `.cursor/mcp.json` 提交到项目，也不要把它贴进 Issue、日志或截图。如果 Key 已公开，先到官网 Agent 页吊销旧 Key，再更新客户端；仅删除帖子或提交不能让旧 Key 失效。

## 安装 Skill

在项目目录运行以下命令，选择 `marketvix-a-share` 和你使用的客户端。

```sh
npx skills add ibizzzaaaa/marketvix-agent-skills
```

安装后，在该项目的新对话里问“MarketVIX 最新发布的数据是哪天？”，即可试用免费状态查询。

把 `skills/marketvix-a-share/` 整个目录复制到所用客户端的 Skills 目录。离线报告渲染命令在该 Skill 目录下执行；连接远程 MCP 不需要安装 Node.js 或 Python。[机器可读服务清单](agent-catalog.json) · [官网接入说明](https://marketvix.org/agents)。
