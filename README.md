# Project 02: Data Visualization with Matplotlib & Seaborn

**InternCircle Task Guide | Data Science & AI | Project 02**

A clear, honest, colorblind-friendly visual analysis of Seaborn's restaurant `tips` dataset (`244` meals, `7` columns) covering histograms, box plots, zero-baseline bar charts, scatter plots, annotated correlation heatmaps, and a combined `150 dpi` 2×2 dashboard.

## Deliverables in This Folder

| File / Folder | Purpose |
| --- | --- |
| `tips_visualization.ipynb` | Executed Jupyter Notebook (`34` cells, `11` code cells, zero errors/warnings) with all charts inline and a one-sentence takeaway beneath each |
| `tips_dashboard.png` | Combined 2×2 overview dashboard saved at `150 dpi` |
| `tips_visualization.html` | Standalone HTML export (ready to open in any browser) |
| `TAKEAWAYS.md` | Written one-sentence takeaways for every chart plus honesty/palette notes |
| `figures/` | Individual `150 dpi` PNGs for all 7 charts (`01_...` to `07_...`) |
| `tips_raw.csv` | Small offline fallback snapshot of `sns.load_dataset('tips')` (`244 × 7`) |

## Charts & Matched Questions

| # | Question | Chart Type | Output File |
| --- | --- | --- | --- |
| Q1 | How are restaurant bills distributed? | Histogram + median/mean lines | `figures/01_bill_distribution.png` |
| Q2 | How do tips differ by day of the week? | Box plot + subtle strip points | `figures/02_tips_by_day_boxplot.png` |
| Q2 | How do meal volume and average bills vary by day? | Zero-baseline bar charts | `figures/03_meals_and_avg_bill_by_day.png` |
| Q3 | Does a bigger bill mean a bigger tip (Lunch vs. Dinner)? | Scatter plot + linear trend line | `figures/04_bill_vs_tip_scatter.png` |
| Q4 | Which numeric variables move together most strongly? | Annotated correlation heatmap (`Blues`) | `figures/05_correlation_heatmap.png` |
| Bonus | How does tip *rate* (`%`) correlate with bill size? | Diverging heatmap (`PuOr`) | `figures/06_extended_correlation_tip_pct.png` |
| Bonus | Does tip `%` shift by party size or smoker status? | Zero-baseline bar charts | `figures/07_tip_pct_by_size_and_smoker.png` |
| Summary | All 4 core visuals at a glance | 2×2 dashboard (`150 dpi`) | `tips_dashboard.png` |

## Requirements Checklist

- [x] Each chart type fits its question (no 3D or pie charts)
- [x] Bar charts and scatter plots included with zero baselines
- [x] Every chart has a finding-first title, labeled axes, and units (`USD`, `%`, `meals`, `people`, `r`)
- [x] Consistent colorblind-friendly palette (Navy/Amber/Steel/Sky/Slate, `Blues`, `PuOr` — no red/green)
- [x] Correlation heatmap annotated and explained (`total_bill` & `tip`, `r = 0.68`)
- [x] One-sentence takeaway sits directly under every chart + consolidated in [`TAKEAWAYS.md`](TAKEAWAYS.md)
- [x] Combined 2×2 dashboard saved at `150 dpi` (`tips_dashboard.png`) with `plt.tight_layout()`

## How to Run or Submit

### View Locally
- Open `tips_dashboard.png` for the 4-panel overview, or open `tips_visualization.html` in any browser.
- Run interactively:
  ```bash
  pip install jupyter pandas numpy matplotlib seaborn scikit-learn
  jupyter notebook tips_visualization.ipynb
  ```

### Submit to InternCircle ("My Tasks")
1. Upload the contents of this folder (`tips_visualization.ipynb`, `tips_dashboard.png`, `TAKEAWAYS.md`, `README.md`, `figures/`, `tips_raw.csv`, and optionally `tips_visualization.html`) to a public **GitHub** repo or **Google Drive** folder with view access enabled.
2. Paste the shareable link (plus the takeaways from [`TAKEAWAYS.md`](TAKEAWAYS.md)) into your InternCircle dashboard.
