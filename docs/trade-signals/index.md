---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-17 16:36 UTC (Thu Dec 17, 11:36 AM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🟢 open (Thu 11:36) · Tokyo 🔴 closed (Fri 01:36) · Korea 🔴 closed (Fri 01:36) · Hong Kong 🔴 closed (Fri 00:36) · Xetra 🔴 closed (Thu 17:36) · Euronext Amsterdam 🔴 closed (Thu 17:36)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$833,573** | $344,912 (41%) | $488,661 (59%) | -16.64% | -74.22% | 🔴 Risk-off (-10.1%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $833,573), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| BUY (new) | **NVDA**<br><small>NVIDIA</small> | 453 | 135.16 USD | $61,228 | Executed (paper) | analyst α +0.85 · momentum -0.35 |
| TRIM | **MRVL**<br><small>Marvell Technology</small> | 114 | 172.01 USD | $19,609 | Executed (paper) | momentum +0.23 · quality -0.08 · ⚠️ rich valuation |
| TRIM | **MU**<br><small>Micron Technology</small> | 19 | 834.88 USD | $15,863 | Executed (paper) | momentum +0.53 · analyst α +0.27 · ⚠️ cycle-peak P/E |
| ADD | **Infineon**<br><small>IFX.DE</small> | 293 | 48.01 EUR | $15,066 | Queued · Xetra closed | analyst α +0.23 · momentum +0.10 |
| BUY (new) | **AMD**<br><small>Advanced Micro Devices</small> | 22 | 493.49 USD | $10,857 | Executed (paper) | analyst α -0.41 · momentum +0.41 |
| TRIM | **LRCX**<br><small>Lam Research</small> | 33 | 196.88 USD | $6,497 | Executed (paper) | analyst α +0.31 · trend -0.18 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.88 | **MU**<br><small>Micron Technology</small> | 834.88 USD | +82% | +4.0% | +207% | +4% | 58 | +0.12 | 9.2% → 9.2% | TRIM 19 | momentum +0.53 · analyst α +0.27 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.79 | **SK hynix**<br><small>000660.KS</small> | 1,222,500 KRW | – | +0.0% | +111% | -20% | 50 | +0.62 | 5.2% → 5.5% | – | momentum +0.35 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.43 | **NVDA**<br><small>NVIDIA</small> | 135.16 USD | +142% | +19.2% | -12% | -32% | 42 | +0.47 | 7.3% → 7.4% | BUY 453 | analyst α +0.85 · momentum -0.35 |
| 🟢🟢 Strong Buy | +1.14 | **AMAT**<br><small>Applied Materials</small> | 323.31 USD | +98% | +8.6% | +35% | -27% | 48 | +0.03 | 5.4% → 5.0% | – | analyst α +0.48 · trend -0.16 |
| 🟢🟢 Strong Buy | +0.82 | **Infineon**<br><small>IFX.DE</small> | 48.01 EUR | +81% | +3.8% | +40% | -17% | 54 | -0.04 | 2.4% → 4.2% | ADD 293 | analyst α +0.23 · momentum +0.10 |
| 🟢 Buy | +0.69 | **MRVL**<br><small>Marvell Technology</small> | 172.01 USD | +71% | +1.2% | +77% | -12% | 57 | -0.12 | 2.3% → 2.3% | TRIM 114 | momentum +0.23 · quality -0.08 · ⚠️ rich valuation |
| 🟢 Buy | +0.62 | **TSM**<br><small>TSMC</small> | 353.06 USD | +56% | -1.4% | +26% | -12% | 49 | +0.58 | 3.8% → 3.8% | – | quality +0.28 · analyst α -0.08 |
| 🟢 Buy | +0.53 | **INTC**<br><small>Intel</small> | 57.57 USD | +102% | +9.0% | +48% | -35% | 47 | -0.62 | 2.0% → 1.6% | – | analyst α +0.55 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| 🟢 Buy | +0.42 | **AMD**<br><small>Advanced Micro Devices</small> | 493.49 USD | +26% | -10.3% | +141% | +9% | 55 | -0.15 | 1.3% → 1.3% | BUY 22 | analyst α -0.41 · momentum +0.41 |
| 🟢 Buy | +0.39 | **LRCX**<br><small>Lam Research</small> | 196.88 USD | +90% | +6.5% | +29% | -29% | 48 | +0.02 | 1.9% → 1.9% | TRIM 33 | analyst α +0.31 · trend -0.18 |
| ⚪ Hold | +0.16 | **ASX**<br><small>ASE Technology</small> | 33.57 USD | +52% | -1.4% | +110% | -4% | 51 | -0.68 | 1.9% → 1.9% | – | momentum +0.30 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.12 | **Tokyo Electron**<br><small>8035.T</small> | 8,584 JPY | +78% | +3.5% | +34% | -17% | 50 | -0.28 | 1.9% → 1.9% | – | analyst α +0.19 · quality -0.18 |
| ⚪ Hold | +0.07 | **ASMI**<br><small>ASM.AS</small> | 655.20 EUR | +72% | +1.8% | +31% | -19% | 52 | -0.10 | 0.0% → 0.0% | – | analyst α +0.08 · quality -0.06 |
| ⚪ Hold | +0.06 | **Advantest**<br><small>6857.T</small> | 27,890 JPY | +53% | -3.1% | +25% | -6% | 50 | +0.33 | 2.1% → 2.1% | – | quality +0.16 · analyst α -0.15 · ⚠️ rich valuation |
| ⚪ Hold | +0.00 | **Samsung**<br><small>005930.KS</small> | 178,600 KRW | – | +0.0% | +84% | -25% | 43 | -0.26 | 7.3% → 7.3% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | -0.01 | **ASML**<br><small>ASML Holding</small> | 1,391.22 USD | +51% | -3.3% | +29% | -12% | 52 | +0.42 | 2.0% → 2.0% | – | analyst α -0.19 · quality +0.18 |
| ⚪ Hold | -0.02 | **KLAC**<br><small>KLA Corp</small> | 149.65 USD | +56% | -1.6% | +19% | -17% | 53 | +0.51 | 2.7% → 2.7% | – | quality +0.24 · momentum -0.12 |
| ⚪ Hold | -0.15 | **GFS**<br><small>GlobalFoundries</small> | 39.63 USD | +92% | +6.9% | +7% | -27% | 52 | -0.21 | 0.0% → 0.0% | – | analyst α +0.36 · momentum -0.14 |
| 🔴 Sell | -0.34 | **ARM**<br><small>Arm Holdings</small> | 189.74 USD | +52% | -4.9% | +51% | -20% | 56 | +0.04 | 0.0% → 0.0% | – | analyst α -0.23 · momentum +0.14 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.34 | **Disco**<br><small>6146.T</small> | 46,950 JPY | +74% | +2.8% | -1% | -25% | 53 | +0.06 | 0.0% → 0.0% | – | momentum -0.20 · analyst α +0.12 |
| 🔴 Sell | -0.53 | **TXN**<br><small>Texas Instruments</small> | 285.51 USD | +14% | -11.8% | +70% | +6% | 52 | +0.24 | 0.0% → 0.0% | – | analyst α -0.66 · momentum +0.20 |
| 🔴 Sell | -0.66 | **AVGO**<br><small>Broadcom</small> | 378.99 USD | +40% | -5.6% | +1% | +3% | 65 | +0.26 | 0.0% → 0.0% | – | analyst α -0.31 · momentum -0.17 |
| 🔴 Sell | -0.69 | **TER**<br><small>Teradyne</small> | 254.24 USD | +76% | +2.9% | +22% | -25% | 54 | -0.31 | 0.0% → 0.0% | – | quality -0.21 · analyst α +0.15 |
| 🔴 Sell | -0.71 | **QCOM**<br><small>Qualcomm</small> | 165.61 USD | +17% | -11.2% | -4% | -3% | 52 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴🔴 Strong Sell | -1.04 | **CDNS**<br><small>Cadence Design Systems</small> | 323.77 USD | +25% | -9.2% | -4% | -2% | 57 | +0.31 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.26 |
| 🔴🔴 Strong Sell | -1.10 | **ENTG**<br><small>Entegris</small> | 158.48 USD | +9% | -13.3% | +61% | +12% | 56 | -0.02 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.32 |
| 🔴🔴 Strong Sell | -1.27 | **Shin-Etsu**<br><small>4063.T</small> | 5,582 JPY | +39% | -5.5% | +20% | -12% | 47 | -0.20 | 0.0% → 0.0% | – | analyst α -0.27 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.39 | **SNPS**<br><small>Synopsys</small> | 474.07 USD | +20% | -10.5% | -6% | +8% | 60 | +0.14 | 0.0% → 0.0% | – | analyst α -0.48 · momentum -0.30 |
| 🔴🔴 Strong Sell | -1.41 | **AMKR**<br><small>Amkor Technology</small> | 33.17 USD | +130% | +16.2% | -15% | -39% | 49 | -1.00 | 0.0% → 0.0% | – | analyst α +0.66 · quality -0.43 |
| 🔴🔴 Strong Sell | -1.47 | **SMIC**<br><small>0981.HK</small> | 50.10 HKD | +92% | +8.1% | -29% | -21% | 48 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · analyst α +0.41 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.88"
    **TRIM 19 sh** → target 9.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 1,520.02 USD vs 834.88 USD (+82%, 46 analysts); de-biased α +4.0% vs CAPM hurdle 14.0%. Uptrend +4% vs 200-day avg; 12-1 mom +207%; RSI 58. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.79"
    Within rebalance band of target 5.5%: no trade. No reliable analyst target: α set to 0. Downtrend -20% vs 200-day avg; 12-1 mom +111%; RSI 50. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.43"
    **BUY (new) 453 sh** → target 7.4% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 135.16 USD (+142%, 59 analysts); de-biased α +19.2% vs CAPM hurdle 13.9%. Downtrend -32% vs 200-day avg; 12-1 mom -12%; RSI 42. Quality z +0.47 (ROE 101%).

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.14"
    Within rebalance band of target 5.0%: no trade. Analyst target 638.94 USD vs 323.31 USD (+98%, 36 analysts); de-biased α +8.6% vs CAPM hurdle 11.6%. Downtrend -27% vs 200-day avg; 12-1 mom +35%; RSI 48. Quality z +0.03 (ROE 36%).

??? success "Infineon (IFX.DE) — 🟢🟢 Strong Buy, score +0.82"
    **ADD 293 sh** → target 4.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 86.74 EUR vs 48.01 EUR (+81%, 23 analysts); de-biased α +3.8% vs CAPM hurdle 14.1%. Downtrend -17% vs 200-day avg; 12-1 mom +40%; RSI 54. Quality z -0.04 (ROE 6%).

??? success "MRVL (MRVL) — 🟢 Buy, score +0.69"
    **TRIM 114 sh** → target 2.3% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 293.88 USD vs 172.01 USD (+71%, 43 analysts); de-biased α +1.2% vs CAPM hurdle 14.1%. Downtrend -12% vs 200-day avg; 12-1 mom +77%; RSI 57. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "TSM (TSM) — 🟢 Buy, score +0.62"
    Within rebalance band of target 3.8%: no trade. Analyst target 552.26 USD vs 353.06 USD (+56%, 20 analysts); de-biased α -1.4% vs CAPM hurdle 10.8%. Downtrend -12% vs 200-day avg; 12-1 mom +26%; RSI 49. Quality z +0.58 (ROE 35%).

??? success "INTC (INTC) — 🟢 Buy, score +0.53"
    Within rebalance band of target 1.6%: no trade. Analyst target 116.37 USD vs 57.57 USD (+102%, 43 analysts); de-biased α +9.0% vs CAPM hurdle 14.0%. Downtrend -35% vs 200-day avg; 12-1 mom +48%; RSI 47. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? success "AMD (AMD) — 🟢 Buy, score +0.42"
    **BUY (new) 22 sh** → target 1.3% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 619.51 USD vs 493.49 USD (+26%, 50 analysts); de-biased α -10.3% vs CAPM hurdle 14.9%. Uptrend +9% vs 200-day avg; 12-1 mom +141%; RSI 55. Quality z -0.15 (ROE 7%).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.39"
    **TRIM 33 sh** → target 1.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 375.06 USD vs 196.88 USD (+90%, 31 analysts); de-biased α +6.5% vs CAPM hurdle 12.6%. Downtrend -29% vs 200-day avg; 12-1 mom +29%; RSI 48. Quality z +0.02 (ROE 65%).

??? note "ASX (ASX) — ⚪ Hold, score +0.16"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 33.57 USD (+52%, 1 analysts); de-biased α -1.4% vs CAPM hurdle 11.9%. Downtrend -4% vs 200-day avg; 12-1 mom +110%; RSI 51. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "Tokyo Electron (8035.T) — ⚪ Hold, score +0.12"
    Hold zone: keep any existing position, no new money. Analyst target 15,275 JPY vs 8,584 JPY (+78%, 23 analysts); de-biased α +3.5% vs CAPM hurdle 12.8%. Downtrend -17% vs 200-day avg; 12-1 mom +34%; RSI 50. Quality z -0.28 (ROE 29%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score +0.07"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 655.20 EUR (+72%, 19 analysts); de-biased α +1.8% vs CAPM hurdle 13.2%. Downtrend -19% vs 200-day avg; 12-1 mom +31%; RSI 52. Quality z -0.10 (ROE 19%).

??? note "Advantest (6857.T) — ⚪ Hold, score +0.06"
    Hold zone: keep any existing position, no new money. Analyst target 42,686 JPY vs 27,890 JPY (+53%, 21 analysts); de-biased α -3.1% vs CAPM hurdle 13.4%. Downtrend -6% vs 200-day avg; 12-1 mom +25%; RSI 50. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.00"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -25% vs 200-day avg; 12-1 mom +84%; RSI 43. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "ASML (ASML) — ⚪ Hold, score -0.01"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,391.22 USD (+51%, 16 analysts); de-biased α -3.3% vs CAPM hurdle 12.3%. Downtrend -12% vs 200-day avg; 12-1 mom +29%; RSI 52. Quality z +0.42 (ROE 50%).

??? note "KLAC (KLAC) — ⚪ Hold, score -0.02"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 149.65 USD (+56%, 26 analysts); de-biased α -1.6% vs CAPM hurdle 11.1%. Downtrend -17% vs 200-day avg; 12-1 mom +19%; RSI 53. Quality z +0.51 (ROE 87%).

??? note "GFS (GFS) — ⚪ Hold, score -0.15"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 39.63 USD (+92%, 22 analysts); de-biased α +6.9% vs CAPM hurdle 12.4%. Downtrend -27% vs 200-day avg; 12-1 mom +7%; RSI 52. Quality z -0.21 (ROE 8%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.34"
    Avoid: not owned. Analyst target 288.70 USD vs 189.74 USD (+52%, 40 analysts); de-biased α -4.9% vs CAPM hurdle 19.6%. Downtrend -20% vs 200-day avg; 12-1 mom +51%; RSI 56. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "Disco (6146.T) — 🔴 Sell, score -0.34"
    Avoid: not owned. Analyst target 81,730 JPY vs 46,950 JPY (+74%, 20 analysts); de-biased α +2.8% vs CAPM hurdle 11.5%. Downtrend -25% vs 200-day avg; 12-1 mom -1%; RSI 53. Quality z +0.06 (ROE 25%).

??? failure "TXN (TXN) — 🔴 Sell, score -0.53"
    Avoid: not owned. Analyst target 324.71 USD vs 285.51 USD (+14%, 31 analysts); de-biased α -11.8% vs CAPM hurdle 10.8%. Uptrend +6% vs 200-day avg; 12-1 mom +70%; RSI 52. Quality z +0.24 (ROE 30%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.66"
    Avoid: not owned. Analyst target 531.31 USD vs 378.99 USD (+40%, 47 analysts); de-biased α -5.6% vs CAPM hurdle 11.2%. Uptrend +3% vs 200-day avg; 12-1 mom +1%; RSI 65. Quality z +0.26 (ROE 31%).

??? failure "TER (TER) — 🔴 Sell, score -0.69"
    Avoid: not owned. Analyst target 446.47 USD vs 254.24 USD (+76%, 15 analysts); de-biased α +2.9% vs CAPM hurdle 12.3%. Downtrend -25% vs 200-day avg; 12-1 mom +22%; RSI 54. Quality z -0.31 (ROE 20%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.71"
    Avoid: not owned. Analyst target 194.13 USD vs 165.61 USD (+17%, 30 analysts); de-biased α -11.2% vs CAPM hurdle 11.9%. Downtrend -3% vs 200-day avg; 12-1 mom -4%; RSI 52. Quality z +0.70 (ROE 23%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -1.04"
    Avoid: not owned. Analyst target 405.47 USD vs 323.77 USD (+25%, 26 analysts); de-biased α -9.2% vs CAPM hurdle 10.0%. Downtrend -2% vs 200-day avg; 12-1 mom -4%; RSI 57. Quality z +0.31 (ROE 22%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -1.10"
    Avoid: not owned. Analyst target 173.36 USD vs 158.48 USD (+9%, 11 analysts); de-biased α -13.3% vs CAPM hurdle 11.0%. Uptrend +12% vs 200-day avg; 12-1 mom +61%; RSI 56. Quality z -0.02 (ROE 6%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.27"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,582 JPY (+39%, 17 analysts); de-biased α -5.5% vs CAPM hurdle 10.8%. Downtrend -12% vs 200-day avg; 12-1 mom +20%; RSI 47. Quality z -0.20 (ROE 10%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.39"
    Avoid: not owned. Analyst target 569.78 USD vs 474.07 USD (+20%, 26 analysts); de-biased α -10.5% vs CAPM hurdle 10.3%. Uptrend +8% vs 200-day avg; 12-1 mom -6%; RSI 60. Quality z +0.14 (ROE 7%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -1.41"
    Avoid: not owned. Analyst target 76.40 USD vs 33.17 USD (+130%, 10 analysts); de-biased α +16.2% vs CAPM hurdle 14.0%. Downtrend -39% vs 200-day avg; 12-1 mom -15%; RSI 49. Quality z -1.00 (ROE 9%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.47"
    Avoid: not owned. Analyst target 95.99 HKD vs 50.10 HKD (+92%, 21 analysts); de-biased α +8.1% vs CAPM hurdle 7.3%. Downtrend -21% vs 200-day avg; 12-1 mom -29%; RSI 48. Quality z -0.99 (ROE 3%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 834.88 USD | $76,809 | 9.2% | Strong Buy |
| NVDA | NVIDIA | 453 | 135.16 USD | $61,228 | 7.3% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 178,600 KRW | $60,877 | 7.3% | Hold |
| AMAT | Applied Materials | 139 | 323.31 USD | $44,940 | 5.4% | Strong Buy |
| 000660.KS | SK hynix | 48 | 1,222,500 KRW | $43,671 | 5.2% | Strong Buy |
| TSM | TSMC | 89 | 353.06 USD | $31,422 | 3.8% | Buy |
| KLAC | KLA Corp | 150 | 149.65 USD | $22,447 | 2.7% | Hold |
| IFX.DE | Infineon Technologies | 383 | 48.01 EUR | $19,694 | 2.4% | Strong Buy |
| MRVL | Marvell Technology | 111 | 172.01 USD | $19,093 | 2.3% | Buy |
| 6857.T | Advantest | 100 | 27,890 JPY | $17,256 | 2.1% | Hold |
| ASML | ASML Holding | 12 | 1,391.22 USD | $16,695 | 2.0% | Hold |
| INTC | Intel | 285 | 57.57 USD | $16,408 | 2.0% | Buy |
| 8035.T | Tokyo Electron | 300 | 8,584 JPY | $15,933 | 1.9% | Hold |
| ASX | ASE Technology | 470 | 33.57 USD | $15,777 | 1.9% | Hold |
| LRCX | Lam Research | 79 | 196.88 USD | $15,554 | 1.9% | Buy |
| AMD | Advanced Micro Devices | 22 | 493.49 USD | $10,857 | 1.3% | Buy |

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

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 52.0%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
