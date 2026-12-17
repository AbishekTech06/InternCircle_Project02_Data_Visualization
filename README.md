# InternCircle Project 02 — Data Visualization with Matplotlib & Seaborn

## Project Overview
This project explores and visualizes the classic **Seaborn Tips** dataset (`244` restaurant dining records across `7` variables) using Python, Pandas, Matplotlib, and Seaborn. Every chart is designed with a clean, color-blind-friendly visual system, finding-driven titles, readable units, and honest statistical reporting.

## Objective
Create professional, informative, and honest visualizations using Python, Pandas, Matplotlib, and Seaborn to answer four core exploratory research questions and synthesize the results in a combined 2x2 overview dashboard and an executed Jupyter Notebook report.

## 📊 Project Dashboard Preview

![Restaurant Tips Overview Dashboard](outputs/tips_overview.png)

This 2x2 overview dashboard (`outputs/tips_overview.png`) combines four complementary visualizations to provide an at-a-glance summary of restaurant billing and tipping behavior:
- **Bill Distribution Histogram** — shows the right-skewed distribution of total bills (`$17.80` median, `$19.79` mean).
- **Tips by Day Box Plot** — compares daily tip medians, interquartile spreads, and high-tip outliers across Thursday–Sunday.
- **Bill vs Tip Scatter Plot** — illustrates the positive linear relationship between total bill and tip amount across Lunch and Dinner.
- **Correlation Heatmap** — quantifies pairwise Pearson correlations across `total_bill`, `tip`, and party `size`.

### Individual Charts
- [Bill Distribution Histogram](outputs/charts/01_bill_distribution_histogram.png) (`outputs/charts/01_bill_distribution_histogram.png`)
- [Tips by Day Box Plot](outputs/charts/02_tips_by_day_boxplot.png) (`outputs/charts/02_tips_by_day_boxplot.png`)
- [Bill vs Tip Scatter Plot](outputs/charts/03_bill_vs_tip_scatterplot.png) (`outputs/charts/03_bill_vs_tip_scatterplot.png`)
- [Correlation Heatmap](outputs/charts/04_correlation_heatmap.png) (`outputs/charts/04_correlation_heatmap.png`)
- [Average Tip by Day Bar Chart](outputs/charts/05_average_tip_by_day.png) (`outputs/charts/05_average_tip_by_day.png`)

## Dataset Description
- **Source:** Built-in Seaborn `tips` dataset (`sns.load_dataset("tips")`), saved locally to `data/tips.csv`.
- **Shape:** `244` rows x `7` columns.
- **Missing Values:** `0` across all columns.
- **Duplicate Rows:** `1` exact duplicate row (indices `198` and `202`: `$13.00` total bill, `$2.00` tip, Female, Smoker, Thursday, Lunch, party size `2`), retained as plausible independent rounded transactions.

| Column | Type | Description |
| :--- | :--- | :--- |
| `total_bill` | `float64` | Total meal bill in USD (`$3.07` – `$50.81`, mean `$19.79`, median `$17.80`) |
| `tip` | `float64` | Tip amount in USD (`$1.00` – `$10.00`, mean `$3.00`, median `$2.90`) |
| `sex` | `category` | Sex of the bill payer (`Male`: 157, `Female`: 87) |
| `smoker` | `category` | Whether the party included smokers (`No`: 151, `Yes`: 93) |
| `day` | `category` | Day of the week (`Thur`: 62, `Fri`: 19, `Sat`: 87, `Sun`: 76) |
| `time` | `category` | Meal service (`Dinner`: 176, `Lunch`: 68) |
| `size` | `int64` | Party size (`1` to `6`, mean `2.57`, median `2`) |

## Tools & Libraries
- **Python** (`3.11.9`)
- **Pandas** (`3.1.2`) — data loading, inspection, grouping, and summary statistics
- **NumPy** (`2.4.6`) — linear trend calculation
- **Matplotlib** (`3.11.2`) — figure layout, reference lines, annotations, and 2x2 dashboard export
- **Seaborn** (`0.13.2`) — statistical plots (`histplot`, `boxplot`, `scatterplot`, `heatmap`, `barplot`)
- **Jupyter / nbconvert / ipykernel** — sequential notebook execution and HTML report export

## Research Questions
1. **Q1:** How are restaurant bills distributed?
2. **Q2:** Do average tips differ across days of the week?
3. **Q3:** Is there a relationship between total bill and tip amount?
4. **Q4:** Which numerical variables have the strongest correlation?

## Visualization Techniques
- **Consistent Theme:** Seaborn `whitegrid` theme with clean spines (`sns.despine()`), readable typography, and zero overlapping labels.
- **Color-Blind-Friendly Palette:** Blue-slate progression (`#7AA6C2` to `#1F5A8A`), deep sky blue vs. amber-orange (`#0072B2` vs. `#E69F00`) for categorical comparisons, and `Blues` sequential colormap for correlations — strictly avoiding red-green combinations.
- **Charts Created:**
  1. `outputs/charts/01_bill_distribution_histogram.png` — 20-bin histogram of `total_bill` with mean and median reference lines.
  2. `outputs/charts/02_tips_by_day_boxplot.png` — Box plot of `tip` by `day` (`Thur`, `Fri`, `Sat`, `Sun`) showing median, IQR, whiskers, and Tukey outliers.
  3. `outputs/charts/03_bill_vs_tip_scatterplot.png` — Scatter plot of `total_bill` vs. `tip` colored by `time` (`Lunch` vs. `Dinner`).
  4. `outputs/charts/04_correlation_heatmap.png` — Annotated Pearson correlation matrix of `total_bill`, `tip`, and `size`.
  5. `outputs/charts/05_average_tip_by_day.png` — Zero-baseline bar chart of mean `tip` by `day` with direct dollar labels.
  6. `outputs/tips_overview.png` — Combined `2x2` overview dashboard (`14 x 10` inches, `150` DPI) using `plt.tight_layout()`.

## Key Findings
- **Q1 (Bill Distribution):** Total bills are right-skewed (`skewness = 1.13`), ranging from `$3.07` to `$50.81`, with a median of `$17.80`, mean of `$19.79` (`std = $8.90`), and IQR of `$10.78` (`$13.35` to `$24.13`).
- **Q2 (Daily Tip Differences):** Average tips differ modestly across days, peaking on **Sunday** (`$3.26` mean, `$3.15` median, `n = 76`), followed by **Saturday** (`$2.99` mean, `$2.75` median, `n = 87`, widest spread `std = $1.63` with six high outliers up to `$10.00`), **Thursday** (`$2.77` mean, `$2.305` median, `n = 62`), and **Friday** (`$2.73` mean, `$3.00` median, `n = 19`).
- **Q3 (Bill vs. Tip Relationship):** Total bill and tip amount show a moderate-to-strong positive linear correlation (`r = 0.6757`, `R² = 0.4566`; `tip = 0.1050 * total_bill + 0.9203`), averaging `16.08%` of the bill (median `15.48%`). Dinner generates higher average bills (`$20.80`) and tips (`$3.10`) than Lunch (`$17.17` bill, `$2.73` tip), though Lunch has a tighter linear correlation (`r = 0.8054` vs. `0.6329`).
- **Q4 (Strongest Numerical Correlation):** `total_bill` and `tip` share the strongest numerical correlation (`r = 0.6757`), ahead of `total_bill` and `size` (`r = 0.5983`) and `tip` and `size` (`r = 0.4893`).

## Project Structure
```text
InternCircle_Project02_Data_Visualization/
│
├── data/
│   └── tips.csv
│
├── notebooks/
│   └── Tips_Data_Visualization.ipynb
│
├── outputs/
│   ├── charts/
│   │   ├── 01_bill_distribution_histogram.png
│   │   ├── 02_tips_by_day_boxplot.png
│   │   ├── 03_bill_vs_tip_scatterplot.png
│   │   ├── 04_correlation_heatmap.png
│   │   └── 05_average_tip_by_day.png
│   │
│   ├── tips_overview.png
│   └── Tips_Data_Visualization_Report.html
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Instructions to Run the Project
1. **Create and activate a virtual environment:**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```
3. **Execute the Jupyter notebook sequentially:**
   ```powershell
   jupyter nbconvert --to notebook --execute --inplace notebooks/Tips_Data_Visualization.ipynb
   ```
4. **Export the HTML report:**
   ```powershell
   jupyter nbconvert --to html --output-dir outputs --output Tips_Data_Visualization_Report notebooks/Tips_Data_Visualization.ipynb
   ```
