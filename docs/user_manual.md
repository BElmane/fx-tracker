---
marp: true
size: 4:3
paginate: true
---

# FX Tracker
## User Manual

Bebba Elmane · ASE 420 · Fall 2026
https://github.com/BElmane/fx-tracker

---

## What FX Tracker Does

FX Tracker helps you know what your money is really worth in another currency.

- See the **live exchange rate** between two currencies
- **Convert** any amount
- See a **trend chart** of the last week, month, or 3 months
- Keep a **watchlist** of the pairs you care about
- Set a **target rate** and get an **alert** when it's reached

165 currencies, real data from the Frankfurter API, no account needed.

---

## What You Need

- A Mac, Windows, or Linux computer
- Python 3.12
- Git
- An internet connection (to get live rates)

---

## Install

```zsh
git clone https://github.com/BElmane/fx-tracker.git
cd fx-tracker
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, use `.venv\Scripts\activate` instead of `source .venv/bin/activate`.

---

## Start the App

```zsh
streamlit run app.py
```

The app opens in your browser at `http://localhost:8501`.

To stop it, click the terminal and press `Ctrl + C`.

The app has 2 tabs at the top: **Convert** and **Watchlist**.

---

## Convert Tab: Check a Rate

1. Pick a currency in **From** (for example, USD).
2. Pick a currency in **To** (for example, MAD).
3. Type an **Amount** (for example, 500).
4. The result card shows the rate, the converted amount, and the rate date.

Click the **swap button** between the two boxes to switch From and To.

---

## Convert Tab: See the Trend

Under the result card, the **Trend** chart shows how the rate changed.

- Pick **1 week**, **1 month**, or **3 months**
- Hover over the line to see the rate on each day
- The line under the chart shows the first and last rate of the period

Use it to see if the rate is going up or down lately.

---

## Watchlist Tab: Add a Pair

1. Pick **From** and **To**.
2. (Optional) Type a **Target rate**. Leave it at 0 for no target.
3. Pick **Goes up to** or **Goes down to**.
4. Click **Add to watchlist**.

Your pair shows in the table with its **current rate** and **target**.

Your watchlist is saved on your computer, so it's still there next time you open the app.

---

## Watchlist Tab: Alerts and Removing

**Alerts:** when a pair reaches its target, a green message shows at the top of the tab, like:

> Target reached: USD/MAD went up to 10.0000. It's now 10.0236.

- **Goes up to:** good if you're **receiving** money (you want a higher rate)
- **Goes down to:** good if you're **paying** in that currency

**Remove a pair:** pick it under **Remove a pair** and click **Remove**.

---

## Messages You Might See

| Message | What it means | What to do |
|---|---|---|
| Pick two different currencies. | From and To are the same | Change one of them |
| Enter an amount greater than 0. | The amount is 0 | Type a bigger number |
| ... is already in your watchlist. | You added the same pair twice | Nothing, it's already there |
| The target rate must be greater than 0. | Bad target | Type a positive number |
| Can't reach the rate service. | No internet, or the API is down | Check your internet and try again |
| Your saved watchlist could not be read. | The `watchlist.json` file is broken | Delete `watchlist.json` and add your pairs again |

---

## Run the Tests (for developers)

```zsh
pytest -v
```

89 tests in 4 types: unit, integration, regression, and acceptance.
The acceptance tests use the real API, so they need internet. All other tests run offline.

---

## Troubleshooting

- **SSL certificate error on Mac:** run the "Install Certificates" file in your Python folder (Applications → Python 3.12).
- **Port 8501 is already in use:** another copy of the app is running. Close it, or run `streamlit run app.py --server.port 8502`.
- **`ModuleNotFoundError`:** the venv is not on. Run `source .venv/bin/activate` again.
- **Rates look the same for a few minutes:** that's normal. The app reuses a rate for 5 minutes to be faster.