## what's a blockchain?

- immutable and distributed ledger
- a blockchain is a specific implementation of a distributed ledger
- distributed: Each participant has an identical copy
- data is secured using cryptography
  - composed of blocks

## what types of blockchain are there?

- public
  - open network: anyone can be a participant
  - data is shared
  - network is decentralised
  - data is trusted and secure (using consensus)
- hybrid
  - permissioned
  - private

## creating a blockchain

- list of transactions

## types of participants

- known as nodes
- full
  - store entire blockchain history
  - enforce rules of network
  - are interconnected, and form the network
- lightweight
  - connect to full node to:
    - broadcast new transactions
    - read existing transactions

## participant responsibilities

- verify that 
  - transaction can take place between two parties (e.g. person a has units available to give to person b)
  - units haven't already been allocated to another party (known as a double spend) 

- place transaction into unconfirmed transactions pool which await mining

## what's mining?

- validate transactions and incorporate into blocks

- proof of work model
  - computing power expended in solving a mathematical puzzle based on cryptography
  - difficult to solve
  - quick for others to verify

- other models exist

- hashing is used for verification
  - sha256 is common
  - digest is always same length regardless of input
    - is deterministic
  - can be computed quickly and simply
  - small change in input results in unpredictable change in output
    - unable to reverse hash to original input
    - hard to guess inputs close to  original as each output is significantly different
  - other properties include [preimage and collision resistance](https://crypto.stackexchange.com/questions/1173/what-are-preimage-resistance-and-collision-resistance-and-how-can-the-lack-ther)