# Reasoning

Blockchain Systems can process transactions and the maximum rate of these transactions is limited by the choice of two parameters: block size and block interval.

 - The block interval defines the average amount of time that passes between the creation of two blocks. If we reduce this time, forks will appear more frequently, which will lead to either non-resolved forks or to decreased throughput since considerable amount of time would be spent on resolving these forks.
 - Larger blocks do however cause slower propagation speeds and will generally lead to huge network usage spikes during block propogation, which in turn will lead to throughput problems and huge forks.

# Waves-NG Solution

Waves addresses this issue by allowing miner to continuosly farm a block during his time of mining.
This continuosly increasing block is called *liquid block*, which becomes immutable when next block refecrencing it is built and appended. *Liquid block* consists of *keyblock* and chain of *microblock*s. The proccess of creating *liquid block* goes as follows:
 - When miner node observes it has the right to create a block, it now creates and sends *keyBlock*, which is regularly just an empty block. 
 - After that, it creates and sends *microblock*s every 3 seconds. *Microblock* is very similar to regular block: it's a pack of transactions, which references its parent: previous *microblock* or *keyblock*. 
 - *Microblocks* are continously mined and propogated to network until a new *keyblock*, referencing current *liquidBlock* appears.

# Microblock Structure
```
generator: PublicKeyAccount 
transactionData: Seq[Transaction]
prevResBlockSig: BlockId
totalResBlockSig: BlockId
signature: ByteStr
```
`totalResBlockSig` is the new total signature of a block with all transcations from blockId=`prevResBlockSig` and own `transactionData`. This means that having a *liquid block* consisting of 1 *keyblock* and 3 *microblock*s:

**KEYBLOCK**() <- **MICRO1**(tx1,tx2) <- **MICRO2**(tx3,tx4) <- **MICRO3**(tx5,tx6)
 
We have 4 versions of last block:

| ID| Transactions |
| :--- | ---:
| `KEYBLOCK.uniqueId` | - |
| `MICRO1.totalResBlockSig` | tx1,tx2 |
| `MICRO2.totalResBlockSig` | tx1,tx2,tx3,tx4 |
| `MICRO3.totalResBlockSig` | tx1,tx2,tx3,tx4,tx5,tx6 |