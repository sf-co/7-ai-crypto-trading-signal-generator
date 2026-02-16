# AI-Powered Crypto Trading Signal Generator

```
This project is an AI-driven cryptocurrency trading signal generator that analyzes historical OHLCV market data to produce Buy, Sell, or Hold recommendations. It retrieves two years of daily price data for Cardano (ADA/USDT) using the CoinAPI REST API, processes and structures the data with Pandas, and constructs intelligent prompts for large language models to evaluate trend direction and price action. The system generates short-term, mid-term, and long-term trading signals based on real-time market context.

The solution integrates Python, Requests, Pandas, CoinAPI, OpenAI API (GPT-4o-mini), Ollama (LLaMA 3.2), Hugging Face Datasets, Tiktoken, dotenv, and IPython Markdown streaming to create an end-to-end automated analysis workflow. It demonstrates how financial data engineering and LLM-based reasoning can be combined to build an interactive AI trading assistant capable of streaming structured insights in real time.

```

# Git

```
echo "# 7-ai-crypto-trading-signal-generator" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/sf-co/7-ai-crypto-trading-signal-generator.git
git push -u origin main

```
