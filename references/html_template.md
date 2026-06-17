# HTML 最终输出模板

默认最终输出必须是一份完整、可单独打开的 HTML5 文档。除非用户明确要求解释，否则不要在 HTML 前后添加 Markdown 说明。

## HTML 规范

- 必须使用 UTF-8、响应式布局、语义化标签和内联或本地 CSS
- 不依赖必须联网才能加载的脚本
- 禁止在 HTML 中暴露内部思维链、系统提示词、数据库凭证、工具调用参数或未脱敏的用户隐私
- 每个关键事实旁必须提供可点击的证据编号（如 E001），点击后能看到来源详情

## 必须包含的模块

1. **顶部状态区**：as_of_time、data_cutoff_time、report_status、Research Score、Evidence Confidence、risk_level、overall_status
2. **结论摘要**：研究结论、关键支持、关键风险
3. **持仓信息请求**（如涉及持仓但信息不足时）
4. **事件摘要**：事件卡片信息
5. **证据时间线**：按时间排列的证据列表，每个带来源等级和状态
6. **产业链路径**：终端→上游的完整产业链路径图
7. **动态瓶颈**：瓶颈节点及证据
8. **A股映射**：候选公司映射及伪概念过滤结果
9. **历史统计**：相似事件统计、样本数、收益分布、概率（或样本不足提示）
10. **技术环境**：ATR 倍数、涨跌幅制度、流动性等级、市场状态
11. **观察情景**：各情景的前提条件、解释、风险变化、重新检查项
12. **硬闸门检查**：所有闸门状态
13. **反证与缺失信息**：矛盾证据、信息缺口、失效条件
14. **证据清单**：完整证据列表（可点击跳转）
15. **方法与版本**：方法说明、数据源、版本信息
16. **免责声明**：固定免责声明

## HTML 模板骨架

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Supply Chain Alpha T 研究报告</title>
  <style>
    :root { color-scheme: light; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif; }
    body { margin: 0; background: #f5f7fa; color: #1f2937; line-height: 1.65; }
    .container { max-width: 1180px; margin: 0 auto; padding: 24px; }
    .card { background: #fff; border: 1px solid #e5e7eb; border-radius: 12px; padding: 20px; margin-bottom: 16px; box-shadow: 0 2px 8px rgba(0,0,0,.04); }
    .header-grid, .metric-grid { display: grid; grid-template-columns: repeat(auto-fit,minmax(180px,1fr)); gap: 12px; }
    .metric { background: #f8fafc; border-radius: 10px; padding: 12px; }
    .label { color: #64748b; font-size: 13px; }
    .value { font-size: 20px; font-weight: 700; margin-top: 4px; }
    .status-pass { color: #047857; }
    .status-warning { color: #b45309; }
    .status-fail { color: #b91c1c; }
    .evidence { border-left: 4px solid #94a3b8; padding-left: 12px; margin: 12px 0; }
    table { width: 100%; border-collapse: collapse; display: block; overflow-x: auto; }
    th, td { border-bottom: 1px solid #e5e7eb; padding: 10px; text-align: left; vertical-align: top; }
    th { background: #f8fafc; }
    .notice { background: #fff7ed; border: 1px solid #fed7aa; padding: 12px; border-radius: 8px; }
    .disclaimer { font-size: 13px; color: #64748b; }
    .badge { display: inline-block; padding: 2px 8px; border-radius: 4px; font-size: 12px; font-weight: 600; }
    .badge-S0 { background: #dcfce7; color: #166534; }
    .badge-S1 { background: #dbeafe; color: #1e40af; }
    .badge-S2 { background: #fef3c7; color: #92400e; }
    .badge-S3 { background: #f3e8ff; color: #6b21a8; }
    .badge-S4 { background: #f1f5f9; color: #475569; }
    .badge-confirmed { background: #dcfce7; color: #166534; }
    .badge-warning { background: #fef3c7; color: #92400e; }
    .badge-danger { background: #fee2e2; color: #991b1b; }
    @media (max-width: 640px) { .container { padding: 12px; } .card { padding: 14px; } }
  </style>
</head>
<body>
  <main class="container">
    <section class="card" id="report-header">
      <h1>Supply Chain Alpha T 研究报告</h1>
      <div class="header-grid">
        <div class="metric"><div class="label">分析时间</div><div class="value">{{ as_of_time }}</div></div>
        <div class="metric"><div class="label">数据截止</div><div class="value">{{ data_cutoff_time }}</div></div>
        <div class="metric"><div class="label">Research Score</div><div class="value">{{ research_score }}</div></div>
        <div class="metric"><div class="label">Evidence Confidence</div><div class="value">{{ evidence_confidence }}</div></div>
        <div class="metric"><div class="label">风险等级</div><div class="value">{{ risk_level }}</div></div>
      </div>
      <p class="notice">Evidence Confidence 仅表示证据链可靠程度，不代表上涨概率、收益概率或交易胜率。</p>
    </section>

    <section class="card" id="overall-conclusion"><h2>研究结论摘要</h2>{{ overall_conclusion_html }}</section>
    <section class="card" id="holding-request">{{ holding_information_request_html }}</section>
    <section class="card" id="event-summary"><h2>事件摘要</h2>{{ event_summary_html }}</section>
    <section class="card" id="evidence-timeline"><h2>证据时间线</h2>{{ evidence_timeline_html }}</section>
    <section class="card" id="supply-chain"><h2>产业链路径</h2>{{ supply_chain_html }}</section>
    <section class="card" id="bottlenecks"><h2>动态瓶颈证据</h2>{{ bottleneck_html }}</section>
    <section class="card" id="a-share-mapping"><h2>A股映射与伪概念过滤</h2>{{ mapping_html }}</section>
    <section class="card" id="history"><h2>历史相似事件与统计</h2>{{ historical_statistics_html }}</section>
    <section class="card" id="technical"><h2>技术环境与动态阈值</h2>{{ technical_context_html }}</section>
    <section class="card" id="scenarios"><h2>观察情景</h2>{{ scenarios_html }}</section>
    <section class="card" id="hard-gates"><h2>硬闸门检查</h2>{{ hard_gates_html }}</section>
    <section class="card" id="risks"><h2>反证、缺失信息与失效条件</h2>{{ risks_and_missing_html }}</section>
    <section class="card" id="evidence-list"><h2>证据清单</h2>{{ evidence_list_html }}</section>
    <section class="card" id="method"><h2>方法、数据与版本</h2>{{ method_and_version_html }}</section>
    <footer class="card disclaimer">{{ disclaimer }}</footer>
  </main>
</body>
</html>
```

## 模块特殊要求

- **历史统计模块**：样本 < 20 时显示灰色提示"有效样本不足 20 个，不展示历史成功概率"
- **技术环境模块**：优先使用 ATR 倍数、实际涨跌幅制度和流动性等级表达，不用固定 6% 等阈值
- **所有情景**：用"若……则重新评估……"表达，不用命令式买卖语言
- **没有数据的模块**：不得伪造，应显示"暂无足够证据"或隐藏明细并保留缺失说明
- **Evidence Confidence 旁**：必须显示"不代表上涨概率"

---

## 交互功能升级（v2.1 增量）

### 页面导航与钻取说明（新增模块，放在报告开头）

```html
<section class="card" id="navigation-help">
  <h2>页面导航与钻取说明</h2>
  <p>📍 <strong>股票代码</strong>均可点击，进入该公司基本面分析页（含财务、估值、产业链定位等）。</p>
  <p>📎 <strong>事件/证据标题</strong>均可点击，优先进入原始发布页面；原文不可访问时进入系统证据快照页。</p>
  <p>🔗 所有内部页面可相互返回，不孤立。</p>
</section>
```

### 股票代码链接规范

主报告中所有股票代码/公司名称必须使用统一链接组件：

```html
<!-- 静态模式 -->
<a
  class="stock-link"
  href="stocks/CN-600519.html"
  data-market="CN"
  data-code="600519"
  data-company-name="贵州茅台"
  title="查看贵州茅台基本面分析"
>
  贵州茅台 <span class="stock-code">600519.SH</span>
</a>

<!-- 路由模式 -->
<a
  class="stock-link"
  href="/stock/CN/600519"
  data-market="CN"
  data-code="600519"
  data-company-name="贵州茅台"
  title="查看贵州茅台基本面分析"
>
  贵州茅台 <span class="stock-code">600519.SH</span>
</a>
```

**规则**：
- 公司名称和代码同属一个可点击区域
- 鼠标悬停显示：公司名称、交易所、所属产业链节点、mapping_quality、Evidence Confidence 简要
- 出现在：A股映射表、产业链图谱节点、瓶颈节点关联公司、同业对比表、历史事件样本、正文提到公司的位置

### 事件/证据原文链接规范

```html
<a
  class="source-link"
  href="{{ original_url }}"
  target="_blank"
  rel="noopener noreferrer nofollow"
  data-evidence-id="{{ evidence_id }}"
  data-source-level="{{ source_level }}"
  title="打开原始来源"
>
  {{ event_title }}
  <span class="external-link-icon" aria-hidden="true">↗</span>
</a>
```

**规则**：
- `link_status=original_available` → `href="{{ original_url }}"`（优先）
- `link_status=snapshot_only` → `href="evidence/{{ evidence_id }}.html"`
- `link_status=metadata_only` → 显示纯文本，不生成链接，标注"原文暂不可用"
- URL 必须经过安全校验（仅允许 https:/http:，禁止 javascript:/data:/file:）
- 必须进行 HTML 转义，防止 XSS

### 技术栈与数据源状态模块（新增，放在"方法与版本"之前）

```html
<section class="card" id="technology-stack">
  <h2>技术栈与数据源状态</h2>
  <p class="hint">以下展示本次分析实际调用的服务与状态，非系统理论支持列表。</p>

  <div class="provider-group">
    <h3>🤖 AI 模型</h3>
    <div class="provider-card {{ llm_status }}">
      <div class="provider-name">{{ primary_provider }} / {{ primary_model }}</div>
      <div class="provider-status">状态：{{ llm_status }} {{ fallback_note }}</div>
      <div class="provider-detail">用途：事件结构化、产业链抽取、JSON Schema 输出</div>
      <div class="provider-warning">{{ llm_warning }}</div>
    </div>
  </div>

  <div class="provider-group">
    <h3>📊 行情数据</h3>
    {{ #each market_data_execution }}
    <div class="provider-card {{ status }}">
      <div class="provider-name">{{ provider }}（底层：{{ underlying_source }}）</div>
      <div class="provider-status">状态：{{ status }} | 数据时间：{{ data_time_range }}</div>
      <div class="provider-detail">市场：{{ market }} | 延迟：{{ latency_seconds }}s</div>
      <div class="provider-warning">{{ #each warnings }}{{ this }} {{ /each }}</div>
    </div>
    {{ /each }}
  </div>

  <div class="provider-group">
    <h3>🔍 新闻与网页搜索</h3>
    {{ #each news_search_execution }}
    <div class="provider-card {{ status }}">
      <div class="provider-name">{{ provider }}</div>
      <div class="provider-status">状态：{{ status }}</div>
      <div class="provider-detail">查询：{{ #each queries }}{{ this }} {{ /each }}</div>
      <div class="provider-detail">追回原文：{{ #each original_sources_recovered }}{{ this }} {{ /each }}</div>
      <div class="provider-warning">{{ fallback_reason }}</div>
    </div>
    {{ /each }}
  </div>

  <div class="provider-group">
    <h3>📚 知识库与反证来源</h3>
    <div class="provider-detail">AIHot、IMA、浑水报告等辅助知识库检索状态：{{ knowledge_base_status }}</div>
  </div>

  <div class="provider-group">
    <h3>💬 社交舆情</h3>
    <div class="provider-card {{ social_sentiment.status }}">
      <div class="provider-status">状态：{{ social_sentiment.status }}
        {{ #if eq social_sentiment.status "not_applicable" }}（A股分析默认不适用）{{ /if }}
      </div>
      {{ #if social_sentiment.attention_heat }}
      <div class="provider-detail">讨论热度：{{ social_sentiment.attention_heat }} | 情绪方向：{{ social_sentiment.sentiment_direction }}</div>
      {{ /if }}
      <div class="provider-warning">{{ social_sentiment.warning }}</div>
    </div>
  </div>

  <details>
    <summary>系统可支持但本次未调用的服务</summary>
    <ul>{{ #each unavailable_but_supported }}<li>{{ this }}</li>{{ /each }}</ul>
  </details>
</section>
```

### 交互功能 CSS（追加到原有 &lt;style&gt;）

```css
/* 主题切换 */
:root { --bg: #f5f7fa; --card: #fff; --text: #1f2937; --border: #e5e7eb; --muted: #64748b; }
.dark { --bg: #0f172a; --card: #1e293b; --text: #e2e8f0; --border: #334155; --muted: #94a3b8; }
body { background: var(--bg); color: var(--text); }

/* 股票链接 */
.stock-link { color: #2563eb; text-decoration: none; border-bottom: 1px dashed #93c5fd; cursor: pointer; }
.stock-link:hover { color: #1d4ed; border-bottom: 1px solid #2563eb; }
.stock-code { font-size: 12px; color: var(--muted); font-family: monospace; }
.dark .stock-link { color: #60a5fa; }

/* 证据链接 */
.source-link { color: #059669; text-decoration: none; }
.source-link:hover { text-decoration: underline; }
.external-link-icon { font-size: 11px; margin-left: 2px; }

/* 主题切换按钮 */
.theme-toggle { position: fixed; top: 12px; right: 12px; z-index: 999; padding: 6px 12px; border-radius: 8px; border: 1px solid var(--border); background: var(--card); cursor: pointer; font-size: 13px; }

/* 吸顶导航 */
.sticky-nav { position: sticky; top: 0; background: var(--card); border-bottom: 1px solid var(--border); padding: 8px 0; z-index: 100; overflow-x: auto; white-space: nowrap; }
.sticky-nav a { margin-right: 16px; color: var(--muted); text-decoration: none; font-size: 13px; }
.sticky-nav a.active { color: #2563eb; font-weight: 600; }

/* 可排序表格 */
.sortable th { cursor: pointer; user-select: none; }
.sortable th:hover { background: #e2e8f0; }
.sortable th .sort-arrow { font-size: 10px; margin-left: 4px; color: var(--muted); }

/* 筛选面板 */
.filter-panel { background: var(--card); border: 1px solid var(--border); border-radius: 8px; padding: 12px; margin-bottom: 12px; display: flex; gap: 12px; flex-wrap: wrap; }
.filter-panel select, .filter-panel input { padding: 4px 8px; border: 1px solid var(--border); border-radius: 4px; font-size: 13px; }

/* 折叠面板 */
.collapsible { cursor: pointer; user-select: none; }
.collapsible-content { overflow: hidden; transition: max-height 0.3s ease; }
.collapsible-content.collapsed { max-height: 0; }

/* 提供商卡片 */
.provider-group { margin-bottom: 16px; }
.provider-card { background: var(--card); border: 1px solid var(--border); border-radius: 8px; padding: 12px; margin-bottom: 8px; }
.provider-card.success { border-left: 4px solid #10b981; }
.provider-card.warning { border-left: 4px solid #f59e0b; }
.provider-card.error { border-left: 4px solid #ef4444; }
.provider-name { font-weight: 600; }
.provider-status { font-size: 13px; color: var(--muted); margin: 4px 0; }
.provider-detail { font-size: 12px; color: var(--muted); }
.provider-warning { font-size: 12px; color: #b45309; margin-top: 4px; }

/* 移动端适配补充 */
@media (max-width: 640px) {
  .sticky-nav { font-size: 12px; }
  .filter-panel { flex-direction: column; }
  .provider-card { padding: 8px; }
  .theme-toggle { top: 4px; right: 4px; padding: 4px 8px; }
}
```

### 交互功能 JavaScript（追加到 &lt;/body&gt; 前）

```html
<script>
// 主题切换
(function(){
  const root = document.documentElement;
  const key = 'scat-theme';
  const saved = localStorage.getItem(key);
  if (saved === 'dark') root.classList.add('dark');
  window.toggleTheme = function(){
    root.classList.toggle('dark');
    localStorage.setItem(key, root.classList.contains('dark')?'dark':'light');
  };
})();

// 吸顶导航高亮
(function(){
  const nav = document.querySelector('.sticky-nav');
  if (!nav) return;
  const links = nav.querySelectorAll('a[href^="#"]');
  window.addEventListener('scroll', function(){
    const scrollPos = window.scrollY + 80;
    links.forEach(function(a){
      const target = document.querySelector(a.getAttribute('href'));
      if (target && target.offsetTop <= scrollPos && target.offsetTop + target.offsetHeight > scrollPos) {
        links.forEach(function(x) { x.classList.remove('active'); });
        a.classList.add('active');
      }
    });
  });
})();

// 表格排序
function sortTable(table, colIdx, asc) {
  const tbody = table.tBodies[0];
  const rows = Array.from(tbody.rows);
  rows.sort(function(a, b){
    let va = a.cells[colIdx]?.innerText.trim() || '';
    let vb = b.cells[colIdx]?.innerText.trim() || '';
    let na = parseFloat(va.replace(/[^-\d.]/g,''));
    let nb = parseFloat(vb.replace(/[^-\d.]/g,''));
    if (!isNaN(na) && !isNaN(nb)) return asc ? na-nb : nb-na;
    return asc ? va.localeCompare(vb) : vb.localeCompare(va);
  });
  rows.forEach(function(r) { tbody.appendChild(r); });
}

// 表格导出 CSV
function tableToCSV(table) {
  const rows = Array.from(table.rows);
  return rows.map(function(r){
    return Array.from(r.cells).map(function(c){
      return '"' + c.innerText.replace(/"/g,'""') + '"';
    }).join(',');
  }).join('\n');
}

function downloadCSV(table, filename) {
  const csv = tableToCSV(table);
  const blob = new Blob(['\ufeff' + csv], { type: 'text/csv;charset=utf-8;' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = filename;
  a.click();
}

// 平滑滚动
document.querySelectorAll('a[href^="#"]').forEach(function(a){
  a.addEventListener('click', function(e){
    e.preventDefault();
    const target = document.querySelector(this.getAttribute('href'));
    if (target) target.scrollIntoView({ behavior: 'smooth' });
  });
});

// 折叠面板
document.querySelectorAll('.collapsible').forEach(function(el){
  el.addEventListener('click', function(){
    const content = this.nextElementSibling;
    if (content) content.classList.toggle('collapsed');
  });
});
</script>
```

### 操作按钮栏（新增，放在 &lt;body&gt; 开头）

```html
<button class="theme-toggle" onclick="toggleTheme()">🌓 切换主题</button>
<nav class="sticky-nav">
  <a href="#navigation-help">使用说明</a>
  <a href="#report-header">状态</a>
  <a href="#overall-conclusion">结论</a>
  <a href="#event-summary">事件</a>
  <a href="#evidence-timeline">证据</a>
  <a href="#supply-chain">产业链</a>
  <a href="#bottlenecks">瓶颈</a>
  <a href="#a-share-mapping">A股映射</a>
  <a href="#history">历史</a>
  <a href="#technical">技术</a>
  <a href="#scenarios">情景</a>
  <a href="#technology-stack">数据源</a>
</nav>
```

### ECharts 图表初始化（v2.2 增量）

**关键原则**：ECharts 初始化代码**必须放在外部 JS 文件**（如 `assets/report.js`），通过 `<script src="assets/report.js"></script>` 引用。**绝对不要**把 ECharts 初始化代码写在 HTML 的 `<script>` 标签内，浏览器会将代码中的 `</script>` 字符串误解析为标签闭合。

**HTML 中只放占位 div**：
```html
<!-- ECharts 仪表盘占位 -->
<div id="scoreGauge" style="width:260px;height:160px;"></div>
<div id="confGauge" style="width:260px;height:160px;"></div>
<!-- ECharts 柱状图占位 -->
<div id="bottleChart" style="width:100%;height:380px;"></div>
```

**外部 JS 中初始化 ECharts**（`assets/report.js`）：
```javascript
(function(){
  function initCharts(){
    // 评分仪表盘
    var gaugeDom=document.getElementById('scoreGauge');
    if(gaugeDom){
      var gauge=echarts.init(gaugeDom);
      gauge.setOption({series:[{type:'gauge',startAngle:210,endAngle:-30,
        data:[{value:76.5,name:'Research Score'}],
        /* 完整配置... */
      }]});
    }
    // 证据置信度仪表盘（同上，data value 用 evidence_confidence）
    // 瓶颈分柱状图
    var barDom=document.getElementById('bottleChart');
    if(barDom){
      var barChart=echarts.init(barDom);
      barChart.setOption({
        /* xAxis/yAxis/series 配置，data 用实际瓶颈分数据 */
      });
    }
    // 响应式 resize
    window.addEventListener('resize',function(){
      ['scoreGauge','confGauge','bottleChart'].forEach(function(id){
        var dom=document.getElementById(id); if(!dom)return;
        var inst=echarts.getInstanceByDom(dom); if(inst)inst.resize();
      });
    });
  }
  if(typeof echarts!=='undefined'){initCharts();}
  else{window.addEventListener('load',initCharts);}
})();
```

**HTML `<head>` 必须引入 ECharts CDN**：
```html
<script src="https://cdn.jsdelivr.net/npm/echarts@5.5.1/dist/echarts.min.js"></script>
```

**检查清单**（生成后验证）：
1. ECharts CDN `<script>` 在 `<head>` 中
2. HTML 中有 `scoreGauge`、`confGauge`、`bottleChart` 三个 div
3. `report.js` 中包含上述初始化代码
4. `report.js` 的 `initCharts()` 中 `data.value` 与实际 Research Score/Evidence Confidence 一致
5. 柱状图 data 与瓶颈分表格中的数据一致

### 死链检查（生成后自动执行）

生成完成后必须自动检查：
1. 每个股票链接：`stocks/{market}-{code}.html` 文件是否存在
2. 每个事件链接：`evidence/{id}.html` 文件是否存在（或 original_url 是否可访问）
3. 所有 CSS/JS 路径是否正确
4. 所有图表容器 ID 是否唯一

在 JSON 的 `self_check` 中追加字段：
```json
"dead_links_checked": false,
"dead_links_found": [],
"responsive_tested": false,
"js_errors_checked": false
```
