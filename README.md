# Cost of Living Visualiser

## Installation

Requires Python 3.11 or newer.

```bash
git clone https://github.com/veronica-tes06/cost-of-living-visualiser.git
cd cost-of-living-visualiser

python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # macOS / Linux

pip install -r requirements.txt
```

## Running

Interactive app (opens in the browser):

```bash
python mini_app.py
```

or

```bash
streamlit run mini_app.py
```

Static figures (saved to `graphics/`):

```bash
python graphics.py
```

Exploration notebook:

```bash
jupyter notebook notebooks/cost_of_living_exploration.ipynb
```
