If difference between Payment transaction's timestamp and last block's timestamp more than **90 minutes** transaction consider outdated and will be removed from UTX pool on full node.

### Propagation to network

1. If new unconfirmed tx appears in pool it will be broadcast to connected peers
2. Periodically one random unconfirmed tx from pool broadcast to connected peers
