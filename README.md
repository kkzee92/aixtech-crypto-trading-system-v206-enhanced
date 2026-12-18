# AIxTech Crypto Trading System v206-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class, refined indicators (CMF proxy, Force Index proxy, Rate of Change proxy, enhanced volume profile POC proxy, refined multi-horizon adaptive weighting), advanced anomaly detection, and strengthened zero-trust cyber/data security architecture. Research and educational purposes only. Builds on v205 and prior + modular patterns from zeekiankok92.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over v205:

- Added Chaikin Money Flow (CMF) proxy for accumulation/distribution
- Added Force Index proxy for price-volume momentum
- Added Rate of Change (ROC) proxy for momentum acceleration
- Added Volume Profile Point of Control (POC) proxy for value area awareness
- Refined multi-horizon trend confluence with further adaptive weighting and volume influence
- Improved anomaly detection incorporating new indicators (CMF extremes, Force divergences, ROC spikes, POC deviations)
- Strengthened zero-trust security: expanded secret redaction (more L2s including Base/Scroll, modular DA, newer exchange/AI agent APIs), additional continuity and entropy-aware checks, refined AuditLog with event-type sensitivity and dual-hash integrity note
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
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Strategies
See [docs/trading-strategies.md](docs/trading-strategies.md).

## Security
See [SECURITY.md](SECURITY.md).

## Licence
MIT
