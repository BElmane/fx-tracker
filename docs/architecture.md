---
marp: true
size: 4:3
paginate: true
---

# FX Tracker
## Architecture and Design Document

Bebba Elmane · ASE 420 · Fall 2026
https://github.com/BElmane/fx-tracker

---

## Overview

FX Tracker is a Python app with 3 layers. Each layer only talks to the one below it.

| Layer | Files | Job |
|---|---|---|
| Screen | `app.py` | Shows things to the user (Streamlit) |
| Rules | `rate_service.py`, `watchlist_service.py`, `alert_rules.py` | Check input, convert, manage the watchlist, check alerts |
| Data | `frankfurter_client.py`, `caching_rate_provider.py`, `watchlist_store.py` | Get rates from the API, cache them, save the watchlist |

---

## UML Class Diagram

![w:720](images/class_diagram.png)

---

## Main Classes (1/2)

| Class | Responsibility |
|---|---|
| `RateProvider` | Abstract contract: `get_currencies()`, `get_rate()`, `get_history()` |
| `FrankfurterClient` | Calls the Frankfurter v2 API and turns JSON and HTTP errors into our own objects and errors |
| `CachingRateProvider` | Sits in front of a provider and reuses rates for 5 minutes |
| `RateService` | Cleans and checks codes, blocks same-currency pairs, converts amounts, gets history |
| `Currency`, `ExchangeRate`, `WatchItem`, `Alert` | Frozen data classes |

---

## Main Classes (2/2)

| Class | Responsibility |
|---|---|
| `WatchlistStore` | Abstract contract: `load()` and `save()` |
| `JsonWatchlistStore` | Saves the watchlist in `watchlist.json` |
| `WatchlistService` | Adds and removes pairs, sets targets, checks alerts |
| `AlertRule` | Abstract strategy: `is_met(current, target)` |
| `AtOrAboveRule`, `AtOrBelowRule` | The 2 alert strategies |
| `FxTrackerError` and children | Our own error types |

---

## Design Pattern 1: Adapter

**Problem:** the Frankfurter API speaks URLs, JSON, and HTTP codes. My app wants `ExchangeRate` objects and my own errors.

| Lecture name | My code |
|---|---|
| Target | `RateProvider` |
| Adaptee | Frankfurter v2 web API |
| Adapter | `FrankfurterClient` |

**Result:** the rest of the app never sees JSON or HTTP codes.

---

## Design Pattern 2: Strategy

**Problem:** a target can mean "tell me when it goes up to X" or "when it goes down to X".

| Lecture name | My code |
|---|---|
| Strategy | `AlertRule` |
| Concrete strategies | `AtOrAboveRule`, `AtOrBelowRule` |
| Context | `WatchlistService.check_alerts()` |

**Result:** a new rule is a new class added to `ALERT_RULES`. Nothing else changes (Open/Closed Principle).

---

## Design Pattern 3: Proxy

**Problem:** the Watchlist tab asked the API for the same rate many times on every click.

| Lecture name | My code |
|---|---|
| Subject | `RateProvider` |
| Real subject | `FrankfurterClient` |
| Proxy | `CachingRateProvider` |

**Result:** the same rate is reused for 5 minutes. The service doesn't know the proxy is there. An integration test proves 2 calls become 1 web request.

---

## Design Principles

| Principle | Where it is used |
|---|---|
| Abstraction | `RateProvider`, `WatchlistStore`, `AlertRule` |
| Inheritance / Polymorphism | Real classes, the proxy, and the test fakes all follow the same contracts |
| Encapsulation | Frozen data classes, private `_fields` |
| Dependency Injection | Provider, store, session, clock, and today's date are all passed in |
| Dependency Inversion | Services depend on abstract contracts, not on the API or the file |
| Single Responsibility | Screen, rules, and data in separate files and functions |
| Open/Closed | New alert rule or data source without changing the services |
| No magic numbers | Constants in `config.py` and named constants in each file |

---

## How an Alert Works

1. The user adds **USD/MAD**, target **10.0**, "Goes up to".
2. `WatchlistService.add()` checks the codes through `RateService` and saves the pair with `JsonWatchlistStore`.
3. On the Watchlist tab, `check_alerts()` loads every pair with a target.
4. For each one, it gets the rate (the proxy reuses it if it's fresh).
5. It picks the strategy, `ALERT_RULES["above"]`, and calls `is_met(10.02, 10.0)`.
6. `True` → an `Alert` is returned, and `app.py` shows a green message.

---

## How Errors Work

| Problem | Error raised | What the user sees |
|---|---|---|
| Bad code, same currency, HTTP 400/404/422 | `InvalidCurrencyError` | Yellow warning |
| Amount 0 or less | `InvalidAmountError` | Yellow warning |
| History days 0 or less | `InvalidPeriodError` | Yellow warning |
| Bad target or direction | `InvalidTargetError` | Yellow warning |
| Pair already added, or not found | `WatchlistError` | Yellow warning |
| Broken `watchlist.json` | `WatchlistStorageError` | Red message |
| No internet, timeout, server error, bad JSON | `RateServiceUnavailableError` | Red message |

All errors inherit from `FxTrackerError`. The app never crashes.

---

## Refactorings

| Refactoring | Why | Evidence |
|---|---|---|
| Shared test fakes in `tests/fakes.py` | Removed duplicated test code | Sprint 1, PR #1 |
| Extract `_to_exchange_rate` in the client | `get_rate` and `get_history` built rates the same way | PR #5 |
| Extract `_clean_pair` in `RateService` | `get_rate` and `get_history` checked codes the same way | PR #5 |
| Moved `FakeRateProvider` into `tests/fakes.py` | Needed by 2 test files | PR #6 |
| Split `main()` into `show_converter` and `show_watchlist` | `main` was doing too much | PR #6 |

---

## Testing Strategy

| Type | Count | What it checks |
|---|---:|---|
| Unit | 63 | One class at a time, with fakes |
| Integration | 8 | Real classes together, only the internet is fake |
| Regression | 9 | Tricky cases that must keep working |
| Acceptance | 9 | The real app used like a user (Streamlit AppTest) |
| **Total** | **89** | |

Fakes are injected (provider, store, session, clock, today's date), so most tests are fast and offline.

---

## Key Decisions

- **Frankfurter v2 over v1:** more currencies, a simple single-pair endpoint, and clear error codes.
- **Streamlit for the UI:** all Python, quick to build, and looks clean on a projector.
- **JSON file for the watchlist:** simple, no database needed, and hidden behind `WatchlistStore` so it can be swapped later.
- **Altair for the chart:** the axis zooms in on the real rates, so small changes are easy to see.
- **Python 3.12:** some packages don't support 3.14 yet.