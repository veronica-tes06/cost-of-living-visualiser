# Cost of Living Visualiser

Data Visualisation 4 group project for the BSc (Hons) Software Design with AI for Cloud Computing at the Technological University of the Shannon (TUS).

## About

A country can have a high salary and still be hard to live in once rent, food, bills and transport are paid for. This project compares income with essential monthly living costs in 37 European countries. It is meant for people who are thinking of moving abroad for work or study and want to know how far a salary would go there.

**Audience:** immigrants, students and workers thinking of moving to another European country.

**Questions:**

1. How does the cost of living compare between European countries?
2. Does a higher minimum wage cover higher living costs?
3. Which costs (rent, food, bills, transport, leisure) explain the differences between countries?

**Main message:** how affordable a country is depends less on its salary level than on how much of that salary rent takes. Salaries and rent tend to rise together, and where rent is high for local pay (Portugal, Malta, Ireland, Albania, Montenegro), an average earner keeps relatively little and a minimum-wage worker may not cover the essentials.

## Data

| Source | What we use | File |
|---|---|---|
| [Numbeo](https://www.numbeo.com/cost-of-living/) (October 2026) | Prices for rent, groceries, eating out, transport, utilities and leisure, and the average monthly net salary, for 37 countries | `data/europe_allyouneed.csv` |
| [Eurostat, earn_mw_cur](https://ec.europa.eu/eurostat/databrowser/view/earn_mw_cur/default/table?lang=en) | Gross monthly minimum wage (24 of the 37 countries have one) | combined into the same CSV |

The CSV has one row per item and country (1,998 rows). Prices are stored as text (for example `€1,574.71`) and are cleaned to numbers in `costs.py`. The raw file is never edited by hand.

## Cost model

All charts use the same estimated monthly cost for one adult:

> **Monthly cost** = rent for a 1-bed apartment outside the city centre + household bills (utilities, internet, mobile) + a monthly public transport pass + food (a grocery basket, 4 inexpensive meals and 4 cappuccinos) + leisure (gym membership and 2 cinema tickets)
>
> **Money left** = income − monthly cost

Groceries and leisure are unit prices multiplied by estimated monthly quantities. The basket is defined once in `costs.py` (`DEFAULT_BASKET`), so the figures and the app always agree. The minimum wage is gross, so the real amount left after tax would be lower.

## Repository structure

```
cost-of-living-visualiser/
├── data/
│   └── europe_allyouneed.csv           raw combined dataset (Numbeo + Eurostat)
├── notebooks/
│   └── cost_of_living_exploration.ipynb  data exploration and chart comparisons
├── costs.py                            data cleaning and the cost model (shared by everything)
├── graphics.py                         for saving static figures
├── mini_app.py                         interactive app: charts, pages and navigation
├── app_data.py                         app data loading, sidebar, scenario calculations, shareable URL
├── app_base.py                         app theme, responsive CSS, Plotly template and UI helpers
├── .streamlit/config.toml              app colours and settings
├── required submissions/               the project's submission documents (for lecturer)
└── requirements.txt
```

`costs.py` is the single source for cleaning and calculations. The notebook, `graphics.py` and the app all import it, so a change to the basket or the cleaning changes every chart in the same way.

## How to run it

Requires Python 3.11 or newer.

```bash
# 1. Create and activate an environment (conda or venv)
conda create -n colv python=3.11
conda activate colv

# 2. Install the packages
pip install -r requirements.txt
pip install matplotlib notebook   # needed for graphics.py and the notebook

# 3. Start the interactive app (opens in the browser)
python mini_app.py
#    or: streamlit run mini_app.py

# 4. Make the static figures (saved to graphics/, which is not tracked by git)
python graphics.py

# 5. Open the exploration notebook and run all cells
jupyter notebook notebooks/cost_of_living_exploration.ipynb
```

## The interactive app

The app is built with Streamlit and Plotly. Every page uses the same scenario, which is set in the sidebar:

| Sidebar control | What it does |
|---|---|
| **Income** | Minimum wage (gross), average net salary, or your own monthly salary |
| **Rent** | 1-bed apartment outside the city centre or in the city centre |
| **People sharing rent & bills** | 1 to 4. Rent and bills are divided by the number of people |
| **Lifestyle** | Basic (×0.75), Standard (×1) or Comfortable (×1.4), applied to food and leisure |
| **Regions** | Show only some regions: Western, Northern & Baltic, Southern, Central & Eastern, Western Balkans |
| **Highlight countries** | Mark chosen countries in every chart. **Focus mode** dims all the others |
| **Reset / Share** | Go back to the default scenario, or copy a link that opens the app with the current settings |

### Pages

| Page | What it shows |
|---|---|
| **Overview** | Choropleth map of Europe. A switch changes the measure: money left, cost as % of income, rent as % of income, or monthly cost. Includes the top 5 and bottom 5 countries. Click a country to open its profile |
| **Affordability** | Income next to monthly cost for each country (grouped bars), and money left after costs as diverging bars around €0 |
| **Salary explorer** | Animated bars showing which countries become affordable as the salary rises. A scatter plot with a choice of X (total cost, rent, food or bills) and Y (minimum wage or average net salary), coloured by region, with an optional trend line, Pearson and Spearman correlations, and a "salary = cost" line |
| **Living costs** | Stacked bars of the cost breakdown (€ or % of total), a heatmap of each part's share of the budget, rent as % of income with a 40% reference line, and a dumbbell chart of city-centre vs outside rent |
| **Distributions** | Histogram with a bins slider and a choice of variable, and box plots by region with every country shown as a point |
| **Country profile** | One country in detail: a donut of where the monthly budget goes, its prices compared with the European median, and similar countries |
| **Compare** | Two countries side by side: the salary needed in one to match a salary in the other, the monthly basket as grouped bars, and the item prices that differ most |
| **Data & method** | The full table for the current scenario (downloadable as CSV), the basket quantities and a guide to the charts |

Clicking a bar or point highlights that country across all charts.

## Static figures

`python graphics.py` saves PNG and SVG versions of the report figures into `graphics/`, together with `cost_of_living_table.csv` (the prepared data: one row per country with each cost part, the total, minimum wage, average net salary, money left and rent shares).

## Limitations

- Numbeo prices and salaries are crowd-sourced. The average net salary is pulled up by high earners, so it is not a typical person's pay.
- The minimum wage is gross, while the average salary is net.
- Rent and prices are national averages and hide differences between cities.
- The basket quantities are our own estimate for one adult.
- The charts show associations between salary and costs, not causes.

## Use of AI

Generative AI was used, as the module allows, to brainstorm, write and fix code (including most of the app code), and to suggest and critique charts. The group decided the questions, the cost model, the chart choices and the message, and checked the results against the data. Significant decisions are recorded in `required submissions/8 AI Decision Log.docx`.

## Team

- Veronica Tesarova
- Dua Khan
- Xavier Camarasa Alepuz
- Osmundas Ciapas
