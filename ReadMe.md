# Example Mission Project: Replicating "Econometric Modelling and Forecasting of Intraday Electricity Prices"

This folder is a **template** showing how a mission submission should be organised and
how much depth is expected. It is a worked (but intentionally simplified) replication
of:

> Narajewski, M. and Ziel, F. (2020). *Econometric modelling and forecasting of intraday
> electricity prices.* Journal of Commodity Markets, 19, 100107.
> (see `paper/Econometric Modelling and Forecasting of intraday electricity prices.pdf`)

Use this project's structure, not necessarily its topic, as the template for your own mission.

## 1. Group registration

Maximum group size is **2 students**. Every group member must fill in their name,
immatriculation number and study program in the "Group" section at the top of
`main_notebook.ipynb`. Submissions with missing group information will not be graded.

## 2. Project structure

```
example_project/
├── ReadMe.md              <- you are here
├── main_notebook.ipynb     <- the ONE notebook you open to run/read the project
├── requirements.txt        <- Python dependencies
├── .env.example            <- template for your API key, copy to ".env"
├── modules/                <- your own .py files with functions used in the notebook
│   ├── data_loader.py       (fetches + caches the market data)
│   ├── transformations.py   (variance-stabilizing transform from the paper)
│   ├── models.py            (benchmark + Lasso/ARX forecasting models)
│   └── evaluation.py        (MAE/RMSE/Diebold-Mariano evaluation)
├── data/
│   ├── raw/                 <- cached API downloads (not committed, see .gitignore)
│   └── processed/           <- intermediate datasets you save (not committed)
└── paper/                   <- the paper you are replicating
```

**Rule of thumb:** if a function is more than ~15-20 lines, or you call it more than
once, move it into one of the files under `modules/` and `import` it in the notebook.
The notebook itself should mainly contain: calls to your functions, plots, tables, and
your markdown commentary. Keep it readable - a grader should be able to follow your
reasoning without scrolling through a wall of code.

## 3. Setup

1. Create and activate a virtual environment (see the main repository `ReadMe.md` for
   the exact commands), then install the dependencies:

   ```
   pip install -r requirements.txt
   ```

2. Copy `.env.example` to `.env` and fill in your API key (see below).
3. Open `main_notebook.ipynb` and run the cells top to bottom.

## 4. API access

This project uses the **ENTSO-E Transparency Platform** (the official European
electricity market data source) via the `entsoe-py` package.

- The original paper uses proprietary EPEX order-book data (the ID3 continuous-trading
  index) that is **not** publicly available. This template therefore replicates the
  paper's methodology (variance-stabilizing transform, AR + day-of-week regression
  structure, Lasso/Elastic Net estimation, rolling-window forecasting, MAE/RMSE/
  Diebold-Mariano evaluation) on the **publicly available day-ahead auction price**
  instead of the ID3 price. This substitution, and why it still lets you replicate the
  paper's methods, is explained again in `main_notebook.ipynb`.
- Request a free API key by registering an account at
  <https://transparency.entsoe.eu/>, then email `transparency@entsoe.eu` with the
  subject "Restful API access" from your registered email address, asking for API
  access to be enabled. The key appears under your account settings afterwards
  (this can take a day or two - start early!).
- Put the key in `.env` as `ENTSOE_API_KEY=...`. **Never commit your `.env` file or
  paste your key into the notebook or into Git** - `.env` is already excluded via
  `.gitignore`.
- No other API keys are required for this template. If your own mission uses a
  different data source, document every required key/account here in the same way.

## 5. What your own mission submission should contain

Following this template, your submission should:

1. State your group members (Section 1 above).
2. Explain, in your own words (markdown cells), which paper you replicate, what its
   core result is, and which data source you use instead of/in addition to the
   original one if the original is not publicly available.
3. Implement the paper's core method with your own code (functions in `modules/`,
   calls + results in the notebook).
4. Reproduce the paper's key descriptive statistics/figures and forecasting results
   on your data, and **interpret** them in markdown cells - do not just show numbers
   and plots without commentary.
5. **Extend the paper** with something that goes beyond pure replication, e.g. a new
   regressor, a different market/country, a different estimation method, or a
   robustness check - and again interpret what you find in markdown.
6. End with a short markdown conclusion summarizing what worked, what did not, and
   why.

Grading focuses on whether the econometric reasoning is sound and well explained, not
on raw code volume.
