### Builds
Release builds are built using the same tools as Bitcoin, gitian signatures are published in our [gitian.sigs](https://github.com/ppcoin/gitian.sigs) github repository.  
You can download builds via the link to our [sourceforge](https://sourceforge.net/projects/ppcoin/files/) page.  
If you use linux you can use this command to verify hash of the executables:  
    `openssl dgst -sha256 <executable_file_name>`  
Then compare to the hash value in gitian.sigs assert files.

### Linux
Unpack ppcoin-0.3.0-linux.tar.gz  
GUI mode: run one of bin/32/ppcoin-qt or bin/64/ppcoin-qt depending on your system (32 bits or 64 bits)  
Daemon mode: run one of bin/32/ppcoind and bin/64/ppcoind depending on your system (32 bits or 64 bits)  
You wallet is located in ~/.ppcoin  
Create ppcoin.conf in the wallet directory (required for daemon mode).  

### Windows
Run the setup file ppcoin-0.3.0-win32-setup.exe  
Default installation location is C:\Program Files\PPCoin  
Run ppcoin-qt (GUI mode) or daemon\ppcoind (daemon mode)  
You wallet is located in the user AppData foler. To locate it, type '%appdata%' in Windows Explorer, then look for 'PPCoin' folder.  
Optionally create ppcoin.conf in the wallet directory. Add server=1 to ppcoin.conf to use RPC query capability with Qt.

### Sample ppcoin configuration
    # ppcoin.conf configuration file. Lines beginning with # are comments.

    # Network-related settings:

    # Run on the test network instead of the real ppcoin network (test network will be available later).
    #testnet=0

    # Connect via a socks4 proxy - default none
    #proxy=127.0.0.1:9050
    # Accepting incoming connections
    #listen=1
    # Enable UPnP negotiation with router/firewall to accept incoming connections
    #upnp=1
 
    ##############################################################
    ##            Quick Primer on addnode vs connect            ##
    ##  Let's say for instance you use addnode=4.2.2.4          ##
    ##  addnode will connect you to and tell you about the      ##
    ##    nodes connected to 4.2.2.4.  In addition it will tell ##
    ##    the other nodes connected to it that you exist so     ##
    ##    they can connect to you.                              ##
    ##  connect will not do the above when you 'connect' to it. ##
    ##    It will *only* connect you to 4.2.2.4 and no one else.##
    ##                                                          ##
    ##  So if you're behind a firewall, or have other problems  ##
    ##  finding nodes, add some using 'addnode'.                ##
    ##                                                          ##
    ##  If you want to stay private, use 'connect' to only      ##
    ##  connect to "trusted" nodes.                             ##
    ##                                                          ##
    ##  If you run multiple nodes on a LAN, there's no need for ##
    ##  all of them to open lots of connections.  Instead       ##
    ##  'connect' them all to one node that is port forwarded   ##
    ##  and has lots of connections.                            ##
    ##       Thanks goes to [Noodle] on Freenode.               ##
    ##############################################################
 
    # Use as many addnode= settings as you like to connect to specific peers
    #addnode=69.164.218.197
    #addnode=10.0.0.2:8333

    # ... or use as many connect= settings as you like to connect ONLY
    # to specific peers:
    #connect=69.164.218.197
    #connect=10.0.0.1:8333

    # Maximum number of inbound+outbound connections.
    #maxconnections=


    # JSON-RPC options (for controlling a running ppcoind process)

    #Server mode allows Qt to accept JSON-RPC commands
    #server=1

    # You must set rpcuser and rpcpassword to secure the JSON-RPC api
    #rpcuser=Ulysseys
    #rpcpassword=YourSuperGreatPasswordNumber_DO_NOT_USE_THIS_OR_YOU_WILL_GET_ROBBED_385593

    # How many seconds ppcoin will wait for a complete RPC HTTP request.
    # after the HTTP connection is established. 
    #rpctimeout=30
 
    # By default, only RPC connections from localhost are allowed.  Specify
    # as many rpcallowip= settings as you like to allow connections from
    # other hosts (and you may use * as a wildcard character):
    #rpcallowip=10.1.1.34
    #rpcallowip=192.168.1.*
 
    # Listen for RPC connections on this TCP port:
    #rpcport=9902

    # You can use ppcoind to send commands to ppcoind
    # running on another host using this option:
    #rpcconnect=127.0.0.1

    # Use Secure Sockets Layer (also known as TLS or HTTPS) to communicate
    # with ppcoind
    #rpcssl=1

    # OpenSSL settings used when rpcssl=1
    #rpcsslciphers=TLSv1+HIGH:!SSLv2:!aNULL:!eNULL:!AH:!3DES:@STRENGTH
    #rpcsslcertificatechainfile=server.cert
    #rpcsslprivatekeyfile=server.pem


    # Miscellaneous options

    # Set gen=1 to attempt to generate ppcoins using built-in CPU mining
    #gen=0
 
    # Use SSE instructions to try to generate ppcoins faster with built-in CPU mining
    #4way=1

    # Pre-generate this many public/private key pairs, so wallet backups will be valid for
    # both prior transactions and several dozen future transactions.
    #keypool=100
 
    # Pay transaction fee amount per kilo-byte. Default 0.01 (1 cent)
    # Minimum required 0.01 (1 cent)
    #paytxfee=0.01

### Mining
You should be able to use most bitcoin miners. RPC port default is 9902 for ppcoind.
Note: ppcoin does _not_ support merge mining with bitcoin