<!-- Generated from the canonical handbook; edit the source guide and regenerate. -->
[Canonical source](../blob/3fbfb85fd2b08204058766a6f3f3eb91a353a6e6/docs/guide/README.md) · Bellomberg 0.8.0

# The Bellomberg handbook

This handbook explains the source distribution and its current interface. The
app lets you choose English or Italian at first login and in Settings. Historical
research keeps its original text. This guide is in English; the glossary also
explains Italian labels. Function numbers follow the shared navigation registry.
**F19 opens the settings panel; it is not a separate research page.**

The chapters show the actual English interface using one invented **DEMO**
account. Analytics, histories and research text are authored synthetic snapshots;
they are not real investment results or data shipped into your portfolio.
The [asset gallery](Assets) keeps these screenshots separate from the
explanatory SVG illustrations. See [reproducing screenshots](Screenshots)
for their source, fixed clock and capture process.

## Start here

1. [Install and launch](Installation): prerequisites, Windows setup, first
   login, desktop packaging and the limits of other operating systems.
2. [Configure your data and services](Configuration): credentials, runtime
   folders, optional sources, instrument metadata and your own mandate.
3. [Complete a first research cycle](First-Session): enter a book, inspect
   data, ask a desk, run the committee and review its decisions.
4. [Read the data correctly](Reading-Data): unavailable values, currencies,
   forecasts, attribution and the meaning of scores.
5. [Update and protect your data](Updates): safe application updates, backups
   and a separate workflow for publishing code.
6. [Troubleshoot](Troubleshooting): startup, authentication, providers and
   missing history.

## Every destination

| Key | Menu destination | Open it when you want to… |
| --- | --- | --- |
| F1 | [Command Center](Page-01-Command-Center) | Review the portfolio and start a research run |
| F2 | [Performance](Page-02-Performance) | Separate investment performance from cash flows |
| F3 | [Watchlist](Page-03-Watchlist) | Keep companies under observation without buying them |
| F4 | [Global Markets](Page-04-Global-Markets) | Search securities, inspect charts and company data |
| F5 | [News Desk](Page-05-News-Desk) | Read news, briefings and event calendars |
| F6 | [Fundamentals](Page-06-Fundamentals) | Inspect generated valuation models and assumptions |
| F7 | [Factor Lab](Page-07-Factor-Lab) | Examine shared portfolio exposures and model quality |
| F8 | [Monte Carlo](Page-08-Monte-Carlo) | Compare a portfolio scenario with the current book |
| F9 | [Vol Deck](Page-09-Vol-Deck) | Inspect expirations, Greeks and option strategies |
| F10 | [Edge Scanner](Page-10-Edge-Scanner) | Investigate quantitative signals and their evidence |
| F11 | [Agent Chat](Page-11-Agent-Chat) | Ask a specialist about a position or a research question |
| F12 | [Agents Live](Page-12-Agents-Live) | Follow the committee while it is working |
| F13 | [Agent Progress](Page-13-Agent-Progress) | Review saved scores, uncertainty and run lessons |
| F14 | [Memo Archive](Page-14-Memo-Archive) | Read previous memos and their linked decisions |
| F15 | [Decisions](Page-15-Decisions) | Record your response, feedback and vetoes |
| F16 | [Trade Entry](Page-16-Trade-Entry) | Record cash movements and executed trades |
| F17 | [Movements](Page-17-Movements) | Inspect the trade and cash ledger over time |
| F18 | [Mandate and Journal](Page-18-Mandate-Journal) | Define the committee's rules and maintain your private diary |
| F19 | [Settings](Page-19-Settings) | Inspect backups, tasks, backend status and model configuration |

## Move around quickly

Press **Ctrl+K** (or **⌘K** where available), type a page name or an exact function
label such as `F18`, use ↑/↓, then press Enter. Escape closes the palette. All
destinations are listed, including F16–F19; a keyboard with only twelve function
keys can still reach every destination through the palette or menu.

Type a ticker from your current book to find its Market, News and Trade Entry
actions. A general query can open Global Markets. Ticker actions are loaded from
your portfolio, not from a built-in list. The palette also includes refresh,
backup, latest-memo and committee commands. A command that requests fresh news,
models or a committee run may consume your own provider quota or credits.

## The words used in the app

| App label | Meaning |
| --- | --- |
| Consigliere / Comitato | The research committee |
| Capo | Chief agent; synthesis of the committee's work |
| Mandato | Your declared investment constraints and preferences |
| Diario | Your private investment journal |
| Tesi | Investment thesis |
| Cassa | Cash |
| Movimenti | Recorded trades and cash movements |
| Aggiorna / Rileggi | Refresh / read again |
| Salva | Save |
| Archivia / Ripristina | Archive / restore |
| n.d. | Not available; not a measured zero |

## Reference

- [Documented sector valuations](Sector-Valuations): the record contract behind
  the methods shown in **F6 Fundamentals**, and why a recognized method still
  yields `FV n.d.` when its records are missing.
- [Changelog](../blob/3fbfb85fd2b08204058766a6f3f3eb91a353a6e6/CHANGELOG.md): what each published version contains.

For contributors: [architecture](../blob/3fbfb85fd2b08204058766a6f3f3eb91a353a6e6/docs/ARCHITETTURA.md),
[contribution guide](../blob/3fbfb85fd2b08204058766a6f3f3eb91a353a6e6/CONTRIBUTING.md), [support channels](../blob/3fbfb85fd2b08204058766a6f3f3eb91a353a6e6/SUPPORT.md)
and [documentation assets](Assets).
