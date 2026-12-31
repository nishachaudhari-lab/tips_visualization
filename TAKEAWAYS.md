# Written Chart Takeaways — Tips Data Visualization (Project 02)

Dataset: Seaborn's restaurant `tips` dataset (**244 meals**, **7 columns**, **0 missing values**).  
Palette: Custom colorblind-friendly **Navy (`#1B365D`) / Amber (`#E69F00`) / Steel Blue (`#4C78A8`) / Sky (`#7FA7CE`) / Slate (`#6C7A89`)** — strictly no red/green pairings; sequential `"Blues"` for positive correlations and diverging `"PuOr"` for signed correlations.

---

### Core Dashboard Charts (`tips_dashboard.png`, 150 dpi)
1. **Bill Distribution — Histogram (`01_bill_distribution.png`):** Just over `70%` of meals (`172 / 244`, `70.5%`) fell between `$10` and `$25` (and `77.0%` were under `$25`), forming a right-skewed distribution with a median of `$17.80`, an IQR of `$13.35–$24.13`, and a higher mean of `$19.79` pulled up by bills up to `$50.81`.
2. **Tip Spread by Day — Box Plot (`02_tips_by_day_boxplot.png`):** Sunday recorded the highest median tip (`$3.15`, IQR `$1.96`) and largest typical spread, while Thursday had the lowest median (`$2.30`) and Saturday produced the dataset's single largest tip (`$10.00` on a `$50.81` bill) — note that Friday has only `19` meals, so its box is less stable.
3. **Total Bill vs. Tip by Meal Time — Scatter Plot (`04_bill_vs_tip_scatter.png`):** Tip dollars climbed clearly with bill size (`r = 0.68`, averaging roughly `+$1.05` more tip per extra `$10` spent), and `Dinner` (`176` meals) dominated higher bills (`$20.80` mean, `$3.00` median tip) compared with `Lunch` (`68` meals, `$17.17` mean, `$2.25` median tip), though spread widens noticeably above `$25`.
4. **Numeric Relationships — Correlation Heatmap (`05_correlation_heatmap.png`):** All three numeric columns move positively together, with **`total_bill` and `tip` showing the strongest relationship (`r = 0.68`)**, followed by `total_bill` and party `size` (`r = 0.60`), and `tip` and party `size` (`r = 0.49`).

### Additional & Bonus Charts
5. **Meal Volume & Average Bill by Day — Zero-Baseline Bar Charts (`03_meals_and_avg_bill_by_day.png`):** Saturday (`87` meals) and Sunday (`76` meals) together generated `66.8%` of all recorded meals (`163 / 244`) and higher average bills (`$20.44` and `$21.41`) than Thursday (`$17.68`) and Friday (`$17.15`), matching the shift from weekday lunches to weekend dinners.
6. **Extended Correlation Matrix with Tip % (`06_extended_correlation_tip_pct.png`):** While larger bills produce more tip *dollars* (`r = +0.68`), `tip_pct` correlates **negatively** with `total_bill` (`r = -0.34`) and slightly negatively with party `size` (`r = -0.14`), partly reflecting small-bill outliers such as `71.0%` (`$5.15` on `$7.25`) and slightly lower percentage tips on larger checks.
7. **Tip Rate by Party Size & Smoker Status — Zero-Baseline Bar Charts (`07_tip_pct_by_size_and_smoker.png`):** Median tip percentage hovered near `15%–16%` for well-sampled party sizes `2–4` (`n = 37–156`) and barely differed between non-smokers (`15.56%`, `n = 151`) and smokers (`15.38%`, `n = 93`); smaller groups (`size = 1, 5, 6`, each `n ≤ 5`) varied more widely (`12.1%–20.3%`) and are too small to generalize.

### Honesty & Interpretation Notes
- All bar charts, histograms, box plots, and scatter plots start at `0` (no truncated baselines).
- Small sample sizes (`Fri: n = 19`, `size = 1: n = 4`, `size = 5: n = 5`, `size = 6: n = 4`) are flagged directly on the visuals.
- Correlation is not causation — `day` and `time` overlap heavily (every Saturday/Sunday meal is `Dinner`, while `61 / 62` Thursday meals are `Lunch`).
