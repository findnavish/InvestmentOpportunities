---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-11-30 23:24 UTC (Mon Nov 30, 06:24 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Mon 18:24) · Tokyo 🔴 closed (Tue 08:24) · Korea 🔴 closed (Tue 08:24) · Hong Kong 🔴 closed (Tue 07:24) · Xetra 🔴 closed (Tue 00:24) · Euronext Amsterdam 🔴 closed (Tue 00:24)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$815,002** | $311,602 (38%) | $503,400 (62%) | -18.50% | -75.63% | 🔴 Risk-off (–) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $815,002), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| BUY (new) | **NVDA**<br><small>NVIDIA</small> | 453 | 152.37 USD | $69,024 | Queued · NYSE/Nasdaq closed | analyst α +0.66 · momentum -0.23 |
| TRIM | **MRVL**<br><small>Marvell Technology</small> | 292 | 144.90 USD | $42,311 | Queued · NYSE/Nasdaq closed | analyst α +0.48 · momentum +0.23 · ⚠️ rich valuation |
| ADD | **MU**<br><small>Micron Technology</small> | 54 | 690.58 USD | $37,291 | Queued · NYSE/Nasdaq closed | analyst α +0.85 · momentum +0.53 · ⚠️ cycle-peak P/E |
| SELL (exit) | **TER**<br><small>Teradyne</small> | 123 | 236.48 USD | $29,087 | Queued · NYSE/Nasdaq closed | trend -0.21 · quality -0.21 |
| TRIM | **INTC**<br><small>Intel</small> | 431 | 59.12 USD | $25,481 | Queued · NYSE/Nasdaq closed | analyst α +0.36 · momentum +0.26 · ⚠️ rich valuation, high σ(e) |
| TRIM | **AMAT**<br><small>Applied Materials</small> | 65 | 331.26 USD | $21,532 | Queued · NYSE/Nasdaq closed | analyst α +0.27 · trend -0.10 |
| TRIM | **ASX**<br><small>ASE Technology</small> | 477 | 33.26 USD | $15,867 | Queued · NYSE/Nasdaq closed | momentum +0.41 · quality -0.28 · ⚠️ rich valuation |
| BUY (new) | **AMD**<br><small>Advanced Micro Devices</small> | 21 | 427.13 USD | $8,970 | Queued · NYSE/Nasdaq closed | momentum +0.35 · analyst α -0.31 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +3.49 | **MU**<br><small>Micron Technology</small> | 690.58 USD | +120% | +12.3% | +306% | -11% | 44 | +0.12 | 5.4% → 10.0% | ADD 54 | analyst α +0.85 · momentum +0.53 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.42 | **SK hynix**<br><small>000660.KS</small> | 1,209,000 KRW | – | +0.0% | +163% | -20% | 50 | +0.62 | 4.6% → 5.6% | – | quality +0.33 · momentum +0.30 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.29 | **MRVL**<br><small>Marvell Technology</small> | 144.90 USD | +103% | +8.0% | +149% | -24% | 41 | -0.12 | 10.7% → 5.5% | TRIM 292 | analyst α +0.48 · momentum +0.23 · ⚠️ rich valuation |
| 🟢🟢 Strong Buy | +1.29 | **NVDA**<br><small>NVIDIA</small> | 152.37 USD | +115% | +11.1% | +19% | -25% | 39 | +0.47 | 0.0% → 8.5% | BUY 453 | analyst α +0.66 · momentum -0.23 |
| 🟢 Buy | +0.58 | **AMAT**<br><small>Applied Materials</small> | 331.26 USD | +93% | +6.2% | +69% | -26% | 42 | +0.03 | 5.9% → 3.3% | TRIM 65 | analyst α +0.27 · trend -0.10 |
| 🟢 Buy | +0.35 | **ASX**<br><small>ASE Technology</small> | 33.26 USD | +53% | -1.8% | +212% | -4% | 47 | -0.68 | 4.1% → 2.2% | TRIM 477 | momentum +0.41 · quality -0.28 · ⚠️ rich valuation |
| 🟢 Buy | +0.31 | **INTC**<br><small>Intel</small> | 59.12 USD | +97% | +6.5% | +150% | -33% | 42 | -0.62 | 4.3% → 1.2% | TRIM 431 | analyst α +0.36 · momentum +0.26 · ⚠️ rich valuation, high σ(e) |
| 🟢 Buy | +0.29 | **Advantest**<br><small>6857.T</small> | 28,215 JPY | +51% | -4.7% | +90% | -4% | 47 | +0.33 | 2.2% → 1.3% | – | analyst α -0.27 · quality +0.16 · ⚠️ rich valuation |
| 🟢 Buy | +0.27 | **Infineon**<br><small>IFX.DE</small> | 44.37 EUR | +96% | +6.3% | +44% | -23% | 41 | -0.04 | 1.3% → 1.8% | – | analyst α +0.31 · momentum -0.10 |
| 🟢 Buy | +0.27 | **AMD**<br><small>Advanced Micro Devices</small> | 427.13 USD | +45% | -6.6% | +164% | -2% | 41 | -0.15 | 0.0% → 1.1% | BUY 21 | momentum +0.35 · analyst α -0.31 |
| ⚪ Hold | +0.23 | **LRCX**<br><small>Lam Research</small> | 197.98 USD | +89% | +5.1% | +65% | -30% | 41 | +0.02 | 3.3% → 3.3% | – | analyst α +0.23 · trend -0.16 |
| ⚪ Hold | +0.20 | **TSM**<br><small>TSMC</small> | 365.07 USD | +51% | -3.9% | +50% | -9% | 46 | +0.58 | 5.7% → 5.7% | – | quality +0.28 · analyst α -0.23 |
| ⚪ Hold | +0.17 | **KLAC**<br><small>KLA Corp</small> | 145.74 USD | +60% | -1.8% | +45% | -20% | 48 | +0.51 | 2.7% → 2.7% | – | quality +0.24 · analyst α -0.08 |
| ⚪ Hold | +0.02 | **Samsung**<br><small>005930.KS</small> | 188,000 KRW | – | +0.0% | +143% | -21% | 44 | -0.26 | 8.0% → 8.0% | – | momentum +0.20 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.02 | **ASML**<br><small>ASML Holding</small> | 1,315.79 USD | +59% | -2.3% | +62% | -18% | 38 | +0.42 | 0.0% → 0.0% | – | analyst α -0.19 · quality +0.18 |
| ⚪ Hold | -0.10 | **GFS**<br><small>GlobalFoundries</small> | 38.11 USD | +99% | +7.6% | +31% | -30% | 43 | -0.21 | 0.0% → 0.0% | – | analyst α +0.41 · trend -0.18 |
| ⚪ Hold | -0.12 | **Tokyo Electron**<br><small>8035.T</small> | 8,576 JPY | +78% | +2.4% | +60% | -17% | 45 | -0.28 | 0.0% → 0.0% | – | quality -0.18 · analyst α +0.12 |
| ⚪ Hold | -0.17 | **ASMI**<br><small>ASM.AS</small> | 633.40 EUR | +78% | +2.1% | +48% | -22% | 43 | -0.10 | 0.0% → 0.0% | – | analyst α +0.08 · quality -0.06 |
| ⚪ Hold | -0.23 | **TXN**<br><small>Texas Instruments</small> | 284.19 USD | +14% | -12.9% | +92% | +7% | 49 | +0.24 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.32 |
| 🔴 Sell | -0.35 | **ARM**<br><small>Arm Holdings</small> | 171.32 USD | +69% | -2.0% | +73% | -27% | 42 | +0.04 | 0.0% → 0.0% | – | analyst α -0.15 · trend -0.12 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.38 | **ENTG**<br><small>Entegris</small> | 146.32 USD | +18% | -12.2% | +114% | +4% | 53 | -0.02 | 0.0% → 0.0% | – | analyst α -0.55 · trend +0.25 |
| 🔴 Sell | -0.40 | **TER**<br><small>Teradyne</small> | 236.48 USD | +89% | +5.0% | +65% | -32% | 44 | -0.31 | 3.6% → 0.0% | SELL 123 | trend -0.21 · quality -0.21 |
| 🔴 Sell | -0.66 | **Disco**<br><small>6146.T</small> | 44,850 JPY | +82% | +3.7% | +12% | -30% | 46 | +0.06 | 0.0% → 0.0% | – | momentum -0.35 · analyst α +0.15 |
| 🔴 Sell | -0.69 | **SNPS**<br><small>Synopsys</small> | 426.93 USD | +33% | -8.4% | +20% | -3% | 46 | +0.14 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.17 |
| 🔴 Sell | -0.70 | **AVGO**<br><small>Broadcom</small> | 324.22 USD | +64% | -0.8% | -13% | -11% | 49 | +0.26 | 0.0% → 0.0% | – | momentum -0.41 · quality +0.11 |
| 🔴🔴 Strong Sell | -0.90 | **AMKR**<br><small>Amkor Technology</small> | 35.60 USD | +115% | +11.1% | +19% | -36% | 48 | -1.00 | 0.0% → 0.0% | – | analyst α +0.55 · quality -0.43 |
| 🔴🔴 Strong Sell | -1.11 | **QCOM**<br><small>Qualcomm</small> | 170.74 USD | +14% | -13.3% | +15% | +0% | 50 | +0.70 | 0.0% → 0.0% | – | analyst α -0.85 · quality +0.43 |
| 🔴🔴 Strong Sell | -1.25 | **CDNS**<br><small>Cadence Design Systems</small> | 306.73 USD | +32% | -8.6% | +12% | -7% | 47 | +0.31 | 0.0% → 0.0% | – | analyst α -0.48 · momentum -0.30 |
| 🔴🔴 Strong Sell | -1.31 | **Shin-Etsu**<br><small>4063.T</small> | 5,894 JPY | +32% | -8.5% | +31% | -7% | 57 | -0.20 | 0.0% → 0.0% | – | analyst α -0.41 · momentum -0.12 |
| 🔴🔴 Strong Sell | -1.81 | **SMIC**<br><small>0981.HK</small> | 55.70 HKD | +72% | +2.1% | -42% | -14% | 62 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · quality -0.33 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +3.49"
    **ADD 54 sh** → target 10.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 1,520.02 USD vs 690.58 USD (+120%, 46 analysts); de-biased α +12.3% vs CAPM hurdle 14.0%. Downtrend -11% vs 200-day avg; 12-1 mom +306%; RSI 44. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.42"
    Within rebalance band of target 5.6%: no trade. No reliable analyst target: α set to 0. Downtrend -20% vs 200-day avg; 12-1 mom +163%; RSI 50. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +1.29"
    **TRIM 292 sh** → target 5.5% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 293.88 USD vs 144.90 USD (+103%, 43 analysts); de-biased α +8.0% vs CAPM hurdle 14.1%. Downtrend -24% vs 200-day avg; 12-1 mom +149%; RSI 41. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.29"
    **BUY (new) 453 sh** → target 8.5% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 152.37 USD (+115%, 59 analysts); de-biased α +11.1% vs CAPM hurdle 13.9%. Downtrend -25% vs 200-day avg; 12-1 mom +19%; RSI 39. Quality z +0.47 (ROE 101%).

??? success "AMAT (AMAT) — 🟢 Buy, score +0.58"
    **TRIM 65 sh** → target 3.3% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 638.94 USD vs 331.26 USD (+93%, 36 analysts); de-biased α +6.2% vs CAPM hurdle 11.6%. Downtrend -26% vs 200-day avg; 12-1 mom +69%; RSI 42. Quality z +0.03 (ROE 36%).

??? success "ASX (ASX) — 🟢 Buy, score +0.35"
    **TRIM 477 sh** → target 2.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 51.00 USD vs 33.26 USD (+53%, 1 analysts); de-biased α -1.8% vs CAPM hurdle 11.9%. Downtrend -4% vs 200-day avg; 12-1 mom +212%; RSI 47. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? success "INTC (INTC) — 🟢 Buy, score +0.31"
    **TRIM 431 sh** → target 1.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 116.37 USD vs 59.12 USD (+97%, 43 analysts); de-biased α +6.5% vs CAPM hurdle 14.0%. Downtrend -33% vs 200-day avg; 12-1 mom +150%; RSI 42. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? success "Advantest (6857.T) — 🟢 Buy, score +0.29"
    Within rebalance band of target 1.3%: no trade. Analyst target 42,686 JPY vs 28,215 JPY (+51%, 21 analysts); de-biased α -4.7% vs CAPM hurdle 13.4%. Downtrend -4% vs 200-day avg; 12-1 mom +90%; RSI 47. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "Infineon (IFX.DE) — 🟢 Buy, score +0.27"
    Within rebalance band of target 1.8%: no trade. Analyst target 86.74 EUR vs 44.37 EUR (+96%, 23 analysts); de-biased α +6.3% vs CAPM hurdle 14.1%. Downtrend -23% vs 200-day avg; 12-1 mom +44%; RSI 41. Quality z -0.04 (ROE 6%).

??? success "AMD (AMD) — 🟢 Buy, score +0.27"
    **BUY (new) 21 sh** → target 1.1% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 619.51 USD vs 427.13 USD (+45%, 50 analysts); de-biased α -6.6% vs CAPM hurdle 14.9%. Downtrend -2% vs 200-day avg; 12-1 mom +164%; RSI 41. Quality z -0.15 (ROE 7%).

??? note "LRCX (LRCX) — ⚪ Hold, score +0.23"
    Hold zone: keep any existing position, no new money. Analyst target 375.06 USD vs 197.98 USD (+89%, 31 analysts); de-biased α +5.1% vs CAPM hurdle 12.6%. Downtrend -30% vs 200-day avg; 12-1 mom +65%; RSI 41. Quality z +0.02 (ROE 65%).

??? note "TSM (TSM) — ⚪ Hold, score +0.20"
    Hold zone: keep any existing position, no new money. Analyst target 552.26 USD vs 365.07 USD (+51%, 20 analysts); de-biased α -3.9% vs CAPM hurdle 10.8%. Downtrend -9% vs 200-day avg; 12-1 mom +50%; RSI 46. Quality z +0.58 (ROE 35%).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.17"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 145.74 USD (+60%, 26 analysts); de-biased α -1.8% vs CAPM hurdle 11.1%. Downtrend -20% vs 200-day avg; 12-1 mom +45%; RSI 48. Quality z +0.51 (ROE 87%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.02"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -21% vs 200-day avg; 12-1 mom +143%; RSI 44. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "ASML (ASML) — ⚪ Hold, score +0.02"
    Hold zone: not owned, no entry. Analyst target 2,096.77 USD vs 1,315.79 USD (+59%, 16 analysts); de-biased α -2.3% vs CAPM hurdle 12.3%. Downtrend -18% vs 200-day avg; 12-1 mom +62%; RSI 38. Quality z +0.42 (ROE 50%).

??? note "GFS (GFS) — ⚪ Hold, score -0.10"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 38.11 USD (+99%, 22 analysts); de-biased α +7.6% vs CAPM hurdle 12.4%. Downtrend -30% vs 200-day avg; 12-1 mom +31%; RSI 43. Quality z -0.21 (ROE 8%).

??? note "Tokyo Electron (8035.T) — ⚪ Hold, score -0.12"
    Hold zone: not owned, no entry. Analyst target 15,275 JPY vs 8,576 JPY (+78%, 23 analysts); de-biased α +2.4% vs CAPM hurdle 12.8%. Downtrend -17% vs 200-day avg; 12-1 mom +60%; RSI 45. Quality z -0.28 (ROE 29%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score -0.17"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 633.40 EUR (+78%, 19 analysts); de-biased α +2.1% vs CAPM hurdle 13.2%. Downtrend -22% vs 200-day avg; 12-1 mom +48%; RSI 43. Quality z -0.10 (ROE 19%).

??? note "TXN (TXN) — ⚪ Hold, score -0.23"
    Hold zone: not owned, no entry. Analyst target 324.71 USD vs 284.19 USD (+14%, 31 analysts); de-biased α -12.9% vs CAPM hurdle 10.8%. Uptrend +7% vs 200-day avg; 12-1 mom +92%; RSI 49. Quality z +0.24 (ROE 30%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.35"
    Avoid: not owned. Analyst target 288.70 USD vs 171.32 USD (+69%, 40 analysts); de-biased α -2.0% vs CAPM hurdle 19.6%. Downtrend -27% vs 200-day avg; 12-1 mom +73%; RSI 42. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "ENTG (ENTG) — 🔴 Sell, score -0.38"
    Avoid: not owned. Analyst target 173.36 USD vs 146.32 USD (+18%, 11 analysts); de-biased α -12.2% vs CAPM hurdle 11.0%. Uptrend +4% vs 200-day avg; 12-1 mom +114%; RSI 53. Quality z -0.02 (ROE 6%).

??? failure "TER (TER) — 🔴 Sell, score -0.40"
    **SELL (exit) 123 sh** → target 0.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 446.47 USD vs 236.48 USD (+89%, 15 analysts); de-biased α +5.0% vs CAPM hurdle 12.3%. Downtrend -32% vs 200-day avg; 12-1 mom +65%; RSI 44. Quality z -0.31 (ROE 20%).

??? failure "Disco (6146.T) — 🔴 Sell, score -0.66"
    Avoid: not owned. Analyst target 81,730 JPY vs 44,850 JPY (+82%, 20 analysts); de-biased α +3.7% vs CAPM hurdle 11.5%. Downtrend -30% vs 200-day avg; 12-1 mom +12%; RSI 46. Quality z +0.06 (ROE 25%).

??? failure "SNPS (SNPS) — 🔴 Sell, score -0.69"
    Avoid: not owned. Analyst target 569.78 USD vs 426.93 USD (+33%, 26 analysts); de-biased α -8.4% vs CAPM hurdle 10.3%. Downtrend -3% vs 200-day avg; 12-1 mom +20%; RSI 46. Quality z +0.14 (ROE 7%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.70"
    Avoid: not owned. Analyst target 531.31 USD vs 324.22 USD (+64%, 47 analysts); de-biased α -0.8% vs CAPM hurdle 11.2%. Downtrend -11% vs 200-day avg; 12-1 mom -13%; RSI 49. Quality z +0.26 (ROE 31%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -0.90"
    Avoid: not owned. Analyst target 76.40 USD vs 35.60 USD (+115%, 10 analysts); de-biased α +11.1% vs CAPM hurdle 14.0%. Downtrend -36% vs 200-day avg; 12-1 mom +19%; RSI 48. Quality z -1.00 (ROE 9%).

??? failure "QCOM (QCOM) — 🔴🔴 Strong Sell, score -1.11"
    Avoid: not owned. Analyst target 194.13 USD vs 170.74 USD (+14%, 30 analysts); de-biased α -13.3% vs CAPM hurdle 11.9%. Uptrend +0% vs 200-day avg; 12-1 mom +15%; RSI 50. Quality z +0.70 (ROE 23%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -1.25"
    Avoid: not owned. Analyst target 405.47 USD vs 306.73 USD (+32%, 26 analysts); de-biased α -8.6% vs CAPM hurdle 10.0%. Downtrend -7% vs 200-day avg; 12-1 mom +12%; RSI 47. Quality z +0.31 (ROE 22%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.31"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,894 JPY (+32%, 17 analysts); de-biased α -8.5% vs CAPM hurdle 10.8%. Downtrend -7% vs 200-day avg; 12-1 mom +31%; RSI 57. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.81"
    Avoid: not owned. Analyst target 95.99 HKD vs 55.70 HKD (+72%, 21 analysts); de-biased α +2.1% vs CAPM hurdle 7.3%. Downtrend -14% vs 200-day avg; 12-1 mom -42%; RSI 62. Quality z -0.99 (ROE 3%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MRVL | Marvell Technology | 601 | 144.90 USD | $87,085 | 10.7% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 188,000 KRW | $64,951 | 8.0% | Hold |
| AMAT | Applied Materials | 146 | 331.26 USD | $48,364 | 5.9% | Buy |
| TSM | TSMC | 127 | 365.07 USD | $46,364 | 5.7% | Hold |
| MU | Micron Technology | 64 | 690.58 USD | $44,197 | 5.4% | Strong Buy |
| 000660.KS | SK hynix | 41 | 1,209,000 KRW | $37,391 | 4.6% | Strong Buy |
| INTC | Intel | 595 | 59.12 USD | $35,176 | 4.3% | Buy |
| ASX | ASE Technology | 1,010 | 33.26 USD | $33,598 | 4.1% | Buy |
| TER | Teradyne | 123 | 236.48 USD | $29,087 | 3.6% | Sell |
| LRCX | Lam Research | 136 | 197.98 USD | $26,925 | 3.3% | Hold |
| KLAC | KLA Corp | 150 | 145.74 USD | $21,861 | 2.7% | Hold |
| 6857.T | Advantest | 100 | 28,215 JPY | $17,677 | 2.2% | Buy |
| IFX.DE | Infineon Technologies | 222 | 44.37 EUR | $10,724 | 1.3% | Buy |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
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
| 2026-11-17 03:55 UTC | TRIM | 000660.KS | -47 | 1,144,000.00 | $40,195 |
| 2026-11-16 20:30 UTC | ADD | ASX | 231 | 32.86 | $7,591 |
| 2026-11-16 20:30 UTC | ADD | INTC | 78 | 55.61 | $4,338 |
| 2026-11-16 20:30 UTC | TRIM | NVDA | -69 | 155.52 | $10,731 |
| 2026-11-13 16:26 UTC | ADD | NVDA | 79 | 159.94 | $12,635 |
| 2026-11-13 16:26 UTC | ADD | AMAT | 23 | 357.03 | $8,212 |
| 2026-11-13 16:26 UTC | TRIM | ASX | -290 | 34.86 | $10,109 |
| 2026-11-13 00:26 UTC | TRIM | 005930.KS | -104 | 214,000.00 | $16,663 |
| 2026-11-12 18:57 UTC | ADD | NVDA | 79 | 164.84 | $13,022 |
| 2026-11-12 18:57 UTC | ADD | AMAT | 20 | 386.98 | $7,740 |
| 2026-11-11 15:13 UTC | TRIM | AMAT | -32 | 387.02 | $12,385 |
| 2026-11-11 15:13 UTC | TRIM | MRVL | -76 | 165.15 | $12,551 |
| 2026-11-11 15:13 UTC | TRIM | INTC | -83 | 61.66 | $5,118 |
| 2026-11-11 06:23 UTC | ADD | 000660.KS | 38 | 1,277,000.00 | $36,371 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 56.8%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
