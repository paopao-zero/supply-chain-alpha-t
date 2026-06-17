# 统一中间 JSON 协议

所有专家必须先写入统一 JSON，不得直接自由生成 HTML。字段缺失必须使用 null、空数组或明确状态。

```json
{
  "skill": "Supply Chain Alpha T",
  "schema_version": "2.0",
  "report_type": "research_and_t_scenario",
  "report_status": "complete|partial|needs_review|insufficient_data|invalid",
  "input": {
    "raw_query": "",
    "subject_type": "company|security|event|theme|holding",
    "entities": [],
    "market": "A_share",
    "as_of_time": "",
    "data_cutoff_time": "",
    "timezone": "Asia/Shanghai"
  },
  "system_status": {
    "available_sources": [],
    "unavailable_sources": [],
    "ingest_warnings": [],
    "data_quality_flags": []
  },
  "event_summary": {
    "event_id": "",
    "event_cluster_id": "",
    "entity": "",
    "event_type": "",
    "summary": "",
    "numeric_delta": [],
    "novelty_status": "first_seen|repeat|revision|follow_up|unknown",
    "narrative_horizon": "intraday|days|weeks|months|unknown",
    "sentiment": "positive|negative|neutral|mixed|unknown",
    "verification_status": "confirmed|partially_confirmed|lead|contradicted|unknown"
  },
  "source_evidence": [
    {
      "evidence_id": "",
      "source_name": "",
      "source_type": "S0|S1|S2|S3|S4",
      "title": "",
      "url_or_document_id": "",
      "source_publish_time": "",
      "first_seen_time": "",
      "fetch_time": "",
      "quote": "",
      "claim_status": "confirmed|company_claim|in_verification|inferred|expired|contradicted",
      "supports_fields": [],
      "contradiction_group": null
    }
  ],
  "main_chain": [
    {
      "level": 0,
      "node_id": "",
      "node_name": "",
      "node_type": "terminal|system|component|equipment|material|process|resource",
      "transmission_logic": "",
      "relationship_status": "confirmed|company_claim|in_verification|inferred|contradicted",
      "evidence_ids": []
    }
  ],
  "bottleneck_nodes": [
    {
      "node_id": "",
      "node_name": "",
      "supplier_count": null,
      "expansion_cycle": null,
      "certification_cycle": null,
      "yield_ramp": null,
      "substitution_difficulty": null,
      "capacity_utilization": null,
      "pricing_power": null,
      "coverage_heat": null,
      "bottleneck_score": null,
      "claim_status": "",
      "evidence_ids": [],
      "missing_fields": [],
      "contradictions": []
    }
  ],
  "a_share_mapping": [
    {
      "security_code": "",
      "company_name": "",
      "mapped_node_id": "",
      "product_match": "",
      "mass_production_status": "confirmed|small_batch|verification|concept_only|unknown",
      "revenue_share": null,
      "customer_binding": "confirmed|company_claim|unknown|contradicted",
      "capacity_status": "",
      "mapping_quality": "high|medium|weak|needs_review|rejected",
      "evidence_ids": [],
      "pseudo_concept_risks": []
    }
  ],
  "historical_statistics": {
    "sample_size": 0,
    "sample_quality": "high|medium|low|insufficient",
    "sample_period": "",
    "industry_concentration": null,
    "success_definition": "",
    "success_probability": null,
    "credible_interval": null,
    "t1_excess_return": {"median": null, "p25": null, "p75": null},
    "t3_excess_return": {"median": null, "p25": null, "p75": null},
    "t5_excess_return": {"median": null, "p25": null, "p75": null},
    "t10_excess_return": {"median": null, "p25": null, "p75": null},
    "median_max_drawdown": null,
    "warnings": []
  },
  "technical_context": {
    "price_time": "",
    "price_limit_regime": "",
    "atr_period": 20,
    "atr_percent": null,
    "gap_atr_ratio": null,
    "vwap_deviation_atr": null,
    "boll_state": "",
    "rsi_state": "",
    "liquidity_grade": "high|medium|low|unqualified|unknown",
    "market_regime": "strong_expansion|neutral|weak_retreat|extreme_risk|unknown",
    "sector_transmission": "confirmed|partial|unconfirmed|broken|unknown",
    "technical_environment_score": null
  },
  "scores": {
    "event_strength": null,
    "chain_relevance": null,
    "bottleneck_scarcity": null,
    "expectation_gap": null,
    "fund_confirmation": null,
    "technical_environment": null,
    "distortion_risk": null,
    "research_score": null,
    "score_explanation": []
  },
  "evidence_confidence": {
    "total": null,
    "source_quality": null,
    "cross_validation": null,
    "chain_evidence_completeness": null,
    "temporal_consistency": null,
    "historical_data_completeness": null,
    "expert_consistency": null,
    "penalties": [],
    "meaning": "证据链可靠程度，不代表上涨概率、收益概率或交易胜率"
  },
  "observation_scenarios": [
    {
      "scenario_name": "",
      "preconditions": [],
      "interpretation": "",
      "risk_change": "",
      "recheck_items": []
    }
  ],
  "holding_information": {
    "personalized_requested": false,
    "provided_fields": {},
    "missing_fields": [],
    "personalization_status": "not_requested|ready|insufficient"
  },
  "contradicting_evidence": [],
  "missing_information": [],
  "hard_gates": [
    {
      "gate_name": "",
      "status": "pass|fail|warning|unknown",
      "reason": "",
      "evidence_ids": []
    }
  ],
  "invalid_conditions": [],
  "risk_level": "low|medium|high|very_high|unknown",
  "overall_conclusion": {
    "status": "positive_research_case|watch|needs_verification|negative_or_invalid|insufficient_data",
    "summary": "",
    "key_supports": [],
    "key_risks": []
  },
  "self_check": {
    "future_information_used": false,
    "unsupported_claims": [],
    "missing_citations": [],
    "agent_boundary_violation": false,
    "execution_instruction_detected": false,
    "schema_valid": true
  },
  "disclaimer": "本报告仅用于产业链研究、信息整理和情景分析，不构成证券投资建议、收益承诺或交易指令。"
}
```

## JSON 校验与逻辑一致性规则

1. **时间一致性**：所有日期必须为带时区的 ISO 8601 格式。as_of_time 不得早于 source_publish_time 却使用该证据。first_seen_time 晚于 as_of_time 的证据不得用于当时结论
2. **证据关联**：所有高可信产业链关系必须至少关联一个 evidence_id
3. **映射质量约束**：mapping_quality 为 high 时，mass_production_status 不得为 concept_only 或 unknown，且必须存在产品对应证据
4. **概率约束**：success_probability 非 null 时，sample_size 必须 ≥ 20。不足 20 时 success_probability 必须为 null
5. **语义约束**：Evidence Confidence 不得出现在任何"上涨概率""胜率""建议仓位"文本中。Research Score 不得作为买入评级
6. **硬闸门约束**：hard_gates 中存在严重 fail 时，overall_conclusion 不得为 positive_research_case。反证闸门严重失败时 risk_level 不得为 low
7. **持仓信息约束**：personalized_requested 为 true 且 personalization_status 为 insufficient 时，observation_scenarios 不得包含基于用户持仓数量的个性化推断
8. **自检约束**：self_check.execution_instruction_detected 为 true 或 agent_boundary_violation 为 true 时，report_status 必须为 needs_review

## JSON 协议增量字段（v2.1 新增）

以下字段追加到现有 JSON 协议末尾（在 `disclaimer` 之前）：

```json
{
  "report_navigation": {
    "report_id": "",
    "report_url": "",
    "stock_pages_enabled": true,
    "evidence_pages_enabled": true,
    "static_mode": false,
    "base_path": ""
  },
  "stock_links": [
    {
      "market": "CN",
      "security_code": "600519",
      "exchange_code": "600519.SH",
      "company_name": "贵州茅台",
      "internal_url": "/stock/CN/600519",
      "static_url": "stocks/CN-600519.html",
      "page_status": "ready|generating|partial|failed|not_generated",
      "mapping_node_id": "",
      "mapping_quality": "",
      "evidence_confidence": null
    }
  ],
  "event_links": [
    {
      "event_id": "",
      "title": "",
      "original_url": "",
      "snapshot_url": "",
      "evidence_detail_url": "/evidence/E001",
      "link_status": "original_available|snapshot_only|metadata_only|unavailable",
      "source_level": "",
      "url_validated": false
    }
  ],
  "interactive_features": {
    "theme_switch": true,
    "sticky_navigation": true,
    "interactive_chain_graph": true,
    "sortable_tables": true,
    "filterable_evidence": true,
    "export_csv": true,
    "export_json": true,
    "print_pdf": true,
    "lazy_loading": true
  },
  "llm_execution": {
    "primary_provider": "",
    "primary_model": "",
    "fallback_used": false,
    "fallback_provider": null,
    "fallback_model": null,
    "failure_status": null,
    "schema_validation_passed": true
  },
  "market_data_execution": [
    {
      "provider": "",
      "underlying_source": "",
      "market": "",
      "data_type": "",
      "status": "",
      "data_time_range": "",
      "latency_seconds": null,
      "warnings": []
    }
  ],
  "news_search_execution": [
    {
      "provider": "",
      "status": "",
      "fallback_reason": null,
      "queries": [],
      "original_sources_recovered": []
    }
  ],
  "social_sentiment": {
    "status": "success|partial|unavailable|not_applicable|disabled",
    "market": "",
    "provider": "",
    "attention_heat": null,
    "sentiment_direction": null,
    "sentiment_dispersion": null,
    "crowding_risk": null,
    "polymarket_probability": null,
    "source_items": [],
    "warning": "社交舆情仅表示市场讨论和观点分布，不构成基本面事实确认"
  }
}
```

### 新增字段说明

**report_navigation**：
- `stock_pages_enabled`：是否生成个股基本面分析页
- `evidence_pages_enabled`：是否生成证据详情页
- `static_mode`：运行环境不支持 Web 路由时为 true，使用相对 HTML 文件
- `base_path`：静态模式下相对路径前缀

**stock_links**：
- 主报告中每个出现过的股票代码都必须填入此数组
- `page_status=generating` 时点击应显示加载状态，不得返回空白页
- `page_status=failed` 时生成降级页面，展示已获数据和缺失原因

**event_links**：
- `link_status=original_available`：原始 URL 可访问，优先链接原始页面
- `link_status=snapshot_only`：原始页面失效，链接系统证据快照页 `/evidence/{evidence_id}`
- `link_status=metadata_only`：仅显示事件标题，不得生成虚假链接
- `url_validated`：URL 已通过安全校验（禁止 javascript:/data:/file: 协议）

**llm_execution**：
- 记录本次分析实际使用的模型，不得声称未使用的模型
- `schema_validation_passed=false` 时 report_status 必须降级

**social_sentiment.status=not_applicable**：
- A 股分析时必须为 not_applicable，不得影响核心 Evidence Confidence
- 不得标记为数据缺失

### 校验规则（追加）

9. **URL 安全校验**：所有 `original_url` 和 `snapshot_url` 必须通过协议白名单校验（仅允许 https:/http:），禁止 javascript:/data:/file:
10. **股票链接完整性**：主报告中出现过的证券代码必须全部出现在 `stock_links` 数组中
11. **事件链接完整性**：所有证据条目必须出现在 `event_links` 数组中
12. **静态模式路径校验**：`static_mode=true` 时，所有 `internal_url` 必须同时填写 `static_url`，且生成后校验文件存在
13. **社交舆情不影响核心分**：`social_sentiment.status` 不得影响 Research Score 和 Evidence Confidence 的计算
