# Architecture Overview - v206 Enhanced

## High-Level Design
Modular paper-only system with enhanced strategy (CMF, Force Index, ROC, volume profile POC proxies, refined volume weighting) and security layers (per-event key rotation, expanded redaction including newer chains and AI agents, stronger integrity, volume spike and continuity checks, and validation).

## Security Principles
Zero-trust: no hardcoded secrets, comprehensive redaction (exchanges, wallets, AI keys, L2/L3, modular DA, hardware, wallet connect, Hyperliquid/dYdX/Starknet/Base/Scroll), HMAC-Merkle audit logs with sequence integrity, rate limiting, circuit breakers, enhanced OHLC/volume validation, input sanitization.

Synthetic data default. Educational/research only.
