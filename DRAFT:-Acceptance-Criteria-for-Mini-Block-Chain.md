```
PLEASE NOTE: THESE REQUIREMENTS ARE CURRENTLY IN DRAFT FORM AND UNTIL THEY HAVE BEEN FORMALLY PUBLISHED, WILL NOT BE CONSIDERED VALID CRITERIA FOR A BOUNTY PAYOUT. Publication of these requirements for acceptance is scheduled for the first half of March, 2014, but is subject to change.
```
### Basic Implementation

_Extension of [bitfreak!'s bounty](https://bitcointalk.org/index.php?topic=371601.msg3970918#msg3970918)_

In order to receive this bounty you must submit a working implementation of the mini-blockchain scheme, and optionally it may include a graphical GUI. The implementation should include all of the 3 core components in order to prove that the mini-blockchain scheme does what we say it does but the implementation doesn't have to include any of the extra features described in the bonus bounties. The implementation should abide by the following specifications:

* [Mini-Blockchain](http://bitfreak.info/mbc-wiki/index.php?title=Mini-blockchain) should have a **5 or 7 day cycle** _(Need confirmation, in relation to the expected dividend period for entities issuing Peershares)_
* [Proof chain](http://bitfreak.info/mbc-wiki/index.php?title=Proof_chain) should consist of block headers, not proof-cells
* [Account tree](http://bitfreak.info/mbc-wiki/index.php?title=Account_tree) should preferably be some type of hash tree
* Should [prevent reuse of signed transactions](http://bitfreak.info/mbc-wiki/index.php?title=Transaction_Signing) with limited duplicate checking
* Should have guards against [secret chain attack](http://bitfreak.info/mbc-wiki/index.php?title=Weaknesses_and_attack_vectors)
* Block time should be between 10 mins and 30 minutes _(Need confirmation, to make sure that this matches the initial Peershares block spacing)_

### Extended Implementation

**Secure 0-Confirmation Transactions**
You may earn a bonus reward by adding support for [secure 0-confirmation transactions](http://bitfreak.info/mbc-wiki/index.php?title=Secure_0-confirmation_transactions) in the main client implementation. Secure 0-conformation transactions can be made possible with a [withdrawal limit](http://bitfreak.info/mbc-wiki/index.php?title=Withdrawal_limit) combined with a system for [punishing double-spending](http://bitfreak.info/mbc-wiki/index.php?title=Punishing_double-spending) and should have the following specifications:

* Default withdrawal limit should be unlimited
* Withdrawal limit update delay should be at least an hour

### Implementation Specifications Not Applicable to the Peershares Project

Some of the original payout criteria do not appear to be valuable to Peershares requirements for the mini block chain. If I've made assumptions incorrectly here, please let me know.

* Should have improved ASIC resistance (check out ProtoShares and Quark) _(Need confirmation, but should not be relevant to Peershare's PoS implementation. Initial distribution of coins won't be publicly available, so use of ASICs will not lead to an "arms race")_
* Max block size of 1 to 5 MB unless using dynamic system _(Need confirmation, the smaller number of Peershares transactions in a given block should not be concerned with this requirement, at least for the mid-term)
* [Quantum-Safe](http://bitcoinmagazine.com/6021/bitcoin-is-not-quantum-safe-and-how-we-can-fix/) Signature Scheme _(Need confirmation, it is not expected that Peershare's primarily-PoS network scheme would not be affected by advances in computing power)

### Possible Requirements Specific to Peershares' Implementation For Follow-up

* Period of time before the mini block chain is "pruned" equal or greater than the time between dividend payments?
* Evaluate potential attack vectors with regards to the differences of Proof-of-Work vs. Proof-of-Stake that could occur due to block pruning
* Checkpointing?