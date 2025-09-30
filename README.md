# PortfolioGPT: Multi-Agent Architecture for Autonomous Trade Recommendation

**Authors:** Shashwat Negi and Vaibhav Dhanuka

A sophisticated multi-agent trading framework that simulates real-world trading firms using specialized LLM-powered agents for comprehensive market analysis and autonomous trade recommendations.

## 🚀 Features

- **Multi-Agent Architecture**: Specialized agents for different aspects of trading
- **Real-time Analysis**: Market sentiment, news, technical indicators, and fundamentals
- **Risk Management**: Built-in portfolio risk assessment and management
- **Interactive CLI**: Easy-to-use command-line interface
- **Flexible Configuration**: Customizable LLM models and parameters

## 🏗️ Architecture

### Analyst Team

- **Fundamentals Analyst**: Company financials and performance metrics
- **Sentiment Analyst**: Social media and public sentiment analysis
- **News Analyst**: Global news and macroeconomic indicators
- **Technical Analyst**: Technical indicators (MACD, RSI) and price patterns

### Research Team

- **Bull Researcher**: Optimistic market analysis and opportunities
- **Bear Researcher**: Risk assessment and potential downsides

### Trading Team

- **Trader Agent**: Final trading decisions based on comprehensive analysis
- **Risk Manager**: Portfolio risk evaluation and strategy adjustment
- **Portfolio Manager**: Final approval/rejection of trading proposals

## 📦 Installation

### Prerequisites

- Python 3.13+
- OpenAI API key
- FinnHub API key

### Setup

1. **Clone the repository**

```bash
git clone <your-repo-url>
cd PortfolioGPT-main
```

2. **Create virtual environment**

```bash
conda create -n portfolioGPT python=3.13
conda activate portfolioGPT
```

3. **Install dependencies**

```bash
pip install -r requirements.txt
```

4. **Set up API keys**

```bash
export OPENAI_API_KEY=your_openai_key_here
export FINNHUB_API_KEY=your_finnhub_key_here
```

## 🎯 Quick Start

### CLI Usage

```bash
python -m cli.main
```

### Python Usage

```python
from portfolioGPT.graph.trading_graph import portfolioGPTGraph
from portfolioGPT.default_config import DEFAULT_CONFIG

# Initialize the trading agents
ta = portfolioGPTGraph(debug=True, config=DEFAULT_CONFIG.copy())

# Run analysis for a specific stock and date
_, decision = ta.propagate("AAPL", "2024-05-10")
print(decision)
```

### Custom Configuration

```python
# Create custom config
config = DEFAULT_CONFIG.copy()
config["deep_think_llm"] = "gpt-4o"
config["quick_think_llm"] = "gpt-4o-mini"
config["max_debate_rounds"] = 3
config["online_tools"] = True

# Initialize with custom settings
ta = portfolioGPTGraph(debug=True, config=config)
_, decision = ta.propagate("NVDA", "2024-05-10")
```

## 📊 Example Output

The framework generates comprehensive reports including:

- Market analysis and sentiment
- Technical indicators and patterns
- News impact assessment
- Risk evaluation
- Final trading recommendations

## ⚠️ Disclaimer

This framework is designed for research and educational purposes only. Trading performance may vary based on multiple factors including model selection, market conditions, and data quality. **This is not financial, investment, or trading advice.**

## 🤝 Contributing

We welcome contributions! Please feel free to:

- Report bugs
- Suggest new features
- Improve documentation
- Submit pull requests

## 📄 License

This project is open source. Please refer to the LICENSE file for details.

## 📞 Contact

**Shashwat Negi and Vaibhav Dhanuka**

For questions, suggestions, or collaboration opportunities, please reach out through the project repository.

---

*Built with LangGraph for flexibility and modularity. Powered by advanced LLMs for intelligent market analysis and autonomous trade recommendations.*
