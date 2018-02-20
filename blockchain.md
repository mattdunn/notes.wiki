## what's a blockchain?

- immutable and distributed ledger
- a blockchain is a specific implementation of a distributed ledger
- distributed: Each participant has an identical copy
- data is secured using cryptography
  - composed of blocks

## what types of blockchain are there?

- public (permissionless)
  - open network: anyone can be a participant
  - data is shared
  - network is decentralised
  - data is trusted and secure (using consensus)
- hybrid
  - public (permissioned)
  - private (permissioned)
- [description of the three types](https://hackernoon.com/3-popular-types-of-blockchains-you-need-to-know-7a5b98ee545a)

## what types of network participants are there?

- known as nodes
- full
  - store entire blockchain history
  - enforce rules of network (e.g total amount of money in the system)
  - are interconnected, and form the network
- lightweight
  - connect to full node to:
    - broadcast new transactions
    - read existing transactions

## what are the participant's responsibilities?

- verify that 
  - transaction can take place between two parties (e.g. person a has units available to give to person b)
  - units haven't already been allocated to another party (known as a double spend) 

- place transaction into unconfirmed transactions pool which await mining

## what's mining?

- validate transactions and incorporate into blocks
- transactions may include fees that are paid to the miner that successfully includes a transaction in a block

## what validation models are there?

- proof of work
  - computing power expended in solving a mathematical puzzle based on cryptography
  - difficult to solve
  - quick for others to verify (by computing a hash)

- [proof of stake](https://github.com/ethereum/wiki/wiki/Proof-of-Stake-FAQ)
  - examples: ethereum creating casper; [algorand](https://people.csail.mit.edu/nickolai/papers/gilad-algorand-eprint.pdf)
- [proof of capacity](https://coincentral.com/what-is-proof-of-capacity/)
- proof of activity
- proof of burn
- proof of elapsed time
- [taxonomy of consensus algorithms](https://hackernoon.com/a-hitchhikers-guide-to-consensus-algorithms-d81aae3eb0e3)

## why use hashing for verification?

- digest is always same length regardless of input
  - is deterministic
- can be computed quickly and simply
- small change in input results in unpredictable change in output
  - unable to reverse hash to original input
  - hard to guess inputs close to  original as each output is significantly different
- other properties include [preimage and collision resistance](https://crypto.stackexchange.com/questions/1173/what-are-preimage-resistance-and-collision-resistance-and-how-can-the-lack-ther)
- sha256 is common

## what does a block contain?

- blocks contain
  - hash of previous block
  - hash of current block 
  - nonce
  - timestamp 
  - list of transactions
  - merkle root of transactions

- difficulty
  - hash of current block has to start with a number of zeros
  - is mechanism to adjust average time to solve the puzzle
  - changed based on number of miners available in network

- the hash of the previous block being an input into the next block is what forms the chain and means only one problem is being solved by all miners at any one time

- merkle root of transactions ensures the set of transactions hasn't changed or been reordered 

## whats proof of work in detail?

- compile a set of unconfirmed transactions
- include a transaction for reward for completing the puzzle
  - new cryptocurrency is introduced (minted) by the mining process
- continuously manipulate the nonce until the computed hash includes the required number of leading zeroes
```
  hash(hash of previous block, transactions, nonce) = 000000000020e8ad9047dd39466b3c8974e592c2fa383d4a3960714caef0c4f2
```

## what attacks are possible?

- 51% attack
  - a group containing 51% of mining power could act in a malicious way (e.g. re-write transaction history) 

## what's forking? 

- [forking](https://medium.com/@lightcoin/the-differences-between-a-hard-fork-a-soft-fork-and-a-chain-split-and-what-they-mean-for-the-769273f358c9)