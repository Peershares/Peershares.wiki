## Peershares Daemon
Compilation and Usage Notes - Updated Feb. 25, 2014

### Retrieve Dependency Packages

```
$ sudo apt-get update
$ sudo apt-get install git build-essential g++ libssl-dev libdb-dev libdb++-dev libboost-all-dev libqrencode-dev qt4-qmake libqt4-dev
```

### Download and Install Mini-UPnPC

```
$ mkdir miniupnpc
$ cd miniupnpc
$ wget "http://miniupnp.tuxfamily.org/files/download.php?file=miniupnpc-1.8.20131209.tar.gz"
$ tar -zxvf download.php?file=miniupnpc-1.8.20131209.tar.gz
$ cd miniupnpc-1.8.20131209/
$ sudo make install
$ cd ~/
```

### Clone the [Peershares Github Repository](https://github.com/Peershares/Peershares)

```
$ git clone https://github.com/Peershares/Peershares.git
```

> Note: If you run into an public key error while attempting to clone the repository, [follow these steps to set up a valid RSA keypair](https://help.github.com/articles/generating-ssh-keys). If you use Github, you can then add that pair to your account, for easier access in the future.


### Compile the Peershares daemon (peersharesd) and Create Peershares configuration file (peershares.conf)

```
$ cd Peershares/src
$ make -f makefile.unix USE_UPNP=
# daemon will be compiled, then move to newly created directory
$ mv peersharesd ~/.Peershares/
$ cd ~/.Peershares/
$ touch peershares.conf
```

In any text editor (vi, vim, nano, etc.) open the file and insert the following content:

```
# 'Clean' configuration file for Peershares development
# Note: This setup does not look for, or connect to, remote network nodes

server=1
testnet=1

rpcuser=pstn
rpcpassword=pstn1
rpcport=9923
```

Save the changes to the file.

### Running the Peershares Daemon

## Peershares Wallet Client
TBA