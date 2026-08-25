# StockMaster Hunter - IB Report Generator
# 摩根士丹利风格A股投行研究报告生成器

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.8+-green.svg)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-lightgrey.svg)]()

## 📖 概述 / Overview

**StockMaster Hunter** 是一个专业的A股上市公司投行研究报告生成器Skill，融合了伍朝辉起涨点技术体系与九大专家视角（GCCEO/CFO/CXO/麦肯锡/摩根士丹利等），能够生成**英中双语（American English + 中文）**的摩根士丹利风格出版级投资研究报告，输出HTML和PDF两种格式。

**StockMaster Hunter** is a professional A-share listed company investment research report generator Skill, integrating Wu Zhaohui's breakout point technical system with nine expert perspectives (GCCEO/CFO/CXO/McKinsey/Morgan Stanley, etc.). It generates **bilingual (American English + Chinese)** Morgan Stanley-style publication-grade investment research reports in both HTML and PDF formats.

---

## ✨ 核心功能 / Core Features

### 📊 九大分析维度 / Nine Analysis Dimensions
1. **公司概况 / Company Profile** - 基本信息、业务版图、商业模式
2. **行业分析 / Industry Analysis** - 行业格局、同业对比、核心矛盾
3. **财务分析 / Financial Analysis** - 杜邦分析、现金流质量、利润结构
4. **估值分析 / Valuation Analysis** - PE/PB/PS、SOTP分部估值、三情景分档
5. **技术面分析 / Technical Analysis** - 伍朝辉起涨点体系、均线、MACD、量能
6. **斐波那契目标 / Fibonacci Targets** - T1-T6目标位、止损止盈策略
7. **风险管理 / Risk Management** - 7维度风险矩阵、止损纪律、证伪信号
8. **投资建议 / Investment Recommendation** - 综合评分、条件式判断
9. **持仓分析 / Position Analysis** - 持仓盈亏敏感性（如提供持仓信息）

### 📈 7张专业图表 / 7 Professional Charts
1. 股价走势与均线系统图 / Price Trend & Moving Averages
2. 营收与净利润趋势图 / Revenue & Net Profit Trends
3. 同业估值对比图 / Peer Valuation Comparison
4. 斐波那契目标价位图 / Fibonacci Target Levels
5. 持仓盈亏敏感性分析图 / Position P&L Sensitivity
6. 收入与净利润分部构成图 / Revenue & Profit Breakdown
7. 风险画像雷达图 / Risk Profile Radar

### 🎨 专业品质 / Professional Quality
- **摩根士丹利风格** / Morgan Stanley Style - 深蓝+金色配色
- **英中双语** / Bilingual - American English + 中文对照
- **出版级PDF** / Publication-Grade PDF - A4尺寸，15-25页
- **中文字体修复** / Chinese Font Fix - 使用PingFang SC确保中文正确显示

---

## 📦 安装 / Installation

### 方式一：clawhub 安装（推荐）/ Method 1: clawhub Install (Recommended)

```bash
clawhub install <your-github-username>/stockmaster-hunter-ib-report
```

### 方式二：手动安装 / Method 2: Manual Install

1. 克隆或下载本仓库 / Clone or download this repository
2. 将 `stockmaster-hunter-ib-report` 目录复制到你的Skill目录 / Copy the `stockmaster-hunter-ib-report` directory to your Skill directory
   - macOS 默认路径 / Default path: `~/Library/Application Support/DoubaoWork/Default/.doubaowork/agent_mode/workspace/.user_skills/`
   - Linux 默认路径 / Default path: `~/.doubaowork/agent_mode/workspace/.user_skills/`

### 依赖 / Dependencies

```bash
# Python 图表生成依赖 / Python chart generation dependencies
pip install matplotlib numpy pandas

# PDF 转换依赖 / PDF conversion dependency
# macOS: 安装 Google Chrome
# Linux: 安装 Chromium
sudo apt install chromium-browser  # Ubuntu/Debian
```

---

## 🚀 使用方法 / Usage

### 触发方式 / Trigger Methods

在对话中输入以下任一内容即可触发 / Trigger by entering any of the following in conversation:

```
分析一下002423
帮我做一份贵州茅台的投行研究报告
600519，生成双语PDF报告
中粮资本深度分析
```

### 工作流程 / Workflow

1. **数据采集 / Data Collection** - 自动采集行情、财务、行业数据
2. **技术分析 / Technical Analysis** - 伍朝辉起涨点体系分析
3. **基本面分析 / Fundamental Analysis** - 财务质量、商业模式、成长性
4. **估值分析 / Valuation Analysis** - 相对估值、SOTP、三情景分档
5. **图表生成 / Chart Generation** - 7张专业图表（使用PingFang SC字体）
6. **报告生成 / Report Generation** - 英中双语HTML报告
7. **PDF转换 / PDF Conversion** - Chrome headless转换为出版级PDF
8. **交付 / Delivery** - HTML + PDF两种格式

### 图表生成脚本 / Chart Generation Script

```bash
# 使用示例数据生成图表 / Generate charts with example data
python3 scripts/generate_charts.py --data example_data.json --output ./charts/

# 参数说明 / Parameters
# --data: JSON数据文件路径 / Path to JSON data file
# --output: 图表输出目录 / Chart output directory
```

### HTML转PDF脚本 / HTML to PDF Script

```bash
# 转换HTML为PDF / Convert HTML to PDF
./scripts/html_to_pdf.sh input.html output.pdf

# 横向模式 / Landscape mode
./scripts/html_to_pdf.sh input.html output.pdf --landscape

# 自定义等待时间 / Custom wait time
./scripts/html_to_pdf.sh input.html output.pdf --wait 5
```

---

## 📁 目录结构 / Directory Structure

```
stockmaster-hunter-ib-report/
├── SKILL.md                          # Skill主文件 / Main Skill file
├── scripts/                          # 脚本目录 / Scripts
│   ├── generate_charts.py            # 图表生成脚本 / Chart generator
│   └── html_to_pdf.sh               # HTML转PDF脚本 / HTML to PDF converter
├── references/                       # 参考文档 / References
│   ├── report_structure.md           # 报告结构模板 / Report structure template
│   ├── technical_analysis.md         # 伍朝辉技术体系 / Wu Zhaohui technical system
│   └── valuation_framework.md        # 估值框架 / Valuation framework
└── assets/                           # 资源目录 / Assets (optional)
```

---

## 📊 数据格式 / Data Format

图表生成脚本需要以下JSON数据格式 / The chart generator requires the following JSON data format:

```json
{
  "stock_name": "中粮资本 / COFCO Capital",
  "stock_code": "002423.SZ",
  "current_price": 9.62,
  "kline": [{"date": "08-25", "close": 9.62, "volume": 6140}],
  "financials": [{"period": "2025", "revenue": 95.9, "net_profit": 11.3}],
  "peers": [{"name": "中粮资本", "pe": 18.4, "pb": 0.96, "is_target": true}],
  "fibonacci": {"base_price": 9.30, "t1": 12.85, "t2": 13.95},
  "position": {"shares": 8000000, "cost_price": 9.61},
  "segments": [{"name": "保险", "revenue": 45.5, "profit": 8.5}],
  "risks": [{"category": "市场风险", "score": 5, "industry_avg": 6}]
}
```

完整示例请参考 `example_data.json` / See `example_data.json` for a complete example.

---

## 🎯 九大专家视角 / Nine Expert Perspectives

1. **GCCEO视角** - 全局战略决策者，宏观政策、产业周期、资金流向
2. **CFO视角** - 财务分析专家，财报解读、业绩拐点、财务风险
3. **CXO视角** - 运营与商业模式分析师，核心竞争力、成长逻辑
4. **超级股票操盘专家** - 量价关系、主力行为学、盘口语言、分时战法
5. **数字人行业专家** - 新兴产业、科技成长、行业轮动
6. **数字人个股专家** - 多维度精准画像、深度基本面研究
7. **财报分析专家** - 杜邦分析、现金流分析、企业质地评估
8. **麦肯锡战略咨询视角** - 结构化思维、行业格局、竞争壁垒
9. **摩根士丹利投行视角** - 机构投资者标准、估值建模、风险评估

---

## ⚠️ 免责声明 / Disclaimer

本Skill生成的报告仅供研究与决策辅助参考，**不构成任何投资建议**。股市有风险，投资需谨慎。报告基于公开信息生成，不保证准确性和完整性。投资者应自行判断并承担投资风险。

Reports generated by this Skill are for research and decision-making assistance only and **do not constitute any investment advice**. Stock market investment involves risks. Reports are generated based on public information and accuracy and completeness are not guaranteed. Investors should make their own judgments and bear investment risks.

---

## 📄 许可证 / License

MIT License - 详见 [LICENSE](LICENSE) 文件 / See [LICENSE](LICENSE) file for details.

---

## 🤝 贡献 / Contributing

欢迎提交Issue和Pull Request！/ Issues and Pull Requests are welcome!

---

## 👤 作者 / Author

**本 Skill 由 Wang Dongjie 王东杰 创作 / Created by Wang Dongjie**

资深复合型战略财务专家 · 上市公司资本运作操盘手 · 集团化财务管控与风险治理高级工程师
Senior Strategic Finance Expert · Listed Co. Capital Ops Lead · Group Finance Control & Risk Gov. Sr. Engineer

📧 Wdj_@163.com · 📱 13952453499

---

## 📞 联系方式 / Contact

如有问题或建议，请通过GitHub Issues联系 / For questions or suggestions, please contact via GitHub Issues.
