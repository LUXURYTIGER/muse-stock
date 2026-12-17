# Korea Leading Stock & Theme Stock Screening Dashboard

A Muse Space dashboard for screening leading and theme stocks in the Korean and U.S. markets. It connects to public Naver Securities quotes and shows prices, percentage changes, trading volume, trading value, and theme news in ranked lists.

> This repository publishes the dashboard documentation. The dashboard itself runs inside the Muse app; it is not a standalone APK or executable app.

[한국어 설명서](README.md) · [Detailed manual in English](MANUAL.en.md) · [한국어 상세 설명서](MANUAL.md)

## Features

- **Leading and theme stocks**: price, percentage change, volume, trading-value bar, theme and news
- **Tabs**: Leading Stocks, Leading Sectors, Market Overview, Market Map, Investor Flows, Market Calendar, and Trading Value Ranking
- **Korea / U.S. switch**: use the same layout for both markets from the top button
- **Dark / light mode**: shared across the Korean and U.S. versions and remembered
- **Trading Value Ranking**: today's top 100 by default; press the `n/n` button to classify the intersection of the previous day's top `n` and today's top `n`
- **Direct number input**: enter any number from 1 to 100; the button label updates and the value is saved
- **Auto-refresh**: cycle through 2, 5, and 10 seconds during market hours; 60 seconds when the market is closed
- **Watchlist stars**: applied immediately when tapped
- **Stock details**: news and a link to Naver Securities
- **Fast button response**: a fresh saved screen is shown immediately; if the snapshot is stale, fresh Naver quotes are fetched directly within the request before display
- **Previous-day ranks**: turning `n/n` on refetches the previous-day ranking, refreshes it every 60 seconds while on, and marks previous-day rank chips in gold

## Screenshots

The leading-stock screen used as the original reference for building the dashboard. The current version removes the Muse emoticon from the top center and adds the Korea/U.S. switch, dark/light mode, the Trading Value Ranking tab, and squared rounded chips.

![Leading-stock dashboard reference screen](images/dashboard-reference.jpg)

Reference screens used to verify the combined KRX+NXT trading-value basis, exclusion of ETFs, ETNs, and SPACs, and the 50/50 classification.

![Trading value 50/50 reference screen](images/trading-value-50-50-reference.jpg)

![Real-time trading value TOP 100 reference screen](images/trading-value-top100-reference.jpg)

## Trading Value Ranking Rule

The default view is today's trading-value ranking from No. 1 to No. 100. Reloading the dashboard always starts with this default view.

If you enter `50`, the button becomes `50/50`. Pressing it keeps only stocks that meet both conditions:

1. Ranked in the previous day's top 50 by trading value
2. Ranked in today's top 50 by trading value

The remaining common stocks are sorted by percentage gain, highest first. Each row also shows today's rank, a gold previous-day rank chip, and the rank change. Turning `n/n` on refetches the previous-day ranking, and it refreshes every 60 seconds while the view stays on. Press the button again to return to today's top 100.

Korean trading value uses the combined KRX+NXT basis and excludes ETFs, ETNs, and SPACs.

## Auto-Refresh

- During market hours, each tap cycles **2 seconds → 5 seconds → 10 seconds → 2 seconds**.
- When the market is closed or on weekends, the interval is **60 seconds**.
- The screen shows the quote timestamp to the second, the last fetched time, the current interval, and the countdown to the next refresh.
- The selected market-hours interval is saved across reloads.

## Data Source and Limitations

- Quotes come from public Naver Securities web data. This is not an official developer API, so response formats and coverage may change without notice.
- Prices and rankings may differ from a broker's HTS or MTS. Check your broker before making a trading decision.
- Naver does not provide historical combined KRX+NXT rankings for every past date. Where no saved record exists, the previous day's rank is shown as an estimate with a warning. The dashboard saves the combined ranking every day at 20:05 KST, so from the next trading day the previous day's rank uses the saved actual ranking.
- Some theme-news rows may contain market-wide articles that Naver linked by stock code.
- This dashboard is an information tool, not investment advice.

## Running Environment

- The Muse app is required.
- On Android, long-press the dashboard in the Library to add a home-screen shortcut or widget.
- A home-screen icon opens the dashboard inside Muse; it does not install a standalone app.
