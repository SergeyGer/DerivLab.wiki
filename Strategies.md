# Strategy Library

| Strategy | Core idea | Best regime | Main risk |
|---|---|---|---|
| **Basis Trade** | Harvest synthetic futures basis / carry | Stable or contango carry | Convergence fails; carry disappears |
| **Covered Call** | Own spot, sell an OTM call | Flat to mildly bullish, stable vol | Upside capped; crash exposure remains |
| **Cash-Secured Put** | Sell a put backed by cash | Neutral to mildly bullish | Forced to buy into a falling market |
| **Long Straddle** | Buy call + put at the same strike | Volatility expansion, large move | Theta decay if the market stalls |
| **Iron Condor** | Sell a call spread + put spread | Range-bound, compressed vol | A breakout through either wing |

---

## Covered Call

Own one simulated lot of spot and sell an out-of-the-money call per lot. The
premium is credited immediately. If the call expires worthless, the shares remain
and the trade can be repeated. If the call finishes in the money, the shares are
called away economically and the engine re-buys them for the next cycle.

**Learn:** premium income, capped upside, assignment, and why strike distance
matters in volatile regimes.

---

## Cash-Secured Put

Sell a put while holding enough cash to buy the shares at the strike. The premium
is the compensation for accepting the obligation to buy lower.

**Learn:** the mirror image of a covered call, assignment risk, and the
difference between “getting paid to wait” and “catching a falling knife.”

---

## Long Straddle

Buy a call and a put at the same strike. The position profits from a large move
in either direction but pays theta while waiting.

**Learn:** vega, gamma, breakevens, and why a big move is not enough if implied
volatility was already expensive.

---

## Iron Condor

Sell a call spread and a put spread around the current spot. The position
collects premium if the market stays inside the wings.

**Learn:** defined risk, credit spreads, wing width, and the cost of being wrong
in a volatility shock.

---

## Basis Trade

Trade the synthetic futures basis across the curve. The desk is designed to be
close to delta-neutral and to harvest carry rather than direction.

**Learn:** contango, convergence, carry, and why a delta-neutral book can still
have tail risk.

---

## Parameters

| Parameter | Effect |
|---|---|
| `tenor_days` | Expiry window (30/60/90 days) |
| `strike_offset_pct` | Distance from spot / strike preset |
| `wing_width_pct` | Wing width for the iron condor |
| `basis_pct` | Synthetic annualized basis for the carry leg |
| `volatility_multiplier` | Stress or soften synthetic implied volatility |
| `fee_bps` | Flat transaction cost |
| `capital` | Starting capital and lot sizing |

---

## The AI Arena angle

The three rival desks use these same strategies. AlphaVanguard rotates between
premium selling, basis, and condors; VoltHawk chooses between straddles and
condors; BasisDyne is the structural carry desk. See [AI Agents](AI-Agents).
