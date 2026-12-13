# Awesome Hyperliquid [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of apps, open-source tools, trading bots, AI and MCP servers, SDKs, data and infrastructure for Hyperliquid.

Hyperliquid is a layer 1 chain built around a fully on-chain order book (HyperCore) and an EVM (HyperEVM). This list covers what people build on it: trading front ends, bots, AI agents, analytics, developer tools and DeFi.

Every link was checked when it was added. Nothing here is financial advice, and a listing is not an endorsement. Crypto is a target for phishing: check a domain against the project's official X account or docs before you connect a wallet, and never share a seed phrase.

## Contents

- [Official Resources](#official-resources)
- [Trading Interfaces](#trading-interfaces)
- [Platform Bridges](#platform-bridges)
- [HIP-3 Markets](#hip-3-markets)
- [Spot and Token Launches](#spot-and-token-launches)
- [Trading Bots and Automation](#trading-bots-and-automation)
- [Copy Trading and Vaults](#copy-trading-and-vaults)
- [AI and MCP](#ai-and-mcp)
- [Analytics and Dashboards](#analytics-and-dashboards)
- [Tools and Utilities](#tools-and-utilities)
- [SDKs and Libraries](#sdks-and-libraries)
- [APIs, Data and Indexers](#apis-data-and-indexers)
- [HyperEVM Development](#hyperevm-development)
- [DeFi](#defi)
- [Wallets, Bridges and Onramps](#wallets-bridges-and-onramps)
- [Nodes and Validators](#nodes-and-validators)
- [Learning and Guides](#learning-and-guides)
- [Community](#community)

## Official Resources

### Websites and Apps

- [Hyperliquid](https://hyperliquid.xyz) - Project homepage with technology overview, news and links to official channels.
- [Hyperliquid app](https://app.hyperliquid.xyz) - Native web app for perps, spot, outcome markets, vaults, staking and EVM transfers.
- [Ecosystem apps](https://hyperliquid.xyz/apps) - Official directory of apps built on HyperCore and HyperEVM.
- [Status page](https://hyperliquid.statuspage.io) - Uptime and incident history for the frontend, L1 and API.
- [News](https://hyperliquid.xyz/news) - Press coverage and announcements collected on the official site.

### Documentation

- [Hyperliquid Docs](https://hyperliquid.gitbook.io/hyperliquid-docs) - Official docs for HyperCore, HyperEVM, trading, HIPs, nodes and the API.
- [Hyperliquid Improvement Proposals](https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips) - Specs for HIP-1 tokens, HIP-2 Hyperliquidity, HIP-3 builder perps and HIP-4 outcomes.
- [Support guide](https://hyperliquid.gitbook.io/hyperliquid-docs/support) - Official FAQ for deposits, withdrawals, liquidations, HyperEVM and scams.
- [Blog (Medium)](https://hyperliquid.medium.com) - Archive of team posts on HLP, the L1 design and latency; last post January 2024.

### Repositories

- [hyperliquid-dex](https://github.com/hyperliquid-dex) - Official GitHub organization with the Python SDK, node and reference code.
- [contracts](https://github.com/hyperliquid-dex/contracts) - Source of the legacy Arbitrum USDC bridge (Bridge2) contract.

### Social and Announcements

- [X: @HyperliquidX](https://x.com/HyperliquidX) - Official announcements account.
- [Discord](https://discord.gg/hyperliquid) - Official server for support, announcements, builder channels and governance proposals.
- [Telegram announcements](https://t.me/hyperliquid_announcements) - Official announcements channel.
- [X: @HyperFND](https://x.com/HyperFND) - Hyper Foundation account for governance proposals and foundation news.
- [X: @chameleon_jeff](https://x.com/chameleon_jeff) - Jeff Yan, co-founder of Hyperliquid Labs; linked from the docs.

### Foundation and Programs

- [Hyper Foundation](https://hyperfoundation.org) - Foundation that supports the network, holds the trademarks and runs delegation programs.
- [Bug bounty program](https://hyperliquid.gitbook.io/hyperliquid-docs/bug-bounty-program) - Foundation-run program paying up to 1M USDC for critical node and API bugs.
- [Audits](https://hyperliquid.gitbook.io/hyperliquid-docs/audits) - Zellic reports for the legacy bridge and links to Circle's audited contracts.
- [Brand kit](https://hyperliquid.gitbook.io/hyperliquid-docs/brand-kit) - Official logo files and Hyper Foundation trademark usage rules.

### Testnet

- [Testnet app](https://app.hyperliquid-testnet.xyz) - Testnet version of the app for trying features and deploying assets.
- [Testnet faucet](https://app.hyperliquid-testnet.xyz/drip) - Claims 1,000 mock USDC; needs a prior mainnet deposit from the same address.

## Trading Interfaces

Third-party front ends that place orders on Hyperliquid's order book. Most earn a builder fee on the trades they route.

### Web Frontends

- [Hypr Markets](https://app.hypr.markets/hyperliquid-white-label) - No-code white-label terminal: launch a branded front end with your own domain and builder fee.
- [Axiom](https://axiom.trade) - Multichain trading terminal whose perps tab routes orders to Hyperliquid.
- [Hyperdash](https://hyperdash.com) - Trading terminal and analytics platform with trader cohorts, copy trading and an API.
- [Insilico Terminal](https://insilicoterminal.com) - Free order and execution management terminal for active traders.
- [Based](https://based.one) - Self-custodial web and mobile app for perps, spot, stock perps and prediction markets.
- [pump.fun perps](https://pump.fun/perps) - Memecoin app with leveraged perps routed to Hyperliquid order books since Oct 2026.
- [Legend Trade](https://www.legend.trade) - Social, gamified trading app for perps and spot.
- [Borsa](https://www.borsa.cc) - Terminal for perps, HIP-3 and outcome markets with no-code strategy automation.
- [Miracle](https://www.miracletrade.com) - Web and mobile trading platform for perps on crypto and traditional assets.
- [Lit](https://www.lit.trade) - Terminal with on-chart orders, multi-chart layouts and aggregated HIP-3 markets.
- [Tread.fi](https://www.tread.fi) - Algorithmic execution terminal (TWAP and similar) for CEXs and DEXs.
- [Pear Protocol](https://www.pear.garden) - Pair-trading interface that opens long/short baskets as a single position.
- [Silhouette](https://silhouette.exchange) - Block-trading and RFQ layer for large orders, including xStocks spot.
- [Limits](https://limits.trade) - Execution tool with chase orders that keep a limit order at the top of the book.
- [Bullpen](https://bullpen.fi) - Desktop, mobile and Telegram terminal for perps, spot and prediction markets.
- [Nansen](https://nansen.ai/hyperliquid) - Onchain analytics platform with built-in perps trading and wallet labels.
- [GTR Trade](https://gtr.trade) - Real-time trading terminal for perps, spot and outcome markets.
- [Graphite](https://graphite.trade) - Charting and trading tool for every market, on web and mobile.
- [MMT](https://mmt.gg) - Orderflow terminal with footprint charts and liquidation maps that can also place trades.
- [Jumper](https://jumper.xyz) - LI.FI cross-chain swap app with a perps section executed on Hyperliquid.
- [DeFi Saver](https://defisaver.com) - DeFi position manager with perps trading and automation.
- [Sushi Perps](https://www.sushi.com/perps) - Sushi's perps page, executed on Hyperliquid order books.
- [HypurrTrade](https://hypurrtrade.live) - Execution tools with order-book-based entries, profit ladders and trailing stops.
- [Perpex](https://perpex.co) - Self-custodial web and mobile app with HIP-3 markets, wallet analysis and copy trading.

### Mobile Apps

- [fomo](https://fomo.family) - Social trading app with perps on crypto, stocks and commodities.
- [Liquid](https://www.liquid.trade) - Mobile app for perps, spot and outcome markets, also routing to Lighter.
- [Invo](https://www.invoapp.com) - Social trading app built around verifiable track records and perps.
- [Dexari](https://dexari.com) - Mobile trading wallet for perps with advanced order types.
- [Dreamcash](https://dreamcash.xyz) - Self-custodial app for perps, spot and stock markets on web, desktop and mobile.
- [Infinex](https://infinex.xyz) - Passkey-wallet crypto app with perps and spot routed to Hyperliquid.
- [Mass](https://mass.money) - Single app for perps, crypto, stocks and prediction markets.
- [Tria](https://app.tria.so) - Self-custody wallet for trading, yield and card spending, with perps.

### Telegram Bots

- [pvp.trade](https://pvp.trade) - Telegram bot for trading perps and spot inside group chats.
- [HypurrFun](https://hypurr.fun) - Telegram trading bot and launchpad for HyperCore spot tokens.
- [SOGO Terminal](https://sogoterminal.com) - Non-custodial Telegram terminal that trades through a trade-only agent key.
- [Hypertg](https://hypertg.com) - Telegram bot for perps with order review, TP/SL and wallet copying.
- [CopyHype](https://copyhype.family) - Telegram Mini App for copying traders or trading perps and prediction markets.
- [WhalePod](https://www.whalepod.trade) - Telegram bot that mirrors selected large traders into your own account.
- [Apexliquid](https://apexliquid.bot) - Telegram copy-trading bot that follows tracked profitable wallets.

### Aggregators

- [Defi App](https://app.defi.app) - Cross-chain app whose perps aggregator executes on Hyperliquid.
- [VOOI](https://vooi.io) - Perp aggregator routing across Hyperliquid, Lighter, Aster, trade.xyz and others.
- [Mozi](https://www.mozi.finance) - Dashboard for trading perps across several DEXs from one place.
- [HyperDex](https://hyperdex.app) - Tokenized-asset marketplace with a perps aggregator across Hyperliquid and Lighter.
- [Tradoor](https://tradoor0.xyz) - Perp aggregator interface for perps and outcome markets.

### Open-Source Clients

- [Hyperopen](https://github.com/thegeronimo/hyperopen) - Open-source trading client with portfolio tearsheets and vault analytics.
- [HypeTerminal](https://github.com/vipineth/hypeterminal) - Lightweight open-source client for perps, spot and HIP-3 dexes with agent-wallet signing.
- [Kerosene](https://github.com/nilesjarvis/kerosene) - GPU-accelerated desktop trading terminal in Rust that signs with a local agent key.

## Platform Bridges

Connect trading platforms and alerts that traders already use to a Hyperliquid account.

### TradingView Alerts and Webhooks

- [Katoshi](https://katoshi.ai) - Automation platform that runs strategies from webhooks and TradingView alerts.
- [TV-Hub](https://www.tv-hub.org) - Executes TradingView alerts and Telegram signals as orders, plus DCA and grid bots.
- [WunderTrading](https://wundertrading.com/en/hyperliquid-trading-bot) - Multi-exchange bot platform with TradingView signal bots, grid and DCA.
- [Altrady](https://www.altrady.com/exchanges/hyperliquid) - Multi-exchange terminal with TradingView webhook signals and bots.
- [tradingview-alert-connector](https://github.com/junta/tradingview-alert-connector) - Self-hosted, noncustodial bridge from TradingView alerts to perp DEXs.
- [HyperTrade](https://github.com/davassi/hypertrade) - Self-hosted server that turns TradingView alerts into orders, with auth and IP allowlist.

### Desktop and Pro Platforms

- [Quantower](https://help.quantower.com/quantower/connections/connection-to-hyperliquid) - Multi-asset desktop platform with a native connector that signs via an agent wallet.
- [MetaScalp](https://metascalp.io) - Desktop scalping terminal with Hyperliquid perps and spot.
- [Moonbot](https://moonbot.pro) - Desktop terminal for manual and automated trading with TradingView and Telegram hooks.
- [MoonTrader](https://www.moontrader.com) - Desktop trading terminal with manual and automated scalping tools.
- [Tealstreet](https://docs.tealstreet.io/docs/connect/hyperliquid) - Crypto trading terminal that connects through an agent wallet API key.
- [StockSharp connector](https://stocksharp.com/en/store/hyperliquid/) - Connector for the StockSharp .NET trading platform and API.

### MetaTrader

- [HYPR Bridge](https://app.hypr.markets/mt5-hyperliquid-bridge) - MetaTrader 5 Expert Advisor and server bridge that trade a Hyperliquid account through a trade-only key.
- [Gold-i MatrixNET](https://www.gold-i.com/hyperliquid-node-hosting) - Institutional FIX bridge that streams Hyperliquid liquidity into MT5 and broker platforms.

## HIP-3 Markets

Builder-deployed perpetual markets (HIP-3): stocks, indices, commodities and more, each run by its own deployer.

### Deployers and Venues

- [trade.xyz](https://app.trade.xyz) - Deployer of the xyz dex: stocks, indices, commodities, FX and pre-IPO perps.
- [Entropy](https://entropy.io) - Deployer of the io dex: equities, indices and pre-IPO markets such as OpenAI.
- [Paragon](https://paragon.trade) - Deployer of the para dex: rates, sector baskets, stocks and crypto-dominance perps.
- [Markets.xyz](https://markets.xyz) - Kinetiq's HIP-3 venue; its mkts dex has one live market (BVIV).

### Explorers and Trackers

- [Hypr Markets market pages](https://app.hypr.markets/markets) - Funding history, leverage, fees and 30-day volume for busy crypto and HIP-3 perps.
- [HypurrScan HIP-3](https://hypurrscan.io/hip3) - Explorer page for HIP-3 dexes and markets, with a perp-deploy tool.
- [ASXN HIP-3](https://hyperscreener.asxn.xyz/hip3markets/overview) - HIP-3 overview with volume, open interest and per-market analytics.
- [Allium HIP-3](https://hyperliquid.allium.so/hip3) - HIP-3 dashboard on Allium's free Hyperliquid data portal.
- [Coinperps HIP-3 statistics](https://www.coinperps.com/learn/hyperliquid-hip-3-statistics) - Volume, open interest, deployer share and incident history for HIP-3.
- [Hype Funding](https://hypefunding.app) - Funding-rate dashboard for main and HIP-3 perps, with history and price context.
- [AlphaYou stocks](https://alphayou.net/hyperliquid/stocks) - Stock perps with funding and the positions tracked traders hold.
- [The Block Data](https://www.theblock.co/data/hyperliquid) - Charts on volume and open interest, including HIP-3 open interest by dex.
- [Hyperliquid Guide HIP-3 registry](https://hyperliquidguide.com/markets/hip-3) - Registry of live HIP-3 markets by builder, with volume, open interest, funding and status.
- [Hyperliquid Guide earnings calendar](https://hyperliquidguide.com/markets/earnings) - Earnings dates for US stocks with Hyperliquid perps, with past perp moves around each report.

### Docs and Guides

- [HIP-3 specification](https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-3-builder-deployed-perpetuals) - Deployer staking, oracle duties, settlement and fee split for builder-deployed perps.
- [HIP-3 deployer actions](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/hip-3-deployer-actions) - API reference for registering assets, setting oracles and managing a HIP-3 dex.
- [trade.xyz docs](https://docs.trade.xyz) - Oracle pricing, market sessions, discovery bounds and specs for xyz markets.
- [Entropy docs](https://docs.entropy.io) - Equity oracle mechanics and pre-IPO settlement rules for io markets.
- [Paragon docs](https://docs.paragon.trade) - Market specs and off-hours pricing for para markets.

## Spot and Token Launches

HIP-1 tokens, HIP-2 liquidity and the tools around spot deploys.

### Official

- [HIP-1 specification](https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-1-native-token-standard) - Native token standard, spot order books and the 31-hour ticker Dutch auction.
- [HIP-2 specification](https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-2-hyperliquidity) - Hyperliquidity, the protocol market-making strategy that seeds new spot books.
- [Deploying HIP-1 and HIP-2 assets](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/deploying-hip-1-and-hip-2-assets) - API steps for registering a token, genesis balances and Hyperliquidity.
- [Spot deploy frontend checks](https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/frontend-checks) - Client-side validation rules for spot deployment parameters.
- [Spot deploy UI](https://app.hyperliquid.xyz/deploySpot) - Official interface for bidding in the ticker auction and deploying a spot token.

### Launchpads

- [Alt Fun](https://alt.fun) - Launchpad for coins backed by Hyperliquid perp positions.
- [Chainzy](https://chainzy.io) - Trading terminal and launchpad for HyperCore and HyperEVM tokens, on web and Telegram.
- [SpinUp](https://www.spinup.zone/meme) - HyperEVM meme launchpad with its own DEX and liquid staking.

### Tokenized Stocks on Spot

- [xStocks](https://xstocks.fi) - Tokenized stocks and ETFs from Kraken's parent, several listed as HyperCore spot pairs.
- [EQX](https://www.eqxlabs.io) - Share-backed US stock and ETF tokens issued as HIP-1 spot assets.

### Trackers and Tools

- [ASXN auctions](https://hyperscreener.asxn.xyz/auctions) - Spot ticker auction history, gas paid per token and auction revenue.
- [GeckoTerminal HyperCore](https://www.geckoterminal.com/hyperliquid/pools) - Price and pool tracker for HyperCore spot pairs.
- [DEX Screener Hyperliquid](https://dexscreener.com/hyperliquid) - Charts and new-pair feed for HyperCore spot tokens.
- [HIP-1 deployment calculator](https://github.com/0xkaz/hyperliquid-hip-1-deployment-calculator) - Validator and budget calculator for HIP-1 deployment parameters.

## Trading Bots and Automation

Run bots from an API wallet, which can trade but cannot withdraw, never from your main key. See [Official API and Data](#official-api-and-data).

### Frameworks

- [Hummingbot](https://hummingbot.org/exchanges/hyperliquid/) - Market-making and arbitrage framework with spot and perp connectors, including vault trading.
- [CCXT](https://docs.ccxt.com/#/exchanges/hyperliquid) - Unified multi-exchange trading library (JS/TS, Python, PHP, C#, Go) with a Hyperliquid adapter.
- [Freqtrade](https://www.freqtrade.io/en/stable/exchanges/#hyperliquid) - Strategy bot with backtesting and hyperopt; supports spot and futures via CCXT.
- [NautilusTrader](https://nautilustrader.io/docs/latest/integrations/hyperliquid/) - Rust-native event-driven trading engine with a Hyperliquid integration adapter.
- [OctoBot](https://www.octobot.cloud/en/guides/octobot-partner-exchanges/hyperliquid) - Grid, DCA, AI and TradingView strategy bot with a Hyperliquid exchange tentacle.
- [Passivbot](https://github.com/enarjord/passivbot/blob/master/docs/hyperliquid_guide.md) - Grid-style perpetual futures market-making bot with a dedicated Hyperliquid setup guide.
- [Jesse](https://docs.jesse.trade/docs/supported-exchanges) - Python strategy research and trading framework that lists Hyperliquid for live trading.
- [hftbacktest](https://github.com/nkaz001/hftbacktest/tree/master/examples/hyperliquid) - Tick-level HFT and market-making backtester with a Hyperliquid data collector and examples.

### Strategy Bots

- [hyperliquid_rust_bot](https://github.com/0xNoSystem/hyperliquid_rust_bot) - Self-hosted Rust trading terminal with a Rhai scripting engine, backtester and indicator bots.
- [keitaj/hyperliquid-bot](https://github.com/keitaj/hyperliquid-bot) - Python bot with seven strategies, including grid and market making, and HIP-3 DEX support.
- [HyperLiquidAlgoBot](https://github.com/SimSimButDifferent/HyperLiquidAlgoBot) - Node.js indicator bot (Bollinger, RSI, ADX) with a backtester and risk manager.
- [Markov Polo](https://github.com/JoaoSilvaIT/Markov-Polo) - Rust research and execution stack for perps using hidden Markov models.
- [dio-domains](https://github.com/malciller/dio-domains) - OCaml 5 multicore trading engine with venue integrations for Kraken, Hyperliquid and Lighter.
- [hyperliquid-trading-bot (Chainstack)](https://github.com/chainstacklabs/hyperliquid-trading-bot) - Extensible grid trading bot with testnet defaults, risk controls and learning examples.

### Market Making

- [basic_adding.py (official example)](https://github.com/hyperliquid-dex/hyperliquid-python-sdk/blob/master/examples/basic_adding.py) - Reference liquidity-providing loop from the official Python SDK examples.
- [OctoBot Market Making](https://github.com/Drakkar-Software/OctoBot-Market-Making) - Market-making strategy software built on OctoBot, with Hyperliquid among supported exchanges.
- [hyperliquid-hip-4](https://github.com/chainstacklabs/hyperliquid-hip-4) - Learning examples and a passive market-maker bot for HIP-4 outcome markets.
- [hyperliquid-mm-example](https://github.com/volmexfinance/hyperliquid-mm-example) - HIP-3 market-making examples for Volmex's BVIV perp, using the Python SDK and Hummingbot.
- [hyperliquid-market-maker-bot](https://github.com/zer0cache/hyperliquid-market-maker-bot) - Go market-making bot quoting around a VWAP anchor on standard and HIP-3 perps.

### Arbitrage and Funding

- [Funding rate arbitrage and vaults (Hummingbot)](https://hummingbot.org/blog/funding-rate-arbitrage-and-creating-vaults-on-hyperliquid/) - Guide to running funding-rate arbitrage and operating a vault with Hummingbot.
- [Funding rate arbitrage guide (Chainstack)](https://docs.chainstack.com/docs/hyperliquid-funding-rate-arbitrage) - Python walkthrough of spot-perp funding capture: sizing, entry and expected returns.
- [funding-arb-bot](https://github.com/Gajesh2007/funding-arb-bot) - TypeScript market-neutral funding arbitrage bot between Hyperliquid and Lighter.
- [DELTA_NEUTRAL_HYPERLIQUID_PERP_SPOT](https://github.com/djienne/DELTA_NEUTRAL_HYPERLIQUID_PERP_SPOT) - Node.js bot that collects funding by holding long spot against a short perp.
- [funding-arb](https://github.com/counterfactual5/funding-arb) - Cross-venue funding arbitrage engine (cash-and-carry and perp spreads) with a dashboard.
- [Liminal](https://liminal.money/) - Delta-neutral yield vaults that capture Hyperliquid funding through spot and perp legs.

### Signal and Alert Bots

- [hyperliquid-telegram-bot](https://github.com/SitoCH/hyperliquid-telegram-bot) - Telegram bot that watches a wallet, reports fills and runs periodic Wyckoff or LLM analysis.
- [Hyperliquid Discord Trading Bot](https://github.com/Sakaar-Sen/Hyperliquid-Trading-Bot) - Discord bot for manual orders and a simple automated strategy with a screener.
- [funding-radar](https://github.com/Flotapponnier/funding-radar) - Telegram bot that flags funding-rate divergences between Hyperliquid and six other venues.
- [Signalview](https://www.signalview.xyz/) - Hosted AI agents that trade backtested perp signals through trade-only API wallets.
- [Cornix](https://cornix.io/) - Signal-following and TradingView automation platform that lists Hyperliquid among exchanges.

### Liquidation and Risk Monitoring

- [PerpGuard](https://perpguard.com/) - Trims leveraged positions before liquidation using a trade-only agent wallet.
- [hl-notify](https://github.com/xvca/hl-notify) - Telegram bot that reports fills, liquidations, funding and transfers for watched wallets.
- [hyperliquid-trader-tracker](https://github.com/KonScanner/hyperliquid-trader-tracker) - Rust Telegram bot that messages you when a followed wallet opens or closes positions.
- [hl-alert (QuickNode)](https://github.com/quicknode/grpc-hl-liquidations-alerts) - Rule-based liquidation alerts to Discord from QuickNode's Hyperliquid gRPC trade stream.

### Hosted Bot Platforms

- [3Commas](https://3commas.io/hyperliquid-trading-bot) - Multi-exchange DCA, grid and signal bots connected through trade-only API wallets.
- [Bitsgap](https://bitsgap.com/crypto-trading-bot/hyperliquid) - Multi-exchange platform with grid, DCA and combo bots for Hyperliquid futures.
- [goodcryptoX](https://goodcrypto.app/hyperliquid-trading-bot/) - Trading app with grid, DCA, trailing and TradingView-driven bots for Hyperliquid.
- [Gainium](https://gainium.io/hyperliquid) - DCA and grid bots plus trailing stops, connected through an agent wallet.
- [Coinrule](https://coinrule.com/) - Rule-based no-code bot builder that lists Hyperliquid among supported venues.
- [Veles](https://veles.finance/en/) - Automated bot platform listing Hyperliquid alongside major centralised exchanges.
- [Finestel](https://finestel.com/venues/hyperliquid/) - Multi-account execution, TradingView and signal bots, and a trade copier for Hyperliquid.

## Copy Trading and Vaults

### Official

- [Vaults](https://app.hyperliquid.xyz/vaults) - Browse, deposit into and withdraw from protocol and user vaults, including HLP.
- [HLP vault](https://app.hyperliquid.xyz/vaults/0xdfc24b077bc1425ad1dea75bcb6f8158e10df303) - Protocol vault that runs market making and liquidations, with community deposits.
- [Leaderboard](https://app.hyperliquid.xyz/leaderboard) - Public trader ranking by PnL, ROI and volume over several time windows.
- [Vaults docs](https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/vaults) - Official docs for the HyperEVM-based vault model built on CoreWriter and precompiles.
- [Protocol vaults](https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/vaults/protocol-vaults) - Official explanation of HLP and other protocol-run vaults.
- [HyperCore vaults (legacy)](https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/vaults/hypercore-vaults-legacy) - Docs for the original HyperCore vaults, with leader and depositor guides.

### Copy Trading Platforms

- [HyperDash Copytrade](https://hyperdash.com/copytrading) - Ranks traders by a copy score and mirrors chosen wallets from an analytics terminal.
- [HyperX](https://hyperx.trade/) - Smart-money tracking, trader analysis and one-click copy trading.
- [Arco](https://arco.so/) - Screener of active traders with automated trade mirroring.
- [Dexly](https://dexly.trade/) - Self-custodial mobile app for perps, spot and HIP-3 markets with copy trading.
- [Farao](https://getfarao.com/) - Social copy-trading mobile app with crypto and stock perps settled on Hyperliquid.
- [WakeTrades](https://waketrades.com/) - Subscription copy-trading service with a Telegram bot, API and MCP server.
- [Hypertg](https://hypertg.com/copy-trading/) - Telegram bot that copies a wallet at fixed margin per trade and closes when it exits.
- [Hypercopy](https://hypercopy.xyz/) - In-browser copy trader that runs on your own API wallet and stops when the tab closes.

### Open-Source Copy Bots

- [Hyperliquid Copy Trader](https://github.com/MaxIsOntoSomething/Hyperliquid_Copy_Trader) - Python bot that mirrors a target wallet in real time with proportional sizing and dry-run mode.
- [copytrading-agent](https://github.com/Gajesh2007/copytrading-agent) - TypeScript agent that mirrors a leader's fills with leverage and notional caps.
- [Hyperscalper](https://github.com/jestersimpps/hyperliquid-copytrader) - Node copy-trading bot with multi-account support, limit-order entries and a live dashboard.
- [HL Wallet Analyzer](https://github.com/Lindagrey/hyperliquid-copy-trader) - Self-hosted whale tracker with wallet rating and paper or live copy trading.
- [Hyperliquid follow toolbox](https://github.com/picasso250/hyperliquid-bot) - Chinese-language Python scripts for following a wallet and a BTC trend strategy.

### Vault Analytics

- [VaultVision](https://vaultvision.tech/vaults/scanner) - Vault scanner with risk scores, drawdown, TVL, flows, deposit status and a public JSON API.
- [Trading Strategy vaults](https://tradingstrategy.ai/vaults/chains/hyperliquid) - Compares listed Hyperliquid vaults by APY, TVL and risk with per-vault pages.
- [CoinGlass Hyperliquid vaults](https://www.coinglass.com/hyperliquid-vaults) - HLP and user-vault performance and liquidity data.
- [DefiLlama HLP](https://defillama.com/protocol/hyperliquid-hlp) - HLP TVL, APY and income statement history.
- [HyperLiquid Vault Analyzer](https://github.com/Aditya-dom/Hyperliquid_vault_analysis) - Streamlit app computing Sharpe, Sortino and drawdown across vaults, refreshed daily.

### Vault Managers and Tokenized Vaults

- [Growi Finance](https://growi.fi/) - Quant manager behind the Growi HF vault, running mean-reversion strategies across perps.

## AI and MCP

Model Context Protocol servers, agents and AI tools for Hyperliquid. A server that can trade needs a key: give it an API wallet with limits, not your main wallet's private key.

### MCP Servers

- [Hypr Markets MCP](https://app.hypr.markets/mcp) - Remote MCP server that builds and publishes a white-label terminal; it has no trading tools.
- [perp-cli](https://github.com/hypurrquant/perp-cli) - Multi-venue perps CLI with a stdio MCP server that can trade, bridge and run bots.
- [pathiel](https://github.com/Julian-dev28/pathiel) - Claude Code plugin and stdio MCP servers: research without a key, bracket orders with an API wallet.
- [hyperliquid-mcp-server (caiovicentino)](https://github.com/caiovicentino/hyperliquid-mcp-server) - Python MCP server for trading and account data, with Portuguese docs; needs a private key.
- [hyperliquid-mcp (edkdev)](https://github.com/edkdev/hyperliquid-mcp) - Python stdio MCP server on the official SDK; places orders and manages vaults with a key.
- [hyperliquid-mcp (GigabrainGG)](https://github.com/GigabrainGG/hyperliquid-mcp) - FastMCP server for perps and spot orders, leverage and account data via a private key.
- [hyperliquid-mcp (dnntminh)](https://github.com/dnntminh/hyperliquid-mcp) - Python MCP server (stdio, HTTP or SSE) for trading and transfers; read-only without a key.
- [0xArchive MCP](https://github.com/0xArchiveIO/0xarchive-mcp) - Hosted read-only MCP for current and historical books, trades, funding and liquidations.
- [Coinversa Pulse MCP](https://github.com/Coinversaa/mcp-server) - Read-only MCP with 100+ tools on wallets, cohorts, builder analytics and HIP-4 markets.
- [Ironflow MCP](https://github.com/ironflowsh/hyperliquid-mcp-quickstart) - Hosted keyless MCP for trades, funding, liquidation map, wallet PnL and read-only SQL.
- [Bitquery Hyperliquid MCP](https://docs.bitquery.io/docs/mcp/hyperliquid/) - Hosted read-only MCP with 29 tools for markets, funding, liquidations, vaults and SQL.
- [Hydromancer MCP](https://github.com/joshavenue/Hydromancer-MCP) - Read-only stdio MCP for the Hydromancer API: wallets, top traders, markets and liquidations.
- [LiqFlow MCP](https://github.com/liqflow-llc/liqflow-mcp) - Hosted read-only MCP for liquidation levels, whale positions, trader cohorts and funding.
- [Allium Hyperliquid tools](https://docs.allium.so/ai/mcp/tools-reference/hyperliquid) - Hosted MCP tools that proxy info API calls, fills and order books without per-IP limits.
- [Chainstack MCP](https://chainstack.com/ship-faster-with-hyperliquid-mcp/) - Hosted MCP for Chainstack's Hyperliquid node methods and documentation, no local install.
- [VOOI MCP](https://github.com/vooi-app/mcp) - Remote MCP to route perp orders and run funding arbitrage across Hyperliquid and other DEXs.
- [Keel](https://github.com/keel-trade/keel-trade) - CLI and MCP server (stdio or hosted) to compose and backtest strategies on Hyperliquid history.
- [Oku CLI](https://github.com/oku-trade/oku-cli) - Go CLI and MCP server for Oku swaps, bridges and perps; trade tools are opt-in.
- [GDEX skills and MCP](https://github.com/GemachDAO/gdex-skill) - Agent skills, TypeScript SDK and MCP server for the GDEX terminal, incl. perps and copy trading.
- [fractrade-hl-simple](https://github.com/fractrade-xyz/fractrade-hl-simple) - Python client with a stdio MCP server; trading is off by default and capped by per-account limits.
- [hyperliquid-mcp (kitsune-de)](https://github.com/kitsune-de/hyperliquid-mcp) - Small read-only stdio MCP for markets, funding, order books, candles and wallet positions.
- [hlmcp (microstructure)](https://github.com/Eugene2710/hyperliquid_marketmicro_mcp) - Read-only stdio MCP that computes order-book microstructure and execution-quality signals.
- [Liquidiction MCP](https://github.com/Liquidiction/liquidiction-mcp) - Read-only stdio MCP for HIP-4 prediction markets: odds, order books, candles and positions.
- [mcp-pear](https://github.com/MarvelNwachukwu/mcp-pear) - Unofficial MCP for Pear Protocol pair trades; write tools are opt-in and keys stay with Pear.
- [paper-exchange](https://github.com/nirholas/paper-exchange) - Paper-trading MCP exchange for agents using live prices: perps, stops and liquidation, no wallet.
- [Hyperliquid WhaleAlert MCP](https://github.com/kukapay/hyperliquid-whalealert-mcp) - Read-only MCP that lists positions over $1M notional, using a CoinGlass API key.
- [Hyperliquid Guide MCP](https://hyperliquidguide.com/guides/trading/hyperliquid-mcp-server) - Read-only-by-default MCP server with capped, testnet-first order tools; sets the site's referral code.
- [cryptofeed402](https://cryptofeed402.site) - Hosted keyless MCP for Hyperliquid funding, open interest and HIP-3 stock perps, paid per call.

### AI Agents and Frameworks

- [Hermes Agent Hyperliquid skill](https://hermes-agent.nousresearch.com/docs/user-guide/skills/optional/blockchain/blockchain-hyperliquid) - Optional Hermes Agent skill for read-only market data, account history and trade review.
- [senpi-skills](https://github.com/Senpi-ai/senpi-skills) - Open-source skills and 140+ strategy templates that Senpi trading agents run.
- [NOFX](https://github.com/NoFxAiOS/nofx) - Self-hosted AI trading terminal where LLM agents trade on several venues incl. Hyperliquid.
- [nof0](https://github.com/wquguru/nof0) - Open-source reproduction of the Alpha Arena setup for running and comparing LLM trading agents.
- [Nocturne](https://github.com/Gajesh2007/ai-trading-agent) - LLM trading loop that reads TAAPI indicators, checks account health and places perp orders.
- [LLM-trader-test](https://github.com/kojott/LLM-trader-test) - Alpha Arena-style LLM paper-trading bot with optional live execution on Hyperliquid.
- [perpad](https://github.com/nirholas/perpad) - LLM perp agents behind a deterministic risk engine, with a hash-chained journal and paper mode.
- [MetaMask Agent Wallet perps](https://docs.metamask.com/agent-wallet/guides/trade-perpetuals/) - Agent wallet CLI whose mm perps commands let AI agents open, adjust and close perps.
- [Cobo Agentic Wallet vault recipe](https://www.cobo.com/agentic-wallet/recipes/hyperliquid-vault-strategy) - Agent wallet recipe for creating, trading and managing vaults under policy limits.
- [Hyper Alpha Arena](https://github.com/HammerGPT/Hyper-Alpha-Arena) - LLM-driven perp trading platform for Hyperliquid and Binance futures.

### LLM Tools and Docs

- [Hyperliquid docs llms.txt](https://hyperliquid.gitbook.io/hyperliquid-docs/llms.txt) - Machine-readable index of the official docs; llms-full.txt holds the full text.
- [Hyperliquid docs MCP](https://hyperliquid.gitbook.io/hyperliquid-docs/~gitbook/mcp) - Remote MCP server with a search tool over the official documentation.
- [@nktkas/hyperliquid docs for LLMs](https://nktkas.gitbook.io/hyperliquid/llms.txt) - An llms.txt file and docs MCP server for the @nktkas/hyperliquid TypeScript SDK.
- [QuickNode Hyperliquid llms.txt](https://www.quicknode.com/docs/hyperliquid/llms.txt) - An llms.txt index of QuickNode's HyperCore and HyperEVM API docs.
- [Chainstack Hyperliquid llms.txt](https://docs.chainstack.com/reference/hyperliquid/llms.txt) - An llms.txt index of Chainstack's Hyperliquid node API reference.
- [Context7: Hyperliquid Python SDK](https://context7.com/hyperliquid-dex/hyperliquid-python-sdk) - Python SDK docs and code snippets indexed for coding assistants through Context7.
- [QuickNode blockchain-skills](https://github.com/quiknode-labs/blockchain-skills) - Coding-agent skills for QuickNode APIs, with a HyperCore and Hyperliquid reference.
- [OKX Hyperliquid plugin skill](https://github.com/okx/plugin-store/tree/main/skills/hyperliquid-plugin) - Agent skill and Rust CLI for perps and spot orders, Arbitrum deposits and account transfers.
- [HyperClaw](https://github.com/zoan37/hyperclaw) - AgentSkills skill for trading native and HIP-3 perps, with a caching proxy against rate limits.
- [senpi-plugin](https://github.com/Senpi-ai/senpi-plugin) - Plugin for Claude Code, ChatGPT, Codex and Cursor that connects to your Senpi agent.
- [Ironflow agent skill](https://github.com/ironflowsh/hyperliquid-history-liquidations-skill) - Agent skill and Claude Code/Cursor plugins for history, liquidations and SQL via Ironflow MCP.
- [OpenFinance skills](https://github.com/openfinance-tech/skills) - Agent skills for researching and trading perps and spot through the hosted OpenFinance MCP.

### AI Trading Platforms

- [Senpi](https://senpi.ai) - Hosted AI agents that trade perps from plain-language strategies or ready-made templates.
- [Cod3x](https://cod3x.org) - Platform for deploying agent-run perp strategies with monitoring and risk management.
- [Superior Trade](https://superior.trade) - Turns plain-language strategy ideas into backtested agents that trade live on Hyperliquid.
- [Shekel](https://shekel.xyz) - No-code builder to backtest, paper-trade and run AI agents on perps, with MCP control.
- [DXAP](https://www.dxap.ai) - Turns a written strategy into an AI agent that trades your account within set limits.
- [Wayfinder](https://wayfinder.ai) - Non-custodial AI agent that researches and trades perps, Polymarket and onchain assets.
- [VelvetX](https://www.velvet.capital) - Social trading app with an AI copilot; leveraged perps are routed through Hyperliquid.
- [Gambit](https://www.gambit.trading) - AI research desk that surfaces funding and open-interest trade ideas with evidence.

## Analytics and Dashboards

### Explorers

- [Hyperliquid Explorer](https://app.hyperliquid.xyz/explorer) - Official HyperCore explorer for blocks, transactions and addresses.
- [HypurrScan](https://hypurrscan.io) - HyperCore explorer with pages for HIP-1 auctions, HIP-3 dexs, builders, TWAPs and staking.
- [Hydromancer Explorer](https://hydromancer.xyz/explorer) - HyperCore explorer from Hydromancer; flowscan.xyz now redirects here.
- [HyperEVMScan](https://hyperevmscan.io) - Etherscan-family block explorer for HyperEVM.
- [Hyperscan](https://hyperscan.com) - HyperEVM explorer covering blocks, tokens, CoreWriter actions and Core-EVM transfers.
- [Hyperliquid testnet explorer](https://app.hyperliquid-testnet.xyz/explorer) - Official explorer for the Hyperliquid testnet.
- [Phalcon Explorer](https://blocksec.com/phalcon/hyperliquid-explorer) - BlockSec transaction explorer for tracing and debugging Hyperliquid and HyperEVM activity.

### Trader and Whale Tracking

- [HyperTracker](https://hypertracker.io) - Wallet and whale tracker for positions, PnL and liquidation risk across millions of addresses.
- [Hyperbot](https://hyperbot.network) - Whale tracking, position and PnL lookups, live order flow and liquidation feeds.
- [CoinGlass Hyperliquid whale tracker](https://www.coinglass.com/hyperliquid) - Real-time feed of large Hyperliquid positions with long/short bias and alerts.
- [CoinGlass Hyperliquid wallet analysis](https://www.coinglass.com/hl) - Address counts, position distribution and PnL cohorts across Hyperliquid wallets.
- [Arkham Intel](https://intel.arkm.com) - Entity explorer that shows HyperCore trades, positions and PnL for labelled addresses.
- [Cielo](https://cielo.finance) - Multi-chain wallet tracker with Hyperliquid position, liquidation and near-liquidation alerts.
- [Block Liquidity](https://blockliquidity.xyz) - Hyperliquid data and analytics on traders, whales, markets and vaults.
- [LabelYX](https://labelyx.xyz) - Free read-only wallet tracker with PnL vs net deposits, win rate and liquidation distance.
- [HyperSonnar](https://hypersonnar.fr) - Leaderboard that ranks Hyperliquid wallets by a published copiability score.
- [CryptoAnimon](https://cryptoanimon.com/en/) - Rebuilds wallet positions from fills with mark-to-market PnL per round and trade alerts.
- [Datawallet Hyperliquid whale tracker](https://www.datawallet.com/hyperliquid-whale-tracker) - Live list of every $1M+ Hyperliquid position with bias by coin and liquidation levels.
- [TraderSpy](https://traderspy.app) - Smart-money tracker for top traders on Hyperliquid alongside Binance, Bybit and OKX.
- [Fera Terra](https://feraterra.app/whales) - Read-only wallet auditor and leaderboard ranking whales by net follower PnL after L2 slippage.

### Market Data

- [Hyperscreener (ASXN)](https://hyperscreener.asxn.xyz) - Dashboard for perps, spot, HIP-3, HyperEVM, revenue, buybacks and builder codes.
- [ASXN Data](https://data.asxn.xyz) - ASXN's research dashboards, including HIP-3 and builder-code views.
- [Allium Hyperliquid portal](https://hyperliquid.allium.so) - Free Hyperliquid data portal with market, HIP-3 and builder-code dashboards.
- [DefiLlama Hyperliquid](https://defillama.com/protocol/hyperliquid) - Volume, fees, revenue, open interest and TVL for Hyperliquid and its sub-protocols.
- [Artemis](https://app.artemis.xyz/project/hyperliquid) - Fundamentals dashboard for Hyperliquid revenue, volume, users and HYPE token data.
- [Token Terminal](https://tokenterminal.com/explorer/projects/hyperliquid) - Standardised financial metrics for Hyperliquid such as fees, revenue and earnings.
- [Blockworks Research](https://blockworks.com/analytics/hyperliquid) - Hyperliquid dashboards for perps volume, builder codes and protocol metrics.
- [Dune: Hyperliquid Stats](https://dune.com/x3research/hyperliquid) - Community Dune dashboard with Hyperliquid volume, users and protocol stats.
- [Dune: Hyperliquid Flows](https://dune.com/mogie/hyperliquid-flows) - Community Dune dashboard of bridge deposits and withdrawals into Hyperliquid.
- [Dune HyperEVM](https://dune.com/blockchains/hyperevm) - Dune's HyperEVM data hub with queryable tables and community dashboards.
- [Velo](https://velo.xyz/futures/) - Futures data terminal covering Hyperliquid funding, open interest and volume.
- [Coinalyze](https://coinalyze.net/markets/?exchange=H) - Futures screener with Hyperliquid funding, open interest and liquidations.
- [Laevitas](https://app.laevitas.ch/exchanges/perpswaps/HYPERLIQUID/screener) - Derivatives analytics with a Hyperliquid perps screener.
- [Loris Tools](https://loris.tools) - Funding-rate arbitrage screener comparing Hyperliquid with 40+ venues.
- [CoinGlass liquidation map](https://www.coinglass.com/hyperliquid-liquidation-map) - Liquidation price levels of large Hyperliquid positions per asset.
- [HYPE Burn](https://www.hypeburn.fun) - Tracks HYPE supply, burns and Assistance Fund buybacks in real time.
- [GeckoTerminal HyperEVM](https://www.geckoterminal.com/hyperevm/pools) - Prices, liquidity and volume for HyperEVM DEX pools.
- [DEX Screener HyperEVM](https://dexscreener.com/hyperevm) - Token pair charts and new-pair feeds for HyperEVM DEXs.

### Builder Codes and Revenue

- [HypurrScan builders](https://hypurrscan.io/builders) - Explorer page listing builder-code addresses with their fees and users.
- [DefiLlama interface fees](https://defillama.com/fees/chain/hyperliquid-l1?category=Interface) - Builder-code fees and revenue per frontend on Hyperliquid, as tracked by DefiLlama.
- [OpenChainBench Hyperliquid frontends](https://openchainbench.com/hyperliquid) - Daily leaderboard of Hyperliquid frontends by builder fees and HIP-3 dexs by volume.
- [Floatout builder fees report](https://floatout.xyz/hyperliquid-builder-revenue) - Daily gross builder fees split by perps, HIP-3, HIP-4 and spot, with CSV and JSON.
- [Blockworks builder codes](https://blockworks.com/analytics/hyperliquid/hyperliquid-builder-codes) - Daily builder fees and volume per builder code.

### Open-Source Dashboards

- [hyperliquid-stats-web](https://github.com/hyperliquid-dex/hyperliquid-stats-web) - Frontend of the original protocol stats site, published in the Hyperliquid GitHub org.
- [LiquidityMapperFast](https://github.com/Karlheinzniebuhr/LiquidityMapperFast) - Browser liquidity heatmap and footprint across venues, with Hyperliquid liquidation levels.
- [wintermute-hyperliquid-analysis](https://github.com/0xLoris/wintermute-hyperliquid-analysis) - Scripts and data that reverse-engineer a market maker's quoting on Hyperliquid.

## Tools and Utilities

### Tax and Accounting

- [Koinly](https://koinly.io/integrations/hyperliquid/) - Tax software that imports Hyperliquid activity from a wallet address.
- [CoinTracker](https://www.cointracker.io/integrations/hyperliquid) - Tax and portfolio app with a Hyperliquid integration for spot, perps and funding.
- [Awaken](https://awaken.tax/integrations/how-to-pay-taxes-on-your-hyperliquid-assets) - Crypto tax tool that syncs Hyperliquid trades and transfers from a public address.
- [CoinLedger](https://coinledger.io/integrations/hyperliquid) - Tax software that imports Hyperliquid by address or transaction CSV.
- [Summ](https://summ.com/integrations/hyperliquid-tax) - Tax calculator (formerly Crypto Tax Calculator) with a Hyperliquid import.
- [CoinTracking](https://www.cointracking.info/imports/hyperliquid-tax) - Portfolio and tax tool that imports Hyperliquid trade, funding and deposit CSV exports.
- [KoinX](https://www.koinx.com/integration/hyperliquid) - Tax tool that imports Hyperliquid perps, spot and vault activity from an address.
- [Coinpanda](https://coinpanda.io/integrations/hyperliquid/) - Tax tool with Hyperliquid API and CSV import.
- [rotki](https://github.com/rotki/rotki) - Open-source, local-first portfolio and accounting app with a Hyperliquid module.

### Portfolio Trackers

- [Octav](https://octav.fi) - Portfolio tracker that decodes Hyperliquid perp positions alongside DeFi and wallets.
- [CoinStats](https://coinstats.app) - Portfolio app that tracks Hyperliquid perp positions, orders and PnL with other accounts.
- [TrueHold](https://www.truehold.xyz/track/hyperliquid) - Read-only tracker for Hyperliquid positions, PnL and funding from a wallet address.
- [DeBank](https://debank.com/chain/hyper) - Multi-chain portfolio tracker with HyperEVM token and DeFi position support.

### Alerts

- [Hyperliquid Whale Tracker Bot](https://github.com/walqed/Hyperliquid-Whale-Tracker-Bot) - Telegram bot that monitors large trades and tracked wallets, with optional trading.
- [Otomato](https://otomato.xyz) - No-code automations with Telegram alerts for HyperEVM DeFi and liquidation risk.

### Calculators and Widgets

- [Hypr Markets calculators](https://app.hypr.markets/tools) - Liquidation price, fee and funding calculators based on the formulas in the official docs.
- [Hypr Markets funding widget](https://app.hypr.markets/tools/hyperliquid-funding-widget) - Free embeddable widget that shows live funding rates for up to 12 markets.
- [Otomato liquidation calculator](https://otomato.xyz/tools/hyperliquid-liquidation-calculator) - Liquidation price calculator using Hyperliquid's margin rules, cross or isolated.
- [TradingView](https://www.tradingview.com/chart/?symbol=HYPERLIQUID:BTCUSDC.P) - Charts and alerts on native Hyperliquid perp and spot feeds under the HYPERLIQUID prefix.
- [Hyperliquid for Raycast](https://www.raycast.com/Insuline/hyperliquid) - Raycast extension for perp prices, charts, wallet PnL and liquidation prices on macOS.
- [HyperEVM Big Block Toggle](https://hyperevmblocktoggle.xyz) - Web UI to switch an address between HyperEVM small and big blocks for large deployments.
- [HyperLens](https://hyperliquidguide.com/hyperlens) - Free read-only Chrome extension for cross-venue funding, position carry and alerts.
- [hyperliquid-trading-tools](https://github.com/SpicySOB/hyperliquid-trading-tools) - Open-source Python CLIs that scan cross-venue perp funding and log Deribit implied vol.

## SDKs and Libraries

### Python

- [hyperliquid-python-sdk](https://github.com/hyperliquid-dex/hyperliquid-python-sdk) - Official Python SDK for the info, exchange and WebSocket APIs, with signing examples.
- [hyperliquid (CCXT)](https://github.com/ccxt/hyperliquid-python) - Standalone sync and async Python client generated from CCXT, with REST and WebSocket.
- [oxarchive (Python)](https://github.com/0xArchiveIO/sdk-python) - Python client for the 0xArchive historical and live market-data API.

### TypeScript and JavaScript

- [@nktkas/hyperliquid](https://github.com/nktkas/hyperliquid) - Typed SDK for Node, Deno, Bun and browsers, with viem/ethers wallet support.
- [hyperliquid (nomeida)](https://github.com/nomeida/hyperliquid) - JavaScript/TypeScript client for REST and WebSocket with symbol name conversion.
- [@siebly/hyperliquid-api](https://github.com/sieblyio/hyperliquid-api) - REST and WebSocket SDK for Node.js and browsers by the authors of the bybit-api package.
- [@outcome.xyz/hip4](https://github.com/Outcome-xyz/hip4) - TypeScript SDK for HIP-4 outcome (prediction) markets, with no runtime dependencies.
- [@perps/hip4](https://github.com/perps-studio/hip-4) - TypeScript SDK for building on HIP-4 prediction markets, with a Python port.
- [Ledger Hyperliquid signer](https://github.com/LedgerHQ/device-sdk-ts/tree/develop/packages/signer/signer-hyperliquid) - Ledger device signer kit for signing Hyperliquid actions on a hardware wallet.

### Rust

- [hyperliquid-rust-sdk](https://github.com/hyperliquid-dex/hyperliquid-rust-sdk) - Official Rust SDK for trading and market data.
- [hypersdk](https://github.com/infinitefield/hypersdk) - Rust SDK for HyperCore and HyperEVM from Infinite Field, referenced by the official docs.
- [ferrofluid](https://github.com/ControlCplusControlV/ferrofluid) - Rust library for the trading and info APIs with typed actions and WebSocket support.
- [hl-rs](https://github.com/kinetiq-research/hl-rs) - Rust SDK from the Kinetiq team, based on the official SDK with API changes; in beta.
- [hyperliquid (dennohpeter)](https://github.com/dennohpeter/hyperliquid) - Rust library for the info, exchange and WebSocket APIs.

### Go

- [go-hyperliquid (sonirico)](https://github.com/sonirico/go-hyperliquid) - Go client for the REST and WebSocket APIs, including order signing.
- [go-hyperliquid (Logarithm Labs)](https://github.com/Logarithm-Labs/go-hyperliquid) - Go SDK for the info and exchange APIs.

### Other Languages

- [hyperliquid-java-sdk](https://github.com/heiye115/hyperliquid-java-sdk) - Type-safe Java SDK for trading and real-time WebSocket market data.
- [HyperLiquid.Net](https://github.com/JKorf/HyperLiquid.Net) - C# client for the REST and WebSocket APIs, part of the CryptoExchange.Net family.
- [hyperliquid-client-websocket](https://github.com/Marfusios/hyperliquid-client-websocket) - C# client for the WebSocket API with reactive streams.
- [hyperliquid-sdk-cpp](https://github.com/TuxedoFish/hyperliquid-sdk-cpp) - C++23 SDK for perps, spot and prediction-market REST and WebSocket APIs.
- [hyperliquid-cpp (SlickQuant)](https://github.com/SlickQuant/hyperliquid-cpp) - C++20 SDK with REST market data, trading, WebSocket streams and native EIP-712 signing.
- [hyperliquid-cpp-sdk](https://github.com/aaliwei91/hyperliquid-cpp-sdk) - C++17 SDK focused on the read-only info API, with optional trading via your own signer.
- [hyperliquid (Elixir)](https://github.com/skedzior/hyperliquid) - Elixir SDK with DSL-defined endpoints, WebSocket subscriptions and optional PostgreSQL support.
- [hyperliquid (Ruby)](https://github.com/carter2099/hyperliquid) - Ruby SDK for the info and exchange APIs, WebSocket streams and HIP-3 markets.
- [hyperliquid-rb](https://github.com/deltabadger/hyperliquid-rb) - Ruby SDK for trading on the API, maintained by the Deltabadger team.
- [hyperliquid_dart](https://pub.dev/packages/hyperliquid_dart) - Dart and Flutter SDK with REST, WebSocket subscriptions and EIP-712 signing.
- [hlz](https://github.com/dzmbs/hlz) - Zig SDK with a command-line tool and terminal trading interface.

### Multi-Exchange

- [QuickNode Hyperliquid SDK](https://github.com/quiknode-labs/hyperliquid-sdk) - Community SDKs for Python, TypeScript, Rust and Go from QuickNode, built for one-line orders.
- [CryptoClients.Net](https://github.com/JKorf/CryptoClients.Net) - C# library that exposes Hyperliquid and other exchanges through one shared API.
- [LI.FI Perps SDK](https://github.com/lifinance/perps-sdk) - Provider-agnostic TypeScript SDK for perps trading with a Hyperliquid provider.

## APIs, Data and Indexers

### Official API and Data

- [API documentation](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api) - Official reference for the info, exchange and WebSocket APIs, signing and limits.
- [Info endpoint](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint) - Read-only POST requests for market data, user state, fills, orders and vaults.
- [Exchange endpoint](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/exchange-endpoint) - Signed actions: orders, cancels, transfers, leverage, vaults and staking.
- [WebSocket API](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/websocket) - Subscriptions for books, trades, candles and user events, plus post requests.
- [Signing](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/signing) - How L1 actions and user-signed actions are signed, with common pitfalls.
- [Nonces and API wallets](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/nonces-and-api-wallets) - Agent (API) wallets, nonce rules and how to run several trading processes safely.
- [Rate limits and user limits](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/rate-limits-and-user-limits) - IP and address-based limits for REST and WebSocket traffic.
- [Historical data](https://hyperliquid.gitbook.io/hyperliquid-docs/historical-data) - Requester-pays S3 buckets with L2 snapshots, asset contexts, fills, trades and node data.
- [L1 data schemas](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/nodes/l1-data-schemas) - Formats of the data a node writes: fills, order statuses, book diffs and blocks.
- [HyperCore builder tools](https://hyperliquid.gitbook.io/hyperliquid-docs/builder-tools/hypercore-tools) - Official directory of APIs, indexers, explorers and custody tools for HyperCore.
- [Testnet faucet](https://hyperliquid.gitbook.io/hyperliquid-docs/onboarding/testnet-faucet) - Claim 1,000 mock USDC on testnet; requires a prior mainnet deposit from the same address.

### Data APIs

- [Hydromancer](https://docs.hydromancer.xyz/) - Non-rate-limited REST and WebSocket data, L2/L4 books, fills and node peering.
- [Allium Hyperliquid API](https://docs.allium.so/api/developer/hyperliquid/overview) - Rate-limit-free info proxy plus fills, order history and per-minute asset context history.
- [Dwellir](https://www.dwellir.com/docs/hyperliquid) - Hyperliquid gRPC streams, WebSocket, historical order books and HyperEVM RPC.
- [QuickNode Hyperliquid](https://www.quicknode.com/docs/hyperliquid) - Hosted info API, HyperCore gRPC streams with L2/L4 books, datasets and HyperEVM RPC.
- [Alchemy Hyperliquid API](https://www.alchemy.com/docs/reference/hyperliquid-api-quickstart) - Hosted HyperCore info and WebSocket APIs alongside HyperEVM RPC.
- [GoldRush Hyperliquid](https://goldrush.dev/docs/goldrush-hyperliquid/overview/) - Covalent's drop-in info and WebSocket API without the public per-IP subscription cap.
- [Uniblock](https://docs.uniblock.dev/guides/hyperliquid/overview) - Non-rate-limited info API, HyperCore WebSockets and HyperEVM RPC behind one key.
- [Bitquery Hyperliquid API](https://docs.bitquery.io/docs/perpetuals/hyperliquid/) - GraphQL and streaming API for trades, order-level book data, funding and liquidations.
- [HypeDexer](https://hypedexer.com/) - Validator-run node peering, archive RPC, indexed data, streams and MCP.
- [Ironflow](https://ironflow.sh/) - Data API with live streams, SQL and MCP over trades, liquidations and wallets since May 2025.
- [Hyperdash Data API](https://hyperdash.com/products/data/api) - Live and historical trades, books, liquidations, funding and wallet history via API and MCP.
- [CoinGlass Hyperliquid API](https://docs.coinglass.com/reference/hyperliquid-whale-position) - Paid endpoints for whale positions, alerts and position distribution by wallet cohort.

### Historical Market Data

- [Hydromancer Reservoir](https://docs.hydromancer.xyz/reservoir) - Free historical archive on requester-pays S3: fills, 1-second candles, books and snapshots.
- [0xArchive](https://www.0xarchive.io/) - Historical and live L2/L4 books, trades and funding via API, WebSocket and Parquet.
- [Tardis.dev](https://docs.tardis.dev/historical-data-details/hyperliquid) - Tick-level historical trades and book data in the WebSocket format, with replay tools.
- [CoinAPI Hyperliquid](https://www.coinapi.io/hyperliquid) - L4 book, trade, oracle and TWAP feeds over WebSocket plus S3 flat files.
- [Amberdata](https://docs.amberdata.io/changelog/hyperliquid-futures-data-now-available) - Institutional REST, WebSocket and S3 data for perps: trades, OHLCV, books, funding and OI.
- [TikTape](https://tiktape.xyz/) - OHLCV history API that goes past the 5,000-candle limit of the public API.

### Indexers and Analytics Databases

- [Dune Hyperliquid tables](https://docs.dune.com/data-catalog/community/hyperliquid/overview) - SQL tables for HyperCore market data, plus curated HIP-3 and HIP-4 datasets.
- [Goldsky](https://docs.goldsky.com/chains/hyperevm) - Subgraphs, pipelines and RPC for HyperEVM, plus HyperCore fills and trades datasets.
- [SQD](https://docs.sqd.dev/en/portal/hyperliquid/overview) - Portal data streams for HyperCore fills and replica commands and HyperEVM blocks.
- [Envio HyperIndex](https://envio.dev/chains/hyperliquid) - Indexing framework and HyperSync data service with HyperEVM support.
- [SonarX](https://docs.sonarx.com/datasets/HYPERLIQUID/Hyperliquid) - Warehouse datasets for HyperCore delivered to Snowflake, BigQuery and other platforms.
- [SubQuery](https://subquery.network/indexer/hyperliquid-evm) - Indexer SDK and hosted indexing for HyperEVM contracts.
- [Ormi](https://ormilabs.com/chain-list/hyperevm) - Hosted subgraphs and APIs for HyperEVM data at chain tip.
- [The Graph](https://thegraph.com/docs/en/supported-networks/) - Decentralized subgraph indexing; HyperEVM is a supported network.
- [GoldRush (Covalent) HyperEVM](https://goldrush.dev/docs/chains/hyperevm/) - Unified balances, transactions and token APIs for HyperEVM.

### Open-Source Data Tools

- [hyperliquid-node-indexer](https://github.com/purr-build/hyperliquid-node-indexer) - Indexes node output (replica_cmds, fills and more) into ClickHouse with a WebSocket server.
- [hyperliquid-stream](https://github.com/Quertyy/hyperliquid-stream) - Streams mempool actions and blocks directly from P2P peers without running a node.
- [hyperliquid-data](https://github.com/bond-labs-dev/hyperliquid-data) - Downloads candles, funding, S3 L2 books, trades and fills into Parquet, with cost estimates.
- [hyperliquid_L2_lakehouse](https://github.com/alvinku0/hyperliquid_L2_lakehouse) - Local lakehouse for downloading and querying the official S3 L2 book archive.
- [L4 Book Visualizer](https://github.com/bad-auth/l4book_visualizer) - Web UI that renders a live heatmap and depth chart from an l4Book WebSocket server.
- [Bookmap Hyperliquid adapter](https://github.com/mikoim/bookmap-hyperliquid-adapter) - Read-only Bookmap market-data adapter for perps, spot and HIP-3 markets.
- [HyPaper](https://github.com/GigabrainGG/HyPaper) - Paper-trading backend that mirrors the API so existing bots can run without real funds.
- [Dwellir order book server examples](https://github.com/dwellir-public/hyperliquid-orderbook-server-code-examples) - Example clients for consuming L2 and L4 order book streams.

## HyperEVM Development

### Docs and Guides

- [HyperEVM docs](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/hyperevm) - Official developer docs for HyperEVM: blocks, RPC, transfers and HyperCore interaction.
- [Interacting with HyperCore](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/hyperevm/interacting-with-hypercore) - Read precompiles (from 0x...0800) and the CoreWriter contract at 0x3333...3333.
- [HyperCore and HyperEVM transfers](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/hyperevm/hypercore-less-than-greater-than-hyperevm-transfers) - How tokens move between HyperCore and HyperEVM via system addresses and linked contracts.
- [Dual-block architecture](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/hyperevm/dual-block-architecture) - Small fast blocks and large slow blocks, and how to opt into big blocks for deployments.
- [JSON-RPC](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/hyperevm/json-rpc) - Supported RPC methods, custom big-block and system-transaction methods, and limits.
- [HyperEVM builder tools](https://hyperliquid.gitbook.io/hyperliquid-docs/builder-tools/hyperevm-tools) - Official directory of RPCs, explorers, oracles, indexers, bridges and AA for HyperEVM.
- [Chainstack CoreWriter guide](https://docs.chainstack.com/docs/hyperliquid-corewriter) - Tutorial for sending HyperCore actions from a contract via CoreWriter, deployed with Foundry.
- [QuickNode Hyperliquid guides](https://www.quicknode.com/guides/hyperliquid) - Tutorials on precompiles, CoreWriter, oracle prices and HyperEVM contracts.
- [Dwellir HyperEVM developer guide](https://www.dwellir.com/blog/hyperevm-developer-guide) - Common HyperEVM failures such as block gas limits and silent CoreWriter rejections.
- [LayerZero Hyperliquid Composer](https://docs.layerzero.network/v2/developers/hyperliquid/hyperliquid-concepts) - Guide to bridging OFT tokens into HyperCore spot through the LayerZero composer.

### Libraries and Templates

- [hyper-evm-lib](https://github.com/hyperliquid-dev/hyper-evm-lib) - Solidity library for CoreWriter actions, precompile reads and Core-EVM bridging.
- [purrkit (hyper-evm-toolkit)](https://github.com/endix-foundation-v1/purrkit) - Foundry library and two-tier HyperCore simulation for testing HyperEVM contracts.
- [hl-evm-core-playground](https://github.com/0xkaz/hl-evm-core-playground) - Runnable demo and web UI showing what L1Read precompiles and CoreWriter can and cannot do.
- [hyperevm-oracle (HyperLend)](https://github.com/hyperlendx/hyperevm-oracle) - Contracts that expose HyperCore system oracle prices in a Chainlink-compatible format.
- [hyperevm-circle-contracts](https://github.com/circlefin/hyperevm-circle-contracts) - Circle's HyperEVM contracts for native USDC and CCTP transfers into HyperCore.
- [hyperevm-rpc-starter](https://github.com/AgenticLabs-Ltd/hyperevm-rpc-starter) - Open-source TypeScript viem and Foundry starter kit for HyperEVM Chain 999 RPC and chunked logs.

### Debugging Tools

- [CoreWriter Trace](https://github.com/cosullivan/corewriter-trace) - Web app that decodes CoreWriter actions from HyperEVM transaction logs.
- [hyperevm-precompile-ui](https://github.com/chase-manning/hyperevm-precompile-ui) - Simple web UI to query and test HyperEVM read precompiles.
- [HyperTrace](https://github.com/KrsnaAgr/HyperTrace) - Rust transaction simulation and tracing engine for HyperEVM built on REVM.

### Oracles

- [Pyth](https://docs.pyth.network/price-feeds/core/contract-addresses/evm) - Pull-based price feeds deployed on HyperEVM.
- [RedStone](https://docs.redstone.finance/) - Push and pull price feeds widely used by HyperEVM lending protocols.
- [Chainlink Data Feeds](https://docs.chain.link/data-feeds/price-feeds/addresses?network=hyperliquid) - Chainlink price feed addresses on HyperEVM.
- [Stork](https://docs.stork.network/resources/contract-addresses/evm#hyperevm) - Low-latency pull oracle with HyperEVM contract addresses.
- [DIA](https://www.diadata.org/docs/guides/chain-specific-guide/hyperevm) - Customizable price feeds with a HyperEVM integration guide.

### Account Abstraction

- [ZeroDev](https://docs.zerodev.app/) - Smart account (ERC-4337/7702) SDK with HyperEVM support.
- [Alchemy Smart Wallets](https://www.alchemy.com/docs/wallets/supported-chains) - Embedded smart wallets with gas sponsorship; supported chains include HyperEVM.
- [Proof of Play vRNG](https://docs.proofofplay.com/services/vrng/about) - Verifiable random number service available on HyperEVM.

## DeFi

Lending, liquid staking, DEXs, yield and stablecoins on HyperEVM and HyperCore. TVL ranks from DefiLlama at the time of writing.

### DEXs and AMMs

- [Hyperliquid spot order book](https://app.hyperliquid.xyz/trade) - Native HyperCore spot order book for HIP-1 tokens.
- [Project X](https://www.prjx.com) - Concentrated-liquidity DEX on HyperEVM.
- [Nest](https://www.usenest.xyz) - HYPE-aligned MetaDEX with concentrated-liquidity and AMM pools.
- [HyperSwap](https://hyperswap.exchange) - V2 and V3 AMM, among the first native DEXs on HyperEVM.
- [Ramses](https://ramses.xyz) - Multichain ve(3,3) DEX with concentrated-liquidity pools on HyperEVM.
- [KittenSwap](https://kittenswap.finance) - Vote-escrow (ve(3,3)) DEX on HyperEVM with Algebra, AMM and concentrated-liquidity pools.
- [Valantis STEX](https://www.valantis.xyz) - Modular AMM with pools for liquid staking tokens such as stHYPE.
- [Hybra](https://www.hybra.finance) - Vote-escrow (ve(3,3)) DEX on HyperEVM with V2, V3 and V4 pools.
- [Upheaval](https://upheaval.fi) - DEX on HyperEVM with concentrated-liquidity pools.
- [Laminar](https://laminar.xyz) - Liquidity engine and DEX for HyperEVM.
- [LlamaSwap](https://swap.defillama.com/?chain=hyperevm) - Meta-aggregator that routes HyperEVM swaps through several DEX aggregators.

### Lending

- [Hyperliquid Earn](https://app.hyperliquid.xyz/earn) - Native HyperCore lending: supply USDC or USDT and borrow against HYPE or BTC.
- [HyperLend](https://hyperlend.finance) - Pooled and isolated lending markets on HyperEVM.
- [Morpho](https://morpho.org) - Lending protocol with isolated markets and curated vaults deployed on HyperEVM.
- [Felix](https://www.usefelix.xyz) - CDP for the feUSD stablecoin plus curated lending vaults.
- [HypurrFi](https://hypurrfi.com) - Pooled and isolated lending markets with a crypto card.
- [Euler](https://www.euler.finance) - Modular lending platform with markets on HyperEVM.
- [Hyperdrive](https://hyperdrive.fi) - Lending markets and yield products on HyperEVM.

### Liquid Staking

- [Kinetiq](https://kinetiq.xyz) - Liquid staking for HYPE that issues kHYPE, plus vkHYPE yield vaults.
- [stHYPE (Valantis)](https://docs.valantis.xyz/stakedhype) - Liquid staking token stHYPE, with a restaking option.
- [Hyperbeat beHYPE](https://app.hyperbeat.org/staking) - Liquid staking token beHYPE from Hyperbeat.
- [Looped HYPE](https://www.loopingcollective.org) - LHYPE token that loops staked HYPE through lending markets for leveraged staking yield.

### Yield and Vaults

- [Hyperbeat Earn](https://app.hyperbeat.org/earn) - Curated yield vaults for HYPE, stablecoins and BTC on HyperEVM.
- [Pendle](https://pendle.finance) - Yield tokenization with fixed and variable yield markets on HyperEVM assets.
- [Monetrix](https://www.monetrix.xyz) - Yield-bearing stable and HYPE tokens backed by on-chain basis trades.
- [Looping Collective Wrapped HLP](https://www.loopingcollective.org/wrapped-hlp) - Tokenised HLP position (wHLP) usable as collateral on HyperEVM.

### Options and Structured Products

- [Rysk](https://app.rysk.finance) - Covered-call and cash-secured put vaults that pay yield upfront.
- [Papertrade](https://papertrade.xyz) - Synthetic perps on HyperEVM priced from Hyperliquid markets, up to 1000x leverage.
- [Hypercall](https://hypercall.xyz) - Fractional, defined-risk options on crypto and pre-IPO assets.
- [Hypersurface](https://app.hypersurface.io) - Structured products that sell options for yield on HyperEVM assets.
- [Bounce Tech](https://bounce.tech) - Leveraged tokens for crypto and stocks backed by Hyperliquid perps.

### Stablecoins

- [USDC](https://www.circle.com/usdc) - Circle's native USDC, the main collateral asset on HyperCore and native on HyperEVM.
- [USDT0](https://usdt0.to) - Omnichain Tether (LayerZero OFT) available on HyperEVM and HyperCore.
- [USDhl](https://usdhl.xyz) - Treasury-backed stablecoin on HyperCore and HyperEVM, linked to Felix.
- [Ethena USDe](https://www.ethena.fi) - Synthetic dollar bridged to HyperEVM, used as collateral in lending markets.
- [Delpho USDV](https://www.delpho.xyz) - Stablecoin minted at 0% borrow rate against HYPE, with funding-based staking yield.

## Wallets, Bridges and Onramps

### Wallets with Built-In Trading

- [MetaMask](https://metamask.io/perps) - EVM wallet with in-app perps executed on Hyperliquid.
- [Phantom](https://phantom.com/perpetual-futures) - Multichain wallet with Hyperliquid-powered perps and HyperEVM support.
- [Trust Wallet](https://trustwallet.com/perps) - Self-custody mobile wallet with native Hyperliquid perps.
- [Coinbase Wallet](https://wallet.coinbase.com/perps) - Self-custody wallet with up to 50x perps routed to Hyperliquid, outside the US.
- [Ledger Wallet](https://www.ledger.com/blog-perpetual-trading) - Hyperliquid perps signed on Ledger hardware, provided through Yield.xyz.
- [OneKey Perps](https://onekey.so/blog/ecosystem/onekey-hyperliquid-setup-trading-guide/) - Perps trading inside the OneKey app, usable with OneKey hardware wallets.
- [SafePal](https://www.safepal.com/en/blog/hyperliquid-hype-integration) - Software and hardware wallet with in-app Hyperliquid perps and HyperEVM assets.
- [Rainbow](https://rainbow.me) - Ethereum wallet with leveraged perps on crypto, indices and commodities via Hyperliquid.
- [Blockchain.com Wallet](https://www.blockchain.com/perps) - DeFi wallet whose perps feature runs on Hyperliquid.
- [Gem Wallet](https://gemwallet.com) - Open-source mobile wallet with HYPE, HyperEVM and perps support.

### HyperEVM Wallets

- [Rabby](https://rabby.io) - EVM browser and mobile wallet with HyperEVM built in; recommended in the docs.
- [Backpack](https://learn.backpack.exchange/blog/backpack-wallet-now-supports-hyperevm-powering-the-hyperliquid-ecosystem) - Multichain wallet with HyperEVM balances, swaps and dApp access.
- [Bitget Wallet](https://web3.bitget.com) - Multichain wallet with HyperEVM support since October 2025.
- [Zerion](https://zerion.io/hyperliquid-wallet) - Wallet and portfolio tracker with HyperEVM support.
- [Trezor](https://trezor.io/coins/wallet/hyperliquid) - Hardware wallet supporting HyperEVM through Trezor Suite, MetaMask or Rabby.
- [Ownbit](https://ownbit.io/en/hyperevm-multisig-wallet/) - Self-custody HyperEVM wallet with offline QR signing and on-chain multisig.
- [Chainlist: HyperEVM](https://chainlist.org/chain/999) - Adds HyperEVM (chain ID 999) to a browser wallet; linked from the docs.

### Multisig

- [Native multi-sig](https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/multi-sig) - How HyperCore native multi-sig accounts work and how to convert a user to one.
- [HyperSig](https://www.hypersig.xyz) - Multisig interface for HyperCore accounts; listed in the docs.
- [Den](https://safe.onchainden.com/welcome) - Safe multisig deployment with HyperEVM support; listed in the docs.

### Native USDC

- [CCTP: Arbitrum to HyperCore](https://developers.circle.com/cctp/howtos/transfer-usdc-from-arbitrum-to-hypercore) - Circle's guide to minting native USDC on HyperCore via CCTP, the preferred route.
- [CCTP: HyperEVM to HyperCore](https://developers.circle.com/cctp/howtos/transfer-usdc-from-hyperevm-to-hypercore) - Moving USDC from HyperEVM to HyperCore through Circle's CoreDepositWallet.
- [Legacy Arbitrum bridge](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/usdc) - Deposit and withdrawal flow of the deprecated Arbitrum USDC bridge (Bridge2).

### Cross-Chain Bridges

- [Unit](https://hyperunit.xyz) - Deposits BTC, ETH, SOL and other assets as HyperCore spot tokens; powers app deposits.
- [Across](https://across.to) - Intent-based bridge that handles USDC deposits for email accounts in the app.
- [deBridge](https://app.debridge.com) - Cross-chain swaps into HyperEVM and HyperCore; listed in the docs.
- [Stargate](https://stargate.finance) - LayerZero bridge front end with routes into HyperEVM and HyperCore.
- [Relay](https://relay.link/bridge) - Cross-chain bridge and swap app with Hyperliquid routes; listed in the docs.
- [Hyperlane Nexus](https://nexus.hyperlane.xyz) - Bridge UI for Hyperlane warp routes, including tokens on HyperEVM.
- [Gas.zip](https://www.gas.zip) - Buys HYPE gas on HyperEVM from other chains; listed in the docs.
- [Mayan](https://swap.mayan.finance) - Cross-chain swaps from Solana and EVM chains; listed in the docs onboarding FAQ.
- [Garden](https://app.garden.finance) - Trustless BTC bridge with Hyperliquid as a destination; listed in the docs.
- [USDT0](https://usdt0.to/transfer) - Transfer app for USDT0, the LayerZero OFT version of USDT, including HyperEVM.

### Bridge Developer Docs

- [Wormhole NTT: deploy to Hyperliquid](https://wormhole.com/docs/products/token-transfers/native-token-transfers/guides/deploy-to-hyperliquid/) - Guide to deploying Native Token Transfers to HyperEVM and linking to HyperCore.
- [Chainlink CCIP: Hyperliquid guide](https://docs.chain.link/ccip/tools-resources/network-specific/hyperliquid-integration-guide) - CCIP integration notes for bridging tokens to HyperEVM and HyperCore.

### Onramps

- [Swapped.com](https://swapped.com) - Fiat onramp built into the official app's deposit flow.
- [MoonPay Gateway](https://www.moonpay.com/newsroom/moonpay-gateway) - Card and bank onramp for USDC and USDH on HyperCore.
- [Transak](https://transak.com/buy/hype) - Fiat onramp for buying HYPE on HyperCore or HyperEVM.

### HyperCore and HyperEVM Transfers

- [How to use the HyperEVM](https://hyperliquid.gitbook.io/hyperliquid-docs/onboarding/how-to-use-the-hyperevm) - User guide to adding HyperEVM to a wallet and using the app's EVM-Core transfer.
- [Chainstack USDC bridging guide](https://docs.chainstack.com/docs/hyperliquid-bridging-usdc) - Moving USDC between Arbitrum, HyperCore and HyperEVM, with fees and pitfalls.

## Nodes and Validators

### Node Software

- [node](https://github.com/hyperliquid-dex/node) - Official instructions and binaries for non-validating and validating nodes.
- [Running a validator](https://hyperliquid.gitbook.io/hyperliquid-docs/validators/running-a-validator) - Permissionless validator setup; active set is the top validators by stake.
- [Foundation non-validating node](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/nodes/foundation-non-validating-node) - Low-latency peer run by the Hyper Foundation, with eligibility and application form.
- [hyper-evm-sync](https://github.com/hyperliquid-dex/hyper-evm-sync) - Replays all HyperEVM transactions from genesis using S3 block data.
- [order_book_server](https://github.com/hyperliquid-dex/order_book_server) - Local WebSocket server for l2book, trades and l4book data from your own node.
- [nanoreth](https://github.com/hl-archive-node/nanoreth) - Reth-based HyperEVM archive node with historical state and tracing.

### Node Operations

- [hyperliquid-exporter](https://github.com/validaoxyz/hyperliquid-exporter) - Prometheus exporter for node, HyperBFT, HyperEVM and host metrics.
- [hyperliquid-node (Buckshot)](https://github.com/BuckshotCapital/hyperliquid-node) - Container image and bootstrap tool for running a non-validating RPC node.
- [hyperliquid-node-playbook](https://github.com/purr-build/hyperliquid-node-playbook) - Ansible playbook for deploying a non-validating node.
- [hl-node-tools](https://github.com/HypervisorLabs/hl-node-tools) - Kernel, systemd and disk-retention settings for running hl-visor on bare metal.

### Validators and Staking

- [Staking docs](https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/staking) - Delegation, validator selection, rewards, lockups and jailing.
- [How to stake HYPE](https://hyperliquid.gitbook.io/hyperliquid-docs/onboarding/how-to-stake-hype) - Step-by-step staking guide that lists the supported staking sites.
- [Delegation program](https://hyperliquid.gitbook.io/hyperliquid-docs/validators/delegation-program) - Hyper Foundation program delegating stake to vetted validators.
- [Staking dashboard](https://app.hyperliquid.xyz/staking) - Official validator list with stake, commission and uptime; delegate HYPE.
- [HypurrScan staking](https://hypurrscan.io/staking) - Validator set with stake, uptime and jailing status; listed in the docs.
- [ValiDAO staking](https://app.validao.xyz/stake/hyperliquid) - Staking UI from validator ValiDAO; listed in the docs.
- [Staking Rewards](https://www.stakingrewards.com/asset/hyperliquid) - Reward-rate data and validator comparisons for HYPE staking.
- [validatorSummaries reference](https://docs.chainstack.com/reference/hyperliquid-info-validator-summaries) - Info call that returns each validator's stake, jailed status, commission and uptime.

### RPC Providers

- [Official HyperEVM RPC](https://rpc.hyperliquid.xyz/evm) - Public JSON-RPC endpoint; latest-state reads only, IP rate limited.
- [Official testnet RPC](https://rpc.hyperliquid-testnet.xyz/evm) - Public testnet JSON-RPC endpoint (chain ID 998).
- [QuickNode](https://www.quicknode.com/chains/hyperliquid) - HyperEVM RPC and HyperCore data endpoints, including archive access.
- [Alchemy](https://www.alchemy.com/hyperevm) - HyperEVM RPC, debug APIs and account abstraction.
- [Chainstack](https://chainstack.com/build-better-with-hyperliquid/) - HyperEVM and HyperCore nodes, archive and trace support.
- [dRPC](https://drpc.org/chainlist/hyperliquid-mainnet-rpc) - Load-balanced HyperEVM RPC with free and paid tiers.
- [Dwellir](https://www.dwellir.com/networks/hyperliquid) - HyperEVM archive RPC plus HyperCore gRPC and WebSocket APIs.
- [OnFinality](https://onfinality.io/en/networks/hyperliquid) - Archive HyperEVM RPC endpoints.
- [Altitude](https://rpc.reachaltitude.xyz/) - Archive HyperEVM RPC and HyperCore node peering.
- [HypeRPC](https://hyperpc.app/) - Archive RPC service for HyperEVM.
- [HypurrScan RPC](https://rpc.hypurrscan.io) - Public HyperEVM RPC run by the HypurrScan explorer team.
- [Stakely](https://hyperliquid-json-rpc.stakely.io) - Load-balanced public HyperEVM JSON-RPC.
- [GetBlock](https://getblock.io/nodes/hyperevm/) - Shared and dedicated HyperEVM nodes.
- [Blockdaemon](https://docs.blockdaemon.com/docs/access-hyperliquid-rpc) - Institutional HyperEVM RPC access.
- [PublicNode](https://hyperliquid.publicnode.com) - Free public HyperEVM RPC by Allnodes.
- [JENSEN HyperEVM RPC](https://jensen.meme/rpc) - Dedicated HyperEVM (Chain 999) JSON-RPC with prepaid 1-tx USDC plans and big-block gas support.

### Node Peering

- [Peering for infra providers](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/nodes/foundation-non-validating-node-for-infra-providers) - Official list of providers that offer peering to the Foundation non-validating node.
- [Run a non-validating node with QuickNode peering](https://www.quicknode.com/guides/hyperliquid/run-non-validating-node-with-quicknode-peering) - Guide to syncing your own node through a paid peering service.
- [DoubleZero for Hyperliquid](https://docs.doublezero.xyz/hyperliquid) - Low-latency fiber network option for peering Hyperliquid nodes.
- [Hydromancer peering](https://hydromancer.xyz/docs/peering/overview) - Paid peer service for nodes, plus non-rate-limited data APIs.

### Testnet Faucets

- [Chainstack faucet](https://faucet.chainstack.com/hyperliquid-testnet-faucet) - Testnet HYPE for HyperEVM gas, 1 HYPE per 24 hours.
- [QuickNode faucet](https://faucet.quicknode.com/hyperliquid) - Testnet HYPE faucet for HyperEVM.

## Learning and Guides

### Official Explainers

- [Hyperliquid 101](https://hyperliquid.gitbook.io/hyperliquid-docs/about-hyperliquid/hyperliquid-101-for-non-crypto-audiences) - Plain-language introduction for readers new to crypto.
- [HyperCore overview](https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/overview) - How HyperBFT consensus and the HyperCore execution layer fit together.
- [HyperEVM overview](https://hyperliquid.gitbook.io/hyperliquid-docs/hyperevm) - Why HyperEVM shares HyperBFT security with HyperCore and what builders can do with it.
- [Builder codes](https://hyperliquid.gitbook.io/hyperliquid-docs/trading/builder-codes) - How frontends attach a builder fee to user orders and how approval works.
- [HIP-4: outcome markets](https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-4-outcome-markets) - Spec for prediction-style outcome markets settled on HyperCore.
- [Liquidations](https://hyperliquid.gitbook.io/hyperliquid-docs/trading/liquidations) - Margin checks, the liquidation process and the role of the liquidator vault.

### Community Docs

- [Hyperliquid Community Wiki](https://hyperliquid-co.gitbook.io/wiki) - Unofficial wiki on architecture, HIPs, ecosystem projects and user and builder guides.
- [HypurrCo Learn](https://www.hypurr.co/learn) - Reading list of official docs, press profiles and talks, kept by HypurrCollective.
- [hyperliquid-docs (mirror)](https://github.com/dzmbs/hyperliquid-docs) - Markdown mirror of the official docs, synced every three hours for AI coding tools.
- [Hyperliquid Guide](https://hyperliquidguide.com) - Unofficial guide to trading, fees, HIP-3 and the ecosystem, with market pages and free tools.

### Developer Tutorials

- [QuickNode Hyperliquid guides](https://www.quicknode.com/guides/tags/hyperliquid) - Tutorials on HyperCore data, L1-L4 order books, HIP-3/HIP-4 markets and node peering.
- [Read HyperCore oracle prices from HyperEVM](https://www.quicknode.com/guides/hyperliquid/read-hypercore-oracle-prices-in-hyperevm) - QuickNode walkthrough of a contract that reads HyperCore prices via precompiles.
- [Chainstack Hyperliquid API reference](https://docs.chainstack.com/reference/hyperliquid-getting-started) - Method-by-method reference for info, exchange and HyperEVM RPC calls with examples.

### Research Reports

- [Hyperliquid's L1 begins to find its footing](https://www.galaxy.com/insights/research/hyperliquids-l1-begins-to-find-its-footing) - Galaxy Research on HyperEVM adoption and the CoreWriter link to HyperCore.
- [trade.xyz oracle and liquidations](https://www.galaxy.com/insights/research/hyperliquid-tradexyz-oracle-liquidations) - Galaxy Research on the July 2026 SK Hynix HIP-3 oracle event and oracle design.
- [Stablecoin giants vie for the USDH ticker](https://www.galaxy.com/insights/research/stablecoin-usdh-ticker-hyperliquid) - Galaxy Research on the first validator vote: the USDH ticker auction.
- [Hyperliquid Annual Report (HRC)](https://research.4pillars.io/en/research/hyperliquid-annual-report-2026) - Annual report by the Hyperliquid Research Collective, GLC Research and Four Pillars.
- [Hyperliquid S1 report: inside Hyperliquid's growth](https://glcresearch.beehiiv.com/p/hyperliquid-s1-report-inside-hyperliquid-s-growth) - GLC Research half-year report on volume, revenue, HLP and HyperEVM.
- [OAK Research: S1 2025 activity report](https://oakresearch.io/en/reports/protocols/hyperliquid-hype-s1-2025-activity-report) - Data report on H1 2025 trading activity, revenue and HYPE token flows.

### Academic Papers

- [Autodeleveraging: Impossibilities and Optimization](https://arxiv.org/abs/2512.01112) - Formal model of ADL, tested on Hyperliquid's 10 October 2025 deleveraging event.
- [Risk-Based Auto-Deleveraging](https://arxiv.org/abs/2603.15963) - ADL as risk minimization, applied to the 10 October 2025 Hyperliquid event.
- [Trading in the Sunshine or in the Shade](https://arxiv.org/abs/2606.15715) - Market impact and adverse selection of publicly visible TWAP orders on Hyperliquid.
- [Public Trader Identity](https://arxiv.org/abs/2608.04373) - Uses wallet-level order data to study adverse selection when traders are not anonymous.
- [Diagnosing High-Performance BFT Consensus](https://arxiv.org/abs/2608.01934) - Models block-time distributions of HotStuff-style chains, including Hyperliquid mainnet.

### Talks, Interviews and Podcasts

- [Beyond the Sky: Jeffrey Yan and Hyperliquid](https://colossus.com/article/beyond-the-sky-jeffrey-yan-hyperliquid/) - Colossus long-form profile of the founder and the project's history.
- [HypurrCollective on YouTube](https://www.youtube.com/@HypurrCollective) - Recorded community talks, including Jeff Yan at HypurrCo Gathers.
- [When Shift Happens E159: Jeff Yan](https://pocketcasts.com/podcast/when-shift-happens-podcast/9b9e3270-3d4b-013a-d66f-0acc26574db2/e159-jeff-yan-hyperliquid-ceo-why-crypto-must-fix-finance-before-ai-takes-over/01979450-019c-41b1-b42f-e35f75a59925) - February 2026 interview on the airdrop, token supply, HyperEVM and long-term goals.
- [The Chopping Block: onchain perps](https://unchainedcrypto.com/toxic-flow-cancel-wars-and-the-unstoppable-rise-of-onchain-perps-the-chopping-block/) - Podcast episode on toxic flow, cancel prioritization and HIP-3.
- [WuBlockchain interview with Jeff Yan](https://wublock.substack.com/p/exclusive-interview-with-hyperliquid) - Interview on self-funding, the small team and user-driven growth.
- [Fortune profile](https://fortune.com/2026/01/12/hyperliquid-jeff-yan-defi-perpetuals-perps-exchange-defi/) - January 2026 profile of Jeff Yan and the exchange's rise.

## Community

### Hubs and Collectives

- [HypurrCollective](https://www.hypurr.co) - Community collective that runs a validator, events, local chapters and ecosystem guides.
- [HypurrCo on X](https://x.com/hypurr_co) - News and event announcements from HypurrCollective.
- [HypurrCo Telegram](https://t.me/hypurrco) - Public Telegram channel of HypurrCollective.
- [Local communities](https://www.hypurr.co/local-communities) - Index of regional Hyperliquid community chapters.
- [Hyperliquid Research Collective](https://x.com/HyperliquidR) - Research hub set up by GLC Research and Four Pillars that publishes reports and news.
- [HypurrCo events](https://luma.com/hypurrco) - Calendar of HypurrCollective meetups and conference gatherings.

### Ecosystem Directories

- [HypurrCo ecosystem projects](https://www.hypurr.co/ecosystem-projects) - Community directory of HyperCore and HyperEVM projects with profiles.
- [ASXN ecosystem dashboard](https://hyperscreener.asxn.xyz/ecosystem) - Directory of ecosystem teams and protocols on ASXN's Hyperscreener.
- [hl.eco](https://hl.eco/projects) - Project directory and 50+ aggregated analytics dashboards.

### Governance and Policy

- [Hyperliquid Policy Center](https://hyperliquidpolicy.org) - Washington DC nonprofit advocating for DeFi and perps rules, funded by the Hyper Foundation.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first: one project per pull request, a neutral description and no referral links.

Found a dead link, a project that shut down or a phishing link? [Open an issue](https://github.com/hypr-markets/awesome-hyperliquid/issues/new/choose).

Disclosure: the maintainer builds [Hypr Markets](https://app.hypr.markets), which has a few entries in this list. They are listed first in their sections.
