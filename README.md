<p align="center"><img src="assets/logo.png" alt="OQRO" width="96"></p>

# OQRO MCP server (free)

[![OQRO MCP connector](https://glama.ai/mcp/connectors/io.github.LdwS123/oqro/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.LdwS123/oqro)

A free, remote MCP server with 117 tools for **insider trades, Congress stock trades, hedge fund 13F moves, SEC-reported financials, short interest, red flags, 8-K events, IPOs, mergers and acquisitions and federal contracts** on US-listed companies, plus the history of official US economic series. Ask Claude, ChatGPT, Cursor or any MCP client; every answer comes with the official filing it was read from.

- **Price:** free. All 117 tools, no credit card, no trial that runs out, no paid tier for the server. You sign in with a free OQRO account (an email address is enough).
- **Server (remote, Streamable HTTP):** `https://oqro.io/api/mcp`
- **Website and setup page:** <https://oqro.io/mcp>
- **Protocol:** MCP `2025-11-25`, and back to `2024-11-05`
- **Auth:** OAuth 2.1 with PKCE and dynamic client registration. Every request needs the sign-in: without a token the server answers HTTP 401 and points at its OAuth metadata, so your client opens the OQRO sign-in by itself. The tool list is public in the server card (<https://oqro.io/.well-known/mcp>).
- **Usage:** your tool calls per day are shown in your account, under API keys and usage.

<p align="center"><a href="assets/oqro-demo.mp4"><img src="assets/oqro-demo.gif" alt="A one-minute tour of OQRO: insider trades, Congress trades, fund moves, federal contracts, M&A and Ask OQRO" width="760"></a></p>
<p align="center"><sub>One-minute tour of the data behind the server. <a href="assets/oqro-demo.mp4">Watch it as a video (MP4)</a>.</sub></p>

OQRO describes what was filed. It is not investment advice.

## Connect

**Claude Code**

```bash
claude mcp add --transport http oqro https://oqro.io/api/mcp
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "oqro": { "url": "https://oqro.io/api/mcp" } } }
```

**Claude, ChatGPT and other clients:** add a remote MCP server (custom connector) with the URL above, then sign in when asked. Step-by-step screens are on <https://oqro.io/mcp>.

**A client that limits the number of tools:** use `https://oqro.io/api/mcp?tools=core`. It lists the 54 main tools only, which also takes less of the model's context.

## Tools (117)

All 117 tools are free with a free OQRO account. Each one is read-only and returns rows that link to the official record.

**Find a company**

| Tool | What it does |
|---|---|
| `search_companies` | Find a covered company by ticker or name. |
| `get_company` | Profile, latest close against the S&P 500, revenue and net income from SEC filings, counts of recent disclosures. |
| `compare_companies` | Two covered companies side by side, with the OQRO comparison page. |
| `company_context` | What has been happening at one company: its weekly note, its Form 8-K reports, mergers and acquisitions, price moves. |
| `company_records` | Public records beyond SEC filings: FDA approvals and recalls, NHTSA recalls, WARN layoff notices, federal securities cases, clinical trials, CFPB complaints. |
| `company_timeline` | One dated list of what happened around one company: insider and Congress trades, 5% owners, contracts, filings. |
| `patents` | US patents granted to one company, from the weekly USPTO grant files. |
| `workforce` | Certified H-1B labor condition applications per quarter (US Department of Labor) and WARN Act layoff notices in six states. |
| `public_attention` | Daily readers of a company's English Wikipedia article against its usual level. |

**Insiders**

| Tool | What it does |
|---|---|
| `insider_trades` | Officer, director and 10% owner trades from SEC Form 4, plus Form 144 notices of planned sales. |
| `rare_insider_trades` | Insider trades that stand out against the company's own record since 2006, each with plain-sentence signals. |
| `insider_record` | Open-market purchases and sales per year since 2006 for one company or one person. |
| `insider_buy_context` | A company's latest insider purchases, each with where the stock stood on the trade date. |
| `insider_stats` | Insider buying statistics per year since 2006: purchases, sales, values, largest purchases. |
| `leaderboard` | Members of Congress or insiders ranked by how their disclosed purchases did against the S&P 500. |
| `executive_pay` | Executive pay from the pay-versus-performance table of the proxy statement. |

**Congress**

| Tool | What it does |
|---|---|
| `congress_trades` | Stock transactions disclosed by members of Congress (House Clerk and Senate), with the official amount ranges. |
| `congress_stats` | Congress stock trades per year from 2021: trades, members, reporting delay, most-traded stocks. |
| `votes_near_trades` | Roll-call votes a member cast within 30 days of their own trade, on a bill that touches the traded company. |
| `member_bills` | Bills of the current Congress that one member sponsored or cosponsored (Congress.gov). |

**Funds and owners**

| Tool | What it does |
|---|---|
| `fund_moves` | Position changes in SEC Form 13F of the managers OQRO follows. |
| `fund_holders` | Mutual funds and ETFs holding one stock, from SEC Form N-PORT. |
| `etf_holdings` | Holdings of the large US ETFs OQRO follows, or the ETFs that hold a stock. |
| `beneficial_owners` | Owners above 5% of one stock, from Schedules 13D and 13G. |
| `convergence` | Companies where insiders, funds and Congress lean the same way at the same time. |
| `baskets` | Disclosure baskets (insider, Congress and fund purchases under a written rule) against the S&P 500. |
| `event_patterns` | How stocks moved after each kind of disclosure, against the S&P 500 (event study). |

**Financials and prices**

| Tool | What it does |
|---|---|
| `latest_results` | Latest quarter, trailing twelve months, fiscal year and balance sheet from the company's own SEC filings. |
| `financial_history` | Up to about 20 fiscal years of annual figures from the company's 10-K filings. |
| `revenue_breakdown` | Revenue by business segment, product or service and geography. |
| `dividends_and_offerings` | Dividends, stock splits and share offerings of one company. |
| `earnings_dates` | Past results-announcement dates with the stock's move around each one. |
| `price_history` | Daily, weekly or monthly closes next to the S&P 500, with drawdown from the high. |
| `short_interest_history` | FINRA short interest counts for one stock: shares short, days to cover. |
| `short_activity` | Daily FINRA short-sale volume and SEC fails to deliver for one stock. |
| `off_exchange_volume` | Weekly dark-pool and other off-exchange volume for one stock (FINRA). |
| `screen` | Filter and sort covered companies on published numbers. |
| `rank_companies` | Rank companies on buybacks, revenue growth, cash, dividends or R&D share. |
| `pre_mortem` | Measurable facts for a risk review: cash burn, debt, profit trend, dilution, insider buying, red-flag filings. |

**Risk, filings and enforcement**

| Tool | What it does |
|---|---|
| `red_flags` | Cyber incidents, CEO or CFO exits, bankruptcies, auditor changes and restatements, from companies' own filings. |
| `risk_factors` | What changed in one company's risk factors since the previous annual report. |
| `sec_enforcement` | SEC litigation releases, administrative proceedings and trading suspensions naming one company. |
| `search_filings` | Full-text search over what companies wrote in their own SEC filings. |
| `filing_context` | The context around one filing: its own figures and the research on filings like it. |

**Government and market**

| Tool | What it does |
|---|---|
| `federal_contracts` | Prime federal contract awards mapped to public companies (USAspending.gov). |
| `lobbying` | Federal lobbying spend per quarter from Lobbying Disclosure Act reports. |
| `political_money` | A company's political action committee: raised, spent and given to candidates (Federal Election Commission). |
| `government_documents` | Federal Register rules, proposed rules and notices that name a company, and presidential documents since 2017. |
| `ipos` | IPOs priced, filed and lock-ups ending, read from the companies' own SEC filings. |
| `ma_deals` | Mergers and acquisitions read from SEC 8-K filings: parties, status, value when disclosed and the source filing. Coverage is partial. |
| `ma_deal` | One deal by its id, with every published development and the quoted passage of the filing. |
| `economy` | Treasury yields, the Fed rate, inflation, jobs and the next releases, with their sources. |
| `economy_series` | History of official series: Treasury yields, fed funds, CPI, jobs, CFTC positioning, Treasury cash and debt, Federal Reserve H.10 exchange rates. |
| `calendar` | Earnings dates, economic releases and SEC filing deadlines for the next 30 days. |

**Companies and market**

| Tool | What it does |
|---|---|
| `top_movers` | The covered stocks that rose and fell the most in one session, each next to its usual daily move, the S&P 500 that day, and the filing, release or press story found for it when there is one. |
| `market_overview` | The last completed session: the index ETFs (S&P 500, Nasdaq 100 and others), the 11 sectors, how many covered stocks rose and fell, and the largest companies that moved the most. |
| `peers` | One covered company and the largest companies of its industry (its sector when the industry is too small), side by side: market value, 12-month price change, revenue and growth, gross, operating and net margin, R&D share, free cash flow margin, P/E, price to sales. |
| `sector_overview` | One of the 11 stock-market sectors: its largest covered companies, the companies whose insiders bought and sold the most over the period, and the latest warning filings (auditor change, restatement, delisting notice and similar). |
| `sector_flows` | The 11 sectors compared over 30 or 90 days: insider open-market purchases and sales in dollars, Congress purchases and sales (counts), and positions the followed funds added to or cut (counts). by="industry" gives the detail. |
| `news_headlines` | Headlines from the press about covered companies, newest first: title, outlet, day and link to the article. |
| `most_active_companies` | Covered companies with the most recent disclosures stored by OQRO, split by kind: insider trades, fund position changes, Congress trades, federal contracts. |
| `new_companies` | Companies recently added to OQRO's coverage, newest first: new listings with their offering price and gross amount when a prospectus states them, and foreign filers. |
| `data_freshness` | Every source OQRO loads with its newest record, last check, usual delay after publication, number of records, and whether it is up to date. |
| `short_interest_ranking` | Covered stocks ranked at the latest FINRA settlement date by days to cover, by growth in shares sold short, or by shares sold short. |
| `company_price_moves` | The days one covered stock moved far more than usual, newest first, with the filing, release or press story published around each when one was found. |
| `sec_8k_feed` | Material event reports (SEC Form 8-K and 6-K) across all covered companies, newest first: what happened in one line, the item numbers, and the filing. |
| `whats_new` | Every disclosure OQRO stored after a moment you give, newest first, all kinds together: insider trades, Congress trades, fund changes, 5% stakes, federal contracts. |

**Insiders and Congress, in depth**

| Tool | What it does |
|---|---|
| `insider_profile` | One company insider (officer, director or 10% owner) found by name: role, companies where they filed, number and result of their purchases, SEC enforcement releases that name them, and latest trades. |
| `insider_performance` | What the stock did after each open-market purchase one insider disclosed: median result against the S&P 500 after 30, 90 and 180 days, share of purchases ahead of the index, and $1,000 placed after each one. |
| `insider_holdings` | Shares one insider reported still owning, per company, direct and indirect, valued at the last close, with what they bought and sold on the open market in 12 months. |
| `company_insiders` | The people who filed insider trades at one covered company, with the number of trades each filed. |
| `cluster_buys` | Companies where several different insiders bought on the open market within a short window, latest first, with each buyer and amount. |
| `insider_monthly` | Open-market purchases and sales by all insiders, per month: counts, dollars, companies bought, and planned sales (Form 144). |
| `planned_sales_ranking` | Form 144 notices added up per company: insiders and large holders must file one before selling restricted shares, so it comes before the sale. |
| `insider_buy_results` | Open-market insider purchases of $50,000 or more disclosed in the last 12 months with what the stock did 30, 90 or 180 days after the filing, against the S&P 500. |
| `insider_copy_simulation` | Past simulation: $1,000 in every insider purchase that meets your rules, bought at the close of the filing day and held a fixed time, next to the same money in the S&P 500. |
| `large_holder_buys` | Purchases of $50,000 or more by companies and funds that own over 10% of a stock (Berkshire Hathaway, for example) in the last 30 days, added up per holder and company. |
| `insider_day` | All open-market insider trades made public on one day: totals, then the largest purchases and sales. |
| `week_summary` | A week in one answer: how many insider purchases, large unplanned sales, Congress trades, contracts and fund changes became public, with the largest of each. |
| `pay_ranking` | CEOs of covered companies ranked by total pay for the latest fiscal year, from proxy statements (SEC), with pay "actually paid" and the median. |
| `person_sec_actions` | SEC litigation releases, administrative proceedings and trading suspensions that name a person or firm, over about three years, with the SEC's own title and link. |
| `member_profile` | One member of the House or Senate found by name: chamber, companies traded, results of their disclosed purchases against the S&P 500, and latest trades. |
| `company_members` | The members of Congress who disclosed trades in one covered company, with the number of trades each. |
| `shared_members` | The members of Congress whose disclosed trades overlap most with one member's: how many companies both traded, and which. |
| `congress_index` | $1,000 placed in every stock purchase disclosed by Congress, after it became public, next to the same money in the S&P 500: value, number of members, stocks ahead of the index, the weight of the five largest, biggest gains and losses. |
| `congress_copy_simulation` | Past simulation: $1,000 in every disclosed Congress purchase that meets your rules, bought after the report became public and held a fixed time, next to the S&P 500. |
| `congress_trade_results` | Stock purchases disclosed by members of Congress with what the stock did 30, 90 or 180 days after the report, against the S&P 500. |
| `committee_overlap` | Congress trades of the current term where the member sits on a committee whose field covers the company's sector, latest first, with the committees. |
| `bill_overlap` | Congress trades of the current term where the member sponsored bills in a policy area that covers the company's sector, latest first, with the bills. |
| `late_congress_filings` | Stock trades members of Congress reported after the 45-day legal limit, longest delay first or latest first. |
| `member_stock_moves` | For one member of Congress, the stocks they traded most with each trade placed on the price: close that day, purchases and sales, and the price change over the period. |
| `campaign_finance` | Money raised, spent and in cash for candidates to the House, Senate or presidency, from the Federal Election Commission. |
| `lobbying_ranking` | Federal lobbying over the last four reported quarters across covered companies: the largest spenders with their subjects, total per quarter, most common subjects and the largest lobbying firms. |

**Funds, in depth**

| Tool | What it does |
|---|---|
| `fund_directory` | The investment managers OQRO follows, with the value and number of their reported positions, the quarter and what they changed. |
| `fund_profile` | One manager found by name: latest quarter, reported value, largest positions with their weight, and how many positions were opened, raised, cut and closed. |
| `fund_position_changes` | Position by position, what one manager opened, raised, cut or closed in its latest quarter, with shares before and after. |
| `fund_value_history` | Reported value of one manager, quarter by quarter, with the number of lines in the filing (one stock held by several subsidiaries takes several lines). |
| `fund_track_record` | How the stocks a manager opened or raised did after the 13F became public, against the S&P 500: median and share ahead after 30, 90 and 180 days. |
| `fund_trade_results` | Each stock one manager opened or raised, with its result against the S&P 500 30, 90 and 180 days after the 13F became public. |
| `fund_changes_ranking` | Across all the managers OQRO follows, the largest positions opened, raised or cut in the latest quarter. |
| `stake_filings` | Investors who crossed or updated a stake above 5% of a company, market-wide and latest first, with the percentage before and after. |
| `institutional_ownership` | All 13F filers added up for one company: number of holders, shares, value, how many opened, closed, raised or cut, holders of puts and calls, and the ten largest. |

**Public records and deals**

| Tool | What it does |
|---|---|
| `recent_layoffs` | Layoff notices (WARN) that listed companies filed with US states: place, employees, notice and effective dates. |
| `fda_feed` | Drug approvals, medical device clearances and approvals, and drug or device recalls by listed companies, newest first, from the FDA. Class I is the most serious recall class. |
| `vehicle_recalls` | Safety recalls by listed car, truck and parts makers, from NHTSA: vehicles, component, units, and whether owners are told not to drive or to park outside. |
| `product_recalls` | Consumer product recalls that name a listed company as maker, importer or seller, from the CPSC: product, hazard, units, injuries and remedy. |
| `securities_cases` | Federal securities cases that name a listed company, newest first: court, docket, plaintiff (the SEC or private) and whether the case is closed. |
| `clinical_trials` | Active Phase 2 and Phase 3 trials led by listed companies, from ClinicalTrials.gov, soonest primary completion first: what is tested, status and expected end of the main measurement. |
| `sec_enforcement_feed` | SEC litigation releases, administrative proceedings and trading suspensions, newest first, whoever they name. |
| `vehicle_investigations` | Defect investigations NHTSA opened into vehicles of listed makers, newest first. |
| `consumer_complaints` | Listed financial companies ranked by consumer complaints in the latest complete month, from the CFPB. Counts are not adjusted for size, so large banks lead; a complaint is a consumer's statement, not a finding. |
| `executive_donations` | Personal contributions to federal committees by executives of listed companies, newest first, as the committees filed them with the FEC. A contribution is the person's own act, not the company's. |
| `pac_ranking` | Political action committees of listed companies ranked by contributions to federal candidates in the latest election cycle, from the FEC. The money comes from employees, not from the company's own funds. |
| `business_review` | From the latest annual report (10-K or 20-F) of one company: sales by segment, product and region with the year before, and the opening of management's own discussion of results. |
| `ma_precedents` | Mergers with the multiples paid: enterprise value to revenue, EBITDA and EBIT, and the premium over the price before the news. |
| `ma_valuation` | For one merger (the id given by ma_deals): each figure behind its valuation with the filing it was read in, the formulas, and the multiples or the reason one cannot be given. |
| `share_offerings` | Follow-on offerings and at-the-market programmes filed by listed companies in the last weeks: price, shares, gross amount and whether existing holders are the sellers. |

## Example questions

- Which companies had several insiders buying within days of each other this month?
- Which members of Congress reported trades after the 45-day limit, and how late were they?
- How did the stocks Berkshire Hathaway opened or raised do after each 13F became public?
- Which software companies were bought this year, and at what multiple of revenue?
- Which insiders bought their own company's stock on the open market in the last 30 days, and which purchases were the largest?
- Which insider purchases this week stand out against that company's last 20 years of filings?
- Show the politician trades in NVDA over the last year, with the official amount range and the link to each filing.
- What did Berkshire Hathaway add to, trim or exit in its latest 13F?
- Run a pre-mortem on Boeing: free cash flow, debt, dilution and the red-flag filings of the last 12 months.
- Which acquisitions of financial companies were reported since September, and what do the filings say?

## What an answer looks like

A real result from `rare_insider_trades`, for the week of November 2, 2026. Your assistant writes the sentences; the facts and links come from the tool.

> **Upbound Group (UPBD).** By November 2, 5 insiders had bought shares on the open market within one week; by November 5 there were 7. No week in UPBD's filings since 2006 had that many buyers, and these were the first open-market purchases by any UPBD insider since May 2025. Among them: Jeffrey J. Brown, about $400,000 (filed November 4), and Glenn P. Marino, about $393,000, Marino's first purchase of UPBD in filings since 2006. [Filing on OQRO](https://oqro.io/e/6578a966-d7b9-5e12-8e9b-d4573b3a82ec)
>
> **LKQ Corporation (LKQ).** Sue Gove bought about $201,000 on November 4, Gove's first open-market purchase of LKQ in filings since 2006. 3 LKQ insiders bought that week, which happened 3 times before since 2006. 5 days later LKQ filed an 8-K about a change of a top executive or board member. [Filing on OQRO](https://oqro.io/e/1688e530-8632-5e7e-8ee6-512b4f3091db)
>
> **AutoZone (AZO).** A sale, for contrast: Jamere Jackson sold about $10.2 million on November 4. Jackson is named in AutoZone's 8-K of October 20, 2026, which reports his resignation as Chief Financial Officer. [Filing on OQRO](https://oqro.io/e/a335b50c-10a0-5cf6-8a3e-d998ddf47a81)

Each OQRO page links on to the SEC Form 4 itself. The same list, refreshed every day, is free without an account: <https://oqro.io/rare-insider-trades> ([JSON](https://oqro.io/rare-insider-trades/data.json)).

## No install: read any page as Markdown

An agent that cannot add an MCP server can still read OQRO. Every public page is also plain Markdown at its own address with `.md` at the end, free, with no account and no key:

```bash
curl https://oqro.io/stocks/AAPL.md      # one company: insider, Congress and fund filings
curl https://oqro.io/insiders.md         # latest insider trades
```

The short guide for agents (addresses, tools, how to quote a filing) is at <https://oqro.io/agents> ([Markdown](https://oqro.io/agents.md)); the full index is <https://oqro.io/llms.txt>.

## Sources

SEC EDGAR (Forms 4, 5, 144, 13F, 8-K, Schedules 13D and 13G), House and Senate periodic transaction reports, USAspending.gov, Lobbying Disclosure Act reports, the Federal Election Commission, the US Patent and Trademark Office, the US Department of Labor, the Federal Register, Congress.gov, FINRA, the FDA, NHTSA, the CPSC, the CFPB, ClinicalTrials.gov, CourtListener. Economic series come from the US Treasury, the Federal Reserve, the New York Fed, the Bureau of Labor Statistics and the CFTC. Every record links to its source.

## What is free

Everything the server returns is also on the website, free (the first page opens without an account, then the site asks for a free one): every company, insider, member of Congress and fund page with the full history, the screener, statistics and track records. A free account adds the MCP server, a REST API key, alerts, watchlists and CSV exports. The one paid option on OQRO is the AI assistant on the website (OQRO Pro); the MCP server does not need it, since your own assistant does the asking. Details: <https://oqro.io/pricing>.

- Rare insider trades, this week: <https://oqro.io/rare-insider-trades>
- Weekly recap of insider and Congress trades: <https://oqro.io/weekly>
- Market map of the S&P 500, today: <https://oqro.io/app/market-update>

## Limits

Filings can arrive late (the trade date can be weeks before the filing date; both are shown). Senate paper filings are read by OCR and can be incomplete. Coverage and freshness per source are on <https://oqro.io/status>.

## More

- OQRO overview and social networks: <https://github.com/LdwS123/oqro-io>
- The same data as a free REST API (29 endpoints, OpenAPI 3.1): <https://github.com/LdwS123/oqro-api>
- X [@oqrofinance](https://x.com/oqrofinance), [LinkedIn](https://www.linkedin.com/company/oqro/), [Instagram](https://www.instagram.com/oqrofinance/)
- Built something with it, or found a gap? Post it in [Discussions](https://github.com/LdwS123/oqro-mcp/discussions). If the server is useful to you, a star on this repository helps other people find it.

## Security

The server is read-only and stateless, and every request needs a signed-in account. To report a vulnerability, follow [SECURITY.md](SECURITY.md) (contact@oqro.io; also at <https://oqro.io/.well-known/security.txt>).

## License

The files in this repository are MIT licensed ([LICENSE](LICENSE)). The OQRO service, its data and its logo are not covered by that license: see <https://oqro.io/terms>.
