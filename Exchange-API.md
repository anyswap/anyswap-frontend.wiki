**Anyswap Exchange API**

## Introduction

Anyswap exchange API URL: https://api.anyswap.exchange/api/

Provide 4 separate endpoints:

| **No.** | **Endpoint** | **Description** |
| --- | --- | --- |
| 1. | /pairs | Details on cryptoassets traded on an exchange. |
| 2. | /tickers | Market related statistics for all markets for the last 24 hours. |
| 3. | /orderbook | Order book depth of any given trading pair, split into two different arrays for bid and ask orders. |
| 4. | /historical | Historical trade data for any given trading pair. |

### Endpoint 1 - /pairs (Overview)

The /pairs endpoint provides a summary on cryptoasset trading pairs available on the exchange. For example, for Anyswap (ANY):
```
{
    "ticker_id":"ANY_FSN",
    "base":"ANY",
    "target":"FSN"
}
```
/pairs endpoint response description:

| Name | Data Type | Category | Description |
| --- | --- | --- | --- |
| ticker_id | string | Mandatory | Identifier of a ticker with delimiter to separate base/target, eg. ANY_FSN |
| base | string | Mandatory | Symbol/currency code of a the base cryptoasset, eg. ANY |
| target | string | Mandatory | Symbol/currency code of the target cryptoasset, eg. FSN |

### Endpoint 2 - /tickers (Market Info)

The /tickers endpoint provides 24-hour pricing and volume information on each market pair available on an exchange.
```
{
    "ticker_id":"ANY_FSN",
    "base_currency":"ANY",
    "target_currency":"FSN",
    "last_price":2.9223826716908485,
    "base_volume":3728294.63048248,
    "target_volume":11233882.22834029,
    "bid":2.9223826716908485,
    "ask":2.9223826716908485,
    "high":3.100065376522769,
    "low":2.9171627491398526
}
```
/tickers endpoint response description:

| Name | Data Type | Category | Description |
| --- | --- | --- | --- |
| ticker_id | string | Mandatory | Identifier of a ticker with delimiter to separate base/target, eg. ANY_FSN |
| base_currency | string | Mandatory | Symbol/currency code of base pair, eg. ANY |
| target_currency | string | Mandatory | Symbol/currency code of target pair, eg. FSN |
| last_price | decimal | Mandatory | Last transacted price of base currency based on given target currency |
| base_volume | decimal | Mandatory | 24 hour trading volume in base pair volume |
| target_volume | decimal | Mandatory | 24 hour trading volume in target pair volume |
| bid | decimal | Mandatory | Current highest bid price |
| ask | decimal | Mandatory | Current lowest ask price |
| high | decimal | Mandatory | Rolling 24-hours highest transaction price |
| low | decimal | Mandatory | Rolling 24-hours lowest transaction price |

### Endpoint 3 - /orderbook (Order book depth details)

The /orderbook/ticker_id endpoint is to provide order book information with at least depth = 100 (50 each side) returned for a given market pair/ticker.

Endpoint parameters:

| Name | Type | Status | Description |
| --- | --- | --- | --- |
| ticker_id | string | Mandatory | A ticker such as "ANY_FSN", with delimiter between different cryptoassets |
| depth | integer | Recommended | Orders depth quantity: [0, 100, 200, 500...]. 0 returns full depth. Depth = 100 means 50 for each bid/ask side.Note that for more liquid or closely priced pairs, the lack of order depth may result in miscalculation of depth/spread. |

Example query:

.../api/orderbook?ticker_id=ANY_FSN&amp;depth=200
```
{
    "ticker_id": "ANY_FSN",
    "timestamp":"1596690560",
    "bids":[
        [
            "2.96484",
            "26895.848696417175"
        ],
        [
            "2.99420",
            "53659.409097475"
        ]
    ],
    "asks":[
        [
            "2.90613",
            "26894.776099040173"
        ],
        [
            "2.87678",
            "53655.15045746602"
        ]
    ]
}
```
Order book response descriptions:

| Name | Data Type | Category | Description |
| --- | --- | --- | --- |
| ticker_id | string | Mandatory | A pair such as "ANY_FSN", with delimiter between different cryptoassets |
| timestamp | timestamp | Recommended | Unix timestamp in milliseconds for when the last updated time occurred. |
| bids | decimal | Mandatory | An array containing 2 elements. The offer price and quantity for each bid order |
| asks | decimal | Mandatory | An array containing 2 elements. The ask price and quantity for each ask order |

### Endpoint 4 - /historical_trades (Historical Data)

The /historical_trades/ticker_id is used to return data on historical completed trades for a given market pair.

Endpoint parameters:

| Name | Data Type | Category | Description |
| --- | --- | --- | --- |
| ticker_id | string | Mandatory | A pair such as "ANY_FSN", with delimiter between different cryptoassets |
| type | string | Mandatory | To indicate nature of trade - buy/sell |
| limit | integer | Recommended | Number of historical trades to retrieve from time of query. [0, 200, 500...]. 0 returns full history. |
| start_time | date | Recommended | Start time from which to query historical trades from |
| end_time | date | Recommended | End time for historical trades query |

Example query:
.../api/historical_trades?ticker_id=ANY_FSN&limit=10

```

"Sell": [
    {
        "trade_id":"0xe3b8cb7d3b04e05916aa913389707cb88c71b1a177b706cf496189463e720d72",
        "price":"2.9215306244296735",
        "base_volume":"169.64922457",
        "target_volume":"495.63540501",
        "trade_timestamp":"1596690821",
        "type":"sell"
    }
],
"Buy": [
    {
        "trade_id":"0xd00aa3789a11117a1d6367979f9975ceb872998095888a5962b9f7d4d5b326a2",
        "price":"2.9454312912598857",
        "base_volume":"86.06782043",
        "target_volume":"253.50685147",
        "trade_timestamp":"1596690808",
        "type":"sell"
    }
]
```
/historical_trades response descriptions:

| Name | Data Type | Category | Description |
| --- | --- | --- | --- |
| trade_id | integer | Mandatory | A unique ID associated with the trade for the currency pair transactionNote: Unix timestamp does not qualify as trade_id. |
| price | decimal | Mandatory | Transaction price in base pair volume. |
| base_volume | decimal | Mandatory | Transaction amount in base pair volume. |
| target_volume | decimal | Mandatory | Transaction amount in target pair volume. |
| trade_timestamp | timestamp | Mandatory | Unix timestamp in milliseconds for when the transaction occurred. |
| type | string | Mandatory | Used to determine the type of the transaction that was completed.Buy – Identifies an ask that was removed from the order book.Sell – Identifies a bid that was removed from the order book. |