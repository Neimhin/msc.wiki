
## Summary of "MSTDB: A Hybrid Storage-Empowered
Scalable Semantic Blockchain Database"

Scalability issue: query blockchain databases. Tradeoff between scalability and security. Can make very secure if all data is in the blocks, but then it is not scalable. Can make more scalable by storing data off-chain, but then is not as secure.

Bitcoin provides limited query APIs, getBlockByHash, getBlockByNum).
Aim: "to build a semantic query layer on the top of a hybrid blockchain storage."
Plan: store bulk of data off-chain, but maintain index and semantic meta data on chain.

IS: index structure.

## Assignment Questions
i. key findings/conclusions/contributions that you think are valuable

ii. tech insights provided to you
> 1. Some weaknesses of TF-IDF
> 2. Vector Commitments, allow for proving that an item is in a specific posititon in a vector without revealing anything else about the vector.
> 3. Divorcing index structure from the underlying database implementation allows the system to support multiple storage media. Tradeoff between optimisation and flexibility. System is intended to be generically useful, so the precise conditions of operation aren't known.

iii. insights relevant to scalability
> 1. Implementing better scalability of a particular functionality (in this case semantic queries) requires the design and deployment of a completely new blockchain system. The lack of compatibility between established blockchains and new blockchains with improved performance is itself a hindrance to scalability, because of the economic/political/emotional dilemmas it creates. This is not the case in computer networking, where layers of the technology stack can be upgraded/changed independently of each other.
> 2.  Hybrid on-chain and off-chain storage. MSTDB makes use of IPFS as a bulk data store, but preprocesses that data and stores index information in the blockchain.
> 3.

