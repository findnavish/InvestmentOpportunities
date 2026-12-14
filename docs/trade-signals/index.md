---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-14 07:56 UTC (Mon Dec 14, 02:56 AM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Mon 02:56) · Tokyo 🔴 closed (Mon 16:56) · Korea 🔴 closed (Mon 16:56) · Hong Kong 🟢 open (Mon 15:56) · Xetra 🔴 closed (Mon 08:56) · Euronext Amsterdam 🔴 closed (Mon 08:56)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$807,090** | $376,063 (47%) | $431,027 (53%) | -19.29% | -76.35% | 🔴 Risk-off (-17.5%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $807,090), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| ADD | **INTC**<br><small>Intel</small> | 312 | 54.63 USD | $17,045 | Queued · NYSE/Nasdaq closed | analyst α +0.85 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| TRIM | **SK hynix**<br><small>000660.KS</small> | 18 | 1,188,000 KRW | $16,177 | Queued · Korea closed | quality +0.33 · momentum +0.30 · ⚠️ cycle-peak P/E, high σ(e) |
| ADD | **AMAT**<br><small>Applied Materials</small> | 50 | 310.07 USD | $15,504 | Queued · NYSE/Nasdaq closed | analyst α +0.66 · trend -0.10 |
| BUY (new) | **GFS**<br><small>GlobalFoundries</small> | 312 | 36.88 USD | $11,508 | Queued · NYSE/Nasdaq closed | analyst α +0.55 · momentum -0.17 |
| ADD | **LRCX**<br><small>Lam Research</small> | 59 | 182.02 USD | $10,739 | Queued · NYSE/Nasdaq closed | analyst α +0.48 · trend -0.18 |
| BUY (new) | **Tokyo Electron**<br><small>8035.T</small> | 200 | 7,850 JPY | $9,713 | Queued · Tokyo closed | analyst α +0.27 · quality -0.18 |
| BUY (new) | **AMD**<br><small>Advanced Micro Devices</small> | 23 | 419.90 USD | $9,658 | Queued · NYSE/Nasdaq closed | momentum +0.41 · analyst α -0.31 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.67 | **MU**<br><small>Micron Technology</small> | 756.48 USD | +101% | +7.0% | +209% | -5% | 52 | +0.12 | 10.4% → 10.0% | – | momentum +0.53 · analyst α +0.41 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.42 | **AMAT**<br><small>Applied Materials</small> | 310.07 USD | +106% | +8.9% | +42% | -30% | 42 | +0.03 | 5.3% → 7.3% | ADD 50 | analyst α +0.66 · trend -0.10 |
| 🟢🟢 Strong Buy | +1.40 | **SK hynix**<br><small>000660.KS</small> | 1,188,000 KRW | – | +0.0% | +118% | -22% | 47 | +0.62 | 7.1% → 5.1% | TRIM 18 | quality +0.33 · momentum +0.30 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.17 | **INTC**<br><small>Intel</small> | 54.63 USD | +113% | +10.0% | +55% | -38% | 41 | -0.62 | 1.9% → 4.0% | ADD 312 | analyst α +0.85 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| 🟢🟢 Strong Buy | +0.99 | **MRVL**<br><small>Marvell Technology</small> | 148.98 USD | +97% | +6.0% | +84% | -23% | 45 | -0.12 | 4.2% → 3.9% | – | analyst α +0.31 · momentum +0.23 · ⚠️ rich valuation |
| 🟢 Buy | +0.69 | **LRCX**<br><small>Lam Research</small> | 182.02 USD | +106% | +8.7% | +39% | -35% | 39 | +0.02 | 2.5% → 3.9% | ADD 59 | analyst α +0.48 · trend -0.18 |
| 🟢 Buy | +0.42 | **TSM**<br><small>TSMC</small> | 330.83 USD | +67% | -0.5% | +34% | -17% | 40 | +0.58 | 3.6% → 3.1% | – | quality +0.28 · analyst α -0.08 |
| 🟢 Buy | +0.40 | **Infineon**<br><small>IFX.DE</small> | 45.22 EUR | +92% | +4.8% | +40% | -22% | 44 | -0.04 | 2.3% → 2.4% | – | analyst α +0.19 · quality -0.04 |
| 🟢 Buy | +0.35 | **Tokyo Electron**<br><small>8035.T</small> | 7,850 JPY | +95% | +6.0% | +49% | -25% | 41 | -0.28 | 0.0% → 1.8% | BUY 200 | analyst α +0.27 · quality -0.18 |
| 🟢 Buy | +0.32 | **AMD**<br><small>Advanced Micro Devices</small> | 419.90 USD | +48% | -6.6% | +164% | -6% | 43 | -0.15 | 0.0% → 1.2% | BUY 23 | momentum +0.41 · analyst α -0.31 |
| 🟢 Buy | +0.30 | **GFS**<br><small>GlobalFoundries</small> | 36.88 USD | +106% | +8.7% | +7% | -32% | 43 | -0.21 | 0.0% → 1.4% | BUY 312 | analyst α +0.55 · momentum -0.17 |
| ⚪ Hold | +0.20 | **Advantest**<br><small>6857.T</small> | 26,635 JPY | +60% | -3.0% | +46% | -10% | 45 | +0.33 | 2.0% → 2.0% | – | analyst α -0.23 · quality +0.16 · ⚠️ rich valuation |
| ⚪ Hold | +0.16 | **ARM**<br><small>Arm Holdings</small> | 157.04 USD | +84% | +1.3% | +47% | -34% | 41 | +0.04 | 0.0% → 0.0% | – | trend -0.14 · momentum +0.10 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | +0.07 | **Samsung**<br><small>005930.KS</small> | 175,000 KRW | – | +0.0% | +104% | -27% | 39 | -0.26 | 7.5% → 7.5% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.05 | **ASX**<br><small>ASE Technology</small> | 31.18 USD | +64% | -0.8% | +124% | -11% | 44 | -0.68 | 1.8% → 1.8% | – | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.01 | **ASMI**<br><small>ASM.AS</small> | 613.60 EUR | +84% | +3.0% | +37% | -24% | 41 | -0.10 | 0.0% → 0.0% | – | analyst α +0.12 · quality -0.06 |
| ⚪ Hold | -0.01 | **KLAC**<br><small>KLA Corp</small> | 142.21 USD | +64% | -1.3% | +27% | -21% | 47 | +0.51 | 2.6% → 2.6% | – | quality +0.24 · analyst α -0.15 |
| ⚪ Hold | -0.02 | **ASML**<br><small>ASML Holding</small> | 1,313.12 USD | +60% | -2.8% | +34% | -17% | 43 | +0.42 | 2.0% → 2.0% | – | analyst α -0.19 · quality +0.18 |
| ⚪ Hold | -0.08 | **Disco**<br><small>6146.T</small> | 44,420 JPY | +84% | +3.6% | +9% | -29% | 46 | +0.06 | 0.0% → 0.0% | – | analyst α +0.15 · momentum -0.14 |
| ⚪ Hold | -0.17 | **TER**<br><small>Teradyne</small> | 225.51 USD | +98% | +6.7% | +29% | -34% | 44 | -0.31 | 0.0% → 0.0% | – | analyst α +0.36 · quality -0.21 |
| 🔴 Sell | -0.54 | **QCOM**<br><small>Qualcomm</small> | 155.78 USD | +25% | -11.1% | -1% | -9% | 43 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴 Sell | -0.55 | **TXN**<br><small>Texas Instruments</small> | 275.86 USD | +18% | -12.6% | +76% | +3% | 47 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.32 |
| 🔴 Sell | -0.61 | **ENTG**<br><small>Entegris</small> | 141.49 USD | +23% | -11.8% | +60% | +0% | 48 | -0.02 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.25 |
| 🔴 Sell | -0.68 | **NVDA**<br><small>NVIDIA</small> | 127.42 USD | – | +0.0% | -8% | -36% | 33 | +0.47 | 0.0% → 0.0% | – | momentum -0.30 · trend -0.21 |
| 🔴 Sell | -0.74 | **AVGO**<br><small>Broadcom</small> | 350.87 USD | +51% | -4.5% | -10% | -4% | 57 | +0.26 | 0.0% → 0.0% | – | momentum -0.35 · analyst α -0.27 |
| 🔴🔴 Strong Sell | -0.86 | **CDNS**<br><small>Cadence Design Systems</small> | 300.12 USD | +35% | -8.5% | -1% | -9% | 46 | +0.31 | 0.0% → 0.0% | – | analyst α -0.41 · momentum -0.20 |
| 🔴🔴 Strong Sell | -1.04 | **SNPS**<br><small>Synopsys</small> | 434.97 USD | +31% | -9.6% | -3% | -1% | 50 | +0.14 | 0.0% → 0.0% | – | analyst α -0.48 · momentum -0.26 |
| 🔴🔴 Strong Sell | -1.23 | **Shin-Etsu**<br><small>4063.T</small> | 5,477 JPY | +42% | -6.6% | +25% | -14% | 41 | -0.20 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.12 |
| 🔴🔴 Strong Sell | -1.41 | **SMIC**<br><small>0981.HK</small> | 50.55 HKD | +90% | +5.9% | -30% | -21% | 49 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · quality -0.33 |
| 🔴🔴 Strong Sell | -2.65 | **AMKR**<br><small>Amkor Technology</small> | 30.54 USD | – | +0.0% | -21% | -44% | 41 | -1.00 | 0.0% → 0.0% | – | quality -0.43 · momentum -0.41 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.67"
    Within rebalance band of target 10.0%: no trade. Analyst target 1,520.02 USD vs 756.48 USD (+101%, 46 analysts); de-biased α +7.0% vs CAPM hurdle 14.0%. Downtrend -5% vs 200-day avg; 12-1 mom +209%; RSI 52. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.42"
    **ADD 50 sh** → target 7.3% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 638.94 USD vs 310.07 USD (+106%, 36 analysts); de-biased α +8.9% vs CAPM hurdle 11.6%. Downtrend -30% vs 200-day avg; 12-1 mom +42%; RSI 42. Quality z +0.03 (ROE 36%).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.40"
    **TRIM 18 sh** → target 5.1% of NAV (sized ∝ score ÷ σ(e), cap 10%). No reliable analyst target: α set to 0. Downtrend -22% vs 200-day avg; 12-1 mom +118%; RSI 47. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "INTC (INTC) — 🟢🟢 Strong Buy, score +1.17"
    **ADD 312 sh** → target 4.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 116.37 USD vs 54.63 USD (+113%, 43 analysts); de-biased α +10.0% vs CAPM hurdle 14.0%. Downtrend -38% vs 200-day avg; 12-1 mom +55%; RSI 41. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.99"
    Within rebalance band of target 3.9%: no trade. Analyst target 293.88 USD vs 148.98 USD (+97%, 43 analysts); de-biased α +6.0% vs CAPM hurdle 14.1%. Downtrend -23% vs 200-day avg; 12-1 mom +84%; RSI 45. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.69"
    **ADD 59 sh** → target 3.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 375.06 USD vs 182.02 USD (+106%, 31 analysts); de-biased α +8.7% vs CAPM hurdle 12.6%. Downtrend -35% vs 200-day avg; 12-1 mom +39%; RSI 39. Quality z +0.02 (ROE 65%).

??? success "TSM (TSM) — 🟢 Buy, score +0.42"
    Within rebalance band of target 3.1%: no trade. Analyst target 552.26 USD vs 330.83 USD (+67%, 20 analysts); de-biased α -0.5% vs CAPM hurdle 10.8%. Downtrend -17% vs 200-day avg; 12-1 mom +34%; RSI 40. Quality z +0.58 (ROE 35%).

??? success "Infineon (IFX.DE) — 🟢 Buy, score +0.40"
    Within rebalance band of target 2.4%: no trade. Analyst target 86.74 EUR vs 45.22 EUR (+92%, 23 analysts); de-biased α +4.8% vs CAPM hurdle 14.1%. Downtrend -22% vs 200-day avg; 12-1 mom +40%; RSI 44. Quality z -0.04 (ROE 6%).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.35"
    **BUY (new) 200 sh** → target 1.8% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 15,275 JPY vs 7,850 JPY (+95%, 23 analysts); de-biased α +6.0% vs CAPM hurdle 12.8%. Downtrend -25% vs 200-day avg; 12-1 mom +49%; RSI 41. Quality z -0.28 (ROE 29%).

??? success "AMD (AMD) — 🟢 Buy, score +0.32"
    **BUY (new) 23 sh** → target 1.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 619.51 USD vs 419.90 USD (+48%, 50 analysts); de-biased α -6.6% vs CAPM hurdle 14.9%. Downtrend -6% vs 200-day avg; 12-1 mom +164%; RSI 43. Quality z -0.15 (ROE 7%).

??? success "GFS (GFS) — 🟢 Buy, score +0.30"
    **BUY (new) 312 sh** → target 1.4% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 76.00 USD vs 36.88 USD (+106%, 22 analysts); de-biased α +8.7% vs CAPM hurdle 12.4%. Downtrend -32% vs 200-day avg; 12-1 mom +7%; RSI 43. Quality z -0.21 (ROE 8%).

??? note "Advantest (6857.T) — ⚪ Hold, score +0.20"
    Hold zone: keep any existing position, no new money. Analyst target 42,686 JPY vs 26,635 JPY (+60%, 21 analysts); de-biased α -3.0% vs CAPM hurdle 13.4%. Downtrend -10% vs 200-day avg; 12-1 mom +46%; RSI 45. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? note "ARM (ARM) — ⚪ Hold, score +0.16"
    Hold zone: not owned, no entry. Analyst target 288.70 USD vs 157.04 USD (+84%, 40 analysts); de-biased α +1.3% vs CAPM hurdle 19.6%. Downtrend -34% vs 200-day avg; 12-1 mom +47%; RSI 41. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.07"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -27% vs 200-day avg; 12-1 mom +104%; RSI 39. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "ASX (ASX) — ⚪ Hold, score +0.05"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 31.18 USD (+64%, 1 analysts); de-biased α -0.8% vs CAPM hurdle 11.9%. Downtrend -11% vs 200-day avg; 12-1 mom +124%; RSI 44. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "ASMI (ASM.AS) — ⚪ Hold, score +0.01"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 613.60 EUR (+84%, 19 analysts); de-biased α +3.0% vs CAPM hurdle 13.2%. Downtrend -24% vs 200-day avg; 12-1 mom +37%; RSI 41. Quality z -0.10 (ROE 19%).

??? note "KLAC (KLAC) — ⚪ Hold, score -0.01"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 142.21 USD (+64%, 26 analysts); de-biased α -1.3% vs CAPM hurdle 11.1%. Downtrend -21% vs 200-day avg; 12-1 mom +27%; RSI 47. Quality z +0.51 (ROE 87%).

??? note "ASML (ASML) — ⚪ Hold, score -0.02"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,313.12 USD (+60%, 16 analysts); de-biased α -2.8% vs CAPM hurdle 12.3%. Downtrend -17% vs 200-day avg; 12-1 mom +34%; RSI 43. Quality z +0.42 (ROE 50%).

??? note "Disco (6146.T) — ⚪ Hold, score -0.08"
    Hold zone: not owned, no entry. Analyst target 81,730 JPY vs 44,420 JPY (+84%, 20 analysts); de-biased α +3.6% vs CAPM hurdle 11.5%. Downtrend -29% vs 200-day avg; 12-1 mom +9%; RSI 46. Quality z +0.06 (ROE 25%).

??? note "TER (TER) — ⚪ Hold, score -0.17"
    Hold zone: not owned, no entry. Analyst target 446.47 USD vs 225.51 USD (+98%, 15 analysts); de-biased α +6.7% vs CAPM hurdle 12.3%. Downtrend -34% vs 200-day avg; 12-1 mom +29%; RSI 44. Quality z -0.31 (ROE 20%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.54"
    Avoid: not owned. Analyst target 194.13 USD vs 155.78 USD (+25%, 30 analysts); de-biased α -11.1% vs CAPM hurdle 11.9%. Downtrend -9% vs 200-day avg; 12-1 mom -1%; RSI 43. Quality z +0.70 (ROE 23%).

??? failure "TXN (TXN) — 🔴 Sell, score -0.55"
    Avoid: not owned. Analyst target 324.71 USD vs 275.86 USD (+18%, 31 analysts); de-biased α -12.6% vs CAPM hurdle 10.8%. Uptrend +3% vs 200-day avg; 12-1 mom +76%; RSI 47. Quality z +0.24 (ROE 30%).

??? failure "ENTG (ENTG) — 🔴 Sell, score -0.61"
    Avoid: not owned. Analyst target 173.36 USD vs 141.49 USD (+23%, 11 analysts); de-biased α -11.8% vs CAPM hurdle 11.0%. Uptrend +0% vs 200-day avg; 12-1 mom +60%; RSI 48. Quality z -0.02 (ROE 6%).

??? failure "NVDA (NVDA) — 🔴 Sell, score -0.68"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -36% vs 200-day avg; 12-1 mom -8%; RSI 33. Quality z +0.47 (ROE 101%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.74"
    Avoid: not owned. Analyst target 531.31 USD vs 350.87 USD (+51%, 47 analysts); de-biased α -4.5% vs CAPM hurdle 11.2%. Downtrend -4% vs 200-day avg; 12-1 mom -10%; RSI 57. Quality z +0.26 (ROE 31%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.86"
    Avoid: not owned. Analyst target 405.47 USD vs 300.12 USD (+35%, 26 analysts); de-biased α -8.5% vs CAPM hurdle 10.0%. Downtrend -9% vs 200-day avg; 12-1 mom -1%; RSI 46. Quality z +0.31 (ROE 22%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.04"
    Avoid: not owned. Analyst target 569.78 USD vs 434.97 USD (+31%, 26 analysts); de-biased α -9.6% vs CAPM hurdle 10.3%. Downtrend -1% vs 200-day avg; 12-1 mom -3%; RSI 50. Quality z +0.14 (ROE 7%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.23"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,477 JPY (+42%, 17 analysts); de-biased α -6.6% vs CAPM hurdle 10.8%. Downtrend -14% vs 200-day avg; 12-1 mom +25%; RSI 41. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.41"
    Avoid: not owned. Analyst target 95.99 HKD vs 50.55 HKD (+90%, 21 analysts); de-biased α +5.9% vs CAPM hurdle 7.3%. Downtrend -21% vs 200-day avg; 12-1 mom -30%; RSI 49. Quality z -0.99 (ROE 3%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -2.65"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -44% vs 200-day avg; 12-1 mom -21%; RSI 41. Quality z -1.00 (ROE 9%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 111 | 756.48 USD | $83,969 | 10.4% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 175,000 KRW | $60,632 | 7.5% | Hold |
| 000660.KS | SK hynix | 64 | 1,188,000 KRW | $57,517 | 7.1% | Strong Buy |
| AMAT | Applied Materials | 139 | 310.07 USD | $43,100 | 5.3% | Strong Buy |
| MRVL | Marvell Technology | 225 | 148.98 USD | $33,519 | 4.2% | Strong Buy |
| TSM | TSMC | 89 | 330.83 USD | $29,444 | 3.6% | Buy |
| KLAC | KLA Corp | 150 | 142.21 USD | $21,332 | 2.6% | Hold |
| LRCX | Lam Research | 112 | 182.02 USD | $20,386 | 2.5% | Buy |
| IFX.DE | Infineon Technologies | 383 | 45.22 EUR | $18,665 | 2.3% | Buy |
| 6857.T | Advantest | 100 | 26,635 JPY | $16,478 | 2.0% | Hold |
| ASML | ASML Holding | 12 | 1,313.12 USD | $15,757 | 2.0% | Hold |
| INTC | Intel | 285 | 54.63 USD | $15,570 | 1.9% | Strong Buy |
| ASX | ASE Technology | 470 | 31.18 USD | $14,657 | 1.8% | Hold |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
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
| 2026-12-01 16:07 UTC | TRIM | ASX | -346 | 34.81 | $12,044 |
| 2026-12-01 16:07 UTC | TRIM | MRVL | -430 | 152.38 | $65,523 |
| 2026-12-01 16:07 UTC | SELL (exit) | INTC | -595 | 61.45 | $36,566 |
| 2026-11-23 12:44 UTC | TRIM | IFX.DE | -147 | 47.12 | $7,589 |
| 2026-11-20 20:22 UTC | ADD | INTC | 365 | 52.70 | $19,236 |
| 2026-11-20 20:22 UTC | ADD | MRVL | 353 | 123.14 | $43,470 |
| 2026-11-20 20:22 UTC | ADD | ASX | 205 | 26.54 | $5,441 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 59.0%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
