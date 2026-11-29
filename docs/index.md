# FX Tracker

FX Tracker is a free Python app that shows live exchange rates and helps you know when it's a good time to convert or send money.

## The problem

Exchange rates change every day. If you send or receive money from another country, a bad day can cost you real money. It's hard to keep checking rates by hand.

## Who it's for

- Students whose families send money from another country
- Travelers who want to know what their money is worth abroad
- Anyone who converts money between currencies

## Features

- Live rates for 165 currencies, from the Frankfurter API
- Convert any amount, and swap the currencies in one click
- Trend chart for the last week, month, or 3 months
- A watchlist of the currency pairs you care about, saved on your computer
- Target rate alerts: "tell me when the rate goes up to" or "goes down to"
- Friendly messages for bad input or no internet. The app never crashes.

## Design

- 3 design patterns: **Adapter** (the API client), **Strategy** (the alert rules), and **Proxy** (the rate cache)
- Abstraction, encapsulation, and Dependency Injection, so most of the code can be tested without internet
- 89 tests: unit, integration, regression, and acceptance

## Documents

- [User Manual](user_manual.html)
- [Architecture and Design Document](architecture.html)

## Links

- [GitHub repository](https://github.com/BElmane/fx-tracker)
- [Canvas Individual Project page](https://nku.instructure.com/courses/91834/pages/individual-project-page-of-bebba-elmane)
- [Canvas Progress page](https://nku.instructure.com/courses/91834/pages/individual-project-progress-page-of-bebba-elmane-in-ase420)

Made by Bebba Elmane for ASE 420 (Software Design), Fall 2026.