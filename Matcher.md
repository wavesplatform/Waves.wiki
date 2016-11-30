The reason behind matcher is to perform secure exchange of assets issued on Waves platform. When user sends an order to Matcher he doesn't transfer ownership of his money to anyone, his money remains on his account until the order is matched with counter-order. And Matcher guarantees to create exchange(`OrderMatch`) transaction on the conditions that are not worser then in user's order. After the transaction confirmed on blockchain user account balances are changed according to amount and order execution price.

##  Limit Order
User initiate his willingness to buy or sell assets by creating, signing and sending Limit Order request to the Matcher node. Order should contain the following fields:

| Field name | Type | Description |
| :--- | :---: | :--- |
| sender        | PublicKeyAccount   | Public key of order creator related to the address from which to spend/receive assets |
| matcher       | PublicKeyAccount   | Public key of matcher to whom user authorise to match his order |
| spendAssetId  | Option[Array[Byte]]| Asset Id that creator wants to spend after exchange. Empty spendAssetId means **WAVES** |
| receiveAssetId| Option[Array[Byte]]| Asset Id that creator wants to receive after exchange. Empty receiveAssetId means **WAVES** |
| price         | Long               | Price for `Asset2` in `Asset1` * 10^8 |
| amount        | Long               | Amount in `Asset1` |
| maxTimestamp  | Long               | Max time of open order to live before execution. Currently max is 1 month |
| matcherFee    | Long               | Fee which goes to Matcher for order matching (execution)
| signature     | Array[Byte]        | Signature of all order data created by private key of sender

`spendAssetId` and `receiveAssetId` form `AssetPair` for which one Order Book is created by the following rule:
`(Asset1, Asset2)` first asset in the pair is an asset with minimal bytes compared byte by byte starting from the first. Empty asset (**WAVES**) is always first in the pair.
```scala
AssetPair(spendAssetId, receiveAssetId) == AssetPair(receiveAssetId, spendAssetId) = (Asset1, Asset2) 
```
Thus for any two different assets one AssetPair is created and corresponding Order Book is used where that pair is traded irrespectively which asset is 'spend' and which is 'received'.

After AssetPair is established Order can be considered of 'BUY' or 'SELL' type  with the following rule:
```scala
val (Asset1, Asset2) = AssetPair(spendAssetId, receiveAssetId)
if (receiveAssetId == Asset1) OrderType.BUY 
else if (spendAssetId == Asset1) OrderType.SELL 
```

## Order validation rules
When new Order is received by matcher all its fields are checked:

1. `amount` should be > 0 and < MaxAmount
1. `price` should be > 0 and < MaxAmount
1. `matcherFee` be > 0 and < MaxAmount
1. `maxTimestamp` should be > now and < than 30 days in the future
1. `signature` should be valid with regards to sender's public key

\* `MaxAmount = 10^16`

Additionally order is validated on internal **Matcher** state:

1. Order with such `id` should not already exist
1. Sum of all open order amounts should be > confirmed balance of that account for all `spendAssetId`

## Matching algorithm

### Price calculation
A new submitted order is matched with some order in `OrderBook` if there is some order, which price is **better** or equal to the submitted one.

1. For 'BUY' order **better**  means there is a 'SELL' order with price < submitted
1. For 'SELL' order **better**  means there is a 'BUY' order with price > submitted

Execution price of `OrderMatch` transaction is always determined by the price of an order that was accepted earlier (order that is already in `OrderBook`).

### Full execution
1. If for received order there is no counter-order matched by price (which price equal or better) it is put in corresponding OrderBook and remains open there until executed or until `maxTimestamp` is reached.
1. If there is an counter-order that matches with received order by price order execution is performed. That means the counter-order removed from Order Book and `OrderMatch` transaction is created and signed by the *Matcher* private key and is sent to the Waves network to be included in the blockchain.
1. If there multiple orders that match a new order the earliest by acceptance time gets chosen.

### Partial execution 
1. If amount of a new `Order` is a big enough to match a few order, Matcher creates several `OrderMatch` transactions. Transactions will have amounts according to opened counter-order sorted in row by their acceptance time.
1. If after a execution of all order at particular price there is still remaining amount from the incoming `Order` and there is no other open orders matched by the price, a new `Order` is put on `OrderBook` with remaining amount out of initial `Order`.
1. If after a match found on the previous step there is still remaining amount from the incoming `Order` and there is no other open orders matched by the price, a new `Order` is put on `OrderBook` with remaining amount out of initial `Order`.
1. If the first matched order in `OrderBook` has amount greater than the new `Order`, `OrderMatch` transaction will be created with amount equals to the incoming `Order`. Partially executed `Order` will be substituted with remaining amount in `OrderBook`.

### Matcher fee calculation
1. `OrderMatch` transaction contains two separate fields for Matcher fee, which goes from *BUY* and *SELL* orders.
If `Order` is fully executed by some transaction, all `matcherFee` is included in that transaction. 
If `Order` is partially executed by some transaction, `matcherFee`, proportionally to the executed amount, is included in that transaction, i.e. ```executedAmount * orderMatcherFee / orderAmount```
If partially executed `Order` is fully executed by some transaction, all remaining `matcherFee` is included in that transaction. 

## OrderMatch fields

New transaction type for blockchain is created for assets exchange.
It contains the following fields: 

| Field name | Type | Description |
| :--- | :---: | :--- |
| buyOrder | Order   | Initial signed order executed in this transaction that *BUY* corresponding `AssetPair` |
| sellOrder | Order   | Initial signed order executed in this transaction that *SELL* corresponding `AssetPair` |
| price | Long | Matching price of orders see [[algorithm][#price-calculation]]. Price is determined for `Asset2` in `Asset1` * 10^8  |
| amount | Long | Executed amount in `Asset1` that is matched from both orders |
| buyMatcherFee | Long | Amount fee for matching from `buyOrder`
| sellMatcherFee | Long | Amount fee for matching from `sellOrder`
| fee | Long | Fee for transaction to be included in block by miner. It is paid from Matcher account
| timestamp | Long| Transaction creation timestamp |
| signature | Array[Byte] | Signature of all transaction data created by Matcher's private key

## OrderMatch validation rules

1. `amount` should be > 0 and < `MaxAmount`
1. `price` should be > 0 and < `MaxAmount`
1. `amount` should be > 0 and < `MaxAmount`
1. `buyMatcherFee` should be > 0 and < `MaxAmount`
1. `sellMatcherFee` should be > 0 and < `MaxAmount`
1. `fee` should be > MinTransactionFee (100000 Wavelets) and < MaxAmount
1. `buyOrder` should has `OrderType.BUY` 
1. `sellOrder` should has `OrderType.SELL`
1. `buyOrder` should be valid according to [[Order validation rules]order-validation-rules] and be not expired
1. `sellOrder` should be valid according to [[Order validation rules]order-validation-rules]  and be not expired
1. Both `orders` should have same `Matcher`
1. Both `orders` should have same `AssetPair`
1. `price` should be not worse than prices in `buyOrder` and `sellOrder`
1. `amount` should not exceed ammounts in `buyOrder` and `sellOrder`
1. `buyMatcherFee` and `sellMatcherFee` should not exceed `matcherFee` in corresponding orders proportionally to the executed `amount`
1. `signature` should be valid with regards to Matcher's public key