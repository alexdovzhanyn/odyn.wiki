This page will serve as a reference point for each of the different parts of the technology. 

There are 2 main types of users:
1. A node
2. A miner

Although these are separate use cases, they will need to utilize a central api server, so the entry for both is `odyn.rb`. The miner needs also to run a miner program. 

### Node
It is the purpose of the node to broadcast transactions to other nodes and miners.

All code for node-specific actions and tools go in the `/node` folder

### Miner
The miner processes transactions by storing them in blocks and running a hashing algorithm to create a proof-of-work.

All code for the miner goes in the `/miner` folder.

### Blockchain
The code behind the actual blockchain, such as the models for a block, chain, ledger, and transaction, are stored in `/lib`
