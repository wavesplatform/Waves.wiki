# Reasoning

Blockchain Systems can process transactions and the maximum rate of these transactions is limited by the choice of two parameters: block size and block interval.

 - The block interval defines the average amount of time that passes between the creation of two blocks. If we reduce this time, forks will appear more frequently, which will lead to either non-resolved forks or to decreased throughput since considerable amount of time would be spent on resolving these forks.
 - Larger blocks do however cause slower propagation speeds and will generally lead to huge network usage spikes during block propogation, which in turn will lead to throughput problems and huge forks.

# Proposal

Waves addresses this issue by allowing miner to continuosly farm a block during his time of mining.
When miner node observes it has the right to create a block, it now creates and sends *keyBlock*, which is just an empty block. After that, it sends *microblock*s every 3 seconds until it applies next *keyBlock*