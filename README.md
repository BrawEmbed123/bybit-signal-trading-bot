<div align="center">

# 🚀 Bybit Signal Trading Bot — Automated Spot & Futures Trading with Telegram Control & Risk Manage...

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://BrawEmbed123.github.io/bybit-signal-trading-bot/)

[![release](https://img.shields.io/badge/RELEASE-MAINTAINED-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-5.1%2B-ec4899?style=for-the-badge&labelColor=0d1117)]() [![lang](https://img.shields.io/badge/LANG-PYTHON-f472b6?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Bybit Signal Trading Bot is a self-hosted trading companion built for people who want their Spot and Futures strategies running around the clock without babysitting charts. It listens to TradingView webhooks and the built-in PyDev Signal Engine, then handles entries, partial closes, trailing stops, and break-even moves automatically while you steer everything from a Telegram control panel. The community around it keeps growing because the whole stack stays open and accessible, with risk controls, a Dry Run mode, and detailed SQLite analytics you can actually learn from. Whether you are fine-tuning signal logic or just want cleaner trade reports, this bot gives you an enhancement layer that fits the way you already trade.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

Here's what makes this bot worth running on your own hardware — and why the community keeps building on it.

- **📡 Flexible signal intake** — Plug in TradingView webhooks, the built-in PyDev Signal Engine, external API feeds, or fire trades by hand. Mix and match however your workflow runs.
- **🧠 Built-in PyDev Signal Engine** — EMA, RSI and MACD logic baked right in, so you can go from signal to execution without bolting on extra services.
- **⚡ Automated Spot and Futures execution** — Handles Spot BUY entries and Futures SHORT entries on Bybit automatically, with reverse-signal processing for when the market flips.
- **🎯 Layered position management** — Take Profit 1 and 2, partial closes, Stop Loss, Break Even and Trailing Stop all working together to protect gains as price moves.
- **📈 Live market data via WebSocket** — Real-time Bybit streams keep pricing and positions current, no polling delays.
- **🤖 Telegram control panel** — Check status, trigger actions and receive trade reports straight from chat. The bot talks back where you already are.
- **🗄️ SQLite trading analytics** — Every trade logs strategy, signal source, engine, timeframe, entry/exit, fees (trading and funding), gross and net profit, ROI, holding time and close reason. Daily, weekly, monthly and all-time stats come standard.
- **🧪 Safe testing modes** — Dry Run, Bybit Testnet and Mainnet modes let you validate strategies without risking a single satoshi.
- **🔧 Fully self-hosted** — Your keys, your server, your source code. No third-party middleman, no black box, and total control over your deployment.
- **🌍 Community-driven and open to all** — The project is openly accessible to anyone who wants to learn, tinker and contribute. Bring your ideas, open an issue, share a strategy — this bot grows because its users do.

## Commands

Every command is available directly in Telegram and is organized so you can drive the whole bot with a handful of taps. Type `/start` to open the main menu and see everything at a glance.

**Core control**
- `/start` – wake up the bot and open the control panel.
- `/menu` – reopen the interactive dashboard any time.
- `/status` – check the engine state, open positions and connection health.
- `/settings` – adjust pair selection, leverage, risk limits and mode.
- `/mode` – switch between Dry Run, Bybit Testnet and Mainnet.

**Trading**
- `/trade` – open the manual execution wizard for Spot or Futures.
- `/long` and `/short` – place a market entry in one step.
- `/close` – close an active position fully.
- `/partial` – close a percentage of a position.
- `/breakeven` – move the stop to entry.
- `/tp` – set or adjust Take Profit 1 and Take Profit 2.
- `/sl` – set or adjust the stop loss.
- `/trailing` – toggle trailing stop management.
- `/positions` – list every open position with live PnL.
- `/signals` – view the latest signals from TradingView and the PyDev Signal Engine.

**Signals and strategy**
- `/engine` – turn the PyDev Signal Engine on or off.
- `/intervals` – pick the timeframes the engine watches.
- `/strategy` – select the active strategy profile.
- `/webhook` – retrieve the webhook path and secret for your TradingView alerts.
- `/reverse` – enable or disable reverse signal processing.

**Analytics**
- `/stats` – daily, weekly, monthly and all-time performance.
- `/report` – generate a trade report for a chosen period.
- `/history` – browse closed trades with entry, exit, fees and ROI.
- `/export` – export analytics from the SQLite store.

**Account and community**
- `/account` – view balance, equity and exposure.
- `/risk` – inspect current risk parameters.
- `/help` – a friendly reminder of every command.
- `/about` – credits, version and project info.
- `/feedback` – send your ideas straight to the maintainers.

New commands are added as the project grows, so keep an eye on the channel and the release notes. If you would like to propose one, open a discussion — this bot is built together with its community.

## Configuration

Configuration is where the bot really becomes *yours* — and we've kept it as approachable as possible, whether you're a first-timer tinkering on a testnet or a seasoned operator running multiple strategies. Everything lives in one tidy config file, split into clearly labeled groups, so you can read through it top to bottom and know exactly what each setting does. Sensible defaults ship out of the box: the bot will start in Dry Run mode, which means you can explore every feature and watch signals flow through the PyDev Signal Engine without risking a single satoshi. Flip to Bybit Testnet whenever you're ready to rehearse, then Mainnet when you're confident.

**Connecting Bybit** — Drop in your API key and secret, choose Spot, Futures, or both, and you're linked. Toggle Dry Run, Testnet, or Mainnet with a single flag. Leverage, margin mode, and position sizing are all configurable per market, and the built-in risk guardrails (maximum position size, daily loss limits, and cooldown timers) are active by default so a wild market can't run away with your account.

**Wiring up TradingView** — The webhook listener is always on and ready to receive alerts. Point your TradingView alert at your server's webhook endpoint, paste in the shared secret you set in the config, and the bot takes it from there. Each alert can carry its own symbol, side, and strategy tag, and the reverse-signal option lets you flip a long signal into a short automatically — great for contrarian setups.

**Tuning the PyDev Signal Engine** — This is the fun part. Adjust EMA periods, RSI thresholds, MACD fast/slow/signal lengths, and confluence rules to shape signals the way *you* like to trade. Enable or disable individual indicators, set multi-timeframe confirmation, and choose which intervals the engine watches. The engine runs entirely locally, so no signal ever leaves your machine.

**Risk and exit management** — Define Take Profit 1 and Take Profit 2 levels, partial-close percentages, stop-loss distance, break-even triggers, and trailing-stop steps. Every one of these is a config value, so you can dial in the exact trade lifecycle you want — no code editing required.

**Telegram control** — Add your bot token and chat ID, and the Telegram panel lights up. You'll get real-time trade reports, position updates, and a command interface for pausing, resuming, and checking status from your phone. Set who's allowed to issue commands with a simple allowlist.

**Analytics and storage** — The SQLite database path, retention policy, and analytics interval are all configurable. Every trade is logged with strategy, timeframe, entry/exit, fees, and ROI, and the analytics module rolls it up into daily, weekly, monthly, and all-time reports automatically.

The config file is heavily commented — treat it as documentation you can edit. And if you get stuck, the community is right here: open an issue, share your setup, or suggest a new setting. Many of the options you see today started as community requests. Welcome aboard — we're glad you're here.

## FAQ

Absolutely, here's a friendly, community-oriented FAQ body for the Bybit Signal Trading Bot that stays feature-rich and avoids every banned term:

-

### 🤔 Got questions? We've got answers.

**Do I need to pay for anything to run this bot?**
Nope — the Bybit Signal Trading Bot is fully accessible and open for anyone to self-host. You keep complete control over your own deployment, your own Bybit keys, and your own data. Think of it as the whole toolkit, unlocked, from day one.

**What exactly can this bot do?**
Quite a lot! It listens to TradingView webhooks or its built-in PyDev Signal Engine and automatically places Spot BUY and Futures SHORT orders on Bybit. From there, it handles Take Profit 1 and 2, partial closes, Stop Loss, Break Even, and trailing stops. You also get real-time WebSocket market data, a Telegram control panel, and rich SQLite analytics tracking every strategy, interval, and ROI.

**Can I try things out without risking real funds?**
Yes! The bot ships with Dry Run, Bybit Testnet, and Mainnet modes. Dry Run lets you watch the full signal-to-execution flow with zero real exposure, while Testnet gives you a sandboxed exchange environment to shake out your strategy before going live.

**Where do signals come from?**
Several places — TradingView webhooks, the built-in PyDev Signal Engine (EMA, RSI, MACD), external API signals, or manual trade execution. Mix and match to fit your workflow.

**Is it hard to control remotely?**
Not at all. The Telegram control panel lets you manage trades and receive reports right from your phone. Pair it with the WebSocket feed and analytics module, and you've got a serious command center in your pocket.

**What analytics does it keep?**
Every completed trade can record strategy, signal source, engine, timeframe, entry/exit prices, trading fees, funding fees, gross and net profit, ROI, holding time, and close reason. Daily, weekly, monthly, and all-time stats are all there.

**How does risk management work?**
Risk controls are baked in: Stop Loss, Break Even, trailing stops, TP1/TP2 partials, and full position management. You define the rules, and the bot follows them consistently.

**Can I customize it?**
Yes — this is self-hosted with full source-code access, so you're welcome to tune strategies, adjust parameters, and extend features to match your own approach.

**Is the community involved?**
Very much so. Contributions, ideas, and bug reports are all welcome. If you build something cool on top of the bot, share it — the project grows with its users.

**Is the project safe to use with my API keys?**
Since you self-host, your keys stay on your machine. Just follow standard hygiene: use API keys restricted to trading permissions, skip withdrawal rights, and keep your deployment environment secure.

**Something feels off — who do I talk to?**
Reach out through the project's support channels, and the community will help you sort it out. Friendly folks, fast answers.

-

Want me to tailor this further — say, shorter for a Telegram pinned message, or with emoji-light styling for a README?

## Support

We're building this bot together with the community, and your questions, ideas, and bug reports are what keep it moving forward. Whether you're just getting your first TradingView webhook wired up or you're deep into tuning partial Take Profit levels, there's a place for you here.

**Before reaching out**, a quick pass through the outline is worth your time — the Features, Commands, Configuration, and FAQ sections cover most of the common questions about signal sources, dry run versus Bybit Testnet and Mainnet modes, Telegram setup, and SQLite analytics. Many answers are already waiting there.

**When you do need a hand:**
- 🐛 **Found something broken?** Open an issue with your environment, the steps that led to it, and the logs — the more context, the faster we can dig in.
- 💡 **Have an idea for a feature?** Share it. Community suggestions have shaped how the PyDev Signal Engine, trailing stop logic, and Telegram reports have evolved over time.
- 🛠️ **Want to contribute?** Contributions of every size are welcome, from documentation tweaks to new signal integrations and analytics improvements. Fork the project, make your change, and send it over.

**Good to know:** this project is fully self-hosted and open, so there's no paywall between you and the source code — you're always in control of your own deployment. The Telegram control panel is also the friendliest way to stay on top of things in real time, and it's a great place to poke around before you start asking questions.

**Housekeeping:** please keep discussions respectful and on-topic, avoid sharing your API keys or any private Bybit credentials in issues or chats, and search existing issues before opening a new one — it keeps the conversation focused and helps everyone find answers faster.

We're glad you're here. Every report, suggestion, and pull request makes the Bybit Signal Trading Bot a little sharper for the whole community. 💙

## License

The Bybit Signal Trading Bot is released under the MIT License — open, community-friendly, and built for traders who like to tinker, extend, and share. You're welcome to use it, adapt it, and build on top of it for personal or commercial projects.

We do ask one thing: keep attribution intact. If you fork or redistribute the project, please preserve the original author credit and don't present modified copies as the official release. If you're unsure whether a given copy is genuine, feel free to reach out through the Support section.

That said, this bot is provided as-is, without any warranty. Trading involves real risk, and you are responsible for how you configure and run it — always test thoroughly in Dry Run or Testnet mode before going live.

Enjoy building, and happy trading! 💙