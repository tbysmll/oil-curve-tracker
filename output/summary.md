# Oil Curve Tracker summary

Run at 16 Dec 2026 09:55 UK time. Prices in $/bbl. Every row shows the date its prices come from.

### Today's numbers

| Measure | Value | Reading | Data date | Working |
|---|---:|---|---|---|
| Brent M1-M2 | +1.39 | backwardation | 15 Dec 2026 | 2027-02 minus 2027-03 |
| Brent M1-M6 | +5.43 | backwardation | 15 Dec 2026 | 2027-02 minus 2027-07 |
| Brent M1-M12 | +9.85 | backwardation | 15 Dec 2026 | 2027-02 minus 2028-01 |
| WTI M1-M2 | +0.39 | backwardation | 15 Dec 2026 | 2027-01 minus 2027-02 |
| WTI M1-M6 | +2.84 | backwardation | 15 Dec 2026 | 2027-01 minus 2027-06 |
| WTI M1-M12 | +6.79 | backwardation | 15 Dec 2026 | 2027-01 minus 2027-12 |
| Brent-WTI spot spread (EIA) | +17.15 | location spread | 08 Dec 2026 | Brent 101.36 minus WTI 84.21 |
| Dated Brent minus front-month future | +10.61 | spot above future | 08 Dec 2026 (latest date both sources have) | EIA 101.36 minus Yahoo BZ=F 90.75 |
| Dated Brent minus front-month future, 2-year average | +2.98 | today +10.61 vs 2-year average +2.98 | 09 Dec 2024 to 08 Dec 2026 | mean of 495 trading days with both EIA and Yahoo prices |
| WTI M1-M2 percentile vs EIA history | 82.1% | higher than 82.1% of trading days, 2010-24 | today 15 Dec 2026; history 04 Jan 2010 to 05 Apr 2024 | +0.39 is higher than 2,955 of 3,598 trading days |

### Charts

**Figure 1: Both curves in backwardation; Brent steeper at +9.85 $/bbl over 12 months**  
Futures price by delivery month, $/bbl: latest (solid) vs the same contracts one month earlier (dashed)

![Figure 1](../docs/charts/curves.svg)

*Source: NYMEX via Yahoo Finance. Data as of 15 Dec 2026 (Brent), 15 Dec 2026 (WTI).*

**Figure 2: Brent-WTI spot spread up 13.69 $/bbl over the past month, to +17.15**  
Daily Brent (Dated, FOB) minus WTI (Cushing) spot price, $/bbl

![Figure 2](../docs/charts/brent_wti_spread.svg)

*Source: EIA. Data as of 08 Dec 2026.*

**Figure 3: Six-month spreads both down on the month: Brent +5.43, WTI +2.84 $/bbl**  
Daily spread between today's M1 and M6 contracts, held fixed (Brent Feb-27 minus Jul-27; WTI Jan-27 minus Jun-27), $/bbl

![Figure 3](../docs/charts/m1_m6_fixed.svg)

*Source: NYMEX via Yahoo Finance. Data as of 15 Dec 2026 (Brent), 15 Dec 2026 (WTI).*

**Figure 4: WTI M1-M2 at +0.39 $/bbl: higher than 82.1% of trading days, 2010-24**  
Number of days at each WTI M1-M2 spread, Jan-10 to Apr-24 (3,598 days); gold line = latest value

![Figure 4](../docs/charts/wti_m1m2_history.svg)

*Note: 18 days below -4.00 $/bbl not shown (lowest -58.06 on 20 Apr 2020).*  
*Source: EIA (history to 05 Apr 2024), NYMEX via Yahoo Finance (latest, 15 Dec 2026).*

**Figure 5: Brent-WTI front-month spread up over the year, to +7.09 $/bbl from +3.74**  
Continuous front-month futures, $/bbl (top); Brent minus WTI, $/bbl (bottom)

![Figure 5](../docs/charts/front_month_comparison.svg)

*Note: Continuous front-month series switch to the next contract on roll days, so a sudden jump on those days isn't a real price move.*  
*Source: NYMEX via Yahoo Finance (BZ=F, CL=F). Data as of 15 Dec 2026.*

### Notes

- Brent and WTI curves can come from different days: each uses its latest day with all 12 contracts priced.
- Futures prices are settlements only: a run before 22:00 UK time uses the previous trading day's settlement.
- EIA spot prices run a few days behind; the WTI percentile deliberately compares today with 2010-2024.
