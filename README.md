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

## Cursor 插件

从本仓库安装 Cursor 插件后，在插件设置中启用 MarketVIX。插件包含 A 股研究 Skill，并连接 `https://marketvix.org/mcp`。首次可问「最近已发布的 A 股交易日，有多少只股票上涨、多少只下跌？」这项查询无需账号。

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

## Pro 会员与按次付费是两条不同路径

- 深度工具：`get_market_snapshot`（市场快照）、`get_close_review`（收盘复盘）、`get_stock_valuation`（个股估值）、`get_macro_rates_valuation`（国债曲线与宽基估值）。在期 Pro 会员可在 [官网 Agent 页](https://marketvix.org/agents) 创建 Key，在客户端的**私有请求头**配置 `Authorization: Bearer <个人 Key>`。不要将真实 Key 放进聊天、仓库或分享的配置文件。
- 同账号所有 Key 在 REST 与 MCP **共享**北京时间自然日 20 次深度调用，其中个股估值最多 10 次。没有 Key 或额度不足时不会自动转为扣款。
- 如需按次购买，须先得到用户同意，改走 REST 的支付宝 HTTP 402 流程。详见 [Skill 使用说明](skills/marketvix-a-share/README.md)和[字段参考](skills/marketvix-a-share/references/api-schema.md)。

## 分享配置前保护你的 Key

上面的匿名配置可以分享。使用 Pro 时，把真实 Key 保存在客户端私有设置或本机密钥管理器中；不要把带有真实 `Authorization` 请求头的 `.cursor/mcp.json` 提交到项目，也不要把它贴进 Issue、日志或截图。如果 Key 已公开，先到官网 Agent 页吊销旧 Key，再更新客户端；仅删除帖子或提交不能让旧 Key 失效。

## 安装 Skill

在项目目录运行以下命令，选择 `marketvix-a-share` 和你使用的客户端。

```sh
npx skills add ibizzzaaaa/marketvix-agent-skills
```

安装后，在该项目的新对话里问“MarketVIX 最新发布的数据是哪天？”，即可试用免费状态查询。

把 `skills/marketvix-a-share/` 整个目录复制到所用客户端的 Skills 目录。离线报告渲染命令在该 Skill 目录下执行；连接远程 MCP 不需要安装 Node.js 或 Python。[机器可读服务清单](agent-catalog.json) · [官网接入说明](https://marketvix.org/agents)。
