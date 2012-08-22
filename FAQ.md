### What's the Difference between PPCoin and Bitcoin?

PPCoin is a crypto-currency project forked from Bitcoin and we aim to achieve energy-efficiency and keep as much as possible the original Bitcoin's preferable properties.

### What's Stake or Proof-of-Stake?

Stake/Proof-of-Stake is term referring to the use of currency itself (ownership) to achieve certain goals. In PPCoin proof-of-stake is used to provide minting and transaction processing in place of proof-of-work. Please refer to our design paper for details of this approach and our implementation.

The 'stake' field in the getinfo output shows the currency amount you currently staked to protect the network. This amount is subject to the holding period of 520-block maturity window before you can use it again (it would return to your balance once matured).

### Why is it energy-efficient when there is still mining?

The energy efficiency we refer to is long-term energy efficiency, as in long term we do not require the use of energy to sustain the network.

Currently proof-of-work remains the most practical way of providing initial minting of a crypto-currency. So we decided to keep it as part of our hybrid design.

### Why do you need central checkpointing?

Decentralization is a hard problem. In our first release we still rely on a centrally broadcasted checkpointing mechanism to fully protect the network. We are actively considering/reviewing proposals to possibly substitute this part of the design and weaken/eliminate central checkpoint in the future to make ppcoin approach the level of decentralization of Bitcoin.

### When can I start generating proof-of-stake blocks?

After 30 days the network would start seeing proof-of-stake blocks. If you have balance ppcoind would automatically try to generate stake for you. If you find a stake the reward is 1 cent per coin-year consumed (can be roughly understood as 1% interest annually). The reward amount is added to your stake amount and is shown together in the 'stake' field of getinfo output.

Because stake is withheld from spending for 520 blocks, if you do need to keep your balance around to be spent soon we provided a configuration option 'reservebalance' to help you keep your balance from being used by stake. You can add a line 'reservebalance=10000' to ppcoin.conf and restart your ppcoind. This way ppcoind would try to keep your balance above 10000 coins when generating stakes.

### Can I use encrypted wallet?

Yes. Encrypted wallet is supported but there is some difference from Bitcoin. If you use an encrypted wallet you would have to unlock the wallet in order to mint blocks. For user security we added an option to the walletpassphrase RPC command to mint block only. In this unlocked wallet mode, one cannot send transaction through RPC command thus providing additional security to the wallet if hacker gains access via RPC.