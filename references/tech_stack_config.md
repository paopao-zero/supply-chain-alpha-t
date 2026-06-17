# 技术栈统一配置

本文档定义 Supply Chain Alpha T Skill 的技术栈配置规范。

## 配置文件结构

```yaml
# config/tech_stack.yaml（Skill 根目录，不提交到公开仓库）
llm:
  primary_provider: openai_compatible
  fallback_providers:
    - deepseek
    - qwen
    - gemini
    - claude
    - ollama
  params:
    temperature: 0
    max_tokens: null
    timeout_seconds: 120
    max_retries: 3
    supports_json_schema: false
    supports_tool_calling: false
    supports_long_context: false

market_data:
  CN:
    preferred:
      - tickflow
      - akshare
      - tushare
      - pytdx
      - baostock
  US:
    preferred:
      - longbridge
      - yfinance
      - tickflow
  HK:
    preferred:
      - longbridge
      - akshare
      - yfinance

news_search:
  preferred:
    - anspire
    - tavily
    - bocha
    - brave
    - serpapi
    - minimax
    - searxng

social_sentiment:
  enabled: false
  markets:
    - US
  provider: stock_sentiment_api

html:
  interactive: true
  charts: echarts
  theme_switch: true
  stock_detail_pages: true
  evidence_detail_pages: true
  external_source_links: true
  static_fallback: true
```

## LLM Provider Adapter 规范

每个模型适配器统一以下参数：

```json
{
  "provider": "",
  "model": "",
  "base_url": "",
  "api_key_env": "",
  "temperature": 0,
  "max_tokens": null,
  "timeout_seconds": 120,
  "max_retries": 3,
  "supports_json_schema": false,
  "supports_tool_calling": false,
  "supports_long_context": false,
  "enabled": true
}
```

**API Key 必须通过环境变量读取**，禁止写入代码、Prompt、HTML、日志和最终报告。

**模型选择原则**：
- 事件结构化、产业链抽取、JSON Schema 输出 → 优先使用支持结构化输出的模型
- 长文档分析 → 优先使用支持长上下文的模型
- 本地隐私场景 → 允许使用 Ollama，但必须在报告中记录模型名称、版本和上下文限制

**模型降级记录**（必须写入 JSON 的 `llm_execution` 字段）：
```
primary_provider
primary_model
failure_status
fallback_provider
fallback_model
fallback_reason
output_validation_result
```

**禁止**：模型降级提高 Evidence Confidence；不同模型给出相同结论不能被视为两个独立事实来源。

## 行情数据适配器规范

统一返回结构：

```json
{
  "provider": "",
  "underlying_source": "",
  "market": "",
  "security_code": "",
  "data_type": "",
  "adjustment": "",
  "frequency": "",
  "start_time": "",
  "end_time": "",
  "fetch_time": "",
  "status": "",
  "latency_seconds": null,
  "missing_ratio": null,
  "warnings": []
}
```

**数据源优先级与路由规则**：

| 市场 | 优先数据源 | 说明 |
|------|------------|------|
| A股 | TickFlow > AkShare > Tushare > Pytdx > Baostock | AkShare 作为结构化聚合入口，必须记录具体接口和底层来源 |
| 港股 | Longbridge > AkShare > YFinance | Longbridge 需用户配置合法账户 |
| 美股 | Longbridge > YFinance > TickFlow | YFinance 主要用于美股/海外，不作为 A 股核心事实首选 |

**强制规则**：
- 同一行情字段来自多个数据源时，检查证券代码映射、复权方式、时区、交易日历、停复牌、价格精度和数据截止时间
- 不同数据源存在冲突时，不得直接取平均值；根据交易所原始行情、授权等级、时效性和字段完整性选择，并保留冲突记录
- 技术指标必须基于同一份经过校验的标准化行情序列计算
- 实时行情不能与延迟行情混合而不标记

## 新闻搜索适配器规范

统一返回结构：

```json
{
  "provider": "",
  "query": "",
  "search_time": "",
  "results": [
    {
      "title": "",
      "url": "",
      "display_domain": "",
      "published_time": null,
      "snippet": "",
      "result_type": "",
      "opened": false,
      "original_source_recovered": false
    }
  ],
  "status": "",
  "fallback_reason": null
}
```

**来源优先级（必须遵守）**：
```
结构化金融数据接口
→ 官方原始发布源（交易所、证监会、公司官网）
→ 产业链原始文档（环评、专利、认证报告）
→ AIHot、IMA 及"浑水"等辅助知识库
→ 新闻搜索和搜索引擎兜底
```

**强制规则**：
- 搜索结果必须经过打开页面、识别发布主体、解析发布时间、提取正文、查找原始引用和 URL 安全校验后，才能进入证据库
- 多个搜索服务返回同一网页时只能算一份证据
- 新闻事件在 HTML 中必须链接到最终追回的原始网页，而不是搜索服务的跳转链接或摘要页面

## 社交舆情数据源

**可选数据源**：Stock Sentiment API、Reddit、X、Polymarket

**强制规则**：
- 只用于美股或明确支持的海外市场，不得默认用于 A 股
- 只反映讨论热度、观点分布、情绪变化和预测市场定价，不能证明公司基本面事实
- 不得提高事件 verification_status，不得把产业链 mapping_quality 升级为 high，不得替代官方公告
- 使用 Reddit 或 X 内容时，记录帖子 URL、作者/账号、发布时间、抓取时间、互动量和是否为官方账号
- 不得把单条热门内容当作总体舆情

**Polymarket 概率说明**：只表示该预测市场参与者的市场定价，不等于客观发生概率，也不等于模型成功概率。

## 静态模式降级

当运行环境不支持 Web 路由时，自动切换为静态 HTML 文件模式：

```
reports/supply-chain-{report_id}.html
stocks/{market}-{security_code}.html
events/{event_id}.html
evidence/{evidence_id}.html
assets/report.css
assets/report.js
assets/stock.css
assets/stock.js
data/report-{report_id}.json
data/stock-{market}-{security_code}.json
data/evidence-{evidence_id}.json
```

所有相对路径在生成后必须进行机械校验，确保不存在死链。

## 缓存与增量更新

股票基本面分析页缓存键：
```
market + security_code + fundamental_data_version + market_data_cutoff + evidence_version + prompt_version + schema_version + template_version
```

更新策略：
- 行情、K线、技术指标 → 高频增量更新
- 财务数据 → 新财报发布、业绩预告更新或用户主动刷新时更新
- 产业链关系、动态瓶颈、关键事件 → 出现新证据、反证或证据状态变化时更新

页面顶部必须显示：基本面数据更新时间、行情数据更新时间、事件数据更新时间、页面模板版本。
