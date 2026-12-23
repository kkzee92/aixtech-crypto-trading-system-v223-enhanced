# AIxTech Crypto Trading System v223-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class, refined indicators (Stochastic RSI proxy, enhanced VWAP deviation proxy, improved multi-horizon confluence with adaptive regime weighting and volume-price), advanced anomaly detection, and strengthened zero-trust cyber/data security architecture. Research and educational purposes only. Builds on v222 and prior + modular patterns from zeekiankok92.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over v222:

- Added Stochastic RSI proxy for better momentum confirmation and overbought/oversold detection
- Added enhanced VWAP deviation proxy for volume-weighted price fair value confluence
- Refined multi-horizon trend confluence with further adaptive weighting, regime awareness, and volume-price influence incorporating new proxies
- Improved anomaly detection incorporating new indicators (StochRSI extremes, VWAP deviations)
- Strengthened zero-trust security: expanded secret redaction (more AI-agent, RWA, restaking, modular DA, newer L2/L3, Grok/xAI, abstract/solana-svm, trading-bot, yield/perp, and current model patterns), tighter volume entropy, continuity, and spike checks
- Synthetic data mode by default for CI and safe development
- Modular structure for extensibility, inspired by zeekiankok92 AI harness patterns

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m crypto_trading demo
PYTHONPATH=src python -m crypto_trading demo --asset-class defi
PYTHONPATH=src python -m crypto_trading demo --asset-class perp
PYTHONPATH=src python -m crypto_trading demo --asset-class layer2
PYTHONPATH=src python -m crypto_trading demo --asset-class meme
PYTHONPATH=src python -m crypto_trading demo --asset-class high_vol
PYTHONPATH=src python -m crypto_trading demo --asset-class ai
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Strategies
See [docs/trading-strategies.md](docs/trading-strategies.md).

## Security
See [SECURITY.md](SECURITY.md).

## Licence
MIT
