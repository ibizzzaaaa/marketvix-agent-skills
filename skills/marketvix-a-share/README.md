# MarketVIX A股 Agent Skill（`marketvix-a-share`）

让 AI Agent 通过**大白话自然语言**直接调用 [MarketVIX](https://marketvix.org) 的四大 A 股量化统计与估值接口，支持 **Pro 会员 API Key / Remote MCP** 与 **支付宝 AI 付（HTTP 402）按次免注册使用**，用户无需手动拼接 URL 或 JSON。

## 包含能力与定价

| 服务 | 接口路径 | 单价 | 适用问题举例（直接对 AI 说大白话） |
| --- | --- | --- | --- |
| **A股波动率与市场情绪日度统计** | `/api/agent/v1/market-snapshot` | `¥0.50 / 次` | “看看昨天沪深300和中证1000隐波差、期权有没有期限倒挂、期指贴水多少、两融怎么变？” |
| **A股收盘复盘结构化数据查询** | `/api/agent/v1/close-review` | `¥0.30 / 次` | “拉一下最新 A 股收盘复盘：广度历史分位、11 个一级行业集中度、以及期权 PCR/期指/两融怎么配合？” |
| **A股个股历史财报多模型估值查询** | `/api/agent/v1/stock-valuation` | `¥0.80 / 次` | “查一下影石的多模型财报估值，看看入选了哪些模型、排除了哪些模型、可比同业和红黄灯？” |
| **国债收益率曲线与宽基估值查询** | `/api/agent/v1/macro-rates-valuation` | `¥0.15 / 次` | “查最新中国国债 3M–30Y 收益率曲线、10Y-1Y 利差、近 20 日股债四象限，以及沪深300/中证500/中证1000 PE 和 PB。” |

## 安装方式

### 方式 A：在对话中读取官网 Skill

如果你的 AI Agent 能读取网页并发送 HTTP `POST` 请求，可以直接把下面的指令发给它。按次付费时还需启用支付宝 AI 付，并由你确认付款。
> 请先阅读 https://marketvix.org/skill.md 并按其中规范执行，帮我用 MarketVIX 查一下最新一期的 A 股收盘复盘（或指定个股估值）。

### 方式 B：安装为本地 / 平台 Skill（一次安装，长期自动触发）
- 将包含本 README 与 `SKILL.md` 的整个 `marketvix-a-share/` 目录复制到你的 Agent Skills 目录（例如 `~/.openclaw/skills/marketvix-a-share/` 或 `~/.claude/skills/marketvix-a-share/`）。不安装 Skill 也可以连接 `https://marketvix.org/mcp`：3 个免费探针无需账号，4 个深度工具需在期 Pro Key，详见 [Remote MCP 与会员 Key](SKILL.md#remote-mcp-与会员-key)。
- **前置付款能力**：按次付费需在 Agent 侧启用支付宝官方 AI 付能力（如 `alipay-payment-skill` / `@alipay/agent-payment`）。

## 数据更新时间说明（重要）
所有数据均为**日频收盘与历史财报客观统计**，**非实时盘中行情**：
- **个股财报多模型估值**：交易日北京时间 **`20:45`** 后更新当日快照
- **衍生品情绪与收盘复盘**：交易日北京时间 **`21:00`** 后更新当日数据
- **两融余额分项**：次交易日北京时间 **`09:10`** 补充

在晚间更新完成前查询 `"latest"`，系统会返回上一已发布交易日数据，并在支付前的 HTTP `402` 响应中通过 `data_as_of` 与 `update_schedule` 明确提示。

个股估值报价分别标明**收盘行情交易日**和**快照版本日期**；财报截止期在付费结果中单列。扫码、授权和简报排版视客户端而定。字段单位、评级和股息回购口径见[接口字段参考](references/api-schema.md)。

## 四种报告预览

市场情绪报告用三指数波动对照查看隐波与实际波动，并分区展示期权、期指和两融。收盘复盘先看市场广度，再读指数、行业和前日变化。国债曲线与宽基估值对照 8 期限中债收益率、20 日股债四象限和四大宽基 PE/PB。个股估值先看收盘价、中枢和偏离，再看模型对照。聊天里按简版 Markdown 展示，有本地文件能力的客户端可从同一份响应生成独立 HTML。

将[完整 Skill 包](https://marketvix.org/marketvix-a-share.zip)解压，或使用仓库内的 Skill 目录。四个服务都可以从已交付的数据生成报告。按接入方式准备 `response.json`。

- **REST**　保存完整的成功响应，或单独保存其中的 `content` 对象。
- **MCP**　从成功的 `tools/call` 原始响应中取出 `result.content[0].text`，将这段文本直接保存为 JSON 文件。

在 Skill 目录中运行以下命令。

```text
node scripts/render-report.mjs response.json report.html
```

在桌面查看对照表，在手机查看分组卡片。原个股估值命令 `render-valuation-report.mjs` 仍可使用。

## 合规说明与官网权益
- 本 Skill 所调用接口仅提供公开市场历史与收盘客观统计参数测算，不构成任何证券投资建议。
- 四项服务按次各调用一次合计 `¥1.75`。网页交互图表和 Pro 会员权益见 <https://marketvix.org/membership>。
