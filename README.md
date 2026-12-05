<div align="center">

# CISC7204 — Assignment 02: charts that survive a second look

**Ten notebooks on data visualisation — Matplotlib, Seaborn, Plotly, Folium — closing with a
final project where the choice of chart, not the choice of library, does the work.**

[![Python](https://img.shields.io/badge/python-3.11-3776ab?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Notebooks](https://img.shields.io/badge/notebooks-10-f37626?style=flat-square&logo=jupyter&logoColor=white)](notebooks/)

[Portfolio write-up](https://miowengkei.github.io/data-science-portfolio/assignment-02.html)

</div>

---

## What is here

A chart can be technically correct and practically useless: a pie chart with nine slices, a
bar chart with a truncated axis, a map with no scale. These notebooks are the opposite
discipline. Each one asks not only *can you draw it* but *should you*, and the final project
uses three libraries on one dataset to show why the answer depends on the question.

| # | Notebook | Topic |
|---|---|---|
| 01 | [`01-pandas-preprocessing`](notebooks/01-pandas-preprocessing.ipynb) | Selecting, filtering, grouping and reshaping before anything is drawn |
| 02 | [`02-matplotlib-line-plots`](notebooks/02-matplotlib-line-plots.ipynb) | Time on the x-axis, labels, legends, line styles |
| 03 | [`03-area-histogram-bar`](notebooks/03-area-histogram-bar.ipynb) | Stacked area for composition, histogram for distribution, bars for categories |
| 04 | [`04-pie-box-scatter-bubble`](notebooks/04-pie-box-scatter-bubble.ipynb) | When a pie is acceptable; reading a box plot; encoding a third variable with size |
| 05 | [`05-matplotlib-direct`](notebooks/05-matplotlib-direct.ipynb) | Figure and axes objects, subplots, gridspec |
| 06 | [`06-waffle-wordcloud-regression`](notebooks/06-waffle-wordcloud-regression.ipynb) | Unit charts, text as data, regression plots with confidence bands |
| 07 | [`07-geospatial-maps`](notebooks/07-geospatial-maps.ipynb) | Choropleths, GeoJSON joins, marker maps, colour ramps |
| 08 | [`08-plotly-basics`](notebooks/08-plotly-basics.ipynb) | Interactive figures and hover information |
| 09 | [`09-final-project-visualisation`](notebooks/09-final-project-visualisation.ipynb) | **Final project**: Matplotlib, Seaborn and Folium on one dataset |
| 10 | [`10-practice-wildfire-australia`](notebooks/10-practice-wildfire-australia.ipynb) | Area charts over time, regional comparison, mapping fire extent |

## Three rules I now apply without thinking

1. **Start the axis at zero when the mark is a length or an area.** Bars and bubbles carry
   meaning in their size; truncating them is a lie. Lines may be truncated, because they
   encode position, not magnitude.
2. **Every chart needs one sentence stating what the reader should notice.** If I cannot
   write that sentence, the chart is decoration.
3. **Colour is the last variable to add, not the first.** If a greyscale version still reads
   correctly, the encoding is sound.

## Layout

```
.
└── notebooks/                 # 10 executed notebooks + the two GeoJSON boundary files
```

Most lab datasets are pulled at run time from the course's public object storage, so the
repository stays small. The two GeoJSON boundary files (`world_countries.json`,
`us-states.json`) are included because the map labs read them from disk.

## Running

```bash
python -m venv .venv && source .venv/bin/activate
pip install pandas numpy matplotlib seaborn plotly folium jupyter
jupyter lab
```

Course: CISC7204 Data Science, University of Macau, 2026. Author: MIO WENG KEI (MC564464).

Notebook text is based on the course laboratory templates; the analyses, chart choices and
interpretations are my own. Datasets: IBM Skills Network visualisation practice datasets and
public GeoJSON boundary files.
