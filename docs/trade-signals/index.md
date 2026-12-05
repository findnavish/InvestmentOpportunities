---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-05 00:59 UTC (Fri Dec 04, 07:59 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Fri 19:59) · Tokyo 🔴 closed (Sat 09:59) · Korea 🔴 closed (Sat 09:59) · Hong Kong 🔴 closed (Sat 08:59) · Xetra 🔴 closed (Sat 01:59) · Euronext Amsterdam 🔴 closed (Sat 01:59)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$822,943** | $399,360 (49%) | $423,583 (51%) | -17.71% | -75.67% | 🔴 Risk-off (-14.9%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $822,943), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| ADD | **NVDA**<br><small>NVIDIA</small> | 336 | 138.63 USD | $46,580 | Queued · NYSE/Nasdaq closed | analyst α +0.85 · quality +0.21 |
| ADD | **AMAT**<br><small>Applied Materials</small> | 84 | 321.40 USD | $26,998 | Queued · NYSE/Nasdaq closed | analyst α +0.48 · trend -0.10 |
| TRIM | **TSM**<br><small>TSMC</small> | 62 | 358.51 USD | $22,228 | Queued · NYSE/Nasdaq closed | quality +0.28 · analyst α -0.23 |
| ADD | **MRVL**<br><small>Marvell Technology</small> | 78 | 151.84 USD | $11,844 | Queued · NYSE/Nasdaq closed | analyst α +0.27 · momentum +0.17 · ⚠️ rich valuation |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +3.13 | **MU**<br><small>Micron Technology</small> | 727.11 USD | +109% | +9.2% | +240% | -7% | 48 | +0.12 | 9.8% → 10.0% | – | analyst α +0.55 · momentum +0.53 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.91 | **NVDA**<br><small>NVIDIA</small> | 138.63 USD | +136% | +16.1% | +12% | -31% | 35 | +0.47 | 4.3% → 10.0% | ADD 336 | analyst α +0.85 · quality +0.21 |
| 🟢🟢 Strong Buy | +1.54 | **SK hynix**<br><small>000660.KS</small> | 1,249,000 KRW | – | +0.0% | +119% | -18% | 51 | +0.62 | 4.7% → 5.7% | – | quality +0.33 · momentum +0.30 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.21 | **AMAT**<br><small>Applied Materials</small> | 321.40 USD | +99% | +7.3% | +38% | -28% | 42 | +0.03 | 3.0% → 6.3% | ADD 84 | analyst α +0.48 · trend -0.10 |
| 🟢🟢 Strong Buy | +0.83 | **MRVL**<br><small>Marvell Technology</small> | 151.84 USD | +94% | +5.3% | +60% | -21% | 45 | -0.12 | 1.8% → 3.3% | ADD 78 | analyst α +0.27 · momentum +0.17 · ⚠️ rich valuation |
| 🟢 Buy | +0.51 | **LRCX**<br><small>Lam Research</small> | 196.40 USD | +91% | +5.1% | +39% | -30% | 43 | +0.02 | 3.2% → 2.9% | – | analyst α +0.23 · trend -0.14 |
| 🟢 Buy | +0.42 | **Advantest**<br><small>6857.T</small> | 27,965 JPY | +53% | -4.7% | +42% | -5% | 47 | +0.33 | 2.1% → 1.7% | – | analyst α -0.27 · quality +0.16 · ⚠️ rich valuation |
| 🟢 Buy | +0.40 | **ASX**<br><small>ASE Technology</small> | 34.18 USD | +49% | -2.5% | +146% | -2% | 49 | -0.68 | 2.0% → 2.3% | – | momentum +0.41 · quality -0.28 · ⚠️ rich valuation |
| 🟢 Buy | +0.38 | **TSM**<br><small>TSMC</small> | 358.51 USD | +54% | -3.6% | +35% | -11% | 44 | +0.58 | 5.5% → 2.8% | TRIM 62 | quality +0.28 · analyst α -0.23 |
| ⚪ Hold | +0.11 | **AMD**<br><small>Advanced Micro Devices</small> | 450.63 USD | +37% | -8.9% | +125% | +2% | 46 | -0.15 | 0.0% → 0.0% | – | analyst α -0.41 · momentum +0.35 |
| ⚪ Hold | +0.07 | **KLAC**<br><small>KLA Corp</small> | 145.67 USD | +60% | -2.1% | +24% | -20% | 48 | +0.51 | 2.7% → 2.7% | – | quality +0.24 · analyst α -0.12 |
| ⚪ Hold | +0.06 | **Samsung**<br><small>005930.KS</small> | 188,800 KRW | – | +0.0% | +114% | -21% | 45 | -0.26 | 8.0% → 8.0% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.03 | **ASML**<br><small>ASML Holding</small> | 1,322.96 USD | +58% | -2.9% | +32% | -17% | 41 | +0.42 | 1.9% → 1.9% | – | analyst α -0.19 · quality +0.18 |
| ⚪ Hold | +0.02 | **Infineon**<br><small>IFX.DE</small> | 46.83 EUR | +85% | +3.3% | +23% | -19% | 47 | -0.04 | 2.4% → 2.4% | – | analyst α +0.15 · momentum -0.10 |
| ⚪ Hold | -0.01 | **Tokyo Electron**<br><small>8035.T</small> | 8,476 JPY | +80% | +2.5% | +37% | -19% | 45 | -0.28 | 0.0% → 0.0% | – | quality -0.18 · analyst α +0.12 |
| ⚪ Hold | -0.15 | **GFS**<br><small>GlobalFoundries</small> | 38.61 USD | +97% | +6.6% | +6% | -29% | 45 | -0.21 | 0.0% → 0.0% | – | analyst α +0.36 · momentum -0.17 |
| ⚪ Hold | -0.15 | **INTC**<br><small>Intel</small> | 58.47 USD | +99% | +6.7% | +33% | -34% | 43 | -0.62 | 0.0% → 0.0% | – | analyst α +0.41 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | -0.23 | **TXN**<br><small>Texas Instruments</small> | 282.09 USD | +15% | -13.0% | +74% | +6% | 48 | +0.24 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.25 |
| ⚪ Hold | -0.23 | **ARM**<br><small>Arm Holdings</small> | 161.29 USD | +79% | +0.3% | +38% | -32% | 40 | +0.04 | 0.0% → 0.0% | – | trend -0.21 · momentum +0.07 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.42 | **QCOM**<br><small>Qualcomm</small> | 161.95 USD | +20% | -12.1% | +1% | -5% | 45 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴 Sell | -0.50 | **ASMI**<br><small>ASM.AS</small> | 631.20 EUR | +79% | +1.9% | +15% | -22% | 43 | -0.10 | 0.0% → 0.0% | – | momentum -0.12 · trend -0.07 |
| 🔴 Sell | -0.62 | **TER**<br><small>Teradyne</small> | 235.56 USD | +90% | +4.8% | +29% | -32% | 44 | -0.31 | 0.0% → 0.0% | – | quality -0.21 · analyst α +0.19 |
| 🔴 Sell | -0.65 | **Disco**<br><small>6146.T</small> | 45,850 JPY | +78% | +2.3% | -12% | -28% | 49 | +0.06 | 0.0% → 0.0% | – | momentum -0.30 · trend -0.09 |
| 🔴 Sell | -0.68 | **AVGO**<br><small>Broadcom</small> | 316.91 USD | +68% | -0.3% | -14% | -14% | 46 | +0.26 | 0.0% → 0.0% | – | momentum -0.35 · quality +0.11 |
| 🔴🔴 Strong Sell | -0.91 | **ENTG**<br><small>Entegris</small> | 159.51 USD | +9% | -15.1% | +66% | +13% | 56 | -0.02 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.32 |
| 🔴🔴 Strong Sell | -0.95 | **SNPS**<br><small>Synopsys</small> | 406.35 USD | +40% | -7.1% | -1% | -8% | 40 | +0.14 | 0.0% → 0.0% | – | analyst α -0.31 · momentum -0.23 |
| 🔴🔴 Strong Sell | -1.08 | **CDNS**<br><small>Cadence Design Systems</small> | 292.48 USD | +39% | -7.4% | -2% | -11% | 40 | +0.31 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.26 |
| 🔴🔴 Strong Sell | -1.25 | **AMKR**<br><small>Amkor Technology</small> | 33.31 USD | +129% | +14.4% | -18% | -40% | 44 | -1.00 | 0.0% → 0.0% | – | analyst α +0.66 · quality -0.43 |
| 🔴🔴 Strong Sell | -1.27 | **Shin-Etsu**<br><small>4063.T</small> | 5,950 JPY | +30% | -9.2% | +30% | -7% | 55 | -0.20 | 0.0% → 0.0% | – | analyst α -0.48 · trend +0.12 |
| 🔴🔴 Strong Sell | -1.52 | **SMIC**<br><small>0981.HK</small> | 50.85 HKD | +89% | +5.8% | -31% | -21% | 51 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · quality -0.33 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +3.13"
    Within rebalance band of target 10.0%: no trade. Analyst target 1,520.02 USD vs 727.11 USD (+109%, 46 analysts); de-biased α +9.2% vs CAPM hurdle 14.0%. Downtrend -7% vs 200-day avg; 12-1 mom +240%; RSI 48. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.91"
    **ADD 336 sh** → target 10.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 138.63 USD (+136%, 59 analysts); de-biased α +16.1% vs CAPM hurdle 13.9%. Downtrend -31% vs 200-day avg; 12-1 mom +12%; RSI 35. Quality z +0.47 (ROE 101%).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.54"
    Within rebalance band of target 5.7%: no trade. No reliable analyst target: α set to 0. Downtrend -18% vs 200-day avg; 12-1 mom +119%; RSI 51. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.21"
    **ADD 84 sh** → target 6.3% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 638.94 USD vs 321.40 USD (+99%, 36 analysts); de-biased α +7.3% vs CAPM hurdle 11.6%. Downtrend -28% vs 200-day avg; 12-1 mom +38%; RSI 42. Quality z +0.03 (ROE 36%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.83"
    **ADD 78 sh** → target 3.3% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 293.88 USD vs 151.84 USD (+94%, 43 analysts); de-biased α +5.3% vs CAPM hurdle 14.1%. Downtrend -21% vs 200-day avg; 12-1 mom +60%; RSI 45. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.51"
    Within rebalance band of target 2.9%: no trade. Analyst target 375.06 USD vs 196.40 USD (+91%, 31 analysts); de-biased α +5.1% vs CAPM hurdle 12.6%. Downtrend -30% vs 200-day avg; 12-1 mom +39%; RSI 43. Quality z +0.02 (ROE 65%).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.42"
    Within rebalance band of target 1.7%: no trade. Analyst target 42,686 JPY vs 27,965 JPY (+53%, 21 analysts); de-biased α -4.7% vs CAPM hurdle 13.4%. Downtrend -5% vs 200-day avg; 12-1 mom +42%; RSI 47. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "ASX (ASX) — 🟢 Buy, score +0.40"
    Within rebalance band of target 2.3%: no trade. Analyst target 51.00 USD vs 34.18 USD (+49%, 1 analysts); de-biased α -2.5% vs CAPM hurdle 11.9%. Downtrend -2% vs 200-day avg; 12-1 mom +146%; RSI 49. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? success "TSM (TSM) — 🟢 Buy, score +0.38"
    **TRIM 62 sh** → target 2.8% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 552.26 USD vs 358.51 USD (+54%, 20 analysts); de-biased α -3.6% vs CAPM hurdle 10.8%. Downtrend -11% vs 200-day avg; 12-1 mom +35%; RSI 44. Quality z +0.58 (ROE 35%).

??? note "AMD (AMD) — ⚪ Hold, score +0.11"
    Hold zone: not owned, no entry. Analyst target 619.51 USD vs 450.63 USD (+37%, 50 analysts); de-biased α -8.9% vs CAPM hurdle 14.9%. Uptrend +2% vs 200-day avg; 12-1 mom +125%; RSI 46. Quality z -0.15 (ROE 7%).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.07"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 145.67 USD (+60%, 26 analysts); de-biased α -2.1% vs CAPM hurdle 11.1%. Downtrend -20% vs 200-day avg; 12-1 mom +24%; RSI 48. Quality z +0.51 (ROE 87%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.06"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -21% vs 200-day avg; 12-1 mom +114%; RSI 45. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "ASML (ASML) — ⚪ Hold, score +0.03"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,322.96 USD (+58%, 16 analysts); de-biased α -2.9% vs CAPM hurdle 12.3%. Downtrend -17% vs 200-day avg; 12-1 mom +32%; RSI 41. Quality z +0.42 (ROE 50%).

??? note "Infineon (IFX.DE) — ⚪ Hold, score +0.02"
    Hold zone: keep any existing position, no new money. Analyst target 86.74 EUR vs 46.83 EUR (+85%, 23 analysts); de-biased α +3.3% vs CAPM hurdle 14.1%. Downtrend -19% vs 200-day avg; 12-1 mom +23%; RSI 47. Quality z -0.04 (ROE 6%).

??? note "Tokyo Electron (8035.T) — ⚪ Hold, score -0.01"
    Hold zone: not owned, no entry. Analyst target 15,275 JPY vs 8,476 JPY (+80%, 23 analysts); de-biased α +2.5% vs CAPM hurdle 12.8%. Downtrend -19% vs 200-day avg; 12-1 mom +37%; RSI 45. Quality z -0.28 (ROE 29%).

??? note "GFS (GFS) — ⚪ Hold, score -0.15"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 38.61 USD (+97%, 22 analysts); de-biased α +6.6% vs CAPM hurdle 12.4%. Downtrend -29% vs 200-day avg; 12-1 mom +6%; RSI 45. Quality z -0.21 (ROE 8%).

??? note "INTC (INTC) — ⚪ Hold, score -0.15"
    Hold zone: not owned, no entry. Analyst target 116.37 USD vs 58.47 USD (+99%, 43 analysts); de-biased α +6.7% vs CAPM hurdle 14.0%. Downtrend -34% vs 200-day avg; 12-1 mom +33%; RSI 43. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? note "TXN (TXN) — ⚪ Hold, score -0.23"
    Hold zone: not owned, no entry. Analyst target 324.71 USD vs 282.09 USD (+15%, 31 analysts); de-biased α -13.0% vs CAPM hurdle 10.8%. Uptrend +6% vs 200-day avg; 12-1 mom +74%; RSI 48. Quality z +0.24 (ROE 30%).

??? note "ARM (ARM) — ⚪ Hold, score -0.23"
    Hold zone: not owned, no entry. Analyst target 288.70 USD vs 161.29 USD (+79%, 40 analysts); de-biased α +0.3% vs CAPM hurdle 19.6%. Downtrend -32% vs 200-day avg; 12-1 mom +38%; RSI 40. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.42"
    Avoid: not owned. Analyst target 194.13 USD vs 161.95 USD (+20%, 30 analysts); de-biased α -12.1% vs CAPM hurdle 11.9%. Downtrend -5% vs 200-day avg; 12-1 mom +1%; RSI 45. Quality z +0.70 (ROE 23%).

??? failure "ASMI (ASM.AS) — 🔴 Sell, score -0.50"
    Avoid: not owned. Analyst target 1,128.53 EUR vs 631.20 EUR (+79%, 19 analysts); de-biased α +1.9% vs CAPM hurdle 13.2%. Downtrend -22% vs 200-day avg; 12-1 mom +15%; RSI 43. Quality z -0.10 (ROE 19%).

??? failure "TER (TER) — 🔴 Sell, score -0.62"
    Avoid: not owned. Analyst target 446.47 USD vs 235.56 USD (+90%, 15 analysts); de-biased α +4.8% vs CAPM hurdle 12.3%. Downtrend -32% vs 200-day avg; 12-1 mom +29%; RSI 44. Quality z -0.31 (ROE 20%).

??? failure "Disco (6146.T) — 🔴 Sell, score -0.65"
    Avoid: not owned. Analyst target 81,730 JPY vs 45,850 JPY (+78%, 20 analysts); de-biased α +2.3% vs CAPM hurdle 11.5%. Downtrend -28% vs 200-day avg; 12-1 mom -12%; RSI 49. Quality z +0.06 (ROE 25%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.68"
    Avoid: not owned. Analyst target 531.31 USD vs 316.91 USD (+68%, 47 analysts); de-biased α -0.3% vs CAPM hurdle 11.2%. Downtrend -14% vs 200-day avg; 12-1 mom -14%; RSI 46. Quality z +0.26 (ROE 31%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -0.91"
    Avoid: not owned. Analyst target 173.36 USD vs 159.51 USD (+9%, 11 analysts); de-biased α -15.1% vs CAPM hurdle 11.0%. Uptrend +13% vs 200-day avg; 12-1 mom +66%; RSI 56. Quality z -0.02 (ROE 6%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -0.95"
    Avoid: not owned. Analyst target 569.78 USD vs 406.35 USD (+40%, 26 analysts); de-biased α -7.1% vs CAPM hurdle 10.3%. Downtrend -8% vs 200-day avg; 12-1 mom -1%; RSI 40. Quality z +0.14 (ROE 7%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -1.08"
    Avoid: not owned. Analyst target 405.47 USD vs 292.48 USD (+39%, 26 analysts); de-biased α -7.4% vs CAPM hurdle 10.0%. Downtrend -11% vs 200-day avg; 12-1 mom -2%; RSI 40. Quality z +0.31 (ROE 22%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -1.25"
    Avoid: not owned. Analyst target 76.40 USD vs 33.31 USD (+129%, 10 analysts); de-biased α +14.4% vs CAPM hurdle 14.0%. Downtrend -40% vs 200-day avg; 12-1 mom -18%; RSI 44. Quality z -1.00 (ROE 9%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.27"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,950 JPY (+30%, 17 analysts); de-biased α -9.2% vs CAPM hurdle 10.8%. Downtrend -7% vs 200-day avg; 12-1 mom +30%; RSI 55. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.52"
    Avoid: not owned. Analyst target 95.99 HKD vs 50.85 HKD (+89%, 21 analysts); de-biased α +5.8% vs CAPM hurdle 7.3%. Downtrend -21% vs 200-day avg; 12-1 mom -31%; RSI 51. Quality z -0.99 (ROE 3%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 111 | 727.11 USD | $80,709 | 9.8% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 188,800 KRW | $65,603 | 8.0% | Hold |
| TSM | TSMC | 127 | 358.51 USD | $45,531 | 5.5% | Buy |
| 000660.KS | SK hynix | 41 | 1,249,000 KRW | $38,851 | 4.7% | Strong Buy |
| NVDA | NVIDIA | 257 | 138.63 USD | $35,628 | 4.3% | Strong Buy |
| LRCX | Lam Research | 136 | 196.40 USD | $26,711 | 3.2% | Buy |
| AMAT | Applied Materials | 77 | 321.40 USD | $24,748 | 3.0% | Strong Buy |
| KLAC | KLA Corp | 150 | 145.67 USD | $21,850 | 2.7% | Hold |
| IFX.DE | Infineon Technologies | 383 | 46.83 EUR | $19,426 | 2.4% | Hold |
| 6857.T | Advantest | 100 | 27,965 JPY | $17,401 | 2.1% | Buy |
| ASX | ASE Technology | 470 | 34.18 USD | $16,065 | 2.0% | Buy |
| ASML | ASML Holding | 12 | 1,322.96 USD | $15,876 | 1.9% | Hold |
| MRVL | Marvell Technology | 100 | 151.84 USD | $15,184 | 1.8% | Strong Buy |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
| 2026-12-04 09:10 UTC | TRIM | IFX.DE | -95 | 46.25 | $4,748 |
| 2026-12-03 16:35 UTC | ADD | AMAT | 19 | 347.93 | $6,611 |
| 2026-12-03 16:35 UTC | TRIM | MRVL | -71 | 162.73 | $11,554 |
| 2026-12-03 16:35 UTC | TRIM | ASX | -194 | 36.01 | $6,985 |
| 2026-12-02 13:53 UTC | ADD | IFX.DE | 143 | 45.52 | $7,068 |
| 2026-12-01 16:07 UTC | BUY (new) | NVDA | 257 | 159.06 | $40,877 |
| 2026-12-01 16:07 UTC | ADD | IFX.DE | 113 | 44.88 | $5,513 |
| 2026-12-01 16:07 UTC | ADD | MU | 47 | 711.21 | $33,427 |
| 2026-12-01 16:07 UTC | BUY (new) | ASML | 12 | 1,314.88 | $15,779 |
| 2026-12-01 16:07 UTC | TRIM | AMAT | -88 | 337.00 | $29,656 |
| 2026-12-01 16:07 UTC | SELL (exit) | TER | -123 | 244.78 | $30,109 |
| 2026-12-01 16:07 UTC | TRIM | ASX | -346 | 34.81 | $12,044 |
| 2026-12-01 16:07 UTC | TRIM | MRVL | -430 | 152.38 | $65,523 |
| 2026-12-01 16:07 UTC | SELL (exit) | INTC | -595 | 61.45 | $36,566 |
| 2026-11-23 12:44 UTC | TRIM | IFX.DE | -147 | 47.12 | $7,589 |
| 2026-11-20 20:22 UTC | ADD | INTC | 365 | 52.70 | $19,236 |
| 2026-11-20 20:22 UTC | ADD | MRVL | 353 | 123.14 | $43,470 |
| 2026-11-20 20:22 UTC | ADD | ASX | 205 | 26.54 | $5,441 |
| 2026-11-20 20:22 UTC | ADD | TER | 88 | 204.82 | $18,024 |
| 2026-11-20 20:22 UTC | ADD | LRCX | 78 | 183.03 | $14,277 |
| 2026-11-20 20:22 UTC | ADD | AMAT | 62 | 303.82 | $18,837 |
| 2026-11-20 20:22 UTC | TRIM | MU | -52 | 596.09 | $30,997 |
| 2026-11-20 20:22 UTC | TRIM | KLAC | -118 | 126.94 | $14,979 |
| 2026-11-20 20:22 UTC | SELL (exit) | NVDA | -268 | 128.30 | $34,384 |
| 2026-11-20 11:54 UTC | ADD | IFX.DE | 144 | 46.65 | $7,364 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 58.3%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
