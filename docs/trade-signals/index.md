---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-07 21:57 UTC (Mon Dec 07, 04:57 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Mon 16:57) · Tokyo 🔴 closed (Tue 06:57) · Korea 🔴 closed (Tue 06:57) · Hong Kong 🔴 closed (Tue 05:57) · Xetra 🔴 closed (Mon 22:57) · Euronext Amsterdam 🔴 closed (Mon 22:57)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$807,092** | $399,360 (49%) | $407,732 (51%) | -19.29% | -76.68% | 🔴 Risk-off (-18.5%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $807,092), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| SELL (exit) | **NVDA**<br><small>NVIDIA</small> | 257 | 130.83 USD | $33,623 | Queued · NYSE/Nasdaq closed | quality +0.21 · trend -0.16 |
| ADD | **SK hynix**<br><small>000660.KS</small> | 36 | 1,222,000 KRW | $33,514 | Queued · Korea closed | momentum +0.41 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| ADD | **AMAT**<br><small>Applied Materials</small> | 51 | 311.91 USD | $15,907 | Queued · NYSE/Nasdaq closed | analyst α +0.41 · trend -0.10 |
| ADD | **MRVL**<br><small>Marvell Technology</small> | 102 | 146.72 USD | $14,965 | Queued · NYSE/Nasdaq closed | analyst α +0.31 · momentum +0.12 · ⚠️ rich valuation |
| BUY (new) | **GFS**<br><small>GlobalFoundries</small> | 396 | 36.39 USD | $14,410 | Queued · NYSE/Nasdaq closed | analyst α +0.55 · momentum -0.17 |
| TRIM | **TSM**<br><small>TSMC</small> | 34 | 340.68 USD | $11,583 | Queued · NYSE/Nasdaq closed | quality +0.28 · analyst α -0.19 |
| ADD | **Infineon**<br><small>IFX.DE</small> | 212 | 45.15 EUR | $10,410 | Queued · Xetra closed | analyst α +0.19 · momentum +0.05 |
| BUY (new) | **Tokyo Electron**<br><small>8035.T</small> | 200 | 8,307 JPY | $10,361 | Queued · Tokyo closed | quality -0.18 · analyst α +0.15 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +3.55 | **MU**<br><small>Micron Technology</small> | 677.54 USD | +124% | +12.1% | +190% | -14% | 44 | +0.12 | 9.3% → 10.0% | – | analyst α +0.66 · momentum +0.53 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.99 | **SK hynix**<br><small>000660.KS</small> | 1,222,000 KRW | – | +0.0% | +117% | -20% | 49 | +0.62 | 4.7% → 8.9% | ADD 36 | momentum +0.41 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +0.78 | **AMAT**<br><small>Applied Materials</small> | 311.91 USD | +105% | +7.9% | +19% | -30% | 40 | +0.03 | 3.0% → 5.0% | ADD 51 | analyst α +0.41 · trend -0.10 |
| 🟢🟢 Strong Buy | +0.76 | **MRVL**<br><small>Marvell Technology</small> | 146.72 USD | +100% | +6.1% | +36% | -24% | 43 | -0.12 | 1.8% → 3.7% | ADD 102 | analyst α +0.31 · momentum +0.12 · ⚠️ rich valuation |
| 🟢 Buy | +0.70 | **Advantest**<br><small>6857.T</small> | 27,815 JPY | +53% | -5.4% | +53% | -6% | 47 | +0.33 | 2.1% → 3.5% | – | analyst α -0.27 · momentum +0.20 · ⚠️ rich valuation |
| 🟢 Buy | +0.49 | **Infineon**<br><small>IFX.DE</small> | 45.15 EUR | +92% | +4.2% | +23% | -22% | 44 | -0.04 | 2.3% → 3.6% | ADD 212 | analyst α +0.19 · momentum +0.05 |
| 🟢 Buy | +0.43 | **TSM**<br><small>TSMC</small> | 340.68 USD | +62% | -2.4% | +22% | -15% | 40 | +0.58 | 5.4% → 3.9% | TRIM 34 | quality +0.28 · analyst α -0.19 |
| 🟢 Buy | +0.31 | **GFS**<br><small>GlobalFoundries</small> | 36.39 USD | +109% | +8.7% | -3% | -33% | 41 | -0.21 | 0.0% → 1.8% | BUY 396 | analyst α +0.55 · momentum -0.17 |
| 🟢 Buy | +0.30 | **Tokyo Electron**<br><small>8035.T</small> | 8,307 JPY | +84% | +2.6% | +39% | -20% | 43 | -0.28 | 0.0% → 1.9% | BUY 200 | quality -0.18 · analyst α +0.15 |
| ⚪ Hold | +0.24 | **INTC**<br><small>Intel</small> | 55.62 USD | +109% | +8.4% | +29% | -37% | 40 | -0.62 | 0.0% → 0.0% | – | analyst α +0.48 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | +0.22 | **Samsung**<br><small>005930.KS</small> | 185,100 KRW | – | +0.0% | +89% | -23% | 43 | -0.26 | 8.0% → 8.0% | – | momentum +0.30 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.19 | **ASX**<br><small>ASE Technology</small> | 32.14 USD | +59% | -1.8% | +98% | -8% | 45 | -0.68 | 1.9% → 1.9% | – | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.19 | **LRCX**<br><small>Lam Research</small> | 190.43 USD | +97% | +5.7% | +18% | -32% | 41 | +0.02 | 3.2% → 3.2% | – | analyst α +0.27 · trend -0.12 |
| ⚪ Hold | +0.15 | **ASML**<br><small>ASML Holding</small> | 1,333.60 USD | +57% | -4.1% | +23% | -16% | 42 | +0.42 | 2.0% → 2.0% | – | analyst α -0.23 · quality +0.18 |
| ⚪ Hold | -0.02 | **KLAC**<br><small>KLA Corp</small> | 140.21 USD | +67% | -1.5% | +8% | -23% | 45 | +0.51 | 2.6% → 2.6% | – | quality +0.24 · analyst α -0.12 |
| ⚪ Hold | -0.12 | **ASMI**<br><small>ASM.AS</small> | 621.20 EUR | +82% | +1.7% | +19% | -23% | 42 | -0.10 | 0.0% → 0.0% | – | analyst α +0.08 · quality -0.06 |
| ⚪ Hold | -0.12 | **AMD**<br><small>Advanced Micro Devices</small> | 428.76 USD | +44% | -8.0% | +87% | -3% | 43 | -0.15 | 0.0% → 0.0% | – | analyst α -0.41 · momentum +0.26 |
| ⚪ Hold | -0.24 | **TXN**<br><small>Texas Instruments</small> | 274.31 USD | +18% | -13.1% | +58% | +3% | 45 | +0.24 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.25 |
| 🔴 Sell | -0.29 | **NVDA**<br><small>NVIDIA</small> | 130.83 USD | – | +0.0% | -1% | -35% | 32 | +0.47 | 4.2% → 0.0% | SELL 257 | quality +0.21 · trend -0.16 |
| 🔴 Sell | -0.41 | **Disco**<br><small>6146.T</small> | 45,120 JPY | +81% | +2.2% | -6% | -29% | 47 | +0.06 | 0.0% → 0.0% | – | momentum -0.23 · analyst α +0.12 |
| 🔴 Sell | -0.42 | **ARM**<br><small>Arm Holdings</small> | 153.82 USD | +88% | +1.6% | +19% | -35% | 38 | +0.04 | 0.0% → 0.0% | – | trend -0.18 · momentum -0.05 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.46 | **TER**<br><small>Teradyne</small> | 221.76 USD | +101% | +6.8% | +7% | -36% | 41 | -0.31 | 0.0% → 0.0% | – | analyst α +0.36 · trend -0.21 |
| 🔴 Sell | -0.69 | **AVGO**<br><small>Broadcom</small> | 310.32 USD | +71% | -0.3% | -23% | -15% | 44 | +0.26 | 0.0% → 0.0% | – | momentum -0.35 · quality +0.11 |
| 🔴🔴 Strong Sell | -0.78 | **QCOM**<br><small>Qualcomm</small> | 155.96 USD | +24% | -11.8% | -9% | -8% | 42 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴🔴 Strong Sell | -0.82 | **AMKR**<br><small>Amkor Technology</small> | 31.62 USD | +142% | +16.6% | -29% | -43% | 41 | -1.00 | 0.0% → 0.0% | – | analyst α +0.85 · quality -0.43 |
| 🔴🔴 Strong Sell | -0.85 | **SNPS**<br><small>Synopsys</small> | 400.05 USD | +42% | -7.4% | -5% | -9% | 38 | +0.14 | 0.0% → 0.0% | – | analyst α -0.31 · momentum -0.20 |
| 🔴🔴 Strong Sell | -1.04 | **ENTG**<br><small>Entegris</small> | 152.75 USD | +13% | -14.8% | +42% | +9% | 53 | -0.02 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.32 |
| 🔴🔴 Strong Sell | -1.07 | **CDNS**<br><small>Cadence Design Systems</small> | 290.14 USD | +40% | -8.0% | -8% | -12% | 39 | +0.31 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.26 |
| 🔴🔴 Strong Sell | -1.29 | **Shin-Etsu**<br><small>4063.T</small> | 5,679 JPY | +37% | -8.5% | +19% | -11% | 47 | -0.20 | 0.0% → 0.0% | – | analyst α -0.48 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.68 | **SMIC**<br><small>0981.HK</small> | 51.60 HKD | +86% | +4.2% | -33% | -20% | 52 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · quality -0.33 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +3.55"
    Within rebalance band of target 10.0%: no trade. Analyst target 1,520.02 USD vs 677.54 USD (+124%, 46 analysts); de-biased α +12.1% vs CAPM hurdle 14.0%. Downtrend -14% vs 200-day avg; 12-1 mom +190%; RSI 44. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.99"
    **ADD 36 sh** → target 8.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). No reliable analyst target: α set to 0. Downtrend -20% vs 200-day avg; 12-1 mom +117%; RSI 49. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +0.78"
    **ADD 51 sh** → target 5.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 638.94 USD vs 311.91 USD (+105%, 36 analysts); de-biased α +7.9% vs CAPM hurdle 11.6%. Downtrend -30% vs 200-day avg; 12-1 mom +19%; RSI 40. Quality z +0.03 (ROE 36%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.76"
    **ADD 102 sh** → target 3.7% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 293.88 USD vs 146.72 USD (+100%, 43 analysts); de-biased α +6.1% vs CAPM hurdle 14.1%. Downtrend -24% vs 200-day avg; 12-1 mom +36%; RSI 43. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.70"
    Within rebalance band of target 3.5%: no trade. Analyst target 42,686 JPY vs 27,815 JPY (+53%, 21 analysts); de-biased α -5.4% vs CAPM hurdle 13.4%. Downtrend -6% vs 200-day avg; 12-1 mom +53%; RSI 47. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "Infineon (IFX.DE) — 🟢 Buy, score +0.49"
    **ADD 212 sh** → target 3.6% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 86.74 EUR vs 45.15 EUR (+92%, 23 analysts); de-biased α +4.2% vs CAPM hurdle 14.1%. Downtrend -22% vs 200-day avg; 12-1 mom +23%; RSI 44. Quality z -0.04 (ROE 6%).

??? success "TSM (TSM) — 🟢 Buy, score +0.43"
    **TRIM 34 sh** → target 3.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 552.26 USD vs 340.68 USD (+62%, 20 analysts); de-biased α -2.4% vs CAPM hurdle 10.8%. Downtrend -15% vs 200-day avg; 12-1 mom +22%; RSI 40. Quality z +0.58 (ROE 35%).

??? success "GFS (GFS) — 🟢 Buy, score +0.31"
    **BUY (new) 396 sh** → target 1.8% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 76.00 USD vs 36.39 USD (+109%, 22 analysts); de-biased α +8.7% vs CAPM hurdle 12.4%. Downtrend -33% vs 200-day avg; 12-1 mom -3%; RSI 41. Quality z -0.21 (ROE 8%).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.30"
    **BUY (new) 200 sh** → target 1.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 15,275 JPY vs 8,307 JPY (+84%, 23 analysts); de-biased α +2.6% vs CAPM hurdle 12.8%. Downtrend -20% vs 200-day avg; 12-1 mom +39%; RSI 43. Quality z -0.28 (ROE 29%).

??? note "INTC (INTC) — ⚪ Hold, score +0.24"
    Hold zone: not owned, no entry. Analyst target 116.37 USD vs 55.62 USD (+109%, 43 analysts); de-biased α +8.4% vs CAPM hurdle 14.0%. Downtrend -37% vs 200-day avg; 12-1 mom +29%; RSI 40. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.22"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -23% vs 200-day avg; 12-1 mom +89%; RSI 43. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "ASX (ASX) — ⚪ Hold, score +0.19"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 32.14 USD (+59%, 1 analysts); de-biased α -1.8% vs CAPM hurdle 11.9%. Downtrend -8% vs 200-day avg; 12-1 mom +98%; RSI 45. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "LRCX (LRCX) — ⚪ Hold, score +0.19"
    Hold zone: keep any existing position, no new money. Analyst target 375.06 USD vs 190.43 USD (+97%, 31 analysts); de-biased α +5.7% vs CAPM hurdle 12.6%. Downtrend -32% vs 200-day avg; 12-1 mom +18%; RSI 41. Quality z +0.02 (ROE 65%).

??? note "ASML (ASML) — ⚪ Hold, score +0.15"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,333.60 USD (+57%, 16 analysts); de-biased α -4.1% vs CAPM hurdle 12.3%. Downtrend -16% vs 200-day avg; 12-1 mom +23%; RSI 42. Quality z +0.42 (ROE 50%).

??? note "KLAC (KLAC) — ⚪ Hold, score -0.02"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 140.21 USD (+67%, 26 analysts); de-biased α -1.5% vs CAPM hurdle 11.1%. Downtrend -23% vs 200-day avg; 12-1 mom +8%; RSI 45. Quality z +0.51 (ROE 87%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score -0.12"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 621.20 EUR (+82%, 19 analysts); de-biased α +1.7% vs CAPM hurdle 13.2%. Downtrend -23% vs 200-day avg; 12-1 mom +19%; RSI 42. Quality z -0.10 (ROE 19%).

??? note "AMD (AMD) — ⚪ Hold, score -0.12"
    Hold zone: not owned, no entry. Analyst target 619.51 USD vs 428.76 USD (+44%, 50 analysts); de-biased α -8.0% vs CAPM hurdle 14.9%. Downtrend -3% vs 200-day avg; 12-1 mom +87%; RSI 43. Quality z -0.15 (ROE 7%).

??? note "TXN (TXN) — ⚪ Hold, score -0.24"
    Hold zone: not owned, no entry. Analyst target 324.71 USD vs 274.31 USD (+18%, 31 analysts); de-biased α -13.1% vs CAPM hurdle 10.8%. Uptrend +3% vs 200-day avg; 12-1 mom +58%; RSI 45. Quality z +0.24 (ROE 30%).

??? failure "NVDA (NVDA) — 🔴 Sell, score -0.29"
    **SELL (exit) 257 sh** → target 0.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). No reliable analyst target: α set to 0. Downtrend -35% vs 200-day avg; 12-1 mom -1%; RSI 32. Quality z +0.47 (ROE 101%).

??? failure "Disco (6146.T) — 🔴 Sell, score -0.41"
    Avoid: not owned. Analyst target 81,730 JPY vs 45,120 JPY (+81%, 20 analysts); de-biased α +2.2% vs CAPM hurdle 11.5%. Downtrend -29% vs 200-day avg; 12-1 mom -6%; RSI 47. Quality z +0.06 (ROE 25%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.42"
    Avoid: not owned. Analyst target 288.70 USD vs 153.82 USD (+88%, 40 analysts); de-biased α +1.6% vs CAPM hurdle 19.6%. Downtrend -35% vs 200-day avg; 12-1 mom +19%; RSI 38. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "TER (TER) — 🔴 Sell, score -0.46"
    Avoid: not owned. Analyst target 446.47 USD vs 221.76 USD (+101%, 15 analysts); de-biased α +6.8% vs CAPM hurdle 12.3%. Downtrend -36% vs 200-day avg; 12-1 mom +7%; RSI 41. Quality z -0.31 (ROE 20%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.69"
    Avoid: not owned. Analyst target 531.31 USD vs 310.32 USD (+71%, 47 analysts); de-biased α -0.3% vs CAPM hurdle 11.2%. Downtrend -15% vs 200-day avg; 12-1 mom -23%; RSI 44. Quality z +0.26 (ROE 31%).

??? failure "QCOM (QCOM) — 🔴🔴 Strong Sell, score -0.78"
    Avoid: not owned. Analyst target 194.13 USD vs 155.96 USD (+24%, 30 analysts); de-biased α -11.8% vs CAPM hurdle 11.9%. Downtrend -8% vs 200-day avg; 12-1 mom -9%; RSI 42. Quality z +0.70 (ROE 23%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -0.82"
    Avoid: not owned. Analyst target 76.40 USD vs 31.62 USD (+142%, 10 analysts); de-biased α +16.6% vs CAPM hurdle 14.0%. Downtrend -43% vs 200-day avg; 12-1 mom -29%; RSI 41. Quality z -1.00 (ROE 9%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -0.85"
    Avoid: not owned. Analyst target 569.78 USD vs 400.05 USD (+42%, 26 analysts); de-biased α -7.4% vs CAPM hurdle 10.3%. Downtrend -9% vs 200-day avg; 12-1 mom -5%; RSI 38. Quality z +0.14 (ROE 7%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -1.04"
    Avoid: not owned. Analyst target 173.36 USD vs 152.75 USD (+13%, 11 analysts); de-biased α -14.8% vs CAPM hurdle 11.0%. Uptrend +9% vs 200-day avg; 12-1 mom +42%; RSI 53. Quality z -0.02 (ROE 6%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -1.07"
    Avoid: not owned. Analyst target 405.47 USD vs 290.14 USD (+40%, 26 analysts); de-biased α -8.0% vs CAPM hurdle 10.0%. Downtrend -12% vs 200-day avg; 12-1 mom -8%; RSI 39. Quality z +0.31 (ROE 22%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.29"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,679 JPY (+37%, 17 analysts); de-biased α -8.5% vs CAPM hurdle 10.8%. Downtrend -11% vs 200-day avg; 12-1 mom +19%; RSI 47. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.68"
    Avoid: not owned. Analyst target 95.99 HKD vs 51.60 HKD (+86%, 21 analysts); de-biased α +4.2% vs CAPM hurdle 7.3%. Downtrend -20% vs 200-day avg; 12-1 mom -33%; RSI 52. Quality z -0.99 (ROE 3%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 111 | 677.54 USD | $75,207 | 9.3% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 185,100 KRW | $64,585 | 8.0% | Hold |
| TSM | TSMC | 127 | 340.68 USD | $43,267 | 5.4% | Buy |
| 000660.KS | SK hynix | 41 | 1,222,000 KRW | $38,169 | 4.7% | Strong Buy |
| NVDA | NVIDIA | 257 | 130.83 USD | $33,623 | 4.2% | Sell |
| LRCX | Lam Research | 136 | 190.43 USD | $25,898 | 3.2% | Hold |
| AMAT | Applied Materials | 77 | 311.91 USD | $24,017 | 3.0% | Strong Buy |
| KLAC | KLA Corp | 150 | 140.21 USD | $21,032 | 2.6% | Hold |
| IFX.DE | Infineon Technologies | 383 | 45.15 EUR | $18,806 | 2.3% | Buy |
| 6857.T | Advantest | 100 | 27,815 JPY | $17,346 | 2.1% | Buy |
| ASML | ASML Holding | 12 | 1,333.60 USD | $16,003 | 2.0% | Hold |
| ASX | ASE Technology | 470 | 32.14 USD | $15,106 | 1.9% | Hold |
| MRVL | Marvell Technology | 100 | 146.72 USD | $14,672 | 1.8% | Strong Buy |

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

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 61.8%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
