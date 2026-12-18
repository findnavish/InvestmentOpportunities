---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-18 06:36 UTC (Fri Dec 18, 01:36 AM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Fri 01:36) · Tokyo 🔴 closed (Fri 15:36) · Korea 🔴 closed (Fri 15:36) · Hong Kong 🟢 open (Fri 14:36) · Xetra 🔴 closed (Fri 07:36) · Euronext Amsterdam 🔴 closed (Fri 07:36)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$840,091** | $344,912 (41%) | $495,179 (59%) | -15.99% | -73.69% | 🔴 Risk-off (-8.3%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $840,091), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| ADD | **Infineon**<br><small>IFX.DE</small> | 413 | 47.85 EUR | $21,238 | Queued · Xetra closed | analyst α +0.27 · momentum +0.10 |
| ADD | **LRCX**<br><small>Lam Research</small> | 29 | 199.79 USD | $5,794 | Queued · NYSE/Nasdaq closed | analyst α +0.31 · trend -0.18 |
| TRIM | **ASX**<br><small>ASE Technology</small> | 143 | 33.88 USD | $4,845 | Queued · NYSE/Nasdaq closed | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.63 | **MU**<br><small>Micron Technology</small> | 862.47 USD | +76% | +3.1% | +213% | +7% | 60 | +0.12 | 9.4% → 8.3% | – | momentum +0.53 · trend +0.16 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.73 | **SK hynix**<br><small>000660.KS</small> | 1,212,000 KRW | – | +0.0% | +105% | -21% | 49 | +0.62 | 5.2% → 5.3% | – | quality +0.33 · momentum +0.30 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.34 | **NVDA**<br><small>NVIDIA</small> | 137.95 USD | +138% | +18.4% | -11% | -30% | 44 | +0.47 | 7.4% → 6.8% | – | analyst α +0.85 · momentum -0.41 |
| 🟢🟢 Strong Buy | +1.16 | **AMAT**<br><small>Applied Materials</small> | 326.57 USD | +96% | +8.6% | +35% | -26% | 48 | +0.03 | 5.4% → 5.0% | – | analyst α +0.48 · trend -0.14 |
| 🟢🟢 Strong Buy | +0.97 | **Infineon**<br><small>IFX.DE</small> | 47.85 EUR | +81% | +4.4% | +40% | -17% | 53 | -0.04 | 2.3% → 4.9% | ADD 413 | analyst α +0.27 · momentum +0.10 |
| 🟢🟢 Strong Buy | +0.78 | **MRVL**<br><small>Marvell Technology</small> | 176.76 USD | +66% | +0.6% | +78% | -9% | 59 | -0.12 | 2.3% → 2.6% | – | momentum +0.23 · quality -0.08 · ⚠️ rich valuation |
| 🟢🟢 Strong Buy | +0.75 | **TSM**<br><small>TSMC</small> | 357.11 USD | +55% | -1.3% | +32% | -11% | 50 | +0.58 | 3.8% → 4.6% | – | quality +0.28 · analyst α -0.08 |
| 🟢 Buy | +0.57 | **INTC**<br><small>Intel</small> | 58.60 USD | +99% | +8.7% | +52% | -34% | 48 | -0.62 | 2.0% → 1.7% | – | analyst α +0.55 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| 🟢 Buy | +0.54 | **LRCX**<br><small>Lam Research</small> | 199.79 USD | +88% | +6.4% | +37% | -28% | 49 | +0.02 | 1.9% → 2.6% | ADD 29 | analyst α +0.31 · trend -0.18 |
| 🟢 Buy | +0.36 | **ASML**<br><small>ASML Holding</small> | 1,394.03 USD | +50% | -2.8% | +38% | -12% | 52 | +0.42 | 2.0% → 2.1% | – | quality +0.18 · analyst α -0.15 |
| 🟢 Buy | +0.27 | **ASX**<br><small>ASE Technology</small> | 33.88 USD | +51% | -1.3% | +123% | -4% | 52 | -0.68 | 1.9% → 1.3% | TRIM 143 | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| 🟢 Buy | +0.26 | **AMD**<br><small>Advanced Micro Devices</small> | 507.27 USD | +22% | -10.7% | +168% | +12% | 57 | -0.15 | 1.3% → 0.8% | – | analyst α -0.48 · momentum +0.41 |
| ⚪ Hold | +0.22 | **Advantest**<br><small>6857.T</small> | 29,185 JPY | +46% | -4.2% | +32% | -1% | 54 | +0.33 | 2.2% → 2.2% | – | analyst α -0.19 · quality +0.16 · ⚠️ rich valuation |
| ⚪ Hold | +0.09 | **KLAC**<br><small>KLA Corp</small> | 151.37 USD | +54% | -1.6% | +24% | -16% | 54 | +0.51 | 2.7% → 2.7% | – | quality +0.24 · analyst α -0.12 |
| ⚪ Hold | -0.07 | **Tokyo Electron**<br><small>8035.T</small> | 8,584 JPY | +78% | +4.1% | +31% | -17% | 50 | -0.28 | 1.9% → 1.9% | – | analyst α +0.23 · quality -0.18 |
| ⚪ Hold | -0.11 | **GFS**<br><small>GlobalFoundries</small> | 40.36 USD | +88% | +6.5% | +10% | -25% | 54 | -0.21 | 0.0% → 0.0% | – | analyst α +0.36 · momentum -0.14 |
| ⚪ Hold | -0.12 | **ASMI**<br><small>ASM.AS</small> | 655.40 EUR | +72% | +2.3% | +31% | -19% | 52 | -0.10 | 0.0% → 0.0% | – | analyst α +0.08 · quality -0.06 |
| ⚪ Hold | -0.15 | **Disco**<br><small>6146.T</small> | 46,860 JPY | +74% | +3.4% | -1% | -25% | 52 | +0.06 | 0.0% → 0.0% | – | momentum -0.20 · analyst α +0.19 |
| ⚪ Hold | -0.16 | **Samsung**<br><small>005930.KS</small> | 176,400 KRW | – | +0.0% | +84% | -26% | 42 | -0.26 | 7.2% → 7.2% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| 🔴 Sell | -0.32 | **ARM**<br><small>Arm Holdings</small> | 192.63 USD | +50% | -4.9% | +60% | -19% | 57 | +0.04 | 0.0% → 0.0% | – | analyst α -0.23 · momentum +0.14 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.48 | **TXN**<br><small>Texas Instruments</small> | 291.11 USD | +12% | -11.8% | +71% | +8% | 54 | +0.24 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.21 |
| 🔴 Sell | -0.69 | **TER**<br><small>Teradyne</small> | 255.33 USD | +75% | +3.2% | +27% | -25% | 54 | -0.31 | 0.0% → 0.0% | – | quality -0.21 · analyst α +0.15 |
| 🔴 Sell | -0.71 | **AVGO**<br><small>Broadcom</small> | 389.05 USD | +37% | -6.0% | +1% | +6% | 67 | +0.26 | 0.0% → 0.0% | – | analyst α -0.31 · momentum -0.17 |
| 🔴🔴 Strong Sell | -0.99 | **QCOM**<br><small>Qualcomm</small> | 168.14 USD | +15% | -11.1% | -6% | -2% | 54 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴🔴 Strong Sell | -1.11 | **CDNS**<br><small>Cadence Design Systems</small> | 322.25 USD | +26% | -8.5% | -2% | -2% | 57 | +0.31 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.23 |
| 🔴🔴 Strong Sell | -1.18 | **ENTG**<br><small>Entegris</small> | 161.76 USD | +7% | -13.4% | +70% | +14% | 58 | -0.02 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.32 |
| 🔴🔴 Strong Sell | -1.27 | **SNPS**<br><small>Synopsys</small> | 474.33 USD | +20% | -10.0% | -4% | +8% | 60 | +0.14 | 0.0% → 0.0% | – | analyst α -0.41 · momentum -0.26 |
| 🔴🔴 Strong Sell | -1.32 | **AMKR**<br><small>Amkor Technology</small> | 33.56 USD | +128% | +16.1% | -9% | -38% | 50 | -1.00 | 0.0% → 0.0% | – | analyst α +0.66 · quality -0.43 |
| 🔴🔴 Strong Sell | -1.44 | **Shin-Etsu**<br><small>4063.T</small> | 5,632 JPY | +38% | -5.3% | +15% | -12% | 49 | -0.20 | 0.0% → 0.0% | – | analyst α -0.27 · momentum -0.12 |
| 🔴🔴 Strong Sell | -1.57 | **SMIC**<br><small>0981.HK</small> | 50.20 HKD | +91% | +8.5% | -26% | -21% | 48 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · analyst α +0.41 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.63"
    Within rebalance band of target 8.3%: no trade. Analyst target 1,520.02 USD vs 862.47 USD (+76%, 46 analysts); de-biased α +3.1% vs CAPM hurdle 14.0%. Uptrend +7% vs 200-day avg; 12-1 mom +213%; RSI 60. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.73"
    Within rebalance band of target 5.3%: no trade. No reliable analyst target: α set to 0. Downtrend -21% vs 200-day avg; 12-1 mom +105%; RSI 49. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.34"
    Within rebalance band of target 6.8%: no trade. Analyst target 327.70 USD vs 137.95 USD (+138%, 59 analysts); de-biased α +18.4% vs CAPM hurdle 13.9%. Downtrend -30% vs 200-day avg; 12-1 mom -11%; RSI 44. Quality z +0.47 (ROE 101%).

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.16"
    Within rebalance band of target 5.0%: no trade. Analyst target 638.94 USD vs 326.57 USD (+96%, 36 analysts); de-biased α +8.6% vs CAPM hurdle 11.6%. Downtrend -26% vs 200-day avg; 12-1 mom +35%; RSI 48. Quality z +0.03 (ROE 36%).

??? success "Infineon (IFX.DE) — 🟢🟢 Strong Buy, score +0.97"
    **ADD 413 sh** → target 4.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 86.74 EUR vs 47.85 EUR (+81%, 23 analysts); de-biased α +4.4% vs CAPM hurdle 14.1%. Downtrend -17% vs 200-day avg; 12-1 mom +40%; RSI 53. Quality z -0.04 (ROE 6%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.78"
    Within rebalance band of target 2.6%: no trade. Analyst target 293.88 USD vs 176.76 USD (+66%, 43 analysts); de-biased α +0.6% vs CAPM hurdle 14.1%. Downtrend -9% vs 200-day avg; 12-1 mom +78%; RSI 59. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "TSM (TSM) — 🟢🟢 Strong Buy, score +0.75"
    Within rebalance band of target 4.6%: no trade. Analyst target 552.26 USD vs 357.11 USD (+55%, 20 analysts); de-biased α -1.3% vs CAPM hurdle 10.8%. Downtrend -11% vs 200-day avg; 12-1 mom +32%; RSI 50. Quality z +0.58 (ROE 35%).

??? success "INTC (INTC) — 🟢 Buy, score +0.57"
    Within rebalance band of target 1.7%: no trade. Analyst target 116.37 USD vs 58.60 USD (+99%, 43 analysts); de-biased α +8.7% vs CAPM hurdle 14.0%. Downtrend -34% vs 200-day avg; 12-1 mom +52%; RSI 48. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? success "LRCX (LRCX) — 🟢 Buy, score +0.54"
    **ADD 29 sh** → target 2.6% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 375.06 USD vs 199.79 USD (+88%, 31 analysts); de-biased α +6.4% vs CAPM hurdle 12.6%. Downtrend -28% vs 200-day avg; 12-1 mom +37%; RSI 49. Quality z +0.02 (ROE 65%).

??? success "ASML (ASML) — 🟢 Buy, score +0.36"
    Within rebalance band of target 2.1%: no trade. Analyst target 2,096.77 USD vs 1,394.03 USD (+50%, 16 analysts); de-biased α -2.8% vs CAPM hurdle 12.3%. Downtrend -12% vs 200-day avg; 12-1 mom +38%; RSI 52. Quality z +0.42 (ROE 50%).

??? success "ASX (ASX) — 🟢 Buy, score +0.27"
    **TRIM 143 sh** → target 1.3% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 51.00 USD vs 33.88 USD (+51%, 1 analysts); de-biased α -1.3% vs CAPM hurdle 11.9%. Downtrend -4% vs 200-day avg; 12-1 mom +123%; RSI 52. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? success "AMD (AMD) — 🟢 Buy, score +0.26"
    Within rebalance band of target 0.8%: no trade. Analyst target 619.51 USD vs 507.27 USD (+22%, 50 analysts); de-biased α -10.7% vs CAPM hurdle 14.9%. Uptrend +12% vs 200-day avg; 12-1 mom +168%; RSI 57. Quality z -0.15 (ROE 7%).

??? note "Advantest (6857.T) — ⚪ Hold, score +0.22"
    Hold zone: keep any existing position, no new money. Analyst target 42,686 JPY vs 29,185 JPY (+46%, 21 analysts); de-biased α -4.2% vs CAPM hurdle 13.4%. Downtrend -1% vs 200-day avg; 12-1 mom +32%; RSI 54. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.09"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 151.37 USD (+54%, 26 analysts); de-biased α -1.6% vs CAPM hurdle 11.1%. Downtrend -16% vs 200-day avg; 12-1 mom +24%; RSI 54. Quality z +0.51 (ROE 87%).

??? note "Tokyo Electron (8035.T) — ⚪ Hold, score -0.07"
    Hold zone: keep any existing position, no new money. Analyst target 15,275 JPY vs 8,584 JPY (+78%, 23 analysts); de-biased α +4.1% vs CAPM hurdle 12.8%. Downtrend -17% vs 200-day avg; 12-1 mom +31%; RSI 50. Quality z -0.28 (ROE 29%).

??? note "GFS (GFS) — ⚪ Hold, score -0.11"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 40.36 USD (+88%, 22 analysts); de-biased α +6.5% vs CAPM hurdle 12.4%. Downtrend -25% vs 200-day avg; 12-1 mom +10%; RSI 54. Quality z -0.21 (ROE 8%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score -0.12"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 655.40 EUR (+72%, 19 analysts); de-biased α +2.3% vs CAPM hurdle 13.2%. Downtrend -19% vs 200-day avg; 12-1 mom +31%; RSI 52. Quality z -0.10 (ROE 19%).

??? note "Disco (6146.T) — ⚪ Hold, score -0.15"
    Hold zone: not owned, no entry. Analyst target 81,730 JPY vs 46,860 JPY (+74%, 20 analysts); de-biased α +3.4% vs CAPM hurdle 11.5%. Downtrend -25% vs 200-day avg; 12-1 mom -1%; RSI 52. Quality z +0.06 (ROE 25%).

??? note "Samsung (005930.KS) — ⚪ Hold, score -0.16"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -26% vs 200-day avg; 12-1 mom +84%; RSI 42. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? failure "ARM (ARM) — 🔴 Sell, score -0.32"
    Avoid: not owned. Analyst target 288.70 USD vs 192.63 USD (+50%, 40 analysts); de-biased α -4.9% vs CAPM hurdle 19.6%. Downtrend -19% vs 200-day avg; 12-1 mom +60%; RSI 57. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "TXN (TXN) — 🔴 Sell, score -0.48"
    Avoid: not owned. Analyst target 324.71 USD vs 291.11 USD (+12%, 31 analysts); de-biased α -11.8% vs CAPM hurdle 10.8%. Uptrend +8% vs 200-day avg; 12-1 mom +71%; RSI 54. Quality z +0.24 (ROE 30%).

??? failure "TER (TER) — 🔴 Sell, score -0.69"
    Avoid: not owned. Analyst target 446.47 USD vs 255.33 USD (+75%, 15 analysts); de-biased α +3.2% vs CAPM hurdle 12.3%. Downtrend -25% vs 200-day avg; 12-1 mom +27%; RSI 54. Quality z -0.31 (ROE 20%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.71"
    Avoid: not owned. Analyst target 531.31 USD vs 389.05 USD (+37%, 47 analysts); de-biased α -6.0% vs CAPM hurdle 11.2%. Uptrend +6% vs 200-day avg; 12-1 mom +1%; RSI 67. Quality z +0.26 (ROE 31%).

??? failure "QCOM (QCOM) — 🔴🔴 Strong Sell, score -0.99"
    Avoid: not owned. Analyst target 194.13 USD vs 168.14 USD (+15%, 30 analysts); de-biased α -11.1% vs CAPM hurdle 11.9%. Downtrend -2% vs 200-day avg; 12-1 mom -6%; RSI 54. Quality z +0.70 (ROE 23%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -1.11"
    Avoid: not owned. Analyst target 405.47 USD vs 322.25 USD (+26%, 26 analysts); de-biased α -8.5% vs CAPM hurdle 10.0%. Downtrend -2% vs 200-day avg; 12-1 mom -2%; RSI 57. Quality z +0.31 (ROE 22%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -1.18"
    Avoid: not owned. Analyst target 173.36 USD vs 161.76 USD (+7%, 11 analysts); de-biased α -13.4% vs CAPM hurdle 11.0%. Uptrend +14% vs 200-day avg; 12-1 mom +70%; RSI 58. Quality z -0.02 (ROE 6%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.27"
    Avoid: not owned. Analyst target 569.78 USD vs 474.33 USD (+20%, 26 analysts); de-biased α -10.0% vs CAPM hurdle 10.3%. Uptrend +8% vs 200-day avg; 12-1 mom -4%; RSI 60. Quality z +0.14 (ROE 7%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -1.32"
    Avoid: not owned. Analyst target 76.40 USD vs 33.56 USD (+128%, 10 analysts); de-biased α +16.1% vs CAPM hurdle 14.0%. Downtrend -38% vs 200-day avg; 12-1 mom -9%; RSI 50. Quality z -1.00 (ROE 9%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.44"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,632 JPY (+38%, 17 analysts); de-biased α -5.3% vs CAPM hurdle 10.8%. Downtrend -12% vs 200-day avg; 12-1 mom +15%; RSI 49. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.57"
    Avoid: not owned. Analyst target 95.99 HKD vs 50.20 HKD (+91%, 21 analysts); de-biased α +8.5% vs CAPM hurdle 7.3%. Downtrend -21% vs 200-day avg; 12-1 mom -26%; RSI 48. Quality z -0.99 (ROE 3%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 862.47 USD | $79,348 | 9.4% | Strong Buy |
| NVDA | NVIDIA | 453 | 137.95 USD | $62,491 | 7.4% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 176,400 KRW | $60,279 | 7.2% | Hold |
| AMAT | Applied Materials | 139 | 326.57 USD | $45,393 | 5.4% | Strong Buy |
| 000660.KS | SK hynix | 48 | 1,212,000 KRW | $43,406 | 5.2% | Strong Buy |
| TSM | TSMC | 89 | 357.11 USD | $31,783 | 3.8% | Strong Buy |
| KLAC | KLA Corp | 150 | 151.37 USD | $22,705 | 2.7% | Hold |
| IFX.DE | Infineon Technologies | 383 | 47.85 EUR | $19,695 | 2.3% | Strong Buy |
| MRVL | Marvell Technology | 111 | 176.76 USD | $19,621 | 2.3% | Strong Buy |
| 6857.T | Advantest | 100 | 29,185 JPY | $18,148 | 2.2% | Hold |
| ASML | ASML Holding | 12 | 1,394.03 USD | $16,728 | 2.0% | Buy |
| INTC | Intel | 285 | 58.60 USD | $16,701 | 2.0% | Buy |
| 8035.T | Tokyo Electron | 300 | 8,584 JPY | $16,014 | 1.9% | Hold |
| ASX | ASE Technology | 470 | 33.88 USD | $15,924 | 1.9% | Buy |
| LRCX | Lam Research | 79 | 199.79 USD | $15,783 | 1.9% | Buy |
| AMD | Advanced Micro Devices | 22 | 507.27 USD | $11,160 | 1.3% | Buy |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
| 2026-12-17 16:36 UTC | BUY (new) | NVDA | 453 | 135.16 | $61,228 |
| 2026-12-17 16:36 UTC | BUY (new) | AMD | 22 | 493.49 | $10,857 |
| 2026-12-17 16:36 UTC | TRIM | MU | -19 | 834.88 | $15,863 |
| 2026-12-17 16:36 UTC | TRIM | LRCX | -33 | 196.88 | $6,497 |
| 2026-12-17 16:36 UTC | TRIM | MRVL | -114 | 172.00 | $19,609 |
| 2026-12-15 05:10 UTC | BUY (new) | 8035.T | 300 | 7,723.00 | $14,317 |
| 2026-12-15 05:10 UTC | TRIM | 000660.KS | -16 | 1,118,000.00 | $13,352 |
| 2026-12-11 03:30 UTC | ADD | 000660.KS | 23 | 1,174,000.00 | $20,275 |
| 2026-12-08 20:28 UTC | BUY (new) | INTC | 285 | 55.12 | $15,708 |
| 2026-12-08 20:28 UTC | ADD | MRVL | 125 | 147.33 | $18,416 |
| 2026-12-08 20:28 UTC | ADD | AMAT | 62 | 316.96 | $19,652 |
| 2026-12-08 20:28 UTC | TRIM | LRCX | -24 | 189.78 | $4,555 |
| 2026-12-08 20:28 UTC | TRIM | TSM | -38 | 338.96 | $12,880 |
| 2026-12-08 20:28 UTC | SELL (exit) | NVDA | -257 | 129.89 | $33,382 |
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

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 50.0%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
