---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-18 18:55 UTC (Fri Dec 18, 01:55 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🟢 open (Fri 13:55) · Tokyo 🔴 closed (Sat 03:55) · Korea 🔴 closed (Sat 03:55) · Hong Kong 🔴 closed (Sat 02:55) · Xetra 🔴 closed (Fri 19:55) · Euronext Amsterdam 🔴 closed (Fri 19:55)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$836,517** | $323,969 (39%) | $512,548 (61%) | -16.35% | -73.75% | 🔴 Risk-off (-8.6%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $836,517), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| TRIM | **Infineon**<br><small>IFX.DE</small> | 328 | 49.67 EUR | $17,409 | Queued · Xetra closed | analyst α +0.12 · momentum +0.07 |
| ADD | **LRCX**<br><small>Lam Research</small> | 46 | 196.82 USD | $9,054 | Executed (paper) | analyst α +0.36 · trend -0.18 |
| TRIM | **ASX**<br><small>ASE Technology</small> | 144 | 33.58 USD | $4,835 | Executed (paper) | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.91 | **MU**<br><small>Micron Technology</small> | 810.03 USD | +88% | +5.9% | +213% | +1% | 55 | +0.12 | 8.9% → 9.5% | – | momentum +0.53 · analyst α +0.27 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.66 | **SK hynix**<br><small>000660.KS</small> | 1,212,000 KRW | – | +0.0% | +105% | -21% | 49 | +0.62 | 5.2% → 5.3% | – | quality +0.33 · momentum +0.30 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.30 | **AMAT**<br><small>Applied Materials</small> | 325.61 USD | +96% | +8.7% | +42% | -26% | 48 | +0.03 | 5.4% → 5.8% | – | analyst α +0.48 · trend -0.14 |
| 🟢🟢 Strong Buy | +1.28 | **NVDA**<br><small>NVIDIA</small> | 138.99 USD | +136% | +18.0% | -11% | -30% | 45 | +0.47 | 7.5% → 6.8% | – | analyst α +0.85 · momentum -0.41 |
| 🟢 Buy | +0.71 | **MRVL**<br><small>Marvell Technology</small> | 174.54 USD | +68% | +1.1% | +78% | -11% | 57 | -0.12 | 2.3% → 2.4% | – | momentum +0.23 · quality -0.08 · ⚠️ rich valuation |
| 🟢 Buy | +0.62 | **TSM**<br><small>TSMC</small> | 356.87 USD | +55% | -1.4% | +32% | -11% | 50 | +0.58 | 3.8% → 4.0% | – | quality +0.28 · analyst α -0.08 |
| 🟢 Buy | +0.60 | **LRCX**<br><small>Lam Research</small> | 196.82 USD | +91% | +7.0% | +37% | -29% | 48 | +0.02 | 2.9% → 2.9% | ADD 46 | analyst α +0.36 · trend -0.18 |
| 🟢 Buy | +0.55 | **INTC**<br><small>Intel</small> | 58.35 USD | +99% | +8.8% | +52% | -34% | 48 | -0.62 | 2.0% → 1.7% | – | analyst α +0.55 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| 🟢 Buy | +0.46 | **AMD**<br><small>Advanced Micro Devices</small> | 514.67 USD | +20% | -11.2% | +168% | +14% | 58 | -0.15 | 1.4% → 1.5% | – | analyst α -0.48 · momentum +0.41 |
| 🟢 Buy | +0.46 | **Infineon**<br><small>IFX.DE</small> | 49.67 EUR | +75% | +2.7% | +39% | -14% | 58 | -0.04 | 4.5% → 2.4% | TRIM 328 | analyst α +0.12 · momentum +0.07 |
| 🟢 Buy | +0.40 | **ASML**<br><small>ASML Holding</small> | 1,431.94 USD | +46% | -3.9% | +38% | -10% | 56 | +0.42 | 2.1% → 2.4% | – | quality +0.18 · analyst α -0.15 |
| 🟢 Buy | +0.26 | **ASX**<br><small>ASE Technology</small> | 33.58 USD | +52% | -1.2% | +123% | -4% | 51 | -0.68 | 1.3% → 1.3% | TRIM 144 | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.06 | **Advantest**<br><small>6857.T</small> | 29,130 JPY | +47% | -4.2% | +32% | -1% | 53 | +0.33 | 2.2% → 2.2% | – | analyst α -0.19 · quality +0.16 · ⚠️ rich valuation |
| ⚪ Hold | +0.05 | **KLAC**<br><small>KLA Corp</small> | 153.20 USD | +53% | -2.1% | +24% | -15% | 55 | +0.51 | 2.7% → 2.7% | – | quality +0.24 · analyst α -0.12 |
| ⚪ Hold | -0.03 | **ASMI**<br><small>ASM.AS</small> | 652.20 EUR | +73% | +2.5% | +34% | -19% | 51 | -0.10 | 0.0% → 0.0% | – | analyst α +0.08 · quality -0.06 |
| ⚪ Hold | -0.04 | **Samsung**<br><small>005930.KS</small> | 176,400 KRW | – | +0.0% | +84% | -26% | 42 | -0.26 | 7.2% → 7.2% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | -0.18 | **Tokyo Electron**<br><small>8035.T</small> | 8,584 JPY | +78% | +4.0% | +31% | -17% | 50 | -0.28 | 1.9% → 1.9% | – | analyst α +0.19 · quality -0.18 |
| ⚪ Hold | -0.19 | **GFS**<br><small>GlobalFoundries</small> | 40.14 USD | +89% | +6.8% | +10% | -26% | 53 | -0.21 | 0.0% → 0.0% | – | analyst α +0.31 · momentum -0.14 |
| ⚪ Hold | -0.25 | **Disco**<br><small>6146.T</small> | 46,790 JPY | +75% | +3.5% | -1% | -25% | 52 | +0.06 | 0.0% → 0.0% | – | momentum -0.20 · analyst α +0.15 |
| 🔴 Sell | -0.27 | **ARM**<br><small>Arm Holdings</small> | 194.35 USD | +49% | -5.3% | +60% | -19% | 57 | +0.04 | 0.0% → 0.0% | – | analyst α -0.23 · momentum +0.14 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.46 | **TXN**<br><small>Texas Instruments</small> | 298.67 USD | +9% | -12.6% | +71% | +10% | 56 | +0.24 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.21 |
| 🔴 Sell | -0.61 | **TER**<br><small>Teradyne</small> | 248.41 USD | +80% | +4.4% | +27% | -27% | 52 | -0.31 | 0.0% → 0.0% | – | analyst α +0.23 · quality -0.21 |
| 🔴 Sell | -0.62 | **AVGO**<br><small>Broadcom</small> | 390.24 USD | +36% | -6.1% | +9% | +6% | 67 | +0.26 | 0.0% → 0.0% | – | analyst α -0.31 · momentum -0.17 |
| 🔴🔴 Strong Sell | -0.90 | **QCOM**<br><small>Qualcomm</small> | 169.76 USD | +14% | -11.4% | -6% | -1% | 55 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴🔴 Strong Sell | -1.02 | **CDNS**<br><small>Cadence Design Systems</small> | 325.71 USD | +24% | -8.9% | -2% | -1% | 58 | +0.31 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.23 |
| 🔴🔴 Strong Sell | -1.22 | **SNPS**<br><small>Synopsys</small> | 482.33 USD | +18% | -10.6% | -4% | +9% | 62 | +0.14 | 0.0% → 0.0% | – | analyst α -0.41 · momentum -0.26 |
| 🔴🔴 Strong Sell | -1.26 | **AMKR**<br><small>Amkor Technology</small> | 33.30 USD | +129% | +16.5% | -9% | -39% | 49 | -1.00 | 0.0% → 0.0% | – | analyst α +0.66 · quality -0.43 |
| 🔴🔴 Strong Sell | -1.35 | **ENTG**<br><small>Entegris</small> | 160.25 USD | +8% | -13.2% | +70% | +13% | 57 | -0.02 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -1.42 | **Shin-Etsu**<br><small>4063.T</small> | 5,638 JPY | +38% | -5.4% | +15% | -11% | 49 | -0.20 | 0.0% → 0.0% | – | analyst α -0.27 · momentum -0.12 |
| 🔴🔴 Strong Sell | -1.51 | **SMIC**<br><small>0981.HK</small> | 50.10 HKD | +92% | +8.6% | -29% | -21% | 48 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · analyst α +0.41 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.91"
    Within rebalance band of target 9.5%: no trade. Analyst target 1,520.02 USD vs 810.03 USD (+88%, 46 analysts); de-biased α +5.9% vs CAPM hurdle 14.0%. Uptrend +1% vs 200-day avg; 12-1 mom +213%; RSI 55. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.66"
    Within rebalance band of target 5.3%: no trade. No reliable analyst target: α set to 0. Downtrend -21% vs 200-day avg; 12-1 mom +105%; RSI 49. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.30"
    Within rebalance band of target 5.8%: no trade. Analyst target 638.94 USD vs 325.61 USD (+96%, 36 analysts); de-biased α +8.7% vs CAPM hurdle 11.6%. Downtrend -26% vs 200-day avg; 12-1 mom +42%; RSI 48. Quality z +0.03 (ROE 36%).

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.28"
    Within rebalance band of target 6.8%: no trade. Analyst target 327.70 USD vs 138.99 USD (+136%, 59 analysts); de-biased α +18.0% vs CAPM hurdle 13.9%. Downtrend -30% vs 200-day avg; 12-1 mom -11%; RSI 45. Quality z +0.47 (ROE 101%).

??? success "MRVL (MRVL) — 🟢 Buy, score +0.71"
    Within rebalance band of target 2.4%: no trade. Analyst target 293.88 USD vs 174.54 USD (+68%, 43 analysts); de-biased α +1.1% vs CAPM hurdle 14.1%. Downtrend -11% vs 200-day avg; 12-1 mom +78%; RSI 57. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "TSM (TSM) — 🟢 Buy, score +0.62"
    Within rebalance band of target 4.0%: no trade. Analyst target 552.26 USD vs 356.87 USD (+55%, 20 analysts); de-biased α -1.4% vs CAPM hurdle 10.8%. Downtrend -11% vs 200-day avg; 12-1 mom +32%; RSI 50. Quality z +0.58 (ROE 35%).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.60"
    **ADD 46 sh** → target 2.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 375.06 USD vs 196.82 USD (+91%, 31 analysts); de-biased α +7.0% vs CAPM hurdle 12.6%. Downtrend -29% vs 200-day avg; 12-1 mom +37%; RSI 48. Quality z +0.02 (ROE 65%).

??? success "INTC (INTC) — 🟢 Buy, score +0.55"
    Within rebalance band of target 1.7%: no trade. Analyst target 116.37 USD vs 58.35 USD (+99%, 43 analysts); de-biased α +8.8% vs CAPM hurdle 14.0%. Downtrend -34% vs 200-day avg; 12-1 mom +52%; RSI 48. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? success "AMD (AMD) — 🟢 Buy, score +0.46"
    Within rebalance band of target 1.5%: no trade. Analyst target 619.51 USD vs 514.67 USD (+20%, 50 analysts); de-biased α -11.2% vs CAPM hurdle 14.9%. Uptrend +14% vs 200-day avg; 12-1 mom +168%; RSI 58. Quality z -0.15 (ROE 7%).

??? success "Infineon (IFX.DE) — 🟢 Buy, score +0.46"
    **TRIM 328 sh** → target 2.4% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 86.74 EUR vs 49.67 EUR (+75%, 23 analysts); de-biased α +2.7% vs CAPM hurdle 14.1%. Downtrend -14% vs 200-day avg; 12-1 mom +39%; RSI 58. Quality z -0.04 (ROE 6%).

??? success "ASML (ASML) — 🟢 Buy, score +0.40"
    Within rebalance band of target 2.4%: no trade. Analyst target 2,096.77 USD vs 1,431.94 USD (+46%, 16 analysts); de-biased α -3.9% vs CAPM hurdle 12.3%. Downtrend -10% vs 200-day avg; 12-1 mom +38%; RSI 56. Quality z +0.42 (ROE 50%).

??? success "ASX (ASX) — 🟢 Buy, score +0.26"
    **TRIM 144 sh** → target 1.3% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 51.00 USD vs 33.58 USD (+52%, 1 analysts); de-biased α -1.2% vs CAPM hurdle 11.9%. Downtrend -4% vs 200-day avg; 12-1 mom +123%; RSI 51. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "Advantest (6857.T) — ⚪ Hold, score +0.06"
    Hold zone: keep any existing position, no new money. Analyst target 42,686 JPY vs 29,130 JPY (+47%, 21 analysts); de-biased α -4.2% vs CAPM hurdle 13.4%. Downtrend -1% vs 200-day avg; 12-1 mom +32%; RSI 53. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.05"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 153.20 USD (+53%, 26 analysts); de-biased α -2.1% vs CAPM hurdle 11.1%. Downtrend -15% vs 200-day avg; 12-1 mom +24%; RSI 55. Quality z +0.51 (ROE 87%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score -0.03"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 652.20 EUR (+73%, 19 analysts); de-biased α +2.5% vs CAPM hurdle 13.2%. Downtrend -19% vs 200-day avg; 12-1 mom +34%; RSI 51. Quality z -0.10 (ROE 19%).

??? note "Samsung (005930.KS) — ⚪ Hold, score -0.04"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -26% vs 200-day avg; 12-1 mom +84%; RSI 42. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "Tokyo Electron (8035.T) — ⚪ Hold, score -0.18"
    Hold zone: keep any existing position, no new money. Analyst target 15,275 JPY vs 8,584 JPY (+78%, 23 analysts); de-biased α +4.0% vs CAPM hurdle 12.8%. Downtrend -17% vs 200-day avg; 12-1 mom +31%; RSI 50. Quality z -0.28 (ROE 29%).

??? note "GFS (GFS) — ⚪ Hold, score -0.19"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 40.14 USD (+89%, 22 analysts); de-biased α +6.8% vs CAPM hurdle 12.4%. Downtrend -26% vs 200-day avg; 12-1 mom +10%; RSI 53. Quality z -0.21 (ROE 8%).

??? note "Disco (6146.T) — ⚪ Hold, score -0.25"
    Hold zone: not owned, no entry. Analyst target 81,730 JPY vs 46,790 JPY (+75%, 20 analysts); de-biased α +3.5% vs CAPM hurdle 11.5%. Downtrend -25% vs 200-day avg; 12-1 mom -1%; RSI 52. Quality z +0.06 (ROE 25%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.27"
    Avoid: not owned. Analyst target 288.70 USD vs 194.35 USD (+49%, 40 analysts); de-biased α -5.3% vs CAPM hurdle 19.6%. Downtrend -19% vs 200-day avg; 12-1 mom +60%; RSI 57. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "TXN (TXN) — 🔴 Sell, score -0.46"
    Avoid: not owned. Analyst target 324.71 USD vs 298.67 USD (+9%, 31 analysts); de-biased α -12.6% vs CAPM hurdle 10.8%. Uptrend +10% vs 200-day avg; 12-1 mom +71%; RSI 56. Quality z +0.24 (ROE 30%).

??? failure "TER (TER) — 🔴 Sell, score -0.61"
    Avoid: not owned. Analyst target 446.47 USD vs 248.41 USD (+80%, 15 analysts); de-biased α +4.4% vs CAPM hurdle 12.3%. Downtrend -27% vs 200-day avg; 12-1 mom +27%; RSI 52. Quality z -0.31 (ROE 20%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.62"
    Avoid: not owned. Analyst target 531.31 USD vs 390.24 USD (+36%, 47 analysts); de-biased α -6.1% vs CAPM hurdle 11.2%. Uptrend +6% vs 200-day avg; 12-1 mom +9%; RSI 67. Quality z +0.26 (ROE 31%).

??? failure "QCOM (QCOM) — 🔴🔴 Strong Sell, score -0.90"
    Avoid: not owned. Analyst target 194.13 USD vs 169.76 USD (+14%, 30 analysts); de-biased α -11.4% vs CAPM hurdle 11.9%. Downtrend -1% vs 200-day avg; 12-1 mom -6%; RSI 55. Quality z +0.70 (ROE 23%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -1.02"
    Avoid: not owned. Analyst target 405.47 USD vs 325.71 USD (+24%, 26 analysts); de-biased α -8.9% vs CAPM hurdle 10.0%. Downtrend -1% vs 200-day avg; 12-1 mom -2%; RSI 58. Quality z +0.31 (ROE 22%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.22"
    Avoid: not owned. Analyst target 569.78 USD vs 482.33 USD (+18%, 26 analysts); de-biased α -10.6% vs CAPM hurdle 10.3%. Uptrend +9% vs 200-day avg; 12-1 mom -4%; RSI 62. Quality z +0.14 (ROE 7%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -1.26"
    Avoid: not owned. Analyst target 76.40 USD vs 33.30 USD (+129%, 10 analysts); de-biased α +16.5% vs CAPM hurdle 14.0%. Downtrend -39% vs 200-day avg; 12-1 mom -9%; RSI 49. Quality z -1.00 (ROE 9%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -1.35"
    Avoid: not owned. Analyst target 173.36 USD vs 160.25 USD (+8%, 11 analysts); de-biased α -13.2% vs CAPM hurdle 11.0%. Uptrend +13% vs 200-day avg; 12-1 mom +70%; RSI 57. Quality z -0.02 (ROE 6%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.42"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,638 JPY (+38%, 17 analysts); de-biased α -5.4% vs CAPM hurdle 10.8%. Downtrend -11% vs 200-day avg; 12-1 mom +15%; RSI 49. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.51"
    Avoid: not owned. Analyst target 95.99 HKD vs 50.10 HKD (+92%, 21 analysts); de-biased α +8.6% vs CAPM hurdle 7.3%. Downtrend -21% vs 200-day avg; 12-1 mom -29%; RSI 48. Quality z -0.99 (ROE 3%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 810.03 USD | $74,523 | 8.9% | Strong Buy |
| NVDA | NVIDIA | 453 | 138.99 USD | $62,962 | 7.5% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 176,400 KRW | $60,213 | 7.2% | Hold |
| AMAT | Applied Materials | 139 | 325.61 USD | $45,260 | 5.4% | Strong Buy |
| 000660.KS | SK hynix | 48 | 1,212,000 KRW | $43,358 | 5.2% | Strong Buy |
| IFX.DE | Infineon Technologies | 706 | 49.67 EUR | $37,473 | 4.5% | Buy |
| TSM | TSMC | 89 | 356.87 USD | $31,761 | 3.8% | Buy |
| LRCX | Lam Research | 125 | 196.82 USD | $24,603 | 2.9% | Buy |
| KLAC | KLA Corp | 150 | 153.20 USD | $22,980 | 2.7% | Hold |
| MRVL | Marvell Technology | 111 | 174.54 USD | $19,374 | 2.3% | Buy |
| 6857.T | Advantest | 100 | 29,130 JPY | $18,024 | 2.2% | Hold |
| ASML | ASML Holding | 12 | 1,431.94 USD | $17,183 | 2.1% | Buy |
| INTC | Intel | 285 | 58.35 USD | $16,631 | 2.0% | Buy |
| 8035.T | Tokyo Electron | 300 | 8,584 JPY | $15,934 | 1.9% | Hold |
| AMD | Advanced Micro Devices | 22 | 514.67 USD | $11,323 | 1.4% | Buy |
| ASX | ASE Technology | 326 | 33.58 USD | $10,945 | 1.3% | Buy |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
| 2026-12-18 18:55 UTC | ADD | LRCX | 46 | 196.82 | $9,054 |
| 2026-12-18 18:55 UTC | TRIM | ASX | -144 | 33.58 | $4,835 |
| 2026-12-18 13:54 UTC | ADD | IFX.DE | 323 | 48.38 | $16,709 |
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

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 50.1%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
