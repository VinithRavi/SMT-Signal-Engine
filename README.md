# SMT Signal Engine v4 — India Intraday | Hull Edition

A non-repainting TradingView indicator for **Nifty 50 / Bank Nifty / Sensex** (index *and*
options charts). It fuses **Smart-Money Concepts** (BOS, CHoCH, Order Blocks, Fair Value Gaps,
liquidity sweeps) with a **Hull Moving Average** trend engine, then prints a single graded
signal with ready-to-use **Entry / Stop-Loss / Target-1 / Target-2** levels — and fires
**sound alerts** for every event (entry, T1, T2, SL, trend flip).

> All signals confirm on **closed bars only → zero repainting.**

![Signal anatomy](docs/signal-anatomy.svg)

---

## Table of Contents
1. [Install (2 minutes)](#1-install-2-minutes)
2. [Recommended settings per timeframe](#2-recommended-settings-per-timeframe)
3. [How to read a signal](#3-how-to-read-a-signal)
4. [The dashboard](#4-the-dashboard)
5. [Setting up sound alerts (the important part)](#5-setting-up-sound-alerts)
6. [Signal filters explained](#6-signal-filters-explained)
7. [Use cases / playbook](#7-use-cases--playbook)
8. [FAQ & troubleshooting](#8-faq--troubleshooting)
9. [Disclaimer](#9-disclaimer)

---

## 1. Install (2 minutes)

1. Open [TradingView](https://www.tradingview.com/) → open any chart (e.g. **NIFTY**, 5-minute).
2. Bottom panel → **Pine Editor**.
3. Delete the template, then **paste the full contents** of
   [`SMT_Signal_Engine_v4.pine`](SMT_Signal_Engine_v4.pine).
4. Click **Save** → give it a name → click **Add to chart**.
5. You should see the Hull ribbon, zone boxes, and the dashboard (top-right). Done.

---

## 2. Recommended settings per timeframe

Open the indicator **⚙ settings** to change these.

| Use style | Chart TF | HMA Fast | HMA Slow | Pivot LB | Notes |
|-----------|----------|----------|----------|----------|-------|
| **Scalp** | 1m / 3m / 5m | 21 | 42 | 5 | Default. Faster, noisier. |
| **Intraday** | 15m | 34 | 68 | 10 | Cleaner, fewer-but-stronger signals. **Our backtest edge lives here.** |

> On **low-priced option charts** (premium < ₹100) raise **Min FVG Size** to `0.5×ATR` to cut
> micro-gap clutter (see [§6](#6-signal-filters-explained)).

---

## 3. How to read a signal

When a setup completes, the indicator prints **one label** under (BUY) or above (SELL) the bar:

```
⚡ BUY PRIME  |  Risk 1.0%
Entry : 116.65
SL    : 108.20  (-8 pts)
T1    : 129.30  (+13 pts | 1.5R)
T2    : 142.00  (+25 pts | 3.0R)
~Rs 4 opt. premium shift (est.)
```

and draws **4 horizontal lines** that extend to the right:

| Line | Colour | Meaning |
|------|--------|---------|
| **Entry** | white dotted | The close that triggered the signal |
| **SL** | solid red | Stop-loss — anchored to the OB/FVG zone − ATR buffer |
| **T1** | green dashed | Target 1 (default 1.5× risk) — book partial, trail SL to entry |
| **T2** | yellow dashed | Target 2 (default 3.0× risk) — full exit |

### Signal grades (quality, high → low)

| Grade | Icon | Required confluence |
|-------|------|---------------------|
| **PRIME** | ⚡ | BOS **+** CHoCH **+** OB/FVG **+** liquidity sweep **+** near PDH/PDL |
| **STRONG** | ★ | BOS **+** CHoCH **+** OB/FVG |
| **STANDARD** | ◎ | CHoCH **+** OB/FVG (no BOS) — *OFF by default, noisy* |

Trade **PRIME** and **STRONG**. Enable **STANDARD** only when you want more setups and accept
lower win-rate.

---

## 4. The dashboard

Top-right panel, live-updating:

| Row | Tells you |
|-----|-----------|
| **HMA Bias** | Current trend direction (▲ Bull / ▼ Bear) |
| **BOS** | Recent Break of Structure direction |
| **CHoCH** | Change of Character + how many bars ago |
| **Liq Sweep** | Whether buy-side (BSL) or sell-side (SSL) liquidity was just swept |
| **RSI** | Live RSI + `OB` (overbought) / `OS` (oversold) / `OK` |
| **Last Signal** | The most recent fired signal & grade |
| **Trade** | Live status of the open trade — see below |

The **Trade** row walks through the life of a position:
`▲ BUY — in trade` → `▲ ✓T1 → T2 open` → `▲ ✓✓ T2 done` *(or)* `▲ ✗ SL hit`.

---

## 5. Setting up sound alerts

This is what gives you a **distinct sound for every event** so you never miss a move.

### One-time setup
1. Click the **alarm-clock icon** (top toolbar) → **Create Alert**.
2. **Condition** → choose `SMT-Sig-v4` → pick **one** event name from the list below.
3. Go to the **Notifications** tab → tick **Play sound** → choose a tone & duration.
4. Click **Create**. Repeat for each event you care about.

> Tip: Create alerts on the **15m NIFTY** chart and leave that tab open during market hours.

### The 18 alert events & recommended sounds

| Event name in dropdown | Suggested sound | When it fires |
|------------------------|-----------------|---------------|
| `⚡ PRIME BUY` / `⚡ PRIME SELL` | **Long Bell** (loud) | Highest-confluence entry |
| `★ STRONG BUY` / `★ STRONG SELL` | **Bell** | High-confluence entry |
| `◎ STANDARD BUY` / `◎ STANDARD SELL` | **Ding** | Lower-confluence entry |
| `✓ T1 Hit — Buy` / `✓ T1 Hit — Sell` | **Chirp** | Target 1 reached → book partial |
| `✓✓ T2 Hit — Buy` / `✓✓ T2 Hit — Sell` | **Ding Ding** | Target 2 reached → full exit |
| `✗ SL Hit — Buy` / `✗ SL Hit — Sell` | **Buzz** | Stop-loss reached → trade closed |
| `🔀 HMA Flip — Bullish` / `🔀 HMA Flip — Bearish` | **Ping** | Trend direction changed |
| `CHoCH Bullish` / `CHoCH Bearish` | **Notification** | Early structure shift (pre-entry warning) |
| `Sweep — BSL` / `Sweep — SSL` | **Notification** | Liquidity grab (pre-entry warning) |

**Minimum recommended set for hands-free trading** (6 alerts):
`⚡ PRIME BUY`, `⚡ PRIME SELL`, `★ STRONG BUY`, `★ STRONG SELL`, `✓✓ T2 Hit` (both), `✗ SL Hit` (both).

> **Spoken alerts:** TradingView's built-in sounds are tones, not speech. For a spoken
> *"Target one hit"* voice, set the alert's **Notify** to a webhook or use a browser
> text-to-speech extension that reads the on-screen alert text — the alert **message**
> already contains a full sentence (e.g. *"T1 TARGET HIT (BUY)…"*) for that purpose.

---

## 6. Signal filters explained

Found under the **⚙ → "Signal Filters"** group. Defaults are tuned to cut noise while staying
faithful to the original logic.

| Filter | Default | What it does | Raise / enable when… |
|--------|---------|--------------|----------------------|
| **RSI Range Filter** | ON | Blocks buys when RSI ≥ 65, sells when RSI ≤ 35 — stops chasing extremes | Keep ON |
| **Candle Body Filter** | ON | Entry candle body must be ≥ 25% of its range — drops dojis/indecision | Keep ON |
| **Min FVG Size ×ATR** | 0.3 | FVG must be ≥ 0.3 ATR wide to be drawn/used — kills micro-gaps | Raise to **0.5** on low-premium options |
| **Max FVG Age (bars)** | 30 | Only fresh FVGs (≤ 30 bars old) can trigger entries | Lower for faster markets |
| **Volume Confirm** | OFF | Entry bar volume must beat its 20-bar average | Turn ON for extra conviction |
| **Min BOS Displacement ×ATR** | 0.0 | Break must clear the swing by N ATRs to count as a real BOS | Set **0.3** to demand strong breaks |

> Setting every filter to its loosest (`0` / OFF) reproduces the original v3 behaviour exactly.

---

## 7. Use cases / playbook

### A. Hands-free scalping (5m index)
- TF 5m, defaults. Set alerts for **PRIME/STRONG buy+sell**, **T2**, **SL**.
- On entry alert → buy the ATM option in your broker. On T1 chirp → sell half. On T2/SL → close.

### B. Selective intraday (15m)
- TF 15m, HMA 34/68, Pivot 10. Trade **PRIME only** (disable STRONG/STANDARD toggles).
- Fewer signals, higher quality — matches the validated backtest edge on 15m.

### C. Trading the option premium directly
- Apply the indicator **on the option's own chart** (as in the sample images).
- Raise **Min FVG Size** to `0.5` (option ATR is small). Entry/SL/T1/T2 are in **premium points**;
  the label's `~Rs … premium shift` is a rough rupee estimate.

### D. Early-warning mode (no auto-entries)
- Disable all entry grades; keep only **CHoCH** and **Sweep** alerts on **Notification** sound.
- You get a heads-up *before* a full setup forms, then decide manually.

### E. Trend-flip awareness
- Add the two **HMA Flip** alerts (Ping). Useful to exit a discretionary position the moment the
  Hull ribbon changes colour, even without a formal SL hit.

---

## 8. FAQ & troubleshooting

**Q. No signals appear.**
Signals only fire inside session windows (09:30–15:00 IST) and need full confluence. Enable
**STANDARD** and/or loosen filters to see more. Check the dashboard — if HMA/BOS/CHoCH disagree,
no signal is correct behaviour.

**Q. Too many FVG boxes / chart is cluttered.**
Raise **Min FVG Size ×ATR** (e.g. 0.5), set **FVG Display = "Unmitigated Only"**, or **"Hide"**.

**Q. Does it repaint?**
No. Every condition uses confirmed/closed bars (`close[1]`, pivots with lookback). What you see
historically is what you'd have seen live.

**Q. T1/T2/SL markers didn't show.**
They appear only while a trade is "active". Make sure **Show T1/T2/SL Hit Markers** (Trade
Tracking group) is ON, and that a signal actually fired first.

**Q. Can I get a real spoken voice?**
TradingView plays tones, not speech, natively. The alert **messages** are written as full
sentences so a TTS browser extension or a webhook → voice service can read them aloud. See the
note in [§5](#5-setting-up-sound-alerts).

---

## 9. Disclaimer

This indicator is an educational / decision-support tool. It is **not** investment advice and
does **not** place orders. Options trading carries substantial risk of loss. Backtested edge is
**not** a guarantee of future results. Always use position sizing and your own judgement.
