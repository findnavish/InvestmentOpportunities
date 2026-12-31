---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-31 10:57 UTC (Thu Dec 31, 05:57 AM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Thu 05:57) · Tokyo 🔴 closed (Thu 19:57) · Korea 🔴 closed (Thu 19:57) · Hong Kong 🔴 closed (Thu 18:57) · Xetra 🔴 closed (Thu 11:57) · Euronext Amsterdam 🟢 open (Thu 11:57)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$803,481** | $321,711 (40%) | $481,770 (60%) | -19.65% | -75.64% | 🔴 Risk-off (-15.7%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $803,481), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| TRIM | **SK hynix**<br><small>000660.KS</small> | 15 | 1,120,000 KRW | $12,625 | Queued · Korea closed | momentum +0.41 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| ADD | **NVDA**<br><small>NVIDIA</small> | 87 | 136.57 USD | $11,882 | Queued · NYSE/Nasdaq closed | analyst α +0.85 · momentum -0.41 |
| TRIM | **LRCX**<br><small>Lam Research</small> | 29 | 175.78 USD | $5,098 | Queued · NYSE/Nasdaq closed | analyst α +0.41 · trend -0.25 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.92 | **MU**<br><small>Micron Technology</small> | 697.68 USD | +118% | +10.8% | +150% | -14% | 43 | +0.12 | 8.0% → 9.7% | – | momentum +0.53 · analyst α +0.48 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.74 | **SK hynix**<br><small>000660.KS</small> | 1,120,000 KRW | – | +0.0% | +133% | -27% | 42 | +0.62 | 7.2% → 5.6% | TRIM 15 | momentum +0.41 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.37 | **NVDA**<br><small>NVIDIA</small> | 136.57 USD | +140% | +16.4% | -16% | -31% | 44 | +0.47 | 5.9% → 7.4% | ADD 87 | analyst α +0.85 · momentum -0.41 |
| 🟢🟢 Strong Buy | +1.19 | **AMAT**<br><small>Applied Materials</small> | 291.26 USD | +119% | +11.9% | +34% | -34% | 40 | +0.03 | 5.1% → 5.4% | – | analyst α +0.55 · trend -0.16 |
| 🟢🟢 Strong Buy | +0.82 | **MRVL**<br><small>Marvell Technology</small> | 157.88 USD | +86% | +2.9% | +77% | -20% | 48 | -0.12 | 2.9% → 2.8% | – | momentum +0.20 · analyst α +0.19 · ⚠️ rich valuation |
| 🟢 Buy | +0.55 | **TSM**<br><small>TSMC</small> | 341.40 USD | +62% | -2.2% | +27% | -15% | 45 | +0.58 | 3.8% → 3.6% | – | quality +0.28 · analyst α -0.12 |
| 🟢 Buy | +0.47 | **Advantest**<br><small>6857.T</small> | 27,255 JPY | +57% | -4.3% | +44% | -8% | 48 | +0.33 | 2.1% → 1.7% | – | analyst α -0.19 · quality +0.16 · ⚠️ rich valuation |
| 🟢 Buy | +0.30 | **Tokyo Electron**<br><small>8035.T</small> | 8,117 JPY | +88% | +4.0% | +42% | -22% | 45 | -0.28 | 1.9% → 1.4% | – | analyst α +0.23 · quality -0.18 |
| 🟢 Buy | +0.28 | **LRCX**<br><small>Lam Research</small> | 175.78 USD | +113% | +10.1% | +20% | -37% | 41 | +0.02 | 2.0% → 1.4% | TRIM 29 | analyst α +0.41 · trend -0.25 |
| ⚪ Hold | +0.18 | **KLAC**<br><small>KLA Corp</small> | 137.29 USD | +70% | -0.3% | +16% | -24% | 45 | +0.51 | 1.6% → 1.6% | – | quality +0.24 · momentum -0.07 |
| ⚪ Hold | +0.16 | **Samsung**<br><small>005930.KS</small> | 175,800 KRW | – | +0.0% | +84% | -26% | 43 | -0.26 | 7.5% → 7.5% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.09 | **INTC**<br><small>Intel</small> | 56.53 USD | +106% | +7.8% | +68% | -37% | 46 | -0.62 | 2.0% → 2.0% | – | analyst α +0.31 · quality -0.24 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | +0.06 | **ASX**<br><small>ASE Technology</small> | 30.63 USD | +67% | -0.6% | +110% | -14% | 44 | -0.68 | 1.2% → 1.2% | – | momentum +0.30 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | -0.02 | **ASML**<br><small>ASML Holding</small> | 1,367.25 USD | +53% | -4.8% | +25% | -14% | 49 | +0.42 | 1.9% → 1.9% | – | analyst α -0.23 · quality +0.18 |
| ⚪ Hold | -0.05 | **AMD**<br><small>Advanced Micro Devices</small> | 472.25 USD | +31% | -11.1% | +115% | +2% | 50 | -0.15 | 2.2% → 2.2% | – | analyst α -0.48 · momentum +0.35 |
| ⚪ Hold | -0.09 | **TER**<br><small>Teradyne</small> | 217.04 USD | +106% | +8.2% | +27% | -36% | 43 | -0.31 | 0.0% → 0.0% | – | analyst α +0.36 · quality -0.21 |
| ⚪ Hold | -0.12 | **Infineon**<br><small>IFX.DE</small> | 49.44 EUR | +75% | +0.3% | +10% | -15% | 56 | -0.04 | 4.6% → 4.6% | – | momentum -0.12 · analyst α +0.08 |
| ⚪ Hold | -0.16 | **GFS**<br><small>GlobalFoundries</small> | 37.99 USD | +100% | +6.8% | +13% | -29% | 48 | -0.21 | 0.0% → 0.0% | – | analyst α +0.27 · quality -0.13 |
| ⚪ Hold | -0.17 | **ASMI**<br><small>ASM.AS</small> | 619.40 EUR | +82% | +2.2% | +2% | -23% | 44 | -0.10 | 0.0% → 0.0% | – | analyst α +0.15 · momentum -0.14 |
| ⚪ Hold | -0.21 | **ARM**<br><small>Arm Holdings</small> | 175.29 USD | +65% | -3.9% | +62% | -27% | 47 | +0.04 | 0.0% → 0.0% | – | analyst α -0.15 · momentum +0.12 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.34 | **Disco**<br><small>6146.T</small> | 46,500 JPY | +76% | +1.1% | -2% | -24% | 52 | +0.06 | 0.0% → 0.0% | – | momentum -0.26 · analyst α +0.12 |
| 🔴 Sell | -0.45 | **ENTG**<br><small>Entegris</small> | 141.46 USD | +23% | -12.2% | +80% | -1% | 47 | -0.02 | 0.0% → 0.0% | – | analyst α -0.55 · momentum +0.23 |
| 🔴 Sell | -0.54 | **AVGO**<br><small>Broadcom</small> | 393.41 USD | +35% | -9.0% | -2% | +6% | 62 | +0.26 | 0.0% → 0.0% | – | analyst α -0.41 · trend +0.32 |
| 🔴 Sell | -0.69 | **QCOM**<br><small>Qualcomm</small> | 160.34 USD | +21% | -12.4% | -0% | -7% | 48 | +0.70 | 0.0% → 0.0% | – | analyst α -0.66 · quality +0.43 |
| 🔴🔴 Strong Sell | -0.77 | **Shin-Etsu**<br><small>4063.T</small> | 5,591 JPY | +39% | -7.7% | +29% | -12% | 49 | -0.20 | 0.0% → 0.0% | – | analyst α -0.31 · quality -0.11 |
| 🔴🔴 Strong Sell | -0.81 | **CDNS**<br><small>Cadence Design Systems</small> | 272.04 USD | +49% | -5.4% | -1% | -17% | 36 | +0.31 | 0.0% → 0.0% | – | analyst α -0.27 · momentum -0.20 |
| 🔴🔴 Strong Sell | -0.88 | **SMIC**<br><small>0981.HK</small> | 42.66 HKD | +125% | +14.3% | -23% | -32% | 33 | -0.99 | 0.0% → 0.0% | – | analyst α +0.66 · momentum -0.53 |
| 🔴🔴 Strong Sell | -0.95 | **TXN**<br><small>Texas Instruments</small> | 287.08 USD | +13% | -14.1% | +65% | +5% | 50 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -1.23 | **SNPS**<br><small>Synopsys</small> | 411.41 USD | +38% | -8.1% | -11% | -7% | 42 | +0.14 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.35 |
| 🔴🔴 Strong Sell | -2.66 | **AMKR**<br><small>Amkor Technology</small> | 29.84 USD | – | +0.0% | -8% | -45% | 42 | -1.00 | 0.0% → 0.0% | – | quality -0.43 · trend -0.32 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.92"
    Within rebalance band of target 9.7%: no trade. Analyst target 1,520.02 USD vs 697.68 USD (+118%, 46 analysts); de-biased α +10.8% vs CAPM hurdle 14.0%. Downtrend -14% vs 200-day avg; 12-1 mom +150%; RSI 43. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.74"
    **TRIM 15 sh** → target 5.6% of NAV (sized ∝ score ÷ σ(e), cap 10%). No reliable analyst target: α set to 0. Downtrend -27% vs 200-day avg; 12-1 mom +133%; RSI 42. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.37"
    **ADD 87 sh** → target 7.4% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 136.57 USD (+140%, 59 analysts); de-biased α +16.4% vs CAPM hurdle 13.9%. Downtrend -31% vs 200-day avg; 12-1 mom -16%; RSI 44. Quality z +0.47 (ROE 101%).

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.19"
    Within rebalance band of target 5.4%: no trade. Analyst target 638.94 USD vs 291.26 USD (+119%, 36 analysts); de-biased α +11.9% vs CAPM hurdle 11.6%. Downtrend -34% vs 200-day avg; 12-1 mom +34%; RSI 40. Quality z +0.03 (ROE 36%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.82"
    Within rebalance band of target 2.8%: no trade. Analyst target 293.88 USD vs 157.88 USD (+86%, 43 analysts); de-biased α +2.9% vs CAPM hurdle 14.1%. Downtrend -20% vs 200-day avg; 12-1 mom +77%; RSI 48. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "TSM (TSM) — 🟢 Buy, score +0.55"
    Within rebalance band of target 3.6%: no trade. Analyst target 552.26 USD vs 341.40 USD (+62%, 20 analysts); de-biased α -2.2% vs CAPM hurdle 10.8%. Downtrend -15% vs 200-day avg; 12-1 mom +27%; RSI 45. Quality z +0.58 (ROE 35%).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.47"
    Within rebalance band of target 1.7%: no trade. Analyst target 42,686 JPY vs 27,255 JPY (+57%, 21 analysts); de-biased α -4.3% vs CAPM hurdle 13.4%. Downtrend -8% vs 200-day avg; 12-1 mom +44%; RSI 48. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.30"
    Within rebalance band of target 1.4%: no trade. Analyst target 15,275 JPY vs 8,117 JPY (+88%, 23 analysts); de-biased α +4.0% vs CAPM hurdle 12.8%. Downtrend -22% vs 200-day avg; 12-1 mom +42%; RSI 45. Quality z -0.28 (ROE 29%).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.28"
    **TRIM 29 sh** → target 1.4% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 375.06 USD vs 175.78 USD (+113%, 31 analysts); de-biased α +10.1% vs CAPM hurdle 12.6%. Downtrend -37% vs 200-day avg; 12-1 mom +20%; RSI 41. Quality z +0.02 (ROE 65%).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.18"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 137.29 USD (+70%, 26 analysts); de-biased α -0.3% vs CAPM hurdle 11.1%. Downtrend -24% vs 200-day avg; 12-1 mom +16%; RSI 45. Quality z +0.51 (ROE 87%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.16"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -26% vs 200-day avg; 12-1 mom +84%; RSI 43. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "INTC (INTC) — ⚪ Hold, score +0.09"
    Hold zone: keep any existing position, no new money. Analyst target 116.37 USD vs 56.53 USD (+106%, 43 analysts); de-biased α +7.8% vs CAPM hurdle 14.0%. Downtrend -37% vs 200-day avg; 12-1 mom +68%; RSI 46. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? note "ASX (ASX) — ⚪ Hold, score +0.06"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 30.63 USD (+67%, 1 analysts); de-biased α -0.6% vs CAPM hurdle 11.9%. Downtrend -14% vs 200-day avg; 12-1 mom +110%; RSI 44. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "ASML (ASML) — ⚪ Hold, score -0.02"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,367.25 USD (+53%, 16 analysts); de-biased α -4.8% vs CAPM hurdle 12.3%. Downtrend -14% vs 200-day avg; 12-1 mom +25%; RSI 49. Quality z +0.42 (ROE 50%).

??? note "AMD (AMD) — ⚪ Hold, score -0.05"
    Hold zone: keep any existing position, no new money. Analyst target 619.51 USD vs 472.25 USD (+31%, 50 analysts); de-biased α -11.1% vs CAPM hurdle 14.9%. Uptrend +2% vs 200-day avg; 12-1 mom +115%; RSI 50. Quality z -0.15 (ROE 7%).

??? note "TER (TER) — ⚪ Hold, score -0.09"
    Hold zone: not owned, no entry. Analyst target 446.47 USD vs 217.04 USD (+106%, 15 analysts); de-biased α +8.2% vs CAPM hurdle 12.3%. Downtrend -36% vs 200-day avg; 12-1 mom +27%; RSI 43. Quality z -0.31 (ROE 20%).

??? note "Infineon (IFX.DE) — ⚪ Hold, score -0.12"
    Hold zone: keep any existing position, no new money. Analyst target 86.74 EUR vs 49.44 EUR (+75%, 23 analysts); de-biased α +0.3% vs CAPM hurdle 14.1%. Downtrend -15% vs 200-day avg; 12-1 mom +10%; RSI 56. Quality z -0.04 (ROE 6%).

??? note "GFS (GFS) — ⚪ Hold, score -0.16"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 37.99 USD (+100%, 22 analysts); de-biased α +6.8% vs CAPM hurdle 12.4%. Downtrend -29% vs 200-day avg; 12-1 mom +13%; RSI 48. Quality z -0.21 (ROE 8%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score -0.17"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 619.40 EUR (+82%, 19 analysts); de-biased α +2.2% vs CAPM hurdle 13.2%. Downtrend -23% vs 200-day avg; 12-1 mom +2%; RSI 44. Quality z -0.10 (ROE 19%).

??? note "ARM (ARM) — ⚪ Hold, score -0.21"
    Hold zone: not owned, no entry. Analyst target 288.70 USD vs 175.29 USD (+65%, 40 analysts); de-biased α -3.9% vs CAPM hurdle 19.6%. Downtrend -27% vs 200-day avg; 12-1 mom +62%; RSI 47. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "Disco (6146.T) — 🔴 Sell, score -0.34"
    Avoid: not owned. Analyst target 81,730 JPY vs 46,500 JPY (+76%, 20 analysts); de-biased α +1.1% vs CAPM hurdle 11.5%. Downtrend -24% vs 200-day avg; 12-1 mom -2%; RSI 52. Quality z +0.06 (ROE 25%).

??? failure "ENTG (ENTG) — 🔴 Sell, score -0.45"
    Avoid: not owned. Analyst target 173.36 USD vs 141.46 USD (+23%, 11 analysts); de-biased α -12.2% vs CAPM hurdle 11.0%. Downtrend -1% vs 200-day avg; 12-1 mom +80%; RSI 47. Quality z -0.02 (ROE 6%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.54"
    Avoid: not owned. Analyst target 531.31 USD vs 393.41 USD (+35%, 47 analysts); de-biased α -9.0% vs CAPM hurdle 11.2%. Uptrend +6% vs 200-day avg; 12-1 mom -2%; RSI 62. Quality z +0.26 (ROE 31%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.69"
    Avoid: not owned. Analyst target 194.13 USD vs 160.34 USD (+21%, 30 analysts); de-biased α -12.4% vs CAPM hurdle 11.9%. Downtrend -7% vs 200-day avg; 12-1 mom -0%; RSI 48. Quality z +0.70 (ROE 23%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -0.77"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,591 JPY (+39%, 17 analysts); de-biased α -7.7% vs CAPM hurdle 10.8%. Downtrend -12% vs 200-day avg; 12-1 mom +29%; RSI 49. Quality z -0.20 (ROE 10%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.81"
    Avoid: not owned. Analyst target 405.47 USD vs 272.04 USD (+49%, 26 analysts); de-biased α -5.4% vs CAPM hurdle 10.0%. Downtrend -17% vs 200-day avg; 12-1 mom -1%; RSI 36. Quality z +0.31 (ROE 22%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -0.88"
    Avoid: not owned. Analyst target 95.99 HKD vs 42.66 HKD (+125%, 21 analysts); de-biased α +14.3% vs CAPM hurdle 7.3%. Downtrend -32% vs 200-day avg; 12-1 mom -23%; RSI 33. Quality z -0.99 (ROE 3%).

??? failure "TXN (TXN) — 🔴🔴 Strong Sell, score -0.95"
    Avoid: not owned. Analyst target 324.71 USD vs 287.08 USD (+13%, 31 analysts); de-biased α -14.1% vs CAPM hurdle 10.8%. Uptrend +5% vs 200-day avg; 12-1 mom +65%; RSI 50. Quality z +0.24 (ROE 30%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.23"
    Avoid: not owned. Analyst target 569.78 USD vs 411.41 USD (+38%, 26 analysts); de-biased α -8.1% vs CAPM hurdle 10.3%. Downtrend -7% vs 200-day avg; 12-1 mom -11%; RSI 42. Quality z +0.14 (ROE 7%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -2.66"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -45% vs 200-day avg; 12-1 mom -8%; RSI 42. Quality z -1.00 (ROE 9%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 697.68 USD | $64,187 | 8.0% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 175,800 KRW | $60,508 | 7.5% | Hold |
| 000660.KS | SK hynix | 69 | 1,120,000 KRW | $58,076 | 7.2% | Strong Buy |
| NVDA | NVIDIA | 346 | 136.57 USD | $47,255 | 5.9% | Strong Buy |
| AMAT | Applied Materials | 142 | 291.26 USD | $41,359 | 5.1% | Strong Buy |
| IFX.DE | Infineon Technologies | 706 | 49.44 EUR | $36,979 | 4.6% | Hold |
| TSM | TSMC | 89 | 341.40 USD | $30,385 | 3.8% | Buy |
| MRVL | Marvell Technology | 150 | 157.88 USD | $23,682 | 2.9% | Strong Buy |
| AMD | Advanced Micro Devices | 37 | 472.25 USD | $17,473 | 2.2% | Hold |
| 6857.T | Advantest | 100 | 27,255 JPY | $16,770 | 2.1% | Buy |
| LRCX | Lam Research | 93 | 175.78 USD | $16,348 | 2.0% | Buy |
| INTC | Intel | 285 | 56.53 USD | $16,112 | 2.0% | Hold |
| ASML | ASML Holding | 11 | 1,367.25 USD | $15,040 | 1.9% | Hold |
| 8035.T | Tokyo Electron | 300 | 8,117 JPY | $14,983 | 1.9% | Buy |
| KLAC | KLA Corp | 92 | 137.29 USD | $12,631 | 1.6% | Hold |
| ASX | ASE Technology | 326 | 30.63 USD | $9,985 | 1.2% | Hold |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
| 2026-12-30 15:12 UTC | ADD | NVDA | 147 | 138.36 | $20,339 |
| 2026-12-30 15:12 UTC | TRIM | MRVL | -30 | 160.00 | $4,800 |
| 2026-12-29 18:03 UTC | ADD | MRVL | 37 | 159.59 | $5,905 |
| 2026-12-29 18:03 UTC | TRIM | ASML | -4 | 1,380.64 | $5,523 |
| 2026-12-29 18:03 UTC | TRIM | NVDA | -188 | 140.05 | $26,329 |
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

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 60.6%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
