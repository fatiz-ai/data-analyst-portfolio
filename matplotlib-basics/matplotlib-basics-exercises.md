# Matplotlib Basics — Recall Quiz & Exercises

## Recall Quiz

1. Your notes cover both `plt.bar()` and `plt.pie()` for categorical data — when would you choose one over the other if you were handing the chart to a client?
2. In `figures, axes = plt.subplots(2,2)`, what does `axes[0,0]` refer to, and what would you change to get a 3-row, 2-column layout instead?
3. In your histogram example, what does the `bins` parameter actually control, and how could choosing too few or too many mislead someone reading the chart?

---

## Beginner Exercises

1. Plot monthly average temperature (12 data points) as a line chart with a custom marker, color, and dashed linestyle.
2. Create a bar chart comparing 5 products' sales figures, each bar a different color.
3. Create a pie chart of 4 companies' market share, with the largest slice exploded and percentages shown.

## Beginner Solutions

**1. Monthly temperature line chart**
```python
import matplotlib.pyplot as plt
import numpy as np

months = np.arange(1, 13)
temps = [5, 6, 9, 13, 17, 21, 24, 23, 19, 14, 9, 6]

plt.plot(months, temps, marker="o", color="#d62728", linestyle="dashed", linewidth=2)
plt.title("Average Monthly Temperature")
plt.xlabel("Month")
plt.ylabel("Temp (°C)")
plt.xticks(months)
plt.show()
```

**2. Product sales bar chart**
```python
products = ["A", "B", "C", "D", "E"]
sales = [120, 95, 150, 80, 110]
colors = ["#4C72B0", "#DD8452", "#55A868", "#C44E52", "#8172B2"]

plt.bar(products, sales, color=colors)
plt.title("Sales by Product")
plt.xlabel("Product")
plt.ylabel("Units Sold")
plt.show()
```

**3. Market share pie chart**
```python
companies = ["Company A", "Company B", "Company C", "Company D"]
share = [40, 25, 20, 15]

plt.pie(share, labels=companies, autopct="%1.1f%%",
        explode=[0.1, 0, 0, 0], shadow=True, startangle=90)
plt.title("Market Share")
plt.show()
```

---

## Intermediate Exercises

1. Recreate a two-class scatter comparison (like your Class A / Class B example), but add a legend, axis labels, and save the result as `scores.png`.
2. Build a 2×2 subplot grid showing quarterly sales for 4 regions, each subplot with its own title.
3. Given a pandas Series of value counts (like your Pokémon type example), create a sorted horizontal bar chart with proper labels and `tight_layout()`.

## Intermediate Solutions

**1. Two-class scatter with legend, saved to file**
```python
x1 = np.array([0,1,2,3,4,5,6,7,8])
y1 = np.array([55,60,63,68,70,74,78,82,85])
x2 = np.array([0,1,2,3,4,5,6,7,8])
y2 = np.array([50,58,65,70,75,80,85,90,95])

plt.scatter(x1, y1, color="skyblue", alpha=0.6, s=100, label="Class A")
plt.scatter(x2, y2, color="salmon", alpha=0.6, s=100, label="Class B")
plt.title("Test Scores by Study Hours")
plt.xlabel("Hours Studied")
plt.ylabel("Score")
plt.legend()
plt.savefig("scores.png", dpi=150, bbox_inches="tight")
plt.show()
```

**2. 2×2 subplot grid for 4 regions**
```python
x = np.arange(1, 5)
fig, axes = plt.subplots(2, 2, figsize=(8, 6))

regions = ["North", "South", "East", "West"]
data = [[10,12,15,14], [8,9,11,13], [20,18,22,25], [5,6,7,9]]

for ax, region, vals in zip(axes.flat, regions, data):
    ax.plot(x, vals, marker="o")
    ax.set_title(region)

plt.tight_layout()
plt.show()
```

**3. Sorted horizontal bar chart from pandas value_counts**
```python
import pandas as pd

# assume df is already loaded
type_count = df["Type1"].value_counts(ascending=True)

plt.barh(type_count.index, type_count.values, color="teal")
plt.xlabel("Count")
plt.ylabel("Type")
plt.title("Count by Category")
plt.tight_layout()
plt.show()
```

---

## Advanced Exercises

1. A client sends a CSV with a messy date column and a sales column containing some negative/missing values — clean it, then plot a properly-formatted date-axis line chart and export as a high-res PNG.
2. Build a single "report" figure with 4 subplots (line, bar, pie, histogram) sharing a consistent color palette, suitable for pasting into a client deck.
3. Plot a histogram of exam scores with an overlaid normal-distribution curve and an annotated line marking the mean.

## Advanced Solutions

**1. Clean messy date/sales data, plot with proper date axis, export**
```python
import pandas as pd
import matplotlib.dates as mdates

df = pd.read_csv("client_sales.csv", parse_dates=["date"])
df = df.dropna(subset=["sales"])
df = df[df["sales"] >= 0]
df = df.sort_values("date")

fig, ax = plt.subplots(figsize=(10, 5))
ax.plot(df["date"], df["sales"], color="#1f77b4", linewidth=2)
ax.xaxis.set_major_formatter(mdates.DateFormatter("%b %Y"))
ax.set_title("Monthly Sales")
ax.set_xlabel("Date")
ax.set_ylabel("Sales ($)")
fig.autofmt_xdate()
plt.savefig("client_sales_report.png", dpi=300, bbox_inches="tight")
plt.show()
```

**2. Four-panel "report" figure with consistent palette**
```python
palette = ["#4C72B0", "#DD8452", "#55A868", "#C44E52"]
fig, axes = plt.subplots(2, 2, figsize=(10, 8))

axes[0,0].plot([1,2,3,4], [10,15,13,18], color=palette[0])
axes[0,0].set_title("Trend")

axes[0,1].bar(["A","B","C"], [5,8,3], color=palette[1])
axes[0,1].set_title("Comparison")

axes[1,0].pie([40,30,30], labels=["X","Y","Z"], colors=palette[:3], autopct="%1.0f%%")
axes[1,0].set_title("Share")

axes[1,1].hist([70,75,80,85,90,88,76,92], bins=8, color=palette[3])
axes[1,1].set_title("Distribution")

fig.suptitle("Quarterly Report", fontsize=16)
plt.tight_layout()
plt.savefig("quarterly_report.png", dpi=200, bbox_inches="tight")
plt.show()
```

**3. Histogram with overlaid normal curve and mean annotation**
```python
from scipy.stats import norm

scores = np.random.normal(loc=80, scale=10, size=200)
scores = np.clip(scores, 0, 100)

fig, ax = plt.subplots()
counts, bins, _ = ax.hist(scores, bins=20, density=True, color="lightgreen", edgecolor="black", alpha=0.7)

x_range = np.linspace(bins[0], bins[-1], 200)
ax.plot(x_range, norm.pdf(x_range, scores.mean(), scores.std()), color="darkgreen", linewidth=2)

mean_score = scores.mean()
ax.axvline(mean_score, color="red", linestyle="dashed", linewidth=1.5)
ax.annotate(f"Mean: {mean_score:.1f}", xy=(mean_score, ax.get_ylim()[1]*0.9),
            xytext=(mean_score + 5, ax.get_ylim()[1]*0.9), color="red")

ax.set_title("Exam Score Distribution")
ax.set_xlabel("Score")
ax.set_ylabel("Density")
plt.show()
```
