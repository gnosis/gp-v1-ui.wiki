# Gnosis Protocol Web
**Gnosis Protocol Web** is an Open Source interface for Gnosis Protocol.

Gnosis Protocol is a fully permissionless DEX that enables ring trades to maximize liquidity. [Read more here](https://docs.gnosis.io/protocol/)

# 🔪 Forks
Anyone project forking the web has to:
* 📄 [Setup it's own config](https://github.com/gnosis/dex-react#config): Make sure you understand all the possible configurations
* 🆔 [Select it's own App ID](https://github.com/gnosis/dex-react/wiki/App-Ids-for-Forks): The configuration requires to have a different App ID for every fork. Check out which is the next available ID and edit the [wiki page](https://github.com/gnosis/dex-react/wiki/App-Ids-for-Forks).

Also, may be interested in:
* 🤖[Telegram Bot](https://docs.gnosis.io/protocol/docs/tutorial-telegram-bot/): Companion Telegram bot for the web, that allows to create your own channel for notifications about new orders in the protocol. The messages include a link to fill the order using a configurable link to the forked web.
* ➕[List tokens in Gnosis Protocol](https://docs.gnosis.io/protocol/docs/addtoken1/): Anyone can list any token compliant with the ERC-20 technical standard. For a token to be tradeable on the protocol, first it must be listed. Once listed on the protocol, a token cannot be unlisted.
* 💹 [Setup a Custom Market Maker - CMM](https://docs.gnosis.io/protocol/docs/tutorial-cmm/): allows you to set multiple limit orders at custom price brackets and passively provide liquidity on Gnosis Protocol
* 🔄 [PRs Accepted](https://github.com/gnosis/dex-react/pulls): Remember to bring back functionality to the community. Code in form of PRs are really appreciated for the web.

# 📚Learn more about Gnosis Protocol
* [Developer portal](https://docs.gnosis.io/protocol): Web with an introduction to the protocol, use cases, documentation and some useful tutorials
* [Smart Contract](https://github.com/gnosis/dex-contracts): Smart Contracts for the protocol

# 🛠 Tools / APIs: Query/Operate in Gnosis Protocol
* [Mainnet Smart Contract](https://etherscan.io/address/0x6F400810b62df8E13fded51bE75fF5393eaa841F#code): Interact directly with the protocol
* [Rinkeby Smart Contract](https://rinkeby.etherscan.io/address/0xC576eA7bd102F7E476368a5E98FA455d1Ea34dE2#code): Interact directly with the protocol in Rinkeby testnet
* [CLI (Command Line Interface) - @gnosis/dex-cli](https://github.com/gnosis/dex-cli): Read-only CLI to query trades, orders, tokens and prices. Allows to export to CSV.
* [Subgraph API](https://thegraph.com/explorer/subgraph/gnosis/protocol) + [@gnosis/dex-subgraph](https://github.com/gnosis/dex-subgraph): Public API to access orders, trades, tokens, prices and solutions
* [Visualization tools - @gnosis/dex-visualization-tools](https://github.com/gnosis/dex-visualization-tools): Python script that allows to visualize solutions in a graph form.
* [Zerion](https://github.com/zeriontech/defi-sdk): SDK to access the Gnosis Protocol using Zerio framework

# 👀 3rd party integrations: Data in Gnosis Protocol
* Protocol info - Dune analytics: 
  * [Gnosis Protocol General](https://explore.duneanalytics.com/public/dashboards/ZGPuC2oB9yainys924GW6G280Pmaq0HBB7sk7ABP)
  * [Trader information](https://explore.duneanalytics.com/public/dashboards/GjrWxuYB6UIawCC1MvmfmFlfHsQQzUo3hwTrmR7l)
  * [Historic prices](https://explore.duneanalytics.com/dashboard/kpi-prices?p_symbol=WETH&p_w4245_dt.start=2020-07-05&p_w4245_dt.end=2020-07-10)
* [Coingecko](https://www.coingecko.com/es/intercambios/gnosis-protocol)
* [Defi Pulse](https://defipulse.com/gnosis-protocol): Not yet published, see <https://github.com/ConcourseOpen/DeFi-Pulse-Adapters/pull/72>
* [Dapp Radar](https://dappradar.com/ethereum/exchanges/gnosis-protocol)
* [CoinMarketCap](https://coinmarketcap.com/exchanges/gnosis-protocol/)

# 💶 Prices and order book
* [Price Estimator - @gnosis/dex-price-estimator](https://github.com/gnosis/dex-price-estimator): Return the current order book, or price for a given volume of a token. Takes ring trades into account.
* Examples:
   * Price example: <https://dex-price-estimator.gnosis.io/api/v1/markets/4-7/estimated-buy-amount/1000000000000000000?atoms=true>
   * Order Book: <https://dex-price-estimator.gnosis.io/api/v1/markets/4-7?atoms=true&hops=2>

⚠️ The endpoints above, require to specify the market as `<base_token>-<quote_token>`, and the token need to be pre-registered in Gnosis Protocol. The token is specified by it's ID. To get the ID of any listed token, read [here](https://docs.gnosis.io/protocol/docs/addtoken6/).

# 🤖 Solvers
* [Open Solver - @gnosis/dex-open-solver](https://github.com/gnosis/dex-open-solver): Open Source code for finding the optimal exchange rate and buy amounts for a set of orders and counter-orders between two tokens.


