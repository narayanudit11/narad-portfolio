<p align="center">
  <img src="screenshots/icon.png" width="88" alt="नारद Portfolio icon" />
</p>

<h1 align="center">नारद Portfolio</h1>

<p align="center">
  <b>Your whole family's stocks and mutual funds, across every broker, in one place.</b><br />
  Live prices, tax planning, dividends and news, on your phone and your laptop.
</p>

<p align="center">
  <a href="https://naradportfolio.vercel.app"><b>Open the app →</b></a>
  &nbsp;·&nbsp; Free &nbsp;·&nbsp; No download needed &nbsp;·&nbsp; Works on phone, tablet and laptop
</p>

<p align="center">
  <img src="screenshots/desktop-holdings-night.png" alt="Holdings on a laptop, Night mode" />
</p>

---

## Why it exists

Most Indian families hold shares in more than one name and with more than one
broker: one parent on Zerodha, another on Dhan, a child on Groww, an old
account somewhere else. Every broker app shows only its own slice. नारद
Portfolio puts all of it together: what the family owns, what it is worth right
now, how it has done, and what tax it owes, person by person or all at once.

You can try it straight away with a made-up sample family, before adding
anything of your own.

## What it does

**One view of everything**
- Any number of people, each with any number of broker accounts. See one
  account, one person, a few of them, or everyone together.
- Live NSE and BSE prices; mutual funds at their latest NAV from AMFI.
- Portfolio value over time, your XIRR, and the day's biggest movers.
- Bring your holdings in from **Zerodha, Groww, Upstox, Dhan, Angel One**, or
  any spreadsheet that lists symbol, quantity and price.

**Each holding, in one window**
- Line and candlestick charts, from 45-minute to weekly.
- Buy, sell and edit; the sale lands in your realised profit and loss.
- Price alerts and percentage-move alerts, sent to you on Telegram.
- The latest news on the company, from नारद Stock News.

**Mutual funds and SIPs**
- Find any fund by name. Add a lumpsum, or a SIP where every instalment is
  priced at the NAV of its own day.

**Tax, worked out for you**
- An estimate of this year's capital gains tax, per person.
- **Wait and save:** how many days until a holding turns long term, and what
  waiting saves you.
- **Moves worth making:** sales that use your yearly tax-free allowance,
  ranked by what they save.
- Short-term and long-term gains tagged on every sale.

**Beyond the numbers**
- Your returns set against the Nifty 50 on the same money.
- A heatmap, sector and position breakdowns, and a warning when too much sits
  in one stock or one sector.
- Dividends: found for you from the exchange's records, by month, and the
  year ahead.
- Upcoming board meetings, dividends and corporate actions.

**Made to be lived with**
- Day and Night modes, a starry sky, and one tap to hide every amount.
- Install it like an app; it opens without a signal, with your holdings as you
  last saw them.
- Nothing to sign up for. Your portfolio stays on your device unless you turn on
  cloud sync to use it across devices.

## A closer look

<p align="center">
  <img src="screenshots/desktop-holdings-day.png" alt="Holdings on a laptop, Day mode" />
  <br /><sub>Holdings, Day mode</sub>
</p>

<p align="center">
  <img src="screenshots/desktop-breakdown-night.png" alt="Breakdown: against the Nifty 50, dividends ahead and a heatmap" />
  <br /><sub>Breakdown: against the Nifty 50, dividends ahead, and a heatmap of every holding</sub>
</p>

<p align="center">
  <img src="screenshots/desktop-tax-night.png" alt="Tax: the year's estimate, Wait and save, and moves worth making" />
  <br /><sub>Tax: the year's estimate, Wait and save, and moves worth making</sub>
</p>

<p align="center">
  <img src="screenshots/desktop-realised-night.png" alt="Realised profit and loss and dividends" />
  <br /><sub>Realised profit and loss, and dividends by month</sub>
</p>

<p align="center">
  <img src="screenshots/phone-holdings-night.png" width="30%" alt="Holdings on a phone" />
  &nbsp;
  <img src="screenshots/phone-holding-window-night.png" width="30%" alt="A holding's window on a phone" />
  &nbsp;
  <img src="screenshots/phone-breakdown-night.png" width="30%" alt="Breakdown on a phone" />
  <br /><sub>On a phone: Holdings, a holding's window, and Breakdown</sub>
</p>

<p align="center"><sub>Every screenshot shows the app's built-in sample family, not a real portfolio.</sub></p>

## Your data

- **Without an account,** everything stays in your browser on your own device.
- **With cloud sync** (optional), your portfolio is stored so that only your
  signed-in account can read it.
- Broker files you import are read on your device and are never uploaded.
- Prices and news are looked up by the symbols you hold.

## How it's built

A web app that installs like a native one (a PWA), written in plain JavaScript
with no framework, served on Vercel, with Supabase for optional sync and alerts.
It is checked by more than a thousand automated tests on every change.

## Sister app

**[नारद Stock News](https://github.com/narayanudit11/narad-stock-news)**
([open the app](https://naradnews.vercel.app)): news on every listed Indian
company you follow, with alerts and a "why it moved" check on big moves. It is
the source of the news inside Portfolio.

---

<sub>नारद Portfolio is a tracking tool, not investment or tax advice. Tax
figures are estimates; check them with a qualified adviser before you act.</sub>

<sub>© 2026 Udit Narayan. All rights reserved. The app's source code is
private. This page and its screenshots may not be copied or reused without
permission.</sub>
