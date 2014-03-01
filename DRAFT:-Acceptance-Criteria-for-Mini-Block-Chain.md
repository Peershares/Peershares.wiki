> PLEASE NOTE: THESE REQUIREMENTS ARE CURRENTLY IN DRAFT FORM AND UNTIL THEY HAVE BEEN FORMALLY PUBLISHED, WILL NOT BE CONSIDERED VALID CRITERIA FOR A BOUNTY PAYOUT. Publication of these requirements for acceptance is scheduled for the first half of March, 2014, but is subject to change.

## Basic Implementation

_Extension of [bitfreak!'s bounty](https://bitcointalk.org/index.php?topic=371601.msg3970918#msg3970918)_

In order to receive this bounty you must submit a working implementation of the mini-blockchain scheme. The implementation should include all of the 3 core components in order to prove that the mini-blockchain scheme does what we say it does but the implementation doesn't have to include any of the extra features described in the bonus bounties. The implementation should abide by the following specifications:

* [Mini-Blockchain](http://bitfreak.info/mbc-wiki/index.php?title=Mini-blockchain) Blockchain should be 1.000 blocks in length
* [Proof chain](http://bitfreak.info/mbc-wiki/index.php?title=Proof_chain) should consist of block headers, not proof-cells
* [Account tree](http://bitfreak.info/mbc-wiki/index.php?title=Account_tree) should preferably be some type of hash tree
* Should [prevent reuse of signed transactions](http://bitfreak.info/mbc-wiki/index.php?title=Transaction_Signing) with limited duplicate checking
* Should have guards against [secret chain attack](http://bitfreak.info/mbc-wiki/index.php?title=Weaknesses_and_attack_vectors)
* Implementation of secure 0-confirmation transactions, withdrawal limits and a scheme for punishing double spending is to be excluded from the solution.
* Leave the block target interval and size unchanged from the Peercoin values. However, block target interval can be compressed in the test environment to expedite testing and still be considered a valid test._

## Implementation Specifications Not Applicable to the Peershares Project

Some of the original payout criteria do not appear to be valuable to Peershares requirements for the mini block chain. If I've made assumptions incorrectly here, please let me know.

* Should have improved ASIC resistance (check out ProtoShares and Quark) _(Need confirmation, but should not be relevant to Peershare's PoS implementation. Initial distribution of coins won't be publicly available, so use of ASICs will not lead to an "arms race")_
* Max block size of 1 to 5 MB unless using dynamic system _(Need confirmation, the smaller number of Peershares transactions in a given block should not be concerned with this requirement, at least for the mid-term)
* [Quantum-Safe](http://bitcoinmagazine.com/6021/bitcoin-is-not-quantum-safe-and-how-we-can-fix/) Signature Scheme _(Need confirmation, it is not expected that Peershare's primarily-PoS network scheme would not be affected by advances in computing power)

## Requirements Specific to Peershares' Implementation

* Evaluate potential attack vectors with regards to the differences of Proof-of-Work vs. Proof-of-Stake that could occur due to block pruning
* Solution must be built from a Peercoin fork, so that moving it into the similar Peershares code will be simple.