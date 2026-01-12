# GARCH / ARCH volatility modeling on SPY

This project implements a full ARCH/GARCH volatility modeling pipeline on SPY daily returns (2016–2026).

The notebook covers:
- Stationarity and ARCH effects
- ARCH, GARCH, GJR-GARCH models (Student-t)
- Model selection (AIC/BIC)
- Rolling-window volatility forecasting
- Out-of-sample evaluation (QLIKE, MSE)

Focus is on volatility dynamics, not return prediction.
