---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-29 01:55 UTC (Mon Dec 28, 08:55 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Mon 20:55) · Tokyo 🟢 open (Tue 10:55) · Korea 🟢 open (Tue 10:55) · Hong Kong 🟢 open (Tue 09:55) · Xetra 🔴 closed (Tue 02:55) · Euronext Amsterdam 🔴 closed (Tue 02:55)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$819,160** | $311,335 (38%) | $507,826 (62%) | -18.08% | -74.75% | 🔴 Risk-off (-12.4%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $819,160), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| TRIM | **NVDA**<br><small>NVIDIA</small> | 176 | 141.87 USD | $24,969 | Queued · NYSE/Nasdaq closed | analyst α +0.55 · momentum -0.41 |
| ADD | **SK hynix**<br><small>000660.KS</small> | 21 | 1,165,000 KRW | $18,347 | Executed (paper) | momentum +0.53 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +3.09 | **MU**<br><small>Micron Technology</small> | 745.63 USD | +104% | +7.7% | +110% | -8% | 48 | +0.12 | 8.4% → 9.8% | – | analyst α +0.41 · momentum +0.41 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +2.44 | **SK hynix**<br><small>000660.KS</small> | 1,165,000 KRW | – | +0.0% | +114% | -24% | 46 | +0.62 | 7.4% → 7.5% | ADD 21 | momentum +0.53 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.11 | **AMAT**<br><small>Applied Materials</small> | 303.98 USD | +110% | +10.0% | +20% | -31% | 44 | +0.03 | 5.3% → 4.8% | – | analyst α +0.48 · trend -0.14 |
| 🟢🟢 Strong Buy | +0.86 | **MRVL**<br><small>Marvell Technology</small> | 162.04 USD | +81% | +2.1% | +52% | -18% | 50 | -0.12 | 2.8% → 2.8% | – | momentum +0.20 · analyst α +0.15 · ⚠️ rich valuation |
| 🟢 Buy | +0.72 | **NVDA**<br><small>NVIDIA</small> | 141.87 USD | +131% | +14.6% | -21% | -28% | 47 | +0.47 | 6.7% → 3.6% | TRIM 176 | analyst α +0.55 · momentum -0.41 |
| 🟢 Buy | +0.69 | **Advantest**<br><small>6857.T</small> | 26,980 JPY | +58% | -3.5% | +45% | -9% | 47 | +0.33 | 2.0% → 2.4% | – | quality +0.16 · analyst α -0.15 · ⚠️ rich valuation |
| 🟢 Buy | +0.59 | **TSM**<br><small>TSMC</small> | 348.04 USD | +59% | -2.6% | +15% | -13% | 47 | +0.58 | 3.8% → 3.6% | – | quality +0.28 · analyst α -0.12 |
| 🟢 Buy | +0.40 | **ASML**<br><small>ASML Holding</small> | 1,401.51 USD | +50% | -5.3% | +23% | -12% | 53 | +0.42 | 2.6% → 2.3% | – | analyst α -0.19 · quality +0.18 |
| 🟢 Buy | +0.28 | **ASX**<br><small>ASE Technology</small> | 31.10 USD | +64% | -0.7% | +92% | -12% | 45 | -0.68 | 1.2% → 1.3% | – | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.24 | **Tokyo Electron**<br><small>8035.T</small> | 8,149 JPY | +87% | +4.2% | +42% | -22% | 46 | -0.28 | 1.8% → 1.8% | – | analyst α +0.19 · quality -0.18 |
| ⚪ Hold | +0.17 | **LRCX**<br><small>Lam Research</small> | 185.93 USD | +102% | +7.6% | +5% | -33% | 45 | +0.02 | 2.1% → 2.1% | – | analyst α +0.36 · trend -0.18 |
| ⚪ Hold | +0.08 | **KLAC**<br><small>KLA Corp</small> | 141.79 USD | +65% | -1.2% | +6% | -22% | 48 | +0.51 | 1.6% → 1.6% | – | quality +0.24 · momentum -0.10 |
| ⚪ Hold | +0.05 | **Samsung**<br><small>005930.KS</small> | 180,200 KRW | – | +0.0% | +79% | -25% | 46 | -0.26 | 7.6% → 7.6% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.03 | **Infineon**<br><small>IFX.DE</small> | 49.26 EUR | +76% | +0.9% | +12% | -15% | 56 | -0.04 | 4.5% → 4.5% | – | analyst α +0.05 · quality -0.04 |
| ⚪ Hold | -0.01 | **INTC**<br><small>Intel</small> | 58.44 USD | +99% | +6.5% | +51% | -34% | 49 | -0.62 | 2.0% → 2.0% | – | analyst α +0.31 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | -0.04 | **ASMI**<br><small>ASM.AS</small> | 629.00 EUR | +79% | +1.9% | +8% | -22% | 47 | -0.10 | 0.0% → 0.0% | – | analyst α +0.12 · quality -0.06 |
| ⚪ Hold | -0.21 | **AMD**<br><small>Advanced Micro Devices</small> | 484.40 USD | +28% | -11.5% | +89% | +5% | 53 | -0.15 | 2.2% → 2.2% | – | analyst α -0.48 · momentum +0.30 |
| 🔴 Sell | -0.39 | **Disco**<br><small>6146.T</small> | 46,770 JPY | +75% | +1.3% | -5% | -24% | 53 | +0.06 | 0.0% → 0.0% | – | momentum -0.20 · analyst α +0.08 |
| 🔴 Sell | -0.43 | **QCOM**<br><small>Qualcomm</small> | 164.53 USD | +18% | -12.7% | -2% | -4% | 51 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴 Sell | -0.46 | **GFS**<br><small>GlobalFoundries</small> | 39.02 USD | +95% | +5.9% | +2% | -27% | 51 | -0.21 | 0.0% → 0.0% | – | analyst α +0.23 · momentum -0.14 |
| 🔴 Sell | -0.52 | **TER**<br><small>Teradyne</small> | 228.19 USD | +96% | +6.2% | +7% | -33% | 47 | -0.31 | 0.0% → 0.0% | – | analyst α +0.27 · quality -0.21 |
| 🔴 Sell | -0.60 | **ARM**<br><small>Arm Holdings</small> | 187.12 USD | +54% | -6.1% | +45% | -22% | 54 | +0.04 | 0.0% → 0.0% | – | analyst α -0.27 · momentum +0.10 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.69 | **SMIC**<br><small>0981.HK</small> | 42.20 HKD | +127% | +15.3% | -17% | -33% | 31 | -0.99 | 0.0% → 0.0% | – | analyst α +0.66 · momentum -0.35 |
| 🔴 Sell | -0.74 | **AVGO**<br><small>Broadcom</small> | 404.29 USD | +31% | -9.5% | -14% | +10% | 68 | +0.26 | 0.0% → 0.0% | – | analyst α -0.41 · trend +0.32 |
| 🔴🔴 Strong Sell | -0.87 | **TXN**<br><small>Texas Instruments</small> | 295.29 USD | +10% | -14.5% | +56% | +8% | 55 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -0.93 | **CDNS**<br><small>Cadence Design Systems</small> | 278.44 USD | +46% | -5.8% | -7% | -15% | 38 | +0.31 | 0.0% → 0.0% | – | analyst α -0.23 · momentum -0.23 |
| 🔴🔴 Strong Sell | -1.05 | **Shin-Etsu**<br><small>4063.T</small> | 5,564 JPY | +40% | -7.1% | +21% | -12% | 47 | -0.20 | 0.0% → 0.0% | – | analyst α -0.31 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.11 | **ENTG**<br><small>Entegris</small> | 147.54 USD | +18% | -13.0% | +51% | +4% | 50 | -0.02 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.18 |
| 🔴🔴 Strong Sell | -1.31 | **AMKR**<br><small>Amkor Technology</small> | 31.15 USD | +145% | +18.3% | -21% | -43% | 45 | -1.00 | 0.0% → 0.0% | – | analyst α +0.85 · momentum -0.53 |
| 🔴🔴 Strong Sell | -1.38 | **SNPS**<br><small>Synopsys</small> | 420.62 USD | +35% | -8.4% | -15% | -5% | 44 | +0.14 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.30 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +3.09"
    Within rebalance band of target 9.8%: no trade. Analyst target 1,520.02 USD vs 745.63 USD (+104%, 46 analysts); de-biased α +7.7% vs CAPM hurdle 14.0%. Downtrend -8% vs 200-day avg; 12-1 mom +110%; RSI 48. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +2.44"
    **ADD 21 sh** → target 7.5% of NAV (sized ∝ score ÷ σ(e), cap 10%). No reliable analyst target: α set to 0. Downtrend -24% vs 200-day avg; 12-1 mom +114%; RSI 46. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.11"
    Within rebalance band of target 4.8%: no trade. Analyst target 638.94 USD vs 303.98 USD (+110%, 36 analysts); de-biased α +10.0% vs CAPM hurdle 11.6%. Downtrend -31% vs 200-day avg; 12-1 mom +20%; RSI 44. Quality z +0.03 (ROE 36%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.86"
    Within rebalance band of target 2.8%: no trade. Analyst target 293.88 USD vs 162.04 USD (+81%, 43 analysts); de-biased α +2.1% vs CAPM hurdle 14.1%. Downtrend -18% vs 200-day avg; 12-1 mom +52%; RSI 50. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "NVDA (NVDA) — 🟢 Buy, score +0.72"
    **TRIM 176 sh** → target 3.6% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 141.87 USD (+131%, 59 analysts); de-biased α +14.6% vs CAPM hurdle 13.9%. Downtrend -28% vs 200-day avg; 12-1 mom -21%; RSI 47. Quality z +0.47 (ROE 101%).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.69"
    Within rebalance band of target 2.4%: no trade. Analyst target 42,686 JPY vs 26,980 JPY (+58%, 21 analysts); de-biased α -3.5% vs CAPM hurdle 13.4%. Downtrend -9% vs 200-day avg; 12-1 mom +45%; RSI 47. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "TSM (TSM) — 🟢 Buy, score +0.59"
    Within rebalance band of target 3.6%: no trade. Analyst target 552.26 USD vs 348.04 USD (+59%, 20 analysts); de-biased α -2.6% vs CAPM hurdle 10.8%. Downtrend -13% vs 200-day avg; 12-1 mom +15%; RSI 47. Quality z +0.58 (ROE 35%).

??? success "ASML (ASML) — 🟢 Buy, score +0.40"
    Within rebalance band of target 2.3%: no trade. Analyst target 2,096.77 USD vs 1,401.51 USD (+50%, 16 analysts); de-biased α -5.3% vs CAPM hurdle 12.3%. Downtrend -12% vs 200-day avg; 12-1 mom +23%; RSI 53. Quality z +0.42 (ROE 50%).

??? success "ASX (ASX) — 🟢 Buy, score +0.28"
    Within rebalance band of target 1.3%: no trade. Analyst target 51.00 USD vs 31.10 USD (+64%, 1 analysts); de-biased α -0.7% vs CAPM hurdle 11.9%. Downtrend -12% vs 200-day avg; 12-1 mom +92%; RSI 45. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "Tokyo Electron (8035.T) — ⚪ Hold, score +0.24"
    Hold zone: keep any existing position, no new money. Analyst target 15,275 JPY vs 8,149 JPY (+87%, 23 analysts); de-biased α +4.2% vs CAPM hurdle 12.8%. Downtrend -22% vs 200-day avg; 12-1 mom +42%; RSI 46. Quality z -0.28 (ROE 29%).

??? note "LRCX (LRCX) — ⚪ Hold, score +0.17"
    Hold zone: keep any existing position, no new money. Analyst target 375.06 USD vs 185.93 USD (+102%, 31 analysts); de-biased α +7.6% vs CAPM hurdle 12.6%. Downtrend -33% vs 200-day avg; 12-1 mom +5%; RSI 45. Quality z +0.02 (ROE 65%).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.08"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 141.79 USD (+65%, 26 analysts); de-biased α -1.2% vs CAPM hurdle 11.1%. Downtrend -22% vs 200-day avg; 12-1 mom +6%; RSI 48. Quality z +0.51 (ROE 87%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.05"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -25% vs 200-day avg; 12-1 mom +79%; RSI 46. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "Infineon (IFX.DE) — ⚪ Hold, score +0.03"
    Hold zone: keep any existing position, no new money. Analyst target 86.74 EUR vs 49.26 EUR (+76%, 23 analysts); de-biased α +0.9% vs CAPM hurdle 14.1%. Downtrend -15% vs 200-day avg; 12-1 mom +12%; RSI 56. Quality z -0.04 (ROE 6%).

??? note "INTC (INTC) — ⚪ Hold, score -0.01"
    Hold zone: keep any existing position, no new money. Analyst target 116.37 USD vs 58.44 USD (+99%, 43 analysts); de-biased α +6.5% vs CAPM hurdle 14.0%. Downtrend -34% vs 200-day avg; 12-1 mom +51%; RSI 49. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? note "ASMI (ASM.AS) — ⚪ Hold, score -0.04"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 629.00 EUR (+79%, 19 analysts); de-biased α +1.9% vs CAPM hurdle 13.2%. Downtrend -22% vs 200-day avg; 12-1 mom +8%; RSI 47. Quality z -0.10 (ROE 19%).

??? note "AMD (AMD) — ⚪ Hold, score -0.21"
    Hold zone: keep any existing position, no new money. Analyst target 619.51 USD vs 484.40 USD (+28%, 50 analysts); de-biased α -11.5% vs CAPM hurdle 14.9%. Uptrend +5% vs 200-day avg; 12-1 mom +89%; RSI 53. Quality z -0.15 (ROE 7%).

??? failure "Disco (6146.T) — 🔴 Sell, score -0.39"
    Avoid: not owned. Analyst target 81,730 JPY vs 46,770 JPY (+75%, 20 analysts); de-biased α +1.3% vs CAPM hurdle 11.5%. Downtrend -24% vs 200-day avg; 12-1 mom -5%; RSI 53. Quality z +0.06 (ROE 25%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.43"
    Avoid: not owned. Analyst target 194.13 USD vs 164.53 USD (+18%, 30 analysts); de-biased α -12.7% vs CAPM hurdle 11.9%. Downtrend -4% vs 200-day avg; 12-1 mom -2%; RSI 51. Quality z +0.70 (ROE 23%).

??? failure "GFS (GFS) — 🔴 Sell, score -0.46"
    Avoid: not owned. Analyst target 76.00 USD vs 39.02 USD (+95%, 22 analysts); de-biased α +5.9% vs CAPM hurdle 12.4%. Downtrend -27% vs 200-day avg; 12-1 mom +2%; RSI 51. Quality z -0.21 (ROE 8%).

??? failure "TER (TER) — 🔴 Sell, score -0.52"
    Avoid: not owned. Analyst target 446.47 USD vs 228.19 USD (+96%, 15 analysts); de-biased α +6.2% vs CAPM hurdle 12.3%. Downtrend -33% vs 200-day avg; 12-1 mom +7%; RSI 47. Quality z -0.31 (ROE 20%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.60"
    Avoid: not owned. Analyst target 288.70 USD vs 187.12 USD (+54%, 40 analysts); de-biased α -6.1% vs CAPM hurdle 19.6%. Downtrend -22% vs 200-day avg; 12-1 mom +45%; RSI 54. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "SMIC (0981.HK) — 🔴 Sell, score -0.69"
    Avoid: not owned. Analyst target 95.99 HKD vs 42.20 HKD (+127%, 21 analysts); de-biased α +15.3% vs CAPM hurdle 7.3%. Downtrend -33% vs 200-day avg; 12-1 mom -17%; RSI 31. Quality z -0.99 (ROE 3%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.74"
    Avoid: not owned. Analyst target 531.31 USD vs 404.29 USD (+31%, 47 analysts); de-biased α -9.5% vs CAPM hurdle 11.2%. Uptrend +10% vs 200-day avg; 12-1 mom -14%; RSI 68. Quality z +0.26 (ROE 31%).

??? failure "TXN (TXN) — 🔴🔴 Strong Sell, score -0.87"
    Avoid: not owned. Analyst target 324.71 USD vs 295.29 USD (+10%, 31 analysts); de-biased α -14.5% vs CAPM hurdle 10.8%. Uptrend +8% vs 200-day avg; 12-1 mom +56%; RSI 55. Quality z +0.24 (ROE 30%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.93"
    Avoid: not owned. Analyst target 405.47 USD vs 278.44 USD (+46%, 26 analysts); de-biased α -5.8% vs CAPM hurdle 10.0%. Downtrend -15% vs 200-day avg; 12-1 mom -7%; RSI 38. Quality z +0.31 (ROE 22%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.05"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,564 JPY (+40%, 17 analysts); de-biased α -7.1% vs CAPM hurdle 10.8%. Downtrend -12% vs 200-day avg; 12-1 mom +21%; RSI 47. Quality z -0.20 (ROE 10%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -1.11"
    Avoid: not owned. Analyst target 173.36 USD vs 147.54 USD (+18%, 11 analysts); de-biased α -13.0% vs CAPM hurdle 11.0%. Uptrend +4% vs 200-day avg; 12-1 mom +51%; RSI 50. Quality z -0.02 (ROE 6%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -1.31"
    Avoid: not owned. Analyst target 76.40 USD vs 31.15 USD (+145%, 10 analysts); de-biased α +18.3% vs CAPM hurdle 14.0%. Downtrend -43% vs 200-day avg; 12-1 mom -21%; RSI 45. Quality z -1.00 (ROE 9%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.38"
    Avoid: not owned. Analyst target 569.78 USD vs 420.62 USD (+35%, 26 analysts); de-biased α -8.4% vs CAPM hurdle 10.3%. Downtrend -5% vs 200-day avg; 12-1 mom -15%; RSI 44. Quality z +0.14 (ROE 7%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 745.63 USD | $68,598 | 8.4% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 180,200 KRW | $61,894 | 7.6% | Hold |
| 000660.KS | SK hynix | 69 | 1,165,000 KRW | $60,284 | 7.4% | Strong Buy |
| NVDA | NVIDIA | 387 | 141.87 USD | $54,904 | 6.7% | Buy |
| AMAT | Applied Materials | 142 | 303.98 USD | $43,165 | 5.3% | Strong Buy |
| IFX.DE | Infineon Technologies | 706 | 49.26 EUR | $37,132 | 4.5% | Hold |
| TSM | TSMC | 89 | 348.04 USD | $30,976 | 3.8% | Buy |
| MRVL | Marvell Technology | 143 | 162.04 USD | $23,172 | 2.8% | Strong Buy |
| ASML | ASML Holding | 15 | 1,401.51 USD | $21,023 | 2.6% | Buy |
| AMD | Advanced Micro Devices | 37 | 484.40 USD | $17,923 | 2.2% | Hold |
| LRCX | Lam Research | 93 | 185.93 USD | $17,291 | 2.1% | Hold |
| INTC | Intel | 285 | 58.44 USD | $16,657 | 2.0% | Hold |
| 6857.T | Advantest | 100 | 26,980 JPY | $16,591 | 2.0% | Buy |
| 8035.T | Tokyo Electron | 300 | 8,149 JPY | $15,033 | 1.8% | Hold |
| KLAC | KLA Corp | 92 | 141.79 USD | $13,045 | 1.6% | Hold |
| ASX | ASE Technology | 326 | 31.10 USD | $10,139 | 1.2% | Buy |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
| 2026-12-29 01:55 UTC | ADD | 000660.KS | 21 | 1,165,000.00 | $18,347 |
| 2026-12-24 17:45 UTC | ADD | ASML | 3 | 1,347.51 | $4,043 |
| 2026-12-24 17:45 UTC | TRIM | AMAT | -34 | 297.04 | $10,099 |
| 2026-12-24 17:45 UTC | TRIM | LRCX | -39 | 179.11 | $6,985 |
| 2026-12-23 17:18 UTC | ADD | NVDA | 83 | 135.88 | $11,278 |
| 2026-12-23 17:18 UTC | ADD | LRCX | 34 | 176.52 | $6,002 |
| 2026-12-22 16:47 UTC | ADD | MRVL | 32 | 158.75 | $5,080 |
| 2026-12-22 16:47 UTC | TRIM | KLAC | -58 | 137.37 | $7,967 |
| 2026-12-21 18:58 UTC | ADD | AMAT | 37 | 312.02 | $11,545 |
| 2026-12-21 18:58 UTC | ADD | AMD | 15 | 499.32 | $7,490 |
| 2026-12-21 18:58 UTC | TRIM | LRCX | -27 | 187.74 | $5,069 |
| 2026-12-21 18:58 UTC | TRIM | NVDA | -149 | 141.52 | $21,086 |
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

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 58.9%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
