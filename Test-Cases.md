STATUS: DRAFT

## Scenario: "Frozen"

### Steps to Replicate

**Single Miner Variation**

* Launch a new TestNet network with at least two discrete nodes.
* On one of the nodes, in the _peershares.conf_ file, set `gen=1` to mine the IPO
* The other node will run with a standard _peershares.conf_
* Between blocks 1 and 400, proof-of-work mining will commence, and pay the mining node a reward of 2500 shares per block.
* After block 400 is paid, the mining node will control 100% of the available 1.0M shares.
* At block 401, proof-of-stake minting will kick in

**Multi-Miner Variation**
