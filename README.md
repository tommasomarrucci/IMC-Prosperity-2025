# IMC Prosperity 2025

Our algorithms for **IMC Prosperity 2025**, IMC's global algorithmic trading competition: five
rounds of a simulated exchange where a Python `Trader` class receives the order book every tick
and sends orders, under position limits.

## How a round works

```mermaid
flowchart LR
    subgraph Research["Research (notebooks)"]
        DATA["data/round_N/<br/>prices · trades · observations"] --> EDA["data_analysis.ipynb<br/>Plot · out-of-sample"]
        EDA --> MODEL["Model<br/>fair value · EMA · Stoikov<br/>implied vol · basket spread"]
        MODEL --> BT["Backtester<br/>out_of_sample/*.csv"]
    end
    BT --> TR["Trader.run(state)<br/>merged*.py"]
    subgraph Exchange["Prosperity exchange (every tick)"]
        OB["TradingState<br/>order depths · positions · own trades"] --> TR
        TR --> ORD["Orders<br/>within position limits"]
        ORD --> PNL["Fills → PnL"]
    end
```

## Products and strategies by round

| Round | Products | Approach | Files |
|---|---|---|---|
| 1 | Rainforest Resin, Kelp, Squid Ink | Market making around fair value, EMA, Avellaneda-Stoikov | `Round_1/` (`STOIKOV_MODEL.ipynb`, `algotested/`) |
| 2 | Picnic baskets: Croissants, Jams, Djembes | Basket vs components spread | `Round_2/` |
| 3 | Volcanic Rock + vouchers (strikes 9500–10500) | Options: implied volatility smile, mispricing | `Round_3/` (`opttry5.py`, `vol*.py`) |
| 4 | Magnificent Macarons (+ all previous) | Observations (sunlight, sugar, tariffs), conversions | `Round_4/` (`merged2.py`) |
| 5 | All products, counterparty info | Final merged algorithm | `Round_5/` (`merged3.py`) |

## Repository structure

```
.
├── Round_1 … Round_5/          # notebooks and trading algorithms per round
├── data/round_1 … round_5/     # official prices / trades / observations
├── data/datamodel.py           # Prosperity data model (TradingState, Order, …)
└── Things to remember for next year
```

## Run

Each `*.py` trading file defines a `Trader` class with `run(self, state)`; upload it to the
Prosperity platform or test it locally with a Prosperity backtester (e.g. `prosperity3bt`):

```bash
pip install prosperity3bt
prosperity3bt Round_5/merged3.py 5
```
