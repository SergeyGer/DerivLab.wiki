# Glossary

| Term | Meaning |
|---|---|
| **Delta (Δ)** | Spot exposure. A delta of 100 behaves like owning 100 shares; a short call has negative delta. |
| **Gamma (Γ)** | How fast delta changes when spot moves. High gamma makes short-dated short options twitchy. |
| **Theta (Θ)** | Time decay per calendar day. Long options pay it; short options collect it. |
| **Vega (ν)** | Sensitivity to implied volatility. Long options are long vega; short options are short vega. |
| **Rho (ρ)** | Sensitivity to interest rates. |
| **Historical volatility** | Backward-looking standard deviation of daily log returns, annualized over 30 days. |
| **Implied volatility** | The volatility input that makes an option price match a market price. In DerivLab it is synthesized from HV. |
| **Contango** | Futures trade above spot because of carry and expectations. |
| **Basis** | The difference between the futures price and the spot price. |
| **Assignment** | The short option is exercised. A put assignment buys shares at the strike; a call assignment sells them. |
| **Roll** | Close an expiring option and open a new one with a different strike or expiry. |
| **Max drawdown** | The deepest peak-to-trough decline in portfolio value. |
| **Sharpe ratio** | Excess return divided by total volatility, annualized. |
| **Sortino ratio** | Like Sharpe, but only downside volatility is penalized. |
| **Calmar ratio** | Annualized return divided by maximum drawdown. |
| **Covered call** | Long spot plus a short call. Premium income with capped upside. |
| **Cash-secured put** | Short put backed by enough cash to buy the shares at the strike. |
| **Iron condor** | Short call spread plus short put spread; defined risk, range-bound thesis. |
| **Synthetic option chain** | Option prices generated from a model rather than quoted by an exchange. |
| **Look-ahead bias** | Using future information in a historical decision. DerivLab’s AI context is strictly pre-scenario. |
