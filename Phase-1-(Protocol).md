## Phase Functional Overview

* Generate genesis block
* Minimum coin age required for minting reduced to 3 days from 30 and coin maturity reduced to 100 from 500 to allow quick shift to proof of stake minting after genesis block.
* Constants for total number of IPO shares (set to 1000000) and block height after which system switches from proof of work to proof of stake (set to 400) added.
* When block height is <= 400, blocks will be proof of work, otherwise proof of stake.
* The initial target interval for blocks will be 30 minutes to keep the blockchain small.
* Proof of stake distribution equal to 1% annual increase in the coinbase, the same as Peercoin.

## Business Use Cases / User Stories
A company has decided to issue 1000000 of its own Peershares. They download the compiled code and start a genesis block. After this the hash of the genesis block must be placed in the source code and then recompiled. The new version is to be run on two nodes both held by the issuer which should result in 1000000 shares being created from 400 PoW blocks. After these seed PoW blocks, only PoS blocks are found at an average interval of 30 minutes (branch 0.1.1-For-Testing-Only has a block target of 15 seconds to allow for rapid testing).

## Dependencies
TBA

## Test Cases
TBA

