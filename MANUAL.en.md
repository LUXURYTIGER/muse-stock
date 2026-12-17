# Korea Leading Stock & Theme Stock Screening Dashboard — Detailed Manual

[한국어 상세 설명서](MANUAL.md) · [README in English](README.en.md) · [한국어 README](README.md)

## 1. Overview

This dashboard is a Muse Space for quickly screening leading and theme stocks with heavy trading value in the Korean and U.S. markets.

It was first built to match a screenshot, then connected to public Naver Securities quotes so that prices, percentage changes, trading volume, and trading value are shown from live public data.

The dashboard runs inside the Muse app. Data storage and quote refresh also run in the Muse environment, so a home-screen shortcut still requires the Muse app.

## Screenshots

The leading-stock screen used as the original reference for building the dashboard. The current version removes the Muse emoticon from the top center and adds the Korea/U.S. switch, dark/light mode, the Trading Value Ranking tab, and squared rounded chips.

![Leading-stock dashboard reference screen](images/dashboard-reference.jpg)

Reference screens used to verify the combined KRX+NXT trading-value basis, exclusion of ETFs, ETNs, and SPACs, and the 50/50 classification.

![Trading value 50/50 reference screen](images/trading-value-50-50-reference.jpg)

![Real-time trading value TOP 100 reference screen](images/trading-value-top100-reference.jpg)

## 2. Screen Layout

### 2.1 Header

The header contains:

- Menu button
- Korea / U.S. switch
- Dark / light mode switch
- More-options button
- Public-quote and market-status indicators
- Refresh button
- Market-hours refresh cycle button

The Muse emoticon that was in the center of the original screenshot has been removed. Chips and buttons use a squared rounded-rectangle shape instead of a pill shape.

### 2.2 Tabs

| Tab | Purpose |
| --- | --- |
| Leading Stocks | Ranked stocks with large trading value and price movement |
| Leading Sectors | Strong sectors and related stocks |
| Market Overview | Overall market conditions |
| Market Map | Strength by stock and sector at a glance |
| Investor Flows | Buying and selling by investor type |
| Market Calendar | Key market events |
| Trading Value Ranking | Today's top 100 and the previous-day/today common-stock classification |

The tab bar can be scrolled horizontally on mobile.

### 2.3 Stock Rows

Where available, each stock row shows:

- Rank
- Company name and stock code or ticker
- Market
- Current price
- Percentage change
- Trading volume
- Trading value and a relative-size bar
- Badges such as leader or surge
- Theme or news summary
- Watchlist star

Tap a stock to open details, related news, and a link to Naver Securities.

## 3. Korea / U.S. Switch

Use the Korea / U.S. button at the top to switch markets.

- The Korean version shows Korean stocks and prices in won.
- The U.S. version shows U.S. stocks, tickers, and prices in dollars.
- Both versions use the same leading-stock layout and trading-value ranking rules.
- Dark / light mode is shared across both versions.
- The ranking number `n` is also shared across both versions.

## 4. Dark / Light Mode

Dark and light modes can be switched at any time.

- The mode applies to cards, tabs, buttons, ranking lists, and the number input.
- A mode selected in the Korean version remains active in the U.S. version, and vice versa.

## 5. Trading Value Ranking

### 5.1 Default View

The default Trading Value Ranking view is today's ranking from No. 1 to No. 100.

Reloading or reopening the dashboard always starts with this default view, not the classified view.

### 5.2 Controls

Only two controls remain in the ranking tab:

1. A number input
2. An `n/n` button showing the saved setting

Preset buttons and separate classification buttons were removed.

### 5.3 Direct Number Input

Enter any number from 1 to 100 directly.

For example, entering `50` changes the button to `50/50`. The value is saved and applies to both the Korean and U.S. versions.

### 5.4 Previous-Day and Today Common Stocks

Pressing `50/50` keeps only stocks that meet both conditions:

- In the previous day's top 50 by trading value
- In today's top 50 by trading value

Common stocks are sorted by percentage gain, highest first, not by trading value.

Each row shows today's rank, a gold previous-day rank chip, and the rank change. Turning `n/n` on refetches the previous-day ranking, and it refreshes every 60 seconds while the view stays on, so previous-day ranks do not disappear in a screen left open for a long time. Press the button again to return to today's top 100.

The same rule applies to any setting: `30` compares the previous day's top 30 with today's top 30, and `100` compares the previous day's top 100 with today's top 100.

### 5.5 Korean Trading-Value Basis

Korean trading value uses the combined KRX+NXT basis.

The ranking excludes:

- ETFs
- ETNs
- SPACs

This basis was matched against a Kiwoom Securities real-time Trading Value TOP 100 screen. In the December 11, 2026 comparison, Robotiz, Korea PIM, Rainbow Robotics, SPG, and AhnLab matched the capture in both today's rank and trading value.

Some stocks still differ between Naver's combined value and a broker's value. In the same comparison, SK hynix and Samsung Electronics were about KRW 47.2 billion and KRW 59.6 billion lower in Naver's combined data, respectively.

### 5.6 Previous-Day Rank Estimates

Naver does not provide the actual historical combined KRX+NXT ranking for every past date.

Where no saved actual ranking exists, the previous day's rank is estimated and labeled on screen as an estimated previous-day rank with a warning. Estimated ranks may differ from the actual previous-day ranking and can affect which stocks remain in the common-stock classification.

The dashboard saves the combined ranking every day at 20:05 KST. From the next trading day, the previous day's rank uses that saved actual ranking. On December 14, 2026, the market-closed display, 60-second closed-market refresh, and the 20:05 ranking save were verified live.

## 6. Auto-Refresh

### 6.1 Market-Hours Cycle Button

One button controls the market-hours refresh interval. Each tap cycles in this order:

```text
2 seconds → 5 seconds → 10 seconds → 2 seconds
```

The current setting is shown on the button and saved across reloads.

### 6.2 Market-Closed Refresh

When the market is closed or on weekends, the refresh interval is 60 seconds.

Prices then reflect the last traded time. Check the quote timestamp on screen to see exactly which moment the values represent.

### 6.3 Timestamps

The screen shows:

- Quote timestamp, to the second
- Last fetched time
- Current refresh interval
- Countdown to the next refresh
- A notice when values are based on the last traded time because the market is closed

### 6.4 Button Response Speed

The dashboard no longer waits for dozens of fresh Naver requests after every button tap.

- A fresh saved screen is displayed immediately.
- If the snapshot is stale, fresh Naver quotes are fetched directly within the request and saved before display, instead of relying on a background refresh. On first entry, a checking-prices state is shown rather than asserting the old market-closed snapshot.
- The opposite market and ranking data are prefetched.
- Watchlist stars update immediately.
- The countdown no longer redraws the whole list repeatedly.

## 7. Watchlist and Sorting

Tap the star on the right side of a stock to mark it as a watchlist item. Tap again to remove it.

The more-options menu can change sorting by trading value, percentage change, or trading volume. The classified `n/n` ranking view is always sorted by percentage gain, highest first, by rule.

## 8. Home-Screen Shortcut and Widget

On Android, the dashboard can be placed on the home screen like an app.

1. Long-press the dashboard in the Muse app Library.
2. Choose Add shortcut.
3. Tap the new home-screen icon to open the dashboard.

Choose Add widget instead to place a home-screen widget.

The icon and widget open the dashboard inside Muse. They do not install a separate APK, and the Muse app is still required.

## 9. Data Source

Quotes and stock information come from public Naver Securities web data, including:

- Current price and percentage change from the previous close
- Trading volume and accumulated trading value
- Market status and last traded time
- Korean stock lists and rankings
- U.S. stock quotes
- Stock news and theme information

Naver's public web data is not an official developer API. Therefore:

- Response formats may change without notice.
- Some stocks or dates may not be covered.
- Prices, trading value, and ranks may differ from a broker's HTS or MTS.
- Displayed values may lag actual executions during market hours.

## 10. FAQ

### Why is the default view today's top 100?

That is the specified default. Previous-day/today common stocks are shown only after pressing the `n/n` button.

### Why does 50/50 show fewer than 50 stocks?

50/50 does not mean “show 50 stocks.” It keeps only stocks that were in both the previous day's top 50 and today's top 50, so the result is usually fewer than 50.

### What happens if I enter 30?

The button becomes `30/30`, and only stocks in both the previous day's top 30 and today's top 30 remain, sorted by percentage gain.

### Why does it keep refreshing when the market is closed?

It checks every 60 seconds while closed or on weekends. Prices remain based on the last traded time until new trades occur.

### Can it run without the Muse app?

The current version requires Muse. Running without Muse would require a separate web deployment or a standalone app project.

### Can I trade based only on this dashboard?

No. It is a market-screening aid with data-delay, source-difference, and previous-day estimate limitations. Always confirm with your broker before placing an order.

## 11. Change Log

### December 13, 2026

- Built the leading-stock and theme-stock screening dashboard from screenshots
- Connected public Naver Securities quotes
- Added auto-refresh: 2, 5, and 10 seconds during market hours; 60 seconds when closed
- Added the Trading Value Ranking tab
- Added direct number input for the ranking count
- Added the Korea / U.S. switch
- Added dark / light mode
- Removed the Muse emoticon from the top center
- Fixed button delay with immediate saved-screen display and background refresh
- Changed Korean trading value to the combined KRX+NXT basis, excluding ETFs, ETNs, and SPACs
- Fixed the default ranking view to today's top 100
- Reduced ranking controls to the number input and `n/n` button
- Changed market-hours refresh to a 2, 5, and 10 second cycle button
- Changed chips and buttons to a squared rounded-rectangle shape

### December 14, 2026

- Fixed prices freezing on a stale snapshot: a stale snapshot now triggers a direct in-request Naver quote fetch before display
- Fixed first entry briefly showing the old market-closed screen: a checking-prices state is shown first
- Fixed previous-day trading-value ranks not appearing when `n/n` was pressed: the previous-day ranking is refetched whenever the view turns on, refreshes every 60 seconds while on, and previous-day rank chips are highlighted in gold
- Verified live: market-closed display, 60-second closed-market refresh, and the 20:05 combined ranking save

## 12. Possible Future Improvements

- Connect a broker API such as Kiwoom
- Build a web or app version that runs without Muse
- Accumulate saved previous-day combined rankings until estimated periods disappear
- Add per-stock alert conditions
- Add a dedicated watchlist-only view
