# Supply Chain Alpha T

A股产业链做T情景分析 Skill —— 面向个人投资者的产业链事件研究、动态瓶颈识别、历史预期差验证和做T技术情景分析。

## 功能特性

- 🔗 **产业链图谱**：自动生成上中下游产业链结构，识别关键瓶颈节点
- 📊 **情景分析**：事件驱动型情景推演，量化预期差
- 📈 **历史回测**：验证产业链事件的历史价格反应
- 🎯 **做T建议**：基于产业链位置的日内交易情景分析
- 🌐 **HTML可视化**：生成交互式产业链图谱，支持浏览器直接查看

## 支持产业链模板

| 模板 | 说明 |
|------|------|
| 半导体 | 上游材料/设备 → 中游制造 → 下游应用 |
| AI算力 | GPU → 服务器 → 数据中心 |
| 光模块 | 芯片 → 光模块 → 云厂商 |
| 锂电 | 锂矿 → 正极/负极 → 电池 → 整车 |
| Tesla | 汽车产业链生态图谱 |

## 安装

将此 skill 放入 WorkBuddy skills 目录：

```bash
# 复制到用户级 skills 目录
cp -r supply-chain-alpha-t ~/.workbuddy/skills/
```

或在 WorkBuddy 中直接加载此 skill。

## 使用方法

在 WorkBuddy 对话中触发：

- "分析光模块产业链"
- "中际旭创 做T情景分析"
- "半导体产业链瓶颈识别"
- "AI算力产业链图谱"

## 技术栈

- Python 3.6+ (聚宽兼容)
- AkShare 金融数据
- Backtrader 回测引擎
- HTML/CSS/JS 可视化

## 目录结构

```
supply-chain-alpha-t/
├── SKILL.md          # Skill 完整定义
├── assets/           # HTML 模板等资源
├── references/       # 参考文档（schema、评分规则等）
└── scripts/         # 分析脚本
```

## 开源协议

MIT License

## 作者

paopao-zero @ WorkBuddy

---
> 本 Skill 由 WorkBuddy AI 辅助开发，适用于 A股量化研究和产业链分析。
