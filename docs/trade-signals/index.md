---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-24 10:37 UTC (Thu Dec 24, 05:37 AM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Thu 05:37) · Tokyo 🔴 closed (Thu 19:37) · Korea 🔴 closed (Thu 19:37) · Hong Kong 🔴 closed (Thu 18:37) · Xetra 🔴 closed (Thu 11:37) · Euronext Amsterdam 🟢 open (Thu 11:37)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$823,041** | $316,660 (38%) | $506,382 (62%) | -17.70% | -74.69% | 🔴 Risk-off (-12.1%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $823,041), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| TRIM | **LRCX**<br><small>Lam Research</small> | 61 | 181.29 USD | $11,059 | Queued · NYSE/Nasdaq closed | analyst α +0.41 · trend -0.25 |
| ADD | **TSM**<br><small>TSMC</small> | 27 | 349.83 USD | $9,445 | Queued · NYSE/Nasdaq closed | quality +0.28 · analyst α -0.12 |
| TRIM | **MRVL**<br><small>Marvell Technology</small> | 50 | 164.52 USD | $8,226 | Queued · NYSE/Nasdaq closed | momentum +0.17 · analyst α +0.08 · ⚠️ rich valuation |
| ADD | **ASX**<br><small>ASE Technology</small> | 198 | 31.45 USD | $6,227 | Queued · NYSE/Nasdaq closed | momentum +0.41 · quality -0.28 · ⚠️ rich valuation |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +3.05 | **MU**<br><small>Micron Technology</small> | 770.41 USD | +97% | +6.0% | +128% | -5% | 51 | +0.12 | 8.6% → 9.1% | – | momentum +0.53 · analyst α +0.23 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.80 | **SK hynix**<br><small>000660.KS</small> | 1,183,000 KRW | – | +0.0% | +81% | -23% | 47 | +0.62 | 5.2% → 5.2% | – | quality +0.33 · momentum +0.30 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.36 | **NVDA**<br><small>NVIDIA</small> | 140.72 USD | +133% | +15.0% | -18% | -29% | 47 | +0.47 | 6.6% → 6.6% | – | analyst α +0.66 · momentum -0.35 |
| 🟢🟢 Strong Buy | +1.31 | **AMAT**<br><small>Applied Materials</small> | 302.25 USD | +111% | +10.2% | +25% | -32% | 43 | +0.03 | 6.5% → 5.4% | – | analyst α +0.48 · trend -0.16 |
| 🟢🟢 Strong Buy | +0.85 | **TSM**<br><small>TSMC</small> | 349.83 USD | +58% | -2.8% | +19% | -12% | 48 | +0.58 | 3.8% → 4.9% | ADD 27 | quality +0.28 · analyst α -0.12 |
| 🟢 Buy | +0.59 | **MRVL**<br><small>Marvell Technology</small> | 164.52 USD | +79% | +1.4% | +50% | -16% | 52 | -0.12 | 2.9% → 1.8% | TRIM 50 | momentum +0.17 · analyst α +0.08 · ⚠️ rich valuation |
| 🟢 Buy | +0.44 | **ASX**<br><small>ASE Technology</small> | 31.45 USD | +62% | -1.0% | +110% | -11% | 46 | -0.68 | 1.2% → 2.0% | ADD 198 | momentum +0.41 · quality -0.28 · ⚠️ rich valuation |
| 🟢 Buy | +0.42 | **ASML**<br><small>ASML Holding</small> | 1,365.01 USD | +54% | -4.4% | +32% | -14% | 49 | +0.42 | 2.0% → 2.3% | – | analyst α -0.19 · quality +0.18 |
| 🟢 Buy | +0.37 | **Advantest**<br><small>6857.T</small> | 27,335 JPY | +56% | -4.1% | +18% | -8% | 47 | +0.33 | 2.1% → 1.2% | – | quality +0.16 · analyst α -0.15 · ⚠️ rich valuation |
| 🟢 Buy | +0.35 | **LRCX**<br><small>Lam Research</small> | 181.29 USD | +107% | +8.9% | +12% | -35% | 43 | +0.02 | 2.9% → 1.6% | TRIM 61 | analyst α +0.41 · trend -0.25 |
| ⚪ Hold | +0.21 | **INTC**<br><small>Intel</small> | 57.94 USD | +101% | +6.9% | +51% | -35% | 48 | -0.62 | 2.0% → 2.0% | – | analyst α +0.31 · quality -0.24 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | +0.18 | **Tokyo Electron**<br><small>8035.T</small> | 8,208 JPY | +86% | +3.8% | +20% | -21% | 46 | -0.28 | 1.8% → 1.8% | – | analyst α +0.19 · quality -0.18 |
| ⚪ Hold | +0.14 | **Samsung**<br><small>005930.KS</small> | 184,600 KRW | – | +0.0% | +61% | -23% | 48 | -0.26 | 7.7% → 7.7% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.12 | **KLAC**<br><small>KLA Corp</small> | 140.75 USD | +66% | -1.0% | +6% | -22% | 47 | +0.51 | 1.6% → 1.6% | – | quality +0.24 · momentum -0.12 |
| ⚪ Hold | +0.06 | **ASMI**<br><small>ASM.AS</small> | 623.60 EUR | +81% | +2.2% | +14% | -22% | 45 | -0.10 | 0.0% → 0.0% | – | analyst α +0.15 · quality -0.06 |
| ⚪ Hold | -0.06 | **AMD**<br><small>Advanced Micro Devices</small> | 487.37 USD | +27% | -11.7% | +92% | +6% | 53 | -0.15 | 2.2% → 2.2% | – | analyst α -0.48 · momentum +0.35 |
| ⚪ Hold | -0.11 | **Infineon**<br><small>IFX.DE</small> | 49.28 EUR | +76% | +0.8% | +9% | -15% | 56 | -0.04 | 4.5% → 4.5% | – | momentum -0.07 · analyst α +0.05 |
| ⚪ Hold | -0.11 | **GFS**<br><small>GlobalFoundries</small> | 38.05 USD | +100% | +7.1% | +2% | -29% | 48 | -0.21 | 0.0% → 0.0% | – | analyst α +0.36 · momentum -0.14 |
| 🔴 Sell | -0.47 | **ARM**<br><small>Arm Holdings</small> | 187.64 USD | +54% | -6.2% | +44% | -22% | 54 | +0.04 | 0.0% → 0.0% | – | analyst α -0.27 · momentum +0.12 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.52 | **QCOM**<br><small>Qualcomm</small> | 164.16 USD | +18% | -12.7% | -4% | -4% | 51 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴 Sell | -0.69 | **TER**<br><small>Teradyne</small> | 226.42 USD | +97% | +6.5% | +8% | -33% | 45 | -0.31 | 0.0% → 0.0% | – | analyst α +0.27 · quality -0.21 |
| 🔴 Sell | -0.73 | **Disco**<br><small>6146.T</small> | 45,820 JPY | +78% | +2.1% | -16% | -26% | 50 | +0.06 | 0.0% → 0.0% | – | momentum -0.30 · analyst α +0.12 |
| 🔴🔴 Strong Sell | -0.78 | **AVGO**<br><small>Broadcom</small> | 399.36 USD | +33% | -9.2% | -13% | +9% | 67 | +0.26 | 0.0% → 0.0% | – | analyst α -0.41 · trend +0.32 |
| 🔴🔴 Strong Sell | -0.88 | **CDNS**<br><small>Cadence Design Systems</small> | 278.70 USD | +45% | -5.9% | -6% | -15% | 38 | +0.31 | 0.0% → 0.0% | – | analyst α -0.23 · momentum -0.20 |
| 🔴🔴 Strong Sell | -0.91 | **ENTG**<br><small>Entegris</small> | 146.46 USD | +18% | -12.9% | +51% | +3% | 50 | -0.02 | 0.0% → 0.0% | – | analyst α -0.66 · momentum +0.23 |
| 🔴🔴 Strong Sell | -0.99 | **AMKR**<br><small>Amkor Technology</small> | 30.72 USD | +149% | +19.0% | -22% | -43% | 44 | -1.00 | 0.0% → 0.0% | – | analyst α +0.85 · quality -0.43 |
| 🔴🔴 Strong Sell | -1.15 | **SNPS**<br><small>Synopsys</small> | 422.37 USD | +35% | -8.6% | -13% | -4% | 45 | +0.14 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.23 |
| 🔴🔴 Strong Sell | -1.19 | **TXN**<br><small>Texas Instruments</small> | 293.80 USD | +11% | -14.4% | +49% | +8% | 54 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -1.24 | **Shin-Etsu**<br><small>4063.T</small> | 5,522 JPY | +41% | -6.9% | +16% | -13% | 45 | -0.20 | 0.0% → 0.0% | – | analyst α -0.31 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.44 | **SMIC**<br><small>0981.HK</small> | 44.04 HKD | +118% | +12.9% | -29% | -30% | 33 | -0.99 | 0.0% → 0.0% | – | analyst α +0.55 · momentum -0.53 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +3.05"
    Within rebalance band of target 9.1%: no trade. Analyst target 1,520.02 USD vs 770.41 USD (+97%, 46 analysts); de-biased α +6.0% vs CAPM hurdle 14.0%. Downtrend -5% vs 200-day avg; 12-1 mom +128%; RSI 51. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.80"
    Within rebalance band of target 5.2%: no trade. No reliable analyst target: α set to 0. Downtrend -23% vs 200-day avg; 12-1 mom +81%; RSI 47. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.36"
    Within rebalance band of target 6.6%: no trade. Analyst target 327.70 USD vs 140.72 USD (+133%, 59 analysts); de-biased α +15.0% vs CAPM hurdle 13.9%. Downtrend -29% vs 200-day avg; 12-1 mom -18%; RSI 47. Quality z +0.47 (ROE 101%).

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.31"
    Within rebalance band of target 5.4%: no trade. Analyst target 638.94 USD vs 302.25 USD (+111%, 36 analysts); de-biased α +10.2% vs CAPM hurdle 11.6%. Downtrend -32% vs 200-day avg; 12-1 mom +25%; RSI 43. Quality z +0.03 (ROE 36%).

??? success "TSM (TSM) — 🟢🟢 Strong Buy, score +0.85"
    **ADD 27 sh** → target 4.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 552.26 USD vs 349.83 USD (+58%, 20 analysts); de-biased α -2.8% vs CAPM hurdle 10.8%. Downtrend -12% vs 200-day avg; 12-1 mom +19%; RSI 48. Quality z +0.58 (ROE 35%).

??? success "MRVL (MRVL) — 🟢 Buy, score +0.59"
    **TRIM 50 sh** → target 1.8% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 293.88 USD vs 164.52 USD (+79%, 43 analysts); de-biased α +1.4% vs CAPM hurdle 14.1%. Downtrend -16% vs 200-day avg; 12-1 mom +50%; RSI 52. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "ASX (ASX) — 🟢 Buy, score +0.44"
    **ADD 198 sh** → target 2.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 51.00 USD vs 31.45 USD (+62%, 1 analysts); de-biased α -1.0% vs CAPM hurdle 11.9%. Downtrend -11% vs 200-day avg; 12-1 mom +110%; RSI 46. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? success "ASML (ASML) — 🟢 Buy, score +0.42"
    Within rebalance band of target 2.3%: no trade. Analyst target 2,096.77 USD vs 1,365.01 USD (+54%, 16 analysts); de-biased α -4.4% vs CAPM hurdle 12.3%. Downtrend -14% vs 200-day avg; 12-1 mom +32%; RSI 49. Quality z +0.42 (ROE 50%).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.37"
    Within rebalance band of target 1.2%: no trade. Analyst target 42,686 JPY vs 27,335 JPY (+56%, 21 analysts); de-biased α -4.1% vs CAPM hurdle 13.4%. Downtrend -8% vs 200-day avg; 12-1 mom +18%; RSI 47. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.35"
    **TRIM 61 sh** → target 1.6% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 375.06 USD vs 181.29 USD (+107%, 31 analysts); de-biased α +8.9% vs CAPM hurdle 12.6%. Downtrend -35% vs 200-day avg; 12-1 mom +12%; RSI 43. Quality z +0.02 (ROE 65%).

??? note "INTC (INTC) — ⚪ Hold, score +0.21"
    Hold zone: keep any existing position, no new money. Analyst target 116.37 USD vs 57.94 USD (+101%, 43 analysts); de-biased α +6.9% vs CAPM hurdle 14.0%. Downtrend -35% vs 200-day avg; 12-1 mom +51%; RSI 48. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? note "Tokyo Electron (8035.T) — ⚪ Hold, score +0.18"
    Hold zone: keep any existing position, no new money. Analyst target 15,275 JPY vs 8,208 JPY (+86%, 23 analysts); de-biased α +3.8% vs CAPM hurdle 12.8%. Downtrend -21% vs 200-day avg; 12-1 mom +20%; RSI 46. Quality z -0.28 (ROE 29%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.14"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -23% vs 200-day avg; 12-1 mom +61%; RSI 48. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.12"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 140.75 USD (+66%, 26 analysts); de-biased α -1.0% vs CAPM hurdle 11.1%. Downtrend -22% vs 200-day avg; 12-1 mom +6%; RSI 47. Quality z +0.51 (ROE 87%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score +0.06"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 623.60 EUR (+81%, 19 analysts); de-biased α +2.2% vs CAPM hurdle 13.2%. Downtrend -22% vs 200-day avg; 12-1 mom +14%; RSI 45. Quality z -0.10 (ROE 19%).

??? note "AMD (AMD) — ⚪ Hold, score -0.06"
    Hold zone: keep any existing position, no new money. Analyst target 619.51 USD vs 487.37 USD (+27%, 50 analysts); de-biased α -11.7% vs CAPM hurdle 14.9%. Uptrend +6% vs 200-day avg; 12-1 mom +92%; RSI 53. Quality z -0.15 (ROE 7%).

??? note "Infineon (IFX.DE) — ⚪ Hold, score -0.11"
    Hold zone: keep any existing position, no new money. Analyst target 86.74 EUR vs 49.28 EUR (+76%, 23 analysts); de-biased α +0.8% vs CAPM hurdle 14.1%. Downtrend -15% vs 200-day avg; 12-1 mom +9%; RSI 56. Quality z -0.04 (ROE 6%).

??? note "GFS (GFS) — ⚪ Hold, score -0.11"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 38.05 USD (+100%, 22 analysts); de-biased α +7.1% vs CAPM hurdle 12.4%. Downtrend -29% vs 200-day avg; 12-1 mom +2%; RSI 48. Quality z -0.21 (ROE 8%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.47"
    Avoid: not owned. Analyst target 288.70 USD vs 187.64 USD (+54%, 40 analysts); de-biased α -6.2% vs CAPM hurdle 19.6%. Downtrend -22% vs 200-day avg; 12-1 mom +44%; RSI 54. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.52"
    Avoid: not owned. Analyst target 194.13 USD vs 164.16 USD (+18%, 30 analysts); de-biased α -12.7% vs CAPM hurdle 11.9%. Downtrend -4% vs 200-day avg; 12-1 mom -4%; RSI 51. Quality z +0.70 (ROE 23%).

??? failure "TER (TER) — 🔴 Sell, score -0.69"
    Avoid: not owned. Analyst target 446.47 USD vs 226.42 USD (+97%, 15 analysts); de-biased α +6.5% vs CAPM hurdle 12.3%. Downtrend -33% vs 200-day avg; 12-1 mom +8%; RSI 45. Quality z -0.31 (ROE 20%).

??? failure "Disco (6146.T) — 🔴 Sell, score -0.73"
    Avoid: not owned. Analyst target 81,730 JPY vs 45,820 JPY (+78%, 20 analysts); de-biased α +2.1% vs CAPM hurdle 11.5%. Downtrend -26% vs 200-day avg; 12-1 mom -16%; RSI 50. Quality z +0.06 (ROE 25%).

??? failure "AVGO (AVGO) — 🔴🔴 Strong Sell, score -0.78"
    Avoid: not owned. Analyst target 531.31 USD vs 399.36 USD (+33%, 47 analysts); de-biased α -9.2% vs CAPM hurdle 11.2%. Uptrend +9% vs 200-day avg; 12-1 mom -13%; RSI 67. Quality z +0.26 (ROE 31%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.88"
    Avoid: not owned. Analyst target 405.47 USD vs 278.70 USD (+45%, 26 analysts); de-biased α -5.9% vs CAPM hurdle 10.0%. Downtrend -15% vs 200-day avg; 12-1 mom -6%; RSI 38. Quality z +0.31 (ROE 22%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -0.91"
    Avoid: not owned. Analyst target 173.36 USD vs 146.46 USD (+18%, 11 analysts); de-biased α -12.9% vs CAPM hurdle 11.0%. Uptrend +3% vs 200-day avg; 12-1 mom +51%; RSI 50. Quality z -0.02 (ROE 6%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -0.99"
    Avoid: not owned. Analyst target 76.40 USD vs 30.72 USD (+149%, 10 analysts); de-biased α +19.0% vs CAPM hurdle 14.0%. Downtrend -43% vs 200-day avg; 12-1 mom -22%; RSI 44. Quality z -1.00 (ROE 9%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.15"
    Avoid: not owned. Analyst target 569.78 USD vs 422.37 USD (+35%, 26 analysts); de-biased α -8.6% vs CAPM hurdle 10.3%. Downtrend -4% vs 200-day avg; 12-1 mom -13%; RSI 45. Quality z +0.14 (ROE 7%).

??? failure "TXN (TXN) — 🔴🔴 Strong Sell, score -1.19"
    Avoid: not owned. Analyst target 324.71 USD vs 293.80 USD (+11%, 31 analysts); de-biased α -14.4% vs CAPM hurdle 10.8%. Uptrend +8% vs 200-day avg; 12-1 mom +49%; RSI 54. Quality z +0.24 (ROE 30%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.24"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,522 JPY (+41%, 17 analysts); de-biased α -6.9% vs CAPM hurdle 10.8%. Downtrend -13% vs 200-day avg; 12-1 mom +16%; RSI 45. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.44"
    Avoid: not owned. Analyst target 95.99 HKD vs 44.04 HKD (+118%, 21 analysts); de-biased α +12.9% vs CAPM hurdle 7.3%. Downtrend -30% vs 200-day avg; 12-1 mom -29%; RSI 33. Quality z -0.99 (ROE 3%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 770.41 USD | $70,878 | 8.6% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 184,600 KRW | $63,327 | 7.7% | Hold |
| NVDA | NVIDIA | 387 | 140.72 USD | $54,459 | 6.6% | Strong Buy |
| AMAT | Applied Materials | 176 | 302.25 USD | $53,196 | 6.5% | Strong Buy |
| 000660.KS | SK hynix | 48 | 1,183,000 KRW | $42,532 | 5.2% | Strong Buy |
| IFX.DE | Infineon Technologies | 706 | 49.28 EUR | $37,190 | 4.5% | Hold |
| TSM | TSMC | 89 | 349.83 USD | $31,135 | 3.8% | Strong Buy |
| LRCX | Lam Research | 132 | 181.29 USD | $23,930 | 2.9% | Buy |
| MRVL | Marvell Technology | 143 | 164.52 USD | $23,526 | 2.9% | Buy |
| AMD | Advanced Micro Devices | 37 | 487.37 USD | $18,033 | 2.2% | Hold |
| 6857.T | Advantest | 100 | 27,335 JPY | $16,877 | 2.1% | Buy |
| INTC | Intel | 285 | 57.94 USD | $16,514 | 2.0% | Hold |
| ASML | ASML Holding | 12 | 1,365.01 USD | $16,380 | 2.0% | Buy |
| 8035.T | Tokyo Electron | 300 | 8,208 JPY | $15,203 | 1.8% | Hold |
| KLAC | KLA Corp | 92 | 140.75 USD | $12,949 | 1.6% | Hold |
| ASX | ASE Technology | 326 | 31.45 USD | $10,253 | 1.2% | Buy |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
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
| 2026-12-08 20:28 UTC | ADD | AMAT | 62 | 316.96 | $19,652 |
| 2026-12-08 20:28 UTC | TRIM | LRCX | -24 | 189.78 | $4,555 |
| 2026-12-08 20:28 UTC | TRIM | TSM | -38 | 338.96 | $12,880 |
| 2026-12-08 20:28 UTC | SELL (exit) | NVDA | -257 | 129.89 | $33,382 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 59.2%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
