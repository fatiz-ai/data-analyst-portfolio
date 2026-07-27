# Matplotlib Cheat Sheet

```python
# --- Line plots ---
plt.plot(x, y, marker=".", markersize=15, color="#b36122")   # draws a line/point plot; marker sets the point shape
plt.plot(x, y, linestyle="dashed")                            # linestyle: solid | dashed | dotted | dashdot | None
plt.plot(x, y, linewidth=3)                                    # controls line thickness

# --- Titles, labels, ticks ---
plt.title("Title", fontsize=16, fontweight="bold")            # sets the chart title and its styling
plt.xlabel("X label")                                          # labels the x-axis
plt.ylabel("Y label")                                          # labels the y-axis
plt.tick_params(axis="x", colors="cyan")                       # restyles tick marks/labels on the given axis

# --- Grid ---
plt.grid(axis="y", linestyle="dashed")                         # adds reference lines to make values easier to read

# --- Bar charts ---
plt.bar(categories, values, color="skyblue")                   # vertical bar chart, one bar per category
plt.barh(categories, values, color="skyblue")                  # horizontal version, good for long category names

# --- Pie chart ---
plt.pie(values, labels=categories, autopct="%1.1f%%",           # circular chart showing share of a total
        explode=[0,0,0,0.1], shadow=True, startangle=90)        # explode "pulls out" a slice for emphasis

# --- Scatter ---
plt.scatter(x, y, alpha=0.5, s=150, label="Group A")            # plots individual points; good for spotting correlation
                                                                 # alpha=transparency, s=marker size
plt.legend()                                                    # shows the label box for each series

# --- Histogram ---
plt.hist(data, bins=20, color="lightgreen", edgecolor="black")  # shows distribution of values across bins
                                                                 # bins: too few hides structure, too many adds noise

# --- Figure & subplots ---
fig, axes = plt.subplots(2, 2, figsize=(8, 6))                  # creates a grid of subplots (rows, cols)
axes[0, 0].plot(x, y)                                           # axes[row, col] targets one panel in the grid
axes[0, 0].set_title("Panel title")                             # sets a title for just that one panel
plt.tight_layout()                                              # auto-adjusts spacing so labels/titles don't overlap

# --- Saving for delivery ---
plt.savefig("chart.png", dpi=300, bbox_inches="tight")          # exports to file; dpi=resolution, bbox_inches trims
                                                                 # whitespace. Call BEFORE plt.show()

# --- Annotating a point ---
plt.annotate("Peak", xy=(x_val, y_val), xytext=(x_val+1, y_val+1),
             arrowprops=dict(arrowstyle="->"))                  # draws an arrow + label pointing at a specific value

# --- Date axes ---
import matplotlib.dates as mdates
ax.xaxis.set_major_formatter(mdates.DateFormatter("%b %Y"))     # formats date ticks (e.g. "Jan 2026")
fig.autofmt_xdate()                                             # rotates date labels so they don't overlap
```
