---
marp: true
size: 4:3
paginate: true
---

# FX Tracker

Bebba Elmane
ASE 420 Final Presentation

https://belmane.github.io/fx-tracker/

---

## The problem

Exchange rates change every day, so the same amount of money can be worth more or less depending on the day you convert it.

Real USD to MAD rates from FX Tracker:

- Oct 31: $500 was 4,912.80 MAD
- Nov 30: $500 was 5,018.15 MAD

Same $500, but 105 MAD more just by waiting one month. Most people don't track this, they just guess.

---

## Who it is for

- Travelers who want to know what their money is worth before and during a trip
- International students who get support from their family overseas
- Anyone who sends money or changes it from one currency to another

---

## What FX Tracker does

- Shows the live exchange rate for 165 currencies
- Converts any amount, and swaps the currencies with one button
- Shows a trend chart for the last week, month, or 3 months
- Saves the currency pairs you care about in a watchlist
- Tells you when a rate reaches your target

The rates come from the Frankfurter API. It's free and uses data from central banks.

---

## Demo: Convert

![h:400](images/final_convert.png)

Pick From and To, type the amount, and you get the rate, the converted amount, and the date of the rate.

---

## Demo: Trend

![h:380](images/final_trend.png)

This shows if the rate is going up or down. Here USD to MAD went up from about 9.83 to 10.04 this month.

---

## Demo: Watchlist and Alerts

![h:400](images/final_watchlist.png)

USD to MAD has a target of 10. The rate is now 10.04, so FX Tracker shows a green message that the target was reached.

---

## Project results

| | Sprint 1 | Sprint 2 | Total |
|---|---:|---:|---:|
| Features | 3 / 3 | 5 / 5 | 8 / 8 |
| Requirements | 2 / 2 | 3 / 3 | 5 / 5 |

- 715 lines of app code and 826 lines of test code
- 89 tests, all passing
- 100% of the features and requirements are done in both sprints

---

<style scoped>
section { font-size: 22px; }
</style>

## How I built it

FX Tracker has 3 parts. Each part has one job.

| Part | Files | What it does |
|---|---|---|
| Screen | `app.py` | Shows the 2 tabs, Convert and Watchlist |
| Rules | `RateService`, `WatchlistService` | Checks the input, converts, handles targets and alerts |
| Data | `FrankfurterClient`, `CachingRateProvider`, `JsonWatchlistStore` | Gets rates from the internet, keeps rates for 5 minutes, saves the watchlist |

The rules part only talks to abstract classes, not the real API. That makes it easy to test and easy to change later.

---

## Pattern 1: Adapter

**What it is:** a class that sits between two things that "speak" differently and translates for them, like a travel plug adapter.

**Where it is in FX Tracker:** `FrankfurterClient`. The API sends web links, JSON text, and error codes like 422. The client turns that into my own `ExchangeRate` objects and my own error messages.

**Why it helps:** the rest of FX Tracker never deals with JSON or web codes. If I change to another API later, only this one class changes.

---

## Pattern 2: Strategy

**What it is:** a few small classes that do the same job in different ways, so the program can pick the one it needs.

**Where it is in FX Tracker:** the alert rules.
- `AtOrAboveRule`: "tell me when the rate goes up to 10"
- `AtOrBelowRule`: "tell me when the rate goes down to 9.5"

Both have the same method, `is_met()`. The watchlist picks one and calls it.

**Why it helps:** to add a new kind of alert, I just add a new class. The watchlist code doesn't change (Open/Closed Principle).

---

## Pattern 3: Proxy

**What it is:** a class that stands in front of the real one and handles some requests by itself.

**Where it is in FX Tracker:** `CachingRateProvider` sits in front of `FrankfurterClient` and remembers each rate for 5 minutes.

**Why it helps:** the watchlist asks for the same rates many times. Now only the first request goes to the internet, so the app is faster. It has the same methods as the real client, so nothing else in FX Tracker had to change.

---

## Other design ideas I used

- Abstraction: `RateProvider`, `WatchlistStore`, and `AlertRule` are contracts that say what each part must do
- Dependency Injection: the data source, the save file, and even today's date are passed in, so they can be swapped in tests
- Encapsulation: the data classes are frozen, so a rate can't be changed by mistake
- Single Responsibility: the screen, the rules, and the data are in separate files
- No magic numbers: all settings are in `config.py`

---

## How I cleaned up the code

- Moved the shared test objects into one file, `tests/fakes.py`, instead of copying them in every test file
- Two methods built rates the same way, so I made one helper they both use (`_to_exchange_rate`)
- Two methods checked currency codes the same way, so I made `_clean_pair`
- The `main()` function was doing too much, so I split it into `show_converter` and `show_watchlist`

---

<style scoped>
section { font-size: 22px; }
</style>

## Testing

| Type | How many | What it checks |
|---|---:|---|
| Unit | 63 | Each class by itself |
| Integration | 8 | The real classes working together |
| Regression | 9 | Tricky cases that must keep working |
| Acceptance | 9 | A robot uses FX Tracker like a real user |

![w:420](images/final_tests.png)

Most tests use test doubles (stand-in objects for testing) instead of the real internet, so they are fast and give the same result every time.

---

## What I learned

What went well:
- Dependency Injection made testing much easier
- The design patterns from class made FX Tracker better (the cache made the watchlist faster)

What was hard:
- Small Git mistakes, like editing the same file on GitHub and on my laptop

Next time:
- Run the tests before every commit

---

## Where to find everything

- Website: https://belmane.github.io/fx-tracker/
- GitHub: https://github.com/BElmane/fx-tracker
- User Manual and Architecture document are in the `docs` folder
- The README explains how to install, run, and test FX Tracker

---

# Thank you!

Any questions?