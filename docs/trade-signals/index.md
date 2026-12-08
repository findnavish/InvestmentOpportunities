---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-08 20:28 UTC (Tue Dec 08, 03:28 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🟢 open (Tue 15:28) · Tokyo 🔴 closed (Wed 05:28) · Korea 🔴 closed (Wed 05:28) · Hong Kong 🔴 closed (Wed 04:28) · Xetra 🔴 closed (Tue 21:28) · Euronext Amsterdam 🔴 closed (Tue 21:28)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$807,119** | $396,349 (49%) | $410,770 (51%) | -19.29% | -76.82% | 🔴 Risk-off (-19.0%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $807,119), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| ADD | **SK hynix**<br><small>000660.KS</small> | 39 | 1,255,000 KRW | $37,109 | Queued · Korea closed | momentum +0.41 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| SELL (exit) | **NVDA**<br><small>NVIDIA</small> | 257 | 129.89 USD | $33,382 | Executed (paper) | quality +0.21 · trend -0.18 |
| ADD | **AMAT**<br><small>Applied Materials</small> | 62 | 316.96 USD | $19,652 | Executed (paper) | analyst α +0.41 · trend -0.10 |
| ADD | **MRVL**<br><small>Marvell Technology</small> | 125 | 147.33 USD | $18,416 | Executed (paper) | analyst α +0.31 · momentum +0.14 · ⚠️ rich valuation |
| BUY (new) | **INTC**<br><small>Intel</small> | 285 | 55.12 USD | $15,708 | Executed (paper) | analyst α +0.55 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| ADD | **Infineon**<br><small>IFX.DE</small> | 295 | 45.72 EUR | $14,663 | Queued · Xetra closed | analyst α +0.19 · momentum +0.07 |
| TRIM | **TSM**<br><small>TSMC</small> | 38 | 338.96 USD | $12,880 | Executed (paper) | quality +0.28 · analyst α -0.19 |
| TRIM | **LRCX**<br><small>Lam Research</small> | 24 | 189.78 USD | $4,555 | Executed (paper) | analyst α +0.27 · trend -0.14 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +3.42 | **MU**<br><small>Micron Technology</small> | 670.03 USD | +127% | +13.1% | +191% | -15% | 43 | +0.12 | 9.2% → 10.0% | – | analyst α +0.66 · momentum +0.53 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.98 | **SK hynix**<br><small>000660.KS</small> | 1,255,000 KRW | – | +0.0% | +117% | -17% | 52 | +0.62 | 4.8% → 9.5% | ADD 39 | momentum +0.41 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +0.81 | **AMAT**<br><small>Applied Materials</small> | 316.96 USD | +102% | +7.5% | +25% | -29% | 41 | +0.03 | 5.5% → 5.5% | ADD 62 | analyst α +0.41 · trend -0.10 |
| 🟢🟢 Strong Buy | +0.80 | **MRVL**<br><small>Marvell Technology</small> | 147.33 USD | +99% | +6.2% | +43% | -23% | 43 | -0.12 | 4.1% → 4.1% | ADD 125 | analyst α +0.31 · momentum +0.14 · ⚠️ rich valuation |
| 🟢🟢 Strong Buy | +0.75 | **Advantest**<br><small>6857.T</small> | 28,070 JPY | +52% | -5.4% | +53% | -5% | 47 | +0.33 | 2.2% → 4.0% | – | analyst α -0.27 · trend +0.21 · ⚠️ rich valuation |
| 🟢 Buy | +0.53 | **Infineon**<br><small>IFX.DE</small> | 45.72 EUR | +90% | +3.9% | +31% | -21% | 45 | -0.04 | 2.4% → 4.2% | ADD 295 | analyst α +0.19 · momentum +0.07 |
| 🟢 Buy | +0.43 | **INTC**<br><small>Intel</small> | 55.12 USD | +111% | +9.2% | +36% | -38% | 40 | -0.62 | 1.9% → 1.9% | BUY 285 | analyst α +0.55 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| 🟢 Buy | +0.39 | **TSM**<br><small>TSMC</small> | 338.96 USD | +63% | -1.9% | +29% | -16% | 40 | +0.58 | 3.7% → 3.7% | TRIM 38 | quality +0.28 · analyst α -0.19 |
| 🟢 Buy | +0.35 | **LRCX**<br><small>Lam Research</small> | 189.78 USD | +98% | +6.2% | +27% | -32% | 41 | +0.02 | 2.6% → 2.6% | TRIM 24 | analyst α +0.27 · trend -0.14 |
| ⚪ Hold | +0.19 | **Samsung**<br><small>005930.KS</small> | 185,750 KRW | – | +0.0% | +89% | -22% | 43 | -0.26 | 8.0% → 8.0% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.18 | **AMD**<br><small>Advanced Micro Devices</small> | 418.37 USD | +48% | -6.8% | +106% | -5% | 42 | -0.15 | 0.0% → 0.0% | – | analyst α -0.31 · momentum +0.30 |
| ⚪ Hold | +0.17 | **Tokyo Electron**<br><small>8035.T</small> | 8,778 JPY | +74% | +0.5% | +39% | -16% | 48 | -0.28 | 0.0% → 0.0% | – | quality -0.18 · momentum +0.12 |
| ⚪ Hold | +0.14 | **GFS**<br><small>GlobalFoundries</small> | 37.18 USD | +104% | +7.9% | -0% | -32% | 43 | -0.21 | 0.0% → 0.0% | – | analyst α +0.48 · momentum -0.17 |
| ⚪ Hold | +0.08 | **ASX**<br><small>ASE Technology</small> | 32.17 USD | +59% | -1.6% | +110% | -8% | 45 | -0.68 | 1.9% → 1.9% | – | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.06 | **ASML**<br><small>ASML Holding</small> | 1,333.94 USD | +57% | -3.8% | +30% | -16% | 42 | +0.42 | 2.0% → 2.0% | – | analyst α -0.23 · quality +0.18 |
| ⚪ Hold | -0.01 | **ASMI**<br><small>ASM.AS</small> | 630.00 EUR | +79% | +1.4% | +24% | -22% | 43 | -0.10 | 0.0% → 0.0% | – | analyst α +0.12 · quality -0.06 |
| ⚪ Hold | -0.07 | **ARM**<br><small>Arm Holdings</small> | 153.75 USD | +88% | +1.9% | +24% | -35% | 38 | +0.04 | 0.0% → 0.0% | – | trend -0.16 · analyst α +0.15 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | -0.09 | **KLAC**<br><small>KLA Corp</small> | 139.49 USD | +68% | -0.9% | +14% | -23% | 45 | +0.51 | 2.6% → 2.6% | – | quality +0.24 · analyst α -0.12 |
| ⚪ Hold | -0.23 | **TXN**<br><small>Texas Instruments</small> | 276.21 USD | +18% | -13.0% | +55% | +3% | 46 | +0.24 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.25 |
| 🔴 Sell | -0.25 | **NVDA**<br><small>NVIDIA</small> | 129.89 USD | – | +0.0% | +3% | -35% | 32 | +0.47 | 0.0% → 0.0% | SELL 257 | quality +0.21 · trend -0.18 |
| 🔴 Sell | -0.45 | **TER**<br><small>Teradyne</small> | 222.34 USD | +101% | +7.0% | +9% | -35% | 41 | -0.31 | 0.0% → 0.0% | – | analyst α +0.36 · trend -0.21 |
| 🔴 Sell | -0.62 | **AMKR**<br><small>Amkor Technology</small> | 31.56 USD | +142% | +17.1% | -24% | -43% | 41 | -1.00 | 0.0% → 0.0% | – | analyst α +0.85 · quality -0.43 |
| 🔴 Sell | -0.65 | **QCOM**<br><small>Qualcomm</small> | 157.06 USD | +24% | -11.7% | -4% | -8% | 43 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴 Sell | -0.75 | **AVGO**<br><small>Broadcom</small> | 311.02 USD | +71% | -0.0% | -24% | -15% | 44 | +0.26 | 0.0% → 0.0% | – | momentum -0.41 · quality +0.11 |
| 🔴🔴 Strong Sell | -0.84 | **SNPS**<br><small>Synopsys</small> | 411.82 USD | +38% | -8.1% | -3% | -6% | 43 | +0.14 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.20 |
| 🔴🔴 Strong Sell | -1.01 | **ENTG**<br><small>Entegris</small> | 147.25 USD | +18% | -13.4% | +44% | +5% | 50 | -0.02 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.32 |
| 🔴🔴 Strong Sell | -1.10 | **Disco**<br><small>6146.T</small> | 47,820 JPY | +71% | -0.1% | -6% | -24% | 53 | +0.06 | 0.0% → 0.0% | – | momentum -0.30 · trend -0.09 |
| 🔴🔴 Strong Sell | -1.21 | **CDNS**<br><small>Cadence Design Systems</small> | 305.27 USD | +33% | -9.4% | -5% | -7% | 48 | +0.31 | 0.0% → 0.0% | – | analyst α -0.48 · momentum -0.26 |
| 🔴🔴 Strong Sell | -1.34 | **Shin-Etsu**<br><small>4063.T</small> | 5,747 JPY | +35% | -8.6% | +19% | -10% | 49 | -0.20 | 0.0% → 0.0% | – | analyst α -0.41 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.65 | **SMIC**<br><small>0981.HK</small> | 51.90 HKD | +85% | +4.3% | -33% | -19% | 53 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · quality -0.33 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +3.42"
    Within rebalance band of target 10.0%: no trade. Analyst target 1,520.02 USD vs 670.03 USD (+127%, 46 analysts); de-biased α +13.1% vs CAPM hurdle 14.0%. Downtrend -15% vs 200-day avg; 12-1 mom +191%; RSI 43. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.98"
    **ADD 39 sh** → target 9.5% of NAV (sized ∝ score ÷ σ(e), cap 10%). No reliable analyst target: α set to 0. Downtrend -17% vs 200-day avg; 12-1 mom +117%; RSI 52. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +0.81"
    **ADD 62 sh** → target 5.5% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 638.94 USD vs 316.96 USD (+102%, 36 analysts); de-biased α +7.5% vs CAPM hurdle 11.6%. Downtrend -29% vs 200-day avg; 12-1 mom +25%; RSI 41. Quality z +0.03 (ROE 36%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.80"
    **ADD 125 sh** → target 4.1% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 293.88 USD vs 147.33 USD (+99%, 43 analysts); de-biased α +6.2% vs CAPM hurdle 14.1%. Downtrend -23% vs 200-day avg; 12-1 mom +43%; RSI 43. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "Advantest (6857.T) — 🟢🟢 Strong Buy, score +0.75"
    Within rebalance band of target 4.0%: no trade. Analyst target 42,686 JPY vs 28,070 JPY (+52%, 21 analysts); de-biased α -5.4% vs CAPM hurdle 13.4%. Downtrend -5% vs 200-day avg; 12-1 mom +53%; RSI 47. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "Infineon (IFX.DE) — 🟢 Buy, score +0.53"
    **ADD 295 sh** → target 4.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 86.74 EUR vs 45.72 EUR (+90%, 23 analysts); de-biased α +3.9% vs CAPM hurdle 14.1%. Downtrend -21% vs 200-day avg; 12-1 mom +31%; RSI 45. Quality z -0.04 (ROE 6%).

??? success "INTC (INTC) — 🟢 Buy, score +0.43"
    **BUY (new) 285 sh** → target 1.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 116.37 USD vs 55.12 USD (+111%, 43 analysts); de-biased α +9.2% vs CAPM hurdle 14.0%. Downtrend -38% vs 200-day avg; 12-1 mom +36%; RSI 40. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? success "TSM (TSM) — 🟢 Buy, score +0.39"
    **TRIM 38 sh** → target 3.7% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 552.26 USD vs 338.96 USD (+63%, 20 analysts); de-biased α -1.9% vs CAPM hurdle 10.8%. Downtrend -16% vs 200-day avg; 12-1 mom +29%; RSI 40. Quality z +0.58 (ROE 35%).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.35"
    **TRIM 24 sh** → target 2.6% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 375.06 USD vs 189.78 USD (+98%, 31 analysts); de-biased α +6.2% vs CAPM hurdle 12.6%. Downtrend -32% vs 200-day avg; 12-1 mom +27%; RSI 41. Quality z +0.02 (ROE 65%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.19"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -22% vs 200-day avg; 12-1 mom +89%; RSI 43. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "AMD (AMD) — ⚪ Hold, score +0.18"
    Hold zone: not owned, no entry. Analyst target 619.51 USD vs 418.37 USD (+48%, 50 analysts); de-biased α -6.8% vs CAPM hurdle 14.9%. Downtrend -5% vs 200-day avg; 12-1 mom +106%; RSI 42. Quality z -0.15 (ROE 7%).

??? note "Tokyo Electron (8035.T) — ⚪ Hold, score +0.17"
    Hold zone: not owned, no entry. Analyst target 15,275 JPY vs 8,778 JPY (+74%, 23 analysts); de-biased α +0.5% vs CAPM hurdle 12.8%. Downtrend -16% vs 200-day avg; 12-1 mom +39%; RSI 48. Quality z -0.28 (ROE 29%).

??? note "GFS (GFS) — ⚪ Hold, score +0.14"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 37.18 USD (+104%, 22 analysts); de-biased α +7.9% vs CAPM hurdle 12.4%. Downtrend -32% vs 200-day avg; 12-1 mom -0%; RSI 43. Quality z -0.21 (ROE 8%).

??? note "ASX (ASX) — ⚪ Hold, score +0.08"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 32.17 USD (+59%, 1 analysts); de-biased α -1.6% vs CAPM hurdle 11.9%. Downtrend -8% vs 200-day avg; 12-1 mom +110%; RSI 45. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "ASML (ASML) — ⚪ Hold, score +0.06"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,333.94 USD (+57%, 16 analysts); de-biased α -3.8% vs CAPM hurdle 12.3%. Downtrend -16% vs 200-day avg; 12-1 mom +30%; RSI 42. Quality z +0.42 (ROE 50%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score -0.01"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 630.00 EUR (+79%, 19 analysts); de-biased α +1.4% vs CAPM hurdle 13.2%. Downtrend -22% vs 200-day avg; 12-1 mom +24%; RSI 43. Quality z -0.10 (ROE 19%).

??? note "ARM (ARM) — ⚪ Hold, score -0.07"
    Hold zone: not owned, no entry. Analyst target 288.70 USD vs 153.75 USD (+88%, 40 analysts); de-biased α +1.9% vs CAPM hurdle 19.6%. Downtrend -35% vs 200-day avg; 12-1 mom +24%; RSI 38. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? note "KLAC (KLAC) — ⚪ Hold, score -0.09"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 139.49 USD (+68%, 26 analysts); de-biased α -0.9% vs CAPM hurdle 11.1%. Downtrend -23% vs 200-day avg; 12-1 mom +14%; RSI 45. Quality z +0.51 (ROE 87%).

??? note "TXN (TXN) — ⚪ Hold, score -0.23"
    Hold zone: not owned, no entry. Analyst target 324.71 USD vs 276.21 USD (+18%, 31 analysts); de-biased α -13.0% vs CAPM hurdle 10.8%. Uptrend +3% vs 200-day avg; 12-1 mom +55%; RSI 46. Quality z +0.24 (ROE 30%).

??? failure "NVDA (NVDA) — 🔴 Sell, score -0.25"
    **SELL (exit) 257 sh** → target 0.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). No reliable analyst target: α set to 0. Downtrend -35% vs 200-day avg; 12-1 mom +3%; RSI 32. Quality z +0.47 (ROE 101%).

??? failure "TER (TER) — 🔴 Sell, score -0.45"
    Avoid: not owned. Analyst target 446.47 USD vs 222.34 USD (+101%, 15 analysts); de-biased α +7.0% vs CAPM hurdle 12.3%. Downtrend -35% vs 200-day avg; 12-1 mom +9%; RSI 41. Quality z -0.31 (ROE 20%).

??? failure "AMKR (AMKR) — 🔴 Sell, score -0.62"
    Avoid: not owned. Analyst target 76.40 USD vs 31.56 USD (+142%, 10 analysts); de-biased α +17.1% vs CAPM hurdle 14.0%. Downtrend -43% vs 200-day avg; 12-1 mom -24%; RSI 41. Quality z -1.00 (ROE 9%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.65"
    Avoid: not owned. Analyst target 194.13 USD vs 157.06 USD (+24%, 30 analysts); de-biased α -11.7% vs CAPM hurdle 11.9%. Downtrend -8% vs 200-day avg; 12-1 mom -4%; RSI 43. Quality z +0.70 (ROE 23%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.75"
    Avoid: not owned. Analyst target 531.31 USD vs 311.02 USD (+71%, 47 analysts); de-biased α -0.0% vs CAPM hurdle 11.2%. Downtrend -15% vs 200-day avg; 12-1 mom -24%; RSI 44. Quality z +0.26 (ROE 31%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -0.84"
    Avoid: not owned. Analyst target 569.78 USD vs 411.82 USD (+38%, 26 analysts); de-biased α -8.1% vs CAPM hurdle 10.3%. Downtrend -6% vs 200-day avg; 12-1 mom -3%; RSI 43. Quality z +0.14 (ROE 7%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -1.01"
    Avoid: not owned. Analyst target 173.36 USD vs 147.25 USD (+18%, 11 analysts); de-biased α -13.4% vs CAPM hurdle 11.0%. Uptrend +5% vs 200-day avg; 12-1 mom +44%; RSI 50. Quality z -0.02 (ROE 6%).

??? failure "Disco (6146.T) — 🔴🔴 Strong Sell, score -1.10"
    Avoid: not owned. Analyst target 81,730 JPY vs 47,820 JPY (+71%, 20 analysts); de-biased α -0.1% vs CAPM hurdle 11.5%. Downtrend -24% vs 200-day avg; 12-1 mom -6%; RSI 53. Quality z +0.06 (ROE 25%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -1.21"
    Avoid: not owned. Analyst target 405.47 USD vs 305.27 USD (+33%, 26 analysts); de-biased α -9.4% vs CAPM hurdle 10.0%. Downtrend -7% vs 200-day avg; 12-1 mom -5%; RSI 48. Quality z +0.31 (ROE 22%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.34"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,747 JPY (+35%, 17 analysts); de-biased α -8.6% vs CAPM hurdle 10.8%. Downtrend -10% vs 200-day avg; 12-1 mom +19%; RSI 49. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.65"
    Avoid: not owned. Analyst target 95.99 HKD vs 51.90 HKD (+85%, 21 analysts); de-biased α +4.3% vs CAPM hurdle 7.3%. Downtrend -19% vs 200-day avg; 12-1 mom -33%; RSI 53. Quality z -0.99 (ROE 3%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 111 | 670.03 USD | $74,373 | 9.2% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 185,750 KRW | $64,500 | 8.0% | Hold |
| AMAT | Applied Materials | 139 | 316.96 USD | $44,058 | 5.5% | Strong Buy |
| 000660.KS | SK hynix | 41 | 1,255,000 KRW | $39,012 | 4.8% | Strong Buy |
| MRVL | Marvell Technology | 225 | 147.33 USD | $33,149 | 4.1% | Strong Buy |
| TSM | TSMC | 89 | 338.96 USD | $30,167 | 3.7% | Buy |
| LRCX | Lam Research | 112 | 189.78 USD | $21,255 | 2.6% | Buy |
| KLAC | KLA Corp | 150 | 139.49 USD | $20,924 | 2.6% | Hold |
| IFX.DE | Infineon Technologies | 383 | 45.72 EUR | $19,038 | 2.4% | Buy |
| 6857.T | Advantest | 100 | 28,070 JPY | $17,459 | 2.2% | Strong Buy |
| ASML | ASML Holding | 12 | 1,333.94 USD | $16,007 | 2.0% | Hold |
| INTC | Intel | 285 | 55.12 USD | $15,708 | 1.9% | Buy |
| ASX | ASE Technology | 470 | 32.17 USD | $15,120 | 1.9% | Hold |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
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
| 2026-12-01 16:07 UTC | TRIM | ASX | -346 | 34.81 | $12,044 |
| 2026-12-01 16:07 UTC | TRIM | MRVL | -430 | 152.38 | $65,523 |
| 2026-12-01 16:07 UTC | SELL (exit) | INTC | -595 | 61.45 | $36,566 |
| 2026-11-23 12:44 UTC | TRIM | IFX.DE | -147 | 47.12 | $7,589 |
| 2026-11-20 20:22 UTC | ADD | INTC | 365 | 52.70 | $19,236 |
| 2026-11-20 20:22 UTC | ADD | MRVL | 353 | 123.14 | $43,470 |
| 2026-11-20 20:22 UTC | ADD | ASX | 205 | 26.54 | $5,441 |
| 2026-11-20 20:22 UTC | ADD | TER | 88 | 204.82 | $18,024 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 60.5%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
