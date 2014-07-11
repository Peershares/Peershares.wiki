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
Add a nrequired-to-sign multisignature address to the wallet. Each key is a peershares address or hex-encoded public key. If [account] is specified, assign address to [account]. 

**backupwallet**
```
$ ./peersharesd backupwallet <destination> 
```
Copies wallet.dat to destination, which can be a directory or a path with filename.

**checkwallet**
```
$ ./peersharesd checkwallet
```
Checks that the "spent" state of the transactions stored in the wallet matches the state on the current best blockchain.

**distribute** 
```
$ ./peersharesd distribute <cutoff timestamp> <amount> [<proceed>]
```
Distributes dividends after the [cutoff timestamp], in the specified [amount] of Peercoins, if [proceed] = true. Timestamp is in [Epoch](http://www.epochconverter.com/) time. Note that the method *exportpeercoinkeys* must be run before distributing dividends.

Example:
```
$ ./peersharesd distribute 1396899364 5000 true
```
If successful, this will return a Peercoin txid, which can then be looked up with your Peercoin daemon, using the *gettransaction* method.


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
Exports your private keys to Peercoin. This method takes all of your Peershare addresses, gets the associated private keys, converts them to Peercoin, and calls the RPC command *importprivkey* on the Peercoin daemon. 

Note that the Peercoin daemon must be running for this method to work correctly.

Note that this method must be run before attempting to distribute dividends. Otherwise, Peershares does not know where to find the Peercoins to distribute as dividends.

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

**getblockhash**
```
$ ./peersharesd getblockhash <index>
```
Returns hash of block in best-block-chain at index. Index 0 is the genesis block.

**getblocktemplate**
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
Returns the number of connections to other nodes. 

**getdifficulty**
```
$ ./peersharesd getdifficulty
```
Returns the proof-of-work difficulty as a multiple of the minimum difficulty. 

**getgenerate**
```
$ ./peersharesd getgenerate
```
Returns true or false whether peersharesd is currently generating hashes.

**gethashespersec**
```
$ ./peersharesd gethashespersec
```
Returns a recent hashes per second performance measurement while generating. 

**getinfo**
```
$ ./peersharesd getinfo
```

Returns an object containing various state info, including:

```
version
protocolversion
walletversion
balance
new mint
stake
blocks
moneysupply
connections
proxy
ip
difficulty
testnet
keypoololdest
keypoolsize
paytxfee
errors
```

Example output:

```
{
    "version" : "v0.3.0ppc-95-g0118ef1-beta",
    "protocolversion" : 60003,
    "walletversion" : 60000,
    "balance" : 0.00000000,
    "newmint" : 122500.00000000,
    "stake" : 0.00000000,
    "blocks" : 92,
    "moneysupply" : 230000.00000000,
    "connections" : 1,
    "proxy" : "",
    "ip" : "0.0.0.0",
    "difficulty" : 0.00392163,
    "testnet" : false,
    "keypoololdest" : 1395443142,
    "keypoolsize" : 101,
    "paytxfee" : 0.01000000,
    "errors" : ""
}
```

**getmininginfo**
```
$ ./peersharesd getmininginfo
```
Returns an object containing mining-related information:
```
blocks
currentblocksize
currentblocktx
difficulty
errors
generate
genproclimit
hashespersec
pooledtx
testnet
```

Example:

```
{
    "blocks" : 158,
    "currentblocksize" : 1000,
    "currentblocktx" : 0,
    "difficulty" : 0.00393247,
    "errors" : "",
    "generate" : true,
    "genproclimit" : -1,
    "hashespersec" : 1600430,
    "networkghps" : 0.00003804,
    "pooledtx" : 0,
    "testnet" : false
}
```

**getnetworkghps**
```
$ ./peersharesd getnetworkghps
```
Returns the total network hash rate in Ghash per second.

**getnewaddress** 
```
$ ./peersharesd getnewaddress [account]
```
Returns a new Peershares address for receiving payments. If [account] is specified, payments received with the address will be credited to [account]. 

**getpeercoinaddresses** 
```
$ ./peersharesd getpeercoinaddresses <account>
```
This method works like *getaddressesbyaccount* except that it returns a map of Peershares addresses to their associated Peercoin address.

Example:
```
$ ./peersharesd getpeercoinaddresses ''
{
    "DtJmPsz7XjqY3TRnNYGzRVkbkXtpA3AgV4" : "mg1RBTXsczSkehSdJgbAjQFkUPFLLR4qv7",
    "E6UyVzkroQ9ZZnAckxQGVgQVCKTfgCFCrE" : "mtBdHaJcteknB2BTh6iSoaudvApBpo63sX",
    "E89dzcm4gcsCSmiVgTUCZjZAGCbLzmpvue" : "murHnCJpmsUR41jLcbnNse4Jz3ws692zFc",
    "EFWefRKhxPtq2BrqPt4eBXkEqQPKMaFrko" : "n3DJSzsU3eW3dRsgL2NpVSFPZFjqWbEf9V"
}
```
Note that the Peershares addresses are on the left and the Peercoin addresses on the right. These are the Peercoin addresses that get exported when you run the method *exportpeercoinkeys*.

**getpeerinfo**
```
$ ./peersharesd getpeerinfo
```
Returns data about each connected node. 

**getreceivedbyaccount**
```
$ ./peersharesd getreceivedbyaccount <account> [minconf=1]
```
Returns the total amount received by addresses with [account] in transactions with at least [minconf] confirmations. If [account] not provided return will include all transactions to all accounts.

**getreceivedbyaddress**
```
$ ./peersharesd getreceivedbyaddress <ppcoinaddress> [minconf=1]
```
Returns the amount received by <ppcoinaddress> in transactions with at least [minconf] confirmations. It correctly handles the case where someone has sent to the address in multiple transactions. Keep in mind that addresses are only ever used for receiving transactions. Works only for addresses in the local wallet, external addresses will always show 0. 

**gettransaction**
```
$ ./peersharesd gettransaction <txid>
```
Returns an object about the given transaction containing:
```

    "amount" : total amount of the transaction
    "confirmations" : number of confirmations of the transaction
    "txid" : the transaction ID
    "time" : time associated with the transaction.
    "details" - An array of objects containing:
        "account"
        "address"
        "category"
        "amount"
        "fee"
```

Example:
```
{
    "amount" : -20000.00000000,
    "fee" : -0.02000000,
    "confirmations" : 8,
    "blockhash" : "00000000e506883d90c5f3c8057ab873026b6bb75d01cf5c534f9fb15091c78f",
    "blockindex" : 1,
    "txid" : "9b97002a6f74dffa00ef2973a600c5c171bff78c7b118dc4879e5dc69fb675c0",
    "time" : 1395444580,
    "details" : [
        {
            "account" : "",
            "address" : "SjTq66MHP8MUWjKTEuHmfgoRUyTdGUH6a7",
            "category" : "send",
            "amount" : -20000.00000000,
            "fee" : -0.02000000
        }
    ]
}
```

**getwork**
```
$ ./peersharesd getwork [data]
```
If [data] is not specified, returns formatted hash data to work on:

    "midstate" : precomputed hash state after hashing the first half of the data
    "data" : block data
    "hash1" : formatted hash buffer for second hash
    "target" : little endian hash target 

If [data] is specified, tries to solve the block and returns true if it was successful. 

**help**
```
$ ./peersharesd help [command]
```
List commands, or get help for a command. 

**importprivkey**
```
$ ./peersharesd importprivkey <ppcoinprivkey> [label]
```
Adds a private key (as returned by dumpprivkey) to your wallet. This may take a while, as a rescan is done, looking for existing transactions.

**keypoolrefill**
```
$ ./peersharesd keypoolrefill
```
Fills the keypool, requires wallet passphrase to be set. 

**listaccounts**
```
$ ./peersharesd listaccounts [minconf=1]
```
Returns Object that has account names as keys, account balances as values. 

**listreceivedbyaccount**
```
$ ./peersharesd listreceivedbyaccount [minconf=1] [includeempty=false]
```
Returns an array of objects containing:

    "account" : the account of the receiving addresses
    "amount" : total amount received by addresses with this account
    "confirmations" : number of confirmations of the most recent transaction included 

**listreceivedbyaddress**
```
$ ./peersharesd listreceivedbyaddress [minconf=1] [includeempty=false]
```
Returns an array of objects containing:

    "address" : receiving address
    "account" : the account of the receiving address
    "amount" : total amount received by the address
    "confirmations" : number of confirmations of the most recent transaction included 

To get a list of accounts on the system, execute ppcoind listreceivedbyaddress 0 true 

**listsinceblock**
```
$ ./peersharesd listsinceblock [blockhash] [target-confirmations]
```
Get all transactions in blocks since block [blockhash], or all transactions if omitted.

**listtransactions**
```
$ ./peersharesd listtransactions [account] [count=10] [from=0]
```
Returns up to [count] most recent transactions skipping the first [from] transactions for account [account]. If [account] not provided it'll return recent transactions from all accounts. 

Example output:
```
    {
        "account" : "",
        "category" : "immature",
        "amount" : 312.50000000,
        "confirmations" : 9,
        "blockhash" : "ff7e17b98819b5a24548e697a85ee0be03074532cb05e184f4865c4ced1565ff",
        "blockindex" : 1,
        "txid" : "13070cf5b090fa5fc87fc95468276f3b6a66f1d0c75a0d48869280a78a934d0f",
        "time" : 1395950332
    }
```
To save a list of the first 500 transactions to a text file, use:
```
$ ./peersharesd listtransactions "" 500 0 > transactions.txt
```

**makekeypair**
```
$ ./peersharesd makekeypair [prefix]
```

**move**
```
$ ./peersharesd move <fromaccount> <toaccount> <amount> [minconf=1] [comment]
```
Move from one account in your wallet to another 

**repairwallet**
```
$ ./peersharesd repairwallet
```
Checks wallet against the transaction index, fixes spent states if necessary, and removes orphans.

**reservebalance**
```
$ ./peersharesd reservebalance [<reserve> [amount]]
```

**sendalert**
```
$ ./peersharesd sendalert <message> <privatekey> <minver> <maxver> <priority> <id> [cancelupto]
```

**sendfrom**
```
$ ./peersharesd sendfrom <fromaccount> <toppcoinaddress> <amount> [minconf=1] [comment] [comment-to]
```

<amount> is a real and is rounded to 4 decimal places. Will send the given amount to the given address, ensuring the account has a valid balance using [minconf] confirmations. Returns the transaction ID if successful.

**sendmany**
```
$ ./peersharesd sendmany <fromaccount> {address:amount,...} [minconf=1] [comment]
```

**sendtoaddress**
```
$ ./peersharesd sendtoaddress <ppcoinaddress> <amount> [comment] [comment-to]
```

<amount> is a real and is rounded to 4 decimal places. Returns the transaction ID <txid> if successful. 

**setaccount**
```
$ ./peersharesd setaccount <ppcoinaddress> <account>
```
Sets the account associated with the given address. Assigning address that is already assigned to the same account will create a new address associated with that account. 

**setgenerate**
```
$ ./peersharesd setgenerate <generate> [genproclimit]
```
<generate> is true or false to turn generation on or off.
Generation is limited to [genproclimit] processors, -1 is unlimited. 

**settxfee**
```
$ ./peersharesd settxfee <amount>
```

**signmessage**
```
$ ./peersharesd signmessage <ppcoinaddress> <message>
```
Sign a message with the private key of an address. 

**stop**
```
$ ./peersharesd stop
```
Stops the Peershares server.

**submitblock**
```
$ ./peersharesd submitblock <hex data> [optional-params-obj]
```
Attempts to submit a new block to the network.  

**validateaddress**
```
$ ./peersharesd validateaddress <peersharesaddress>
```
Returns information about peersharesaddress:
```
$ ./ppcoind validateaddress EGsYpM3kXoSjnVGMtmt3uVRMscTJ4hWjJL
{
    "isvalid" : true,
    "address" : "EGsYpM3kXoSjnVGMtmt3uVRMscTJ4hWjJL",
    "ismine" : true,
    "pubkey" : "02646ad3498d8d024cf1e103c0a3d04b7bf34db7da30d2c6d84dc377322f3f6803",
    "iscompressed" : true,
    "account" : ""
}
```

**verifymessage** 
```
$ ./peersharesd verifymessage <ppcoinaddress> <signature> <message>
```
Verify a signed message. 