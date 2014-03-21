Page Status: **DRAFT**

Page Layout Model: [Original Bitcoin client/API calls list](https://en.bitcoin.it/wiki/Original_Bitcoin_client/API_calls_list) from en.bitcoin.it

-----

TODO: 
* Decide on version naming scheme
* Put these individual calls into an index table
* Include details for each method covering (when applicable):
 * Overview / Description
 * Attributes
 * Parameters
 * Authentication
 * Sample usage
 * Errors
 * Other References

-----

## API Methods

**addmultisigaddress** 
```
$ ./peersharesd addmultisigaddress <nrequired> <'["key","key"]'> [account] 
```
Add a nrequired-to-sign multisignature address to the wallet. Each key is a bitcoin address or hex-encoded public key. If [account] is specified, assign address to [account]. 

**backupwallet**
```
$ ./peersharesd backupwallet <destination> 
```
Copies wallet.dat to destination, which can be a directory or a path with filename.

**checkwallet**
```
$ ./peersharesd checkwallet
```

**distribute** 
```
$ ./peersharesd distribute <amount>
```

**dumpprivkey** 
```
$ ./peersharesd dumpprivkey <ppcoinaddress>
```
Reveals the private key corresponding to ppcoinaddress

**encryptwallet**
```
$ ./peersharesd encryptwallet <passphrase>
```
Encrypts the wallet with passphrase

**exportpeercoinkeys**
```
$ ./peersharesd exportpeercoinkeys
```

**getaccount**
```
$ ./peersharesd getaccount <ppcoinaddress>
```
Returns the account associated with the given ppcoin address. 

**getaccountaddress**
```
$ ./peersharesd getaccountaddress <account>
```
Returns the current ppcoin address for receiving payments to this account. 

**getaddressesbyaccount**
```
$ ./peersharesd getaddressesbyaccount <account>
```
Returns the list of addresses for the given account. 

**getbalance** 
```
$ ./peersharesd getbalance <account> [minconf=1]
```
If [account] is not specified, returns the server's total available balance.
If [account] is specified, returns the balance in the account. 

**getblock** 
```
$ ./peersharesd getblock <hash> [txinfo]
```
Returns information about the block with the given hash. 

**getblockcount**
```
$ ./peersharesd getblockcount
```
Returns the number of blocks in the longest block chain. 

**getblockhash** <index>
```
$ ./peersharesd getblockhash <index>
```
Returns hash of block in best-block-chain at index. Index 0 is the genesis block.

**getblocktemplate** [params]
```
$ ./peersharesd getblocktemplate [params]
```
Returns data needed to construct a block to work on. See BIP_0022 for more info on params.

**getcheckpoint**
```
$ ./peersharesd getcheckpoint
```

**getconnectioncount**
```
$ ./peersharesd getconnectioncount
```

**getdifficulty**
```
$ ./peersharesd getdifficulty
```

**getgenerate**
```
$ ./peersharesd getgenerate
```

**gethashespersec**
```
$ ./peersharesd gethashespersec
```

**getinfo**
```
$ ./peersharesd getinfo
```

**getmininginfo**
```
$ ./peersharesd getmininginfo
```

**getnetworkghps**
```
$ ./peersharesd getnetworkghps
```

**getnewaddress** [account]
```
$ ./peersharesd getnewaddress [account]
```

**getpeercoinaddresses** <account>
```
$ ./peersharesd getpeercoinaddresses <account>
```

**getpeerinfo**
```
$ ./peersharesd getpeerinfo
```

**getreceivedbyaccount** <account> [minconf=1]
```
$ ./peersharesd getreceivedbyaccount <account> [minconf=1]
```

**getreceivedbyaddress** <ppcoinaddress> [minconf=1]
```
$ ./peersharesd getreceivedbyaddress <ppcoinaddress> [minconf=1]
```

**gettransaction** <txid>
```
$ ./peersharesd gettransaction <txid>
```

**getwork** [data]
```
$ ./peersharesd getwork [data]
```

**help** [command]
```
$ ./peersharesd help [command]
```

**importprivkey** <ppcoinprivkey> [label]
```
$ ./peersharesd importprivkey <ppcoinprivkey> [label]
```

**keypoolrefill**
```
$ ./peersharesd keypoolrefill
```

**listaccounts** [minconf=1]
```
$ ./peersharesd listaccounts [minconf=1]
```

**listreceivedbyaccount** [minconf=1] [includeempty=false]
```
$ ./peersharesd listreceivedbyaccount [minconf=1] [includeempty=false]
```

**listreceivedbyaddress** [minconf=1] [includeempty=false]
```
$ ./peersharesd listreceivedbyaddress [minconf=1] [includeempty=false]
```

**listsinceblock** [blockhash] [target-confirmations]
```
$ ./peersharesd listsinceblock [blockhash] [target-confirmations]
```

**listtransactions** [account] [count=10] [from=0]
```
$ ./peersharesd listtransactions [account] [count=10] [from=0]
```

**makekeypair** [prefix]
```
$ ./peersharesd makekeypair [prefix]
```

**move** <fromaccount> <toaccount> <amount> [minconf=1] [comment]
```
$ ./peersharesd move <fromaccount> <toaccount> <amount> [minconf=1] [comment]
```

**repairwallet**
```
$ ./peersharesd repairwallet
```

**reservebalance** [<reserve> [amount]]

**sendalert** <message> <privatekey> <minver> <maxver> <priority> <id> [cancelupto]

**sendfrom** <fromaccount> <toppcoinaddress> <amount> [minconf=1] [comment] [comment-to]

**sendmany** <fromaccount> {address:amount,...} [minconf=1] [comment]

**sendtoaddress** <ppcoinaddress> <amount> [comment] [comment-to]

**setaccount** <ppcoinaddress> <account>

**setgenerate** <generate> [genproclimit]

**settxfee** <amount>

**signmessage** <ppcoinaddress> <message>

**stop**

**submitblock** <hex data> [optional-params-obj]

**validateaddress** <ppcoinaddress>

**verifymessage** <ppcoinaddress> <signature> <message>

-----

