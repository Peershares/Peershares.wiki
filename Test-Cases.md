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

Notes:

At block 400, the network "stalled" and proof-of-stake did not start up as expected. Block 400 output of `getinfo` on the mining node:

```
{
    "version" : "v0.3.0ppc-132-ge05f93f-dirty-beta",
    "protocolversion" : 60003,
    "walletversion" : 60000,
    "balance" : 802500.00000000,
    "newmint" : 197500.00000000,
    "stake" : 0.00000000,
    "blocks" : 400,
    "moneysupply" : 1000000.00000000,
    "connections" : 2,
    "proxy" : "",
    "ip" : "172.15.131.27",
    "difficulty" : 0.00024887,
    "testnet" : true,
    "keypoololdest" : 1395890309,
    "keypoolsize" : 102,
    "paytxfee" : 0.01000000,
    "errors" : ""
}
```

Output from `listtransactions` on the mining node:

```
[
    {
        "account" : "",
        "category" : "immature",
        "amount" : 2500.00000000,
        "confirmations" : 10,
        "blockhash" : "000003d87a39a4751242df82c0048dc877b1250090adda97fc2c462839bb30e2",
        "blockindex" : 0,
        "txid" : "20087d247b3c8d91d3eee88ee32fa2e658d919aab56c74dcdffcbfc25f6e3fe5",
        "time" : 1395890366
    },
    {
        "account" : "",
        "category" : "immature",
        "amount" : 2500.00000000,
        "confirmations" : 11,
        "blockhash" : "00000c3f7fcef0c9888338802468e97285c70602e862ecb1e52e270e45f1c89d",
        "blockindex" : 0,
        "txid" : "5de9f2b83fa9614a275fa459fed5803b36eb094796b5ba2f3fbea1819b4a19a9",
        "time" : 1395890366
    },
    {
        "account" : "",
        "category" : "immature",
        "amount" : 2500.00000000,
        "confirmations" : 9,
        "blockhash" : "000009dad8c6cf8b8551b507e47c2c947fc3829c7774acb674fe566e349bae9c",
        "blockindex" : 0,
        "txid" : "9993cf5ddfdd6c4fa50da88adff88926da264f8720b687fe3bb5d5bc76a8757f",
        "time" : 1395890366
    },
    {
        "account" : "",
        "category" : "immature",
        "amount" : 2500.00000000,
        "confirmations" : 5,
        "blockhash" : "00000e0f293365d5cced7f0ffc326e8d8a6ee6d63e2f9db9f92878acf12e0c1f",
        "blockindex" : 0,
        "txid" : "2fe6768da7fc9c00cbc43190317635b001bb29a87bd000fdb36f20fa32bf8298",
        "time" : 1395890367
    },
    {
        "account" : "",
        "category" : "immature",
        "amount" : 2500.00000000,
        "confirmations" : 7,
        "blockhash" : "000006f24e466a07df040295c801dc078f1527249136614b9c38087c412cecbd",
        "blockindex" : 0,
        "txid" : "b177b892966a9cf0e55ee8b046f48e4c43fd30859dfb4faf08fa1ed921a005b1",
        "time" : 1395890367
    },
    {
        "account" : "",
        "category" : "immature",
        "amount" : 2500.00000000,
        "confirmations" : 6,
        "blockhash" : "00000f85528eda6ee42e6c4a0d76db0511ef7ee5f2d932860670347379cb932f",
        "blockindex" : 0,
        "txid" : "dfc55cf40fef2e3732c8752556676a99a29131187758d1a16b6b8d45f3da41c8",
        "time" : 1395890367
    },
    {
        "account" : "",
        "category" : "immature",
        "amount" : 2500.00000000,
        "confirmations" : 3,
        "blockhash" : "0000051c4e1abe1684306d0257e4cf38dfe0747f4fab5a2f7c42334970e535b5",
        "blockindex" : 0,
        "txid" : "157d7e2f66aca52c4b9f6844f2fececd4b16f7670c10289ebb9338fe93f3dcc4",
        "time" : 1395890368
    },
    {
        "account" : "",
        "category" : "immature",
        "amount" : 2500.00000000,
        "confirmations" : 4,
        "blockhash" : "0000096c6ae747bf692389ecfebd5f7e94b2b37087ed42b0a28cb51f179277d9",
        "blockindex" : 0,
        "txid" : "3a37b4af835dbe09d1e8dd6a87026e44f581652e9bfa67ee5371ceaad011fc9e",
        "time" : 1395890368
    },
    {
        "account" : "",
        "category" : "immature",
        "amount" : 2500.00000000,
        "confirmations" : 2,
        "blockhash" : "0000027bb8b2c8ecd025a7bd091b1914e2684e36bb9f50e39bc38d26001ba403",
        "blockindex" : 0,
        "txid" : "e4c3e1cdde62191972205b6c76b9203307132b49f3ac4a1ea876e25f90082a22",
        "time" : 1395890369
    },
    {
        "account" : "",
        "category" : "immature",
        "amount" : 2500.00000000,
        "confirmations" : 1,
        "blockhash" : "00000f31b737fe1d2f259084298f3dd6ee755027a65d3504f13e92c24c9a0334",
        "blockindex" : 0,
        "txid" : "6ed50cc8a307c1ecd0d2517c511087704eb3d9cb19e5ef940404342eb1f415f1",
        "time" : 1395890370
    }
]
```

Mining node [debug.log](https://gist.github.com/pennybreak/9799558) file, at block 400.

**Multi-Miner Variation**
