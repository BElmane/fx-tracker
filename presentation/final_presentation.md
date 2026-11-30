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

## How it's built

FX Tracker has 3 parts, and each part has one job:

- **Screen:** shows the 2 tabs, Convert and Watchlist
- **Rules:** checks the input, converts money, handles targets and alerts
- **Data:** gets rates from the internet and saves the watchlist

Because each part is separate, I can change or test one part without breaking the others.

---

<style scoped>
section { font-size: 24px; }
</style>

## Design patterns I used

**Adapter** (`FrankfurterClient`)
Translates the API's web data into objects my app understands, like a travel plug adapter.

**Strategy** (`AtOrAboveRule`, `AtOrBelowRule`)
Two ways to check a target, "goes up to" or "goes down to." A new kind of alert is just a new class.

**Proxy** (`CachingRateProvider`)
Remembers each rate for 5 minutes, so the app doesn't ask the internet again and again. This made the watchlist faster.

---

## Testing

89 tests in 4 types:

- **Unit (63):** each part by itself
- **Integration (8):** the parts working together
- **Regression (9):** tricky cases that must keep working
- **Acceptance (9):** a robot uses FX Tracker like a real user

![w:420](images/final_tests.png)

---

## What I learned

- Splitting the app into small parts made it much easier to test and change
- The design patterns from class made FX Tracker better, like the cache making the watchlist faster
- Next time, I'll run the tests before every commit

---

# Thank you!
