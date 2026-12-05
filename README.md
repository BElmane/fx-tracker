# FX Tracker

FX Tracker is a Python app that shows live exchange rates between currencies. You can convert money, see how the rate changed lately, keep a watchlist of pairs, and get an alert when a rate reaches your target.

**Website:** https://belmane.github.io/fx-tracker/

## Problem
Exchange rates change every day, and that changes how much money a person gets when they convert from one currency to another. It's hard to keep checking rates by hand and know when it's a good time to convert or send money.

## Users
- **People who send or receive money internationally**, like students whose families send money from another country to help with expenses.
- **Travelers** who want to know how much their money is worth before a trip, or what a price in another currency means in their own money.
- **Anyone who converts money between currencies** and wants to check the rate before making an exchange.

## Solution
A Python app where users pick supported currency pairs, see the current rate, convert an amount, see a trend chart, save the pairs they care about, and set a target rate so the app tells them when it's reached.

## Technology
- Python 3.12
- [Frankfurter v2 API](https://frankfurter.dev/) for exchange rates (free, no API key)
- `requests` to call the API
- Streamlit for the user interface
- Altair and pandas for the trend chart
- pytest for testing

## Features
**Convert tab**
- Pick "From" and "To" currencies from 165 supported currencies
- See the current rate and the rate date
- Convert an amount, and swap the two currencies with one click
- Trend chart for the last week, month, or 3 months

**Watchlist tab**
- Add the currency pairs you want to track. They are saved on your computer.
- Set a target rate: "goes up to" or "goes down to"
- See an alert when a target is reached
- Remove pairs you don't need anymore

The app shows a friendly message for bad input, no internet, or API errors. It never crashes.

## Setup
You need Python 3.12 and Git.

```zsh
git clone https://github.com/BElmane/fx-tracker.git
cd fx-tracker
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, use `.venv\Scripts\activate` instead of `source .venv/bin/activate`.

## Run the App
```zsh
streamlit run app.py
```
The app opens in your browser at `http://localhost:8501`. Press `Ctrl + C` in the terminal to stop it.

## Run the Tests
```zsh
pytest -v
```
There are 89 tests in 4 types, in the `tests` folder:
- `unit/` (63): one class at a time, using fake objects (no internet)
- `integration/` (8): real classes working together, only the internet is fake
- `regression/` (9): tricky cases that must keep working
- `acceptance/` (9): uses the real app like a user would (needs internet)

## Project Structure
```
fx-tracker/
├── app.py                       # Streamlit screen (Convert and Watchlist tabs)
├── fx_tracker/
│   ├── config.py                # settings and constants
│   ├── errors.py                # custom errors
│   ├── models.py                # Currency, ExchangeRate, WatchItem, Alert
│   ├── rate_provider.py         # abstract RateProvider (the contract)
│   ├── frankfurter_client.py    # talks to the Frankfurter API (Adapter)
│   ├── caching_rate_provider.py # reuses rates for 5 minutes (Proxy)
│   ├── rate_service.py          # rules for rates, converting, and history
│   ├── alert_rules.py           # "goes up to" and "goes down to" (Strategy)
│   ├── watchlist_store.py       # saves the watchlist in a JSON file
│   └── watchlist_service.py     # rules for the watchlist and alerts
├── tests/                       # unit, integration, regression, acceptance
├── docs/                        # User Manual, Architecture doc, website
└── presentation/                # Sprint 1 Review slides
```

## Design Patterns
- **Adapter:** `FrankfurterClient` turns the web API (URLs, JSON, HTTP codes) into the `RateProvider` interface my app uses.
- **Strategy:** `AtOrAboveRule` and `AtOrBelowRule` are 2 ways to check a target. The watchlist picks one and calls `is_met`.
- **Proxy:** `CachingRateProvider` sits in front of the real client and reuses a rate for 5 minutes, so the app calls the API less.

## Design Principles
- **Abstraction:** `RateProvider`, `WatchlistStore`, and `AlertRule` are abstract classes that say what each part must do.
- **Inheritance and Polymorphism:** the real classes, the proxy, and the test fakes all follow the same contracts, so they can be swapped.
- **Encapsulation:** data classes are frozen, so they can't be changed by mistake, and private fields start with `_`.
- **Dependency Injection:** the provider, the store, and even today's date are passed in, so most tests run without internet.
- **Single Responsibility:** the screen, the rules, and the data each live in their own files and functions.
- **Open/Closed:** a new alert rule or data source can be added without changing the services.
- **No magic numbers:** fixed values have names in `config.py`.

## Status
- **Sprint 1 (Weeks 5–9):** working prototype. Pick currencies, see the rate, convert, and handle errors. 35 tests.
- **Sprint 2 (Weeks 10–15):** MVP done. Rate history and trend chart, watchlist, target rates and alerts, 3 design patterns, and 89 tests.

## Project Links
- Website: https://belmane.github.io/fx-tracker/
- Code: [fx_tracker/](fx_tracker) and [app.py](app.py)
- Tests: [tests/](tests)
- User Manual: [docs/user_manual.md](docs/user_manual.md)
- Architecture and Design Document: [docs/architecture.md](docs/architecture.md)
- Sprint 1 Review slides: [presentation/sprint1_review.md](presentation/sprint1_review.md)
- Canvas Individual Project page: https://nku.instructure.com/courses/91834/pages/individual-project-page-of-bebba-elmane
- Canvas Individual Project Progress page: https://nku.instructure.com/courses/91834/pages/individual-project-progress-page-of-bebba-elmane-in-ase420
- User Manual (PDF): [docs/user_manual.pdf](docs/user_manual.pdf)
- Architecture Document (PDF): [docs/architecture.pdf](docs/architecture.pdf)
- UML class diagram: [docs/images/class_diagram.png](docs/images/class_diagram.png)
- Final presentation: [presentation/final_presentation.pdf](presentation/final_presentation.pdf)