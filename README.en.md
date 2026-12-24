# Radar Tático

[Português (Brasil)](README.md) · **English**

Radar Tático is an experimental web app for studying Brazilian stock trades held for 1 to 30 days. It combines portfolio tracking, statistical analysis, email alerts, and a record of opportunities the model passed over.

**Status** · Working prototype. An invitation-only pilot is undergoing validation. This repository presents the project. The production app’s source code, training sample, and evaluation datasets remain private.

**[Try the interactive demo in Portuguese](https://guilhermebrandao1108-cell.github.io/radar-tatico/)**

![Illustration of the portfolio dashboard showing a fictional cash balance and two sample holdings](imagens/painel.png)

*The interface is in Portuguese. All figures and ticker symbols shown here are fictional.*

## Research question

Do stocks that pass the model’s filters outperform those it rejects? Radar Tático records both groups and tracks what happens after each decision. This comparison helps identify filters that may exclude promising trades.

## How it works

1. Users record deposits, withdrawals, interest, purchases, and sales. The cash balance reflects these manual entries.
2. **Buscar oportunidades** (Find opportunities) retrieves quotes and checks data coverage. A scan can end without a buy signal.
3. When a trade qualifies, the report shows the reference price, number of shares, estimated cost, target price, and rationale. Signal strength reflects historical patterns. Even a strong signal can lead to a loss.
4. The app flags open positions for review or exit. Users decide whether to place a trade through their broker.
5. Pilot participants can opt in to email reports through their authorized Google account. Scheduled scans run around 10:30 a.m. and 3:30 p.m. Brasília time.

## Architecture

| Component | Responsibility |
| --- | --- |
| HTML, CSS, and JavaScript | Monochrome interface and transaction forms |
| Google Apps Script | User identity, business rules, server-side analysis, and scheduling |
| brapi and the Central Bank of Brazil | Market data and daily CDI rates |
| Apps Script User Properties | Transaction history, preferences, and paper portfolios for each user |
| Google Sheets | Decision records and subsequent price performance |
| MailApp | Optional reports sent to the user’s own email address |

## Model evaluation

Model 0.22 compares current price patterns with similar historical cases. It weighs risk and return against a cash benchmark based on the CDI, a Brazilian interbank interest rate. The decision logic runs on the server.

Two paper portfolios start with R$10,000 each and receive the same scheduled signals. One allocates a fixed share of available cash to each trade. The other varies position size with signal strength. The comparison tracks returns, equity exposure, volatility, maximum drawdown, and performance relative to the CDI.

The audit records each decision and its rationale at scan time. It then measures returns after 1, 3, 5, 10, 15, and 30 trading sessions. It distinguishes technical rejections from missing data and insufficient cash. These fixed-horizon results are reported separately from portfolio returns, which reflect the model’s exit rules.

## Testing and limitations

- Local tests cover transactions, costs, scheduling, signal classification, account isolation, and updates across all six evaluation horizons. The pilot still needs validation with separate Google accounts.
- Quotes may be delayed or adjusted. Two observations per day capture only part of each trading session.
- Historical observations overlap. Results may depend on the stocks and periods selected. Forward testing is still in development.
- The app has no access to bank accounts, places no orders, and provides no continuous protection against losses.

## Privacy and access

The public demo uses fictional assets and a scripted scenario. Its code is public and independent of the private app. Pilot participants need an invitation, their own Google account, and their own market data API key. Use fictional data only during validation.

Never post API keys, email addresses, account statements, or financial details in issues, comments, or screenshots.

Radar Tático is an experimental software engineering and quantitative analysis project. Past results do not guarantee future returns.
