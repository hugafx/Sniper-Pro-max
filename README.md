# AutoTrade Pro 1.9 — Final Sniper / Boom & Crash

This package is signal-only. It connects to Deriv's public market-data WebSocket with no authentication, discovers Boom/Crash symbols, streams live ticks, builds M1/M5/M15 candles, and can request historical candles for paper backtesting.

Strategy framework:
HTF bias -> liquidity sweep -> MSS/CHOCH -> displacement -> FVG -> OTE/Premium-Discount -> session filter -> 85/100 -> 2R -> signal lock.

Important:
- No broker login.
- No account balance access.
- No buy/sell execution.
- Backtest is a simplified deterministic candle test of the objective structure conditions. It is not proof of profitability.
- OTE and some discretionary confirmations remain explicit/manual gates in this version; they are not falsely represented as perfectly inferred from raw ticks.
- Boom/Crash are synthetic indices and do not follow normal London/NY market hours. The session filter is therefore configurable rather than treated as a real market-open condition.

Install: host the files on HTTPS (GitHub Pages works), open the site in Chrome, then use Add to Home screen / Install App.
