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

addmultisigaddress <nrequired> <'["key","key"]'> [account]

backupwallet <destination>

checkwallet

distribute <amount>

dumpprivkey <ppcoinaddress>

encryptwallet <passphrase>

exportpeercoinkeys

getaccount <ppcoinaddress>

getaccountaddress <account>

getaddressesbyaccount <account>

getbalance [account] [minconf=1]

getblock <hash> [txinfo]

getblockcount

getblockhash <index>

getblocktemplate [params]

getcheckpoint

getconnectioncount

getdifficulty

getgenerate

gethashespersec

getinfo

getmininginfo

getnetworkghps

getnewaddress [account]

getpeercoinaddresses <account>

getpeerinfo

getreceivedbyaccount <account> [minconf=1]

getreceivedbyaddress <ppcoinaddress> [minconf=1]

gettransaction <txid>

getwork [data]

help [command]

importprivkey <ppcoinprivkey> [label]

keypoolrefill

listaccounts [minconf=1]

listreceivedbyaccount [minconf=1] [includeempty=false]

listreceivedbyaddress [minconf=1] [includeempty=false]

listsinceblock [blockhash] [target-confirmations]

listtransactions [account] [count=10] [from=0]

makekeypair [prefix]

move <fromaccount> <toaccount> <amount> [minconf=1] [comment]

repairwallet

reservebalance [<reserve> [amount]]

sendalert <message> <privatekey> <minver> <maxver> <priority> <id> [cancelupto]

sendfrom <fromaccount> <toppcoinaddress> <amount> [minconf=1] [comment] [comment-to]

sendmany <fromaccount> {address:amount,...} [minconf=1] [comment]

sendtoaddress <ppcoinaddress> <amount> [comment] [comment-to]

setaccount <ppcoinaddress> <account>

setgenerate <generate> [genproclimit]

settxfee <amount>

signmessage <ppcoinaddress> <message>

stop

submitblock <hex data> [optional-params-obj]

validateaddress <ppcoinaddress>

verifymessage <ppcoinaddress> <signature> <message>

-----

Command | Parameters | Description | Sample Usage
--------|------------|-------------|-------------
addmultisigaddress | <nrequired> <'["key","key"]'> [account] | Add a nrequired-to-sign multisignature address to the wallet. Each key is a bitcoin address or hex-encoded public key. If [account] is specified, assign address to [account]. |