<div align="center">

# 🤖 Polymarket Trading Arbitrage Bot Desalan — community-built, feature-rich, fully automated for a...

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://gkshitij299-ship-it.github.io/polymarket-trading-arbitrage-bot-desalan/)

[![build](https://img.shields.io/badge/BUILD-GREEN-2ea44f?style=social&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-794-ec4899?style=social&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/CHANNEL-PRODUCTION-2ea44f?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-5.1%2B_%2F_7%2B-f472b6?style=social&labelColor=0d1117)]() [![lang](https://img.shields.io/badge/LANG-PYTHON-db2777?style=social&labelColor=0d1117)]()

<div align="center">
<h3>Show your support</h3>
<p><strong>ETH</strong>:&nbsp;<code>0x355aa113cC0796D9a0E98bcA9C5B476ADe96BA64</code> | <strong>BTC</strong>:&nbsp;<code>15nfiBn4AmUQreeQhcwpUHmymFJCx5An3o</code> | <strong>TRON</strong>:&nbsp;<code>TWmh4Whd4wNuF6Q1wqBHU9HdnMU2tRCYRD</code></p>
</div>

</div>

---

Meet the Polymarket Trading Arbitrage Bot Desalan, a fully automated companion built for traders who want to stay on top of fast-moving arbitrage opportunities without watching charts all day. It runs quietly in the background, scanning markets, spotting price discrepancies, and executing strategies so you can focus on tuning your approach rather than clicking through orders. Packed with configurable parameters, sensible defaults, and room to grow, it is designed to fit everything from quick experiments to more serious setups. The project thrives on community feedback, so your ideas, tweaks, and shared strategies help shape where it goes next. Jump in, explore the code, and make it your own.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

Here's what makes this bot tick — built with the community in mind, packed with everything you need to hunt arbitrage opportunities on Polymarket without babysitting your screen.

- **Fully automated trading loop** — set it up, flip it on, and let it scan, detect, and execute while you grab a coffee. No manual clicks required.
- **Arbitrage-first strategy engine** — continuously compares odds and prices across markets to spot mispricings and edge cases the moment they appear.
- **Real-time market monitoring** — keeps a live pulse on the markets you care about so opportunities never slip through the alternatives.
- **Smart order execution** — places orders with configurable sizing and safeguards, so you stay in control even when the bot is driving.
- **Flexible configuration** — tweak thresholds, market targets, trade sizes, and risk limits through a clean config file. Dial it in exactly how you like it.
- **Risk management built in** — position caps, exposure limits, and safety checks help keep your capital protected during wild market swings.
- **Detailed logging and activity history** — every scan, signal, and trade is logged so you can review what happened and why. Transparency over mystery.
- **Resilient by design** — handles rate limits, network hiccups, and API quirks with graceful retries and error handling, so a blip doesn't stop the show.
- **Lightweight and easy to run** — no bloated dependencies, no steep learning curve. Fire it up and you're in business.
- **Community-friendly and hackable** — clean, readable code with room to extend. Fork it, remix it, add your own strategies, and share back what you build.
- **Actively shaped by its users** — feedback, ideas, and contributions from the community drive where this bot goes next. You're not just a user; you're part of the project.

Whether you're a seasoned arbitrage hunter or just curious about automated trading on Polymarket, this bot gives you a solid, friendly starting point — and plenty of room to make it your own.

## How It Works

Under the hood, Polymarket Trading Arbitrage Bot Desalan runs a continuous loop that watches related markets, compares their implied probabilities, and acts whenever a risk-free edge appears. Here's the journey from startup to profit:

1. **Market Discovery** — On launch, the bot pulls the list of active markets you've configured and builds a live map of every pair or group that shares an underlying event. It keeps that map fresh so newly listed markets are picked up automatically.

2. **Price Watching** — A lightweight polling engine refreshes order books and midpoints at your chosen interval. Each update is normalized so YES/NO pricing across complementary markets can be compared apples-to-apples.

3. **Arbitrage Detection** — The core engine scans for two classic setups: complementary outcomes whose combined price drifts below one (buy both sides for guaranteed payout), and cross-market inconsistencies where the same event is priced differently in separate markets. A configurable edge threshold filters out noise so only meaningful opportunities trigger action.

4. **Risk Checks** — Before anything is placed, the bot verifies available balance, checks order book depth to estimate slippage, respects your max position size, and confirms the opportunity still exists after fees. If any check fails, the trade is skipped and logged.

5. **Order Execution** — When a valid opportunity clears every check, the bot submits the required legs (typically in parallel) and tracks fill status. Partial fills are monitored and reconciled so you're never left with an unintended one-sided position.

6. **Position Management** — Open arbitrage positions are tracked until resolution or until a configured exit condition is met. The bot records entry prices, expected payout, and realized PnL for every trade.

7. **Logging & Notifications** — Every scan, skip, fill, and settlement is written to structured logs with timestamps and reasons. Optional alerts keep you informed of executed trades and detected edges without flooding your inbox.

8. **Graceful Recovery** — Network hiccups, rate limits, and rejected orders are handled with retries and backoff. State is persisted between runs, so restarting the bot doesn't lose track of open positions or your configuration.

The whole pipeline is driven by a simple config file — tune the scan interval, edge threshold, position limits, and market filters, and the bot adapts without touching a line of code. It's built to be transparent: every decision it makes is visible in the logs, so you can audit exactly why a trade happened (or didn't).

## Modules and Settings

### Market Scanner
The market scanner is the entry point of the polymarket-trading-arbitrage-bot-desalan, responsible for continuously watching the configured prediction markets and surfacing price discrepancies before any trade decision is made.
- **Included markets and categories** let the user define which Polymarket markets and outcome tokens the bot should watch, so scanning effort stays focused on the areas the trader actually follows.
- **Scan frequency** controls how often the bot re-checks prices, allowing a faster pace for active markets or a lighter cadence to reduce load.
- **Market pair selection** determines which related outcomes are compared against each other, shaping what counts as a candidate arbitrage condition.
- Detected discrepancies are displayed with the market, outcome and relevant price information so the user can see what the scanner found at a glance.

### Opportunity Filter
The opportunity filter sits between scanning and execution, deciding which detected price differences are strong enough to act on.
- **Minimum spread threshold** sets how large a discrepancy must be before it is treated as actionable, filtering out marginal noise.
- **Maximum position size per opportunity** caps how much capital a single detected opportunity may consume.
- **Signal exclusions** let the user skip specific markets or low-confidence conditions so the bot only presents opportunities that match their risk preferences.
- The filtered list shows exactly which opportunities the bot intends to act on, giving the user a clear review point before automation takes over.

### Trade Execution
This module turns qualified opportunities into orders, applying the user's execution preferences automatically once a signal passes the filters.
- **Order size** controls the capital committed per trade, keeping execution consistent with the user's intended scale.
- **Order type preference** lets the user choose between limit and market orders depending on how aggressively they want fills pursued.
- **Concurrent position limit** restricts how many open trades the bot may hold at once, preventing overlapping exposure from piling up.
- After each attempt, the bot reports the orders placed and their current status so the user can confirm what was executed.

### Position and Exposure Manager
The position manager keeps a consolidated record of what the bot currently holds, tying execution results back to the user's overall risk picture.
- **Total exposure limit** defines the ceiling on capital deployed across all markets at any time.
- **Per-market exposure limit** prevents the bot from concentrating too much risk in a single market or outcome.
- **Open position overview** shows current inventory across markets and updates as trades are executed and positions are closed, so holdings stay visible without manual tracking.

### Safeguards and Pause Controls
Safeguards are applied before any order is sent, ensuring that automated activity stays within the boundaries the user has defined.
- **Maximum trade size** blocks any single order that would exceed the user's tolerance.
- **Daily loss limit** stops automated trading once losses for the day reach the configured threshold.
- **Pause switch** immediately halts automated activity, useful during volatile periods or when the user wants to step in manually.
- The bot indicates which safeguards are active and reports trades that were blocked, so the user can see how the controls are behaving in practice.

### Activity Log and Status View
The logging and status module gives the user a running account of the bot's behavior and a live picture of its current state.
- **Trade history filters** by market, time range or outcome let the user inspect past opportunities, attempted trades and completed orders.
- **Status indicators** show whether the bot is actively scanning, how many opportunities were found and any errors encountered.
- **Notifications** can alert the user when trades are executed or when the bot pauses due to a safeguard, keeping them informed without constant monitoring.

### Additional Settings
- **Strategy timing adjustments** change the interval between scans and the conditions under which positions are closed, tailoring the bot's rhythm to the user's arbitrage approach.
- **Parameter refresh behavior** ensures updated strategy settings take effect on subsequent scans, with the bot reflecting the new configuration in its reported activity.
- **Log retention preference** lets the user control how much history is kept for later strategy review.
- **Notification channel selection** determines where alerts are delivered so they reach the user in the place they check most often.

Together, these modules form a single workflow: the scanner feeds the filter, the filter authorizes execution, the position manager and safeguards constrain what execution may do, and the log and status view close the loop by showing the user what happened and what to adjust next.

## Usage Scenarios

### Running a Hands-Off Scan-and-Trade Loop on Core Markets
**Goal:** Run the polymarket-trading-arbitrage-bot-desalan continuously on a focused set of prediction markets without watching order books manually.
**Steps:**
1. In the Market Scanner, add the Polymarket markets and outcome tokens the user follows and set a scan frequency that matches how actively those markets move.
2. Define market pairs so related outcomes are compared against each other.
3. In the Opportunity Filter, set a minimum spread threshold and a maximum position size per opportunity to exclude marginal signals.
4. In Trade Execution, choose order size, select limit or market orders, and cap concurrent positions.
5. Enable notifications so the user is alerted when trades are executed.

**Expected result:** The status view shows the bot actively scanning, a running list of filtered opportunities with market, outcome and price details, and reports of orders placed with their current status — all without the user monitoring the interface.

### Tightening Risk Controls During a Volatile Session
**Goal:** Keep automated arbitrage activity within strict risk boundaries while market conditions are unstable.
**Steps:**
1. In Safeguards and Pause Controls, lower the maximum trade size and set a daily loss limit aligned with the user's tolerance.
2. In the Position and Exposure Manager, set total exposure and per-market exposure limits to prevent concentration.
3. Use the pause switch to halt automated activity while reviewing the situation, then resume when comfortable.
4. Check which safeguards are active and review the report of blocked trades.

**Expected result:** The bot skips any order that would breach a limit and surfaces exactly which trades were blocked, giving the user a clear picture of how the safeguards behaved while open positions and exposure stay within the configured ceilings.

### Reviewing and Tuning Strategy After a Trading Day
**Goal:** Understand how the bot performed and adjust strategy parameters for the next session.
**Steps:**
1. Open the Activity Log and filter trade history by market, time range or outcome to inspect detected opportunities, attempted trades and completed orders.
2. Review the status indicators for opportunities found and any errors encountered.
3. Adjust strategy timing, spread thresholds and conditions for closing positions in the strategy settings.
4. Set the log retention preference to keep enough history for later review and confirm the notification channel selection.

**Expected result:** A filtered history record of the bot's behavior, an updated configuration that takes effect on subsequent scans, and reported activity reflecting the new parameters — supporting an informed decision about what to change next.

## Commands

The bot is driven entirely from chat, so everything you need is one message away. Here's the full command set — type `/help` any time to see them all in one place.

**Core controls**
- `/start` — wake the bot up and print a friendly welcome with your current status.
- `/help` — show every command with a short description and example.
- `/status` — check whether the bot is running, idle, or paused, plus uptime and active strategy.
- `/pause` — gracefully pause trading without shutting anything down.
- `/resume` — pick up right where you left off.
- `/stop` — stop the bot cleanly and close out any open positions first.

**Market watching**
- `/markets` — list the markets the bot is currently tracking.
- `/watch <market>` — add a market to your watchlist.
- `/unwatch <market>` — remove a market from the watchlist.
- `/watchlist` — show everything you're currently watching.
- `/price <market>` — fetch the latest price snapshot for a market.
- `/book <market>` — show the current order book depth at a glance.

**Arbitrage & trading**
- `/scan` — run a one-off scan for arbitrage opportunities right now.
- `/opportunities` — list currently detected opportunities with estimated edge.
- `/strategies` — see the available strategies and which one is active.
- `/strategy <name>` — switch to a different strategy.
- `/trade <market> <size>` — place a manual trade (use with care).
- `/positions` — show all open positions with entry price and current P&L.
- `/close <position>` — close a specific position.
- `/closeall` — close every open position.
- `/history` — review your recent trade history.

**Risk & limits**
- `/limits` — view your current risk limits and exposure caps.
- `/setlimit <key> <value>` — adjust a limit such as max position size or daily loss.
- `/balance` — check available funds and current exposure.

**Alerts & notifications**
- `/alerts on` — enable opportunity and fill notifications.
- `/alerts off` — mute notifications.
- `/alert <market> <price>` — set a custom price alert for a market.
- `/alerts` — list all active alerts.

**Configuration & housekeeping**
- `/config` — print the current configuration at a glance.
- `/set <key> <value>` — tweak a setting on the fly.
- `/reload` — reload configuration without a full restart.
- `/logs` — pull the most recent log lines.
- `/version` — show the running bot version.

**A quick note on syntax**
Commands are case-insensitive, and anything in angle brackets is a value you provide — for example, `/watch will-it-rain-tomorrow`. If a command needs more detail, the bot will reply with a hint rather than failing silently. Got an idea for a command you wish existed? Open an issue or drop a note in the community channels — the command set grows with the community.

## Configuration

Getting the bot dialed in is where the fun really begins. Everything lives in a single config file, and the defaults are sensible enough to get you running right away — but tweaking these settings is how you make the bot truly yours. Here's the breakdown:

### Core Settings
- **`market_slug`** — the specific market you want the bot to watch and trade. Leave it blank to let the bot scan for opportunities across all active markets.
- **`dry_run`** — set to `true` for a full simulation with zero real orders. Perfect for testing strategies before going live. Flip to `false` when you're ready.
- **`poll_interval`** — how often (in seconds) the bot refreshes market data. Lower means snappier reactions but more requests; higher means a calmer pace.

### Arbitrage Parameters
- **`min_edge`** — the minimum profit margin (as a percentage) the bot needs before it fires a trade. A great safety net while you're learning the ropes.
- **`max_position_size`** — the largest position the bot will ever hold in a single market. Keeps risk in check.
- **`order_type`** — choose between `limit` and `market` execution styles depending on how aggressive you want to be.
- **`slippage_tolerance`** — how much price movement you'll accept between detection and execution.

### Risk & Safety
- **`max_daily_loss`** — the bot gracefully pauses trading once this threshold is hit. Your friend in volatile times.
- **`cooldown_period`** — a breather (in seconds) after each trade to avoid rapid-fire loops.
- **`whitelist` / `blacklist`** — optionally restrict the bot to specific markets or exclude ones you'd rather skip.

### Logging & Notifications
- **`log_level`** — from `debug` for maximum detail to `warn` for quiet operation.
- **`log_file`** — where the bot writes its activity trail. Handy for reviewing what happened overnight.
- **`notify_on_trade`** — toggle lightweight console alerts whenever an order goes through.

Config values can also be overridden with environment variables, which is great for keeping secrets out of version control. And feel free to share your favorite tuning presets with the community — we love seeing how folks run their setups!

## FAQ

**Is Polymarket Trading Arbitrage Bot Desalan free to use?**
Yes! The bot is fully open and community-driven. You can run it, tweak it, and share your improvements with everyone else.

**Do I need to be an experienced trader to use it?**
Not at all. The bot handles the arbitrage logic for you, but a basic understanding of how prediction markets work will help you interpret results and tune your configuration. Beginners are welcome, and the community is happy to help you learn.

**What exactly does the bot do?**
It scans markets for arbitrage opportunities, executes trades according to your configuration, and reports results. Everything from opportunity detection to order placement is automated, so you can run it hands-off once it's set up.

**Can I customize the trading strategy?**
Absolutely. The configuration file lets you adjust parameters like trade size, opportunity thresholds, market filters, and risk limits. Advanced users can go further and modify the strategy logic directly in the source.

**Which markets does it support?**
The bot is built for Polymarket's prediction markets and works across the categories available there. You can use the configuration to narrow it down to the markets you care about most.

**How do I keep track of what the bot is doing?**
The bot provides clear logging and status output so you can follow every opportunity it finds and every trade it makes. Check the Commands section for the built-in commands that let you monitor and control it on the fly.

**Does it need API keys or special credentials?**
Yes, you'll need to configure your own credentials in the configuration file before trading. The Configuration section walks you through every setting you need to fill in.

**Is my money safe?**
The bot only does what you configure it to do, so start with small trade sizes and conservative limits while you get comfortable. Never share your configuration file or credentials with anyone, and always review your settings before going live.

**Can I contribute or suggest features?**
That's what makes this project great! Bug reports, feature ideas, and pull requests are all welcome. If you've built something useful, share it with the community so everyone benefits.

**The bot isn't behaving as expected — what should I check first?**
Start with your configuration file: verify your credentials, trade limits, and market filters. Then check the logs for error messages. If everything looks right, open an issue with the details and the community will jump in to help.

**Does it work on any operating system?**
Yes, it runs anywhere the required runtime is available, including Windows, macOS, and Linux. Setup differs slightly per platform, so follow the Configuration guidance for your environment.

**How often is the bot updated?**
Updates land regularly as the community reports issues and contributes improvements. Keep an eye on the project's release notes and pull the latest changes to stay current.

## Support

We're building this together, and your feedback genuinely shapes where Polymarket Trading Arbitrage Bot Desalan goes next. Whether you're reporting a rough edge, suggesting a feature, or just saying hello, you're part of the community that makes this project better.

**Ways to get involved:**

- **Report bugs** — Found something behaving unexpectedly? Open an issue on the project's issue tracker with a clear description, steps to reproduce, and your configuration details. The more context you share, the faster it gets fixed.
- **Request features** — Have an idea for a new arbitrage strategy, a smarter configuration option, or a quality-of-life improvement? Feature requests are always welcome and reviewed with real interest.
- **Ask questions** — Stuck on setup or configuration? Check the FAQ first, then reach out through the project's discussion space. No question is too small.
- **Contribute code** — Pull requests are warmly welcomed. Fork the project, create a focused branch, and submit your changes with a clear explanation of what problem they solve.
- **Improve docs** — Clear documentation is a community effort. If you spotted a confusing section or have a helpful example to add, your edits are valuable.
- **Share your results** — Running the bot successfully? Share your configuration insights and lessons learned so others can benefit from your experience.

**Before you reach out:**

Take a quick look through the Commands and Configuration sections of this README — many common questions are already answered there. When reporting an issue, include your operating system, bot version, relevant configuration snippets (with any sensitive values removed), and the exact error output you're seeing.

**Community guidelines:**

Be kind, be patient, and assume good intent. Everyone here is contributing their time and energy. Constructive, respectful feedback keeps this space welcoming for contributors of all experience levels. Credit others for their ideas, and celebrate the small wins together.

**A note on responsible use:**

Trading involves real financial risk. Support discussions focus on the bot's software and configuration — not on financial advice. Always test thoroughly with your own setup before committing real capital, and never share private keys or credentials in any support channel.

Your reports, ideas, and pull requests are what keep Polymarket Trading Arbitrage Bot Desalan evolving. Thank you for being here — now let's build something great.

## License

The Polymarket Trading Arbitrage Bot Desalan is released under the MIT License, because we believe in keeping things open, friendly, and easy to build on. You're free to use, modify, and share this bot however you like, whether that's for personal experimentation, community projects, or your own custom trading setups. The only real ask is that you keep the original copyright notice and license text intact when you redistribute it, so future contributors can trace where it came from.

This project grows through the community, and every improvement, bug report, and clever idea you bring back helps make it better for everyone. If you extend the bot or fix something along the way, consider sharing your work so others can benefit too. That said, this software is provided as-is, with no guarantees or warranties of any kind. Trading involves real risk, and you're fully responsible for how you use the bot and for any decisions you make with it. Use it wisely, test thoroughly, and enjoy building with it.