### What's the Difference between PPCoin and Bitcoin?

PPCoin is a crypto-currency project forked from Bitcoin and we aim to achieve energy-efficiency and keep as much as possible the original Bitcoin's preferable properties.

### What's Stake or Proof-of-Stake?

Stake/Proof-of-Stake is term referring to the use of currency itself (ownership) to achieve certain goals. In PPCoin proof-of-stake is used to provide minting and transaction processing in place of proof-of-work. Please refer to our design paper for details of this approach and our implementation.

The 'stake' field in the getinfo output shows the currency amount you currently staked to protect the network. This amount is subject to the holding period of 520-block maturity window before you can use it again (it would return to your balance once matured).

### How is it energy-efficient when there is still mining?

The energy efficiency we refer to is long-term energy efficiency, as in long term we do not require the use of energy to sustain the network.

Currently proof-of-work remains the most practical way of providing initial minting of a crypto-currency. So we decided to keep it as part of our hybrid design.

### Why do you need central checkpointing?

As of our v0.2 centrally broadcasted checkpointing is no longer a critical part of the protocol. It's main purpose now is to defend the network during the initial growth period and help ensure a smooth upgrade path if critical vulnerability is found. We are confident that central checkpointing can now be gradually weakened and eventually removed to achieve similar decentralization level of Bitcoin as the ppcoin network matures.

### When can I start generating proof-of-stake blocks?

After 30 days the network would start seeing proof-of-stake blocks. If you have balance ppcoind would automatically try to generate stake for you. If you find a stake the reward is 1 cent per coin-year consumed (can be roughly understood as 1% interest annually). The reward amount is added to your stake amount and is shown together in the 'stake' field of getinfo output.

Because stake is withheld from spending for 520 blocks, if you do need to keep your balance around to be spent soon we provided a configuration option 'reservebalance' to help you keep your balance from being used by stake. You can add a line 'reservebalance=10000' to ppcoin.conf and restart your ppcoind. This way ppcoind would try to keep your balance above 10000 coins when generating stakes.

### Can I use encrypted wallet?

Yes. Encrypted wallet is supported but there is some difference from Bitcoin. If you use an encrypted wallet you would have to unlock the wallet in order to mint blocks. For user security we added an option to the walletpassphrase RPC command to mint block only. In this unlocked wallet mode, one cannot send transaction through RPC command thus providing additional security to the wallet if hacker gains access via RPC.

### Is there a cap on total money supply like Bitcoin's 21 million?

Unlike bitcoin, ppcoin does not have a fixed money supply cap. However this does not mean that ppcoin is significantly more inflationary than Bitcoin. The minting design attempts to better mimick gold than Bitcoin does in our opinion. Gold does not have a known money supply cap either, but we know it's reliably scarce. For many years annual inflation of gold is around 1-3%. In ppcoin there are two types of minting, proof-of-work and proof-of-stake. The proof-of-work minting rate is regulated by Moore's Law, which dictates that our ability in proof-of-work grows exponentially. We are aware that Moore's Law eventually has to end, but by that time inflation in ppcoin is likely already approaching gold's level. The proof-of-stake minting introduces at most 1% annual inflation. Meanwhile ppcoin's transaction fees are destroyed to counterbalance these inflationary forces. So overall ppcoin's minting design is still a very low future-inflation design comparable to Bitcoin.

There is a 2-billion coin max value in the source code, however that is only used for consistency checking and is not meant to be part of the minting design.

Since 0.2 release a 'moneysupply' stat is included in the getinfo output so everyone can see how many coins are in the market.

### How do I generate a vanity address containing some pattern like in a bitcoin vanity address?

(courtesy of dreamwatcher)  
`vanitygen -X 55 <pattern>`  
Once the key is generated you can use `ppcoind importprivkey <privkey>` to import it into your wallet.