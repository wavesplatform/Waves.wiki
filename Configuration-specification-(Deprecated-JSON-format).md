**_INFO_**

This document describes deprecated configuration file format (JSON-based). It could be applied to versions of Waves Node before version 0.6.0. For description of new (HOCON-based) configuration file, please, see [[Waves Node configuration file]].

***

Here is the waves testnet node configuration example.

```
{
  "p2p": {
    "nodeName": "",
    "bindAddress": "0.0.0.0",
    "myAddress": "",
    "upnp": false,
    "upnpGatewayTimeout": 7000,
    "upnpDiscoverTimeout": 3000,
    "port": 6863,
    "knownPeers": [
      "52.30.47.67:6863",
      "52.28.66.217:6863",
      "52.77.111.219:6863",
      "52.51.92.182:6863"
    ],
    "maxConnections": 30
  },
  "walletDir": "",
  "walletSeed": "",
  "walletPassword": "ridethewaves!",
  "dataDir": "",
  "rpcEnabled": false,
  "rpcPort": 6869,
  "rpcAddress": "127.0.0.1",
  "blockGenerationDelay": 15000,
  "historySynchronizerTimeout": 15,
  "cors": true,
  "maxRollback": 100,
  "apiKeyHash": "H6nsiifwYKYEx6YzYD7woP1XCn72RVvx6tC1zjjLXqsu", // ridethewaves!
  "history": "blockchain",
  "offlineGeneration": false,
  "testnet": true,
  "loggingLevel": "info",
  "genesisSignature": "4YJxQUyWx6qJYKPePN1CWjzZAbZ3rNPXZ9JteU1G9J4j2zK1Pa5LjvFtMs5ZdM8JRmZKAKqsNmLyuXjBUSCXyS8k",
  "checkpoints": {
    "publicKey": "4PvoqxpWi7kCA9N3UXcEB9CZx4iPPeHX9jSYdAioPhnr"
  },
  "feeMap": {    
    "2": {
      "Waves": 100000
    },
    "3": {
      "Waves": 100000000
    },
    "4": {
      "Waves": 100000,
      "4764Pr9DpKQAHAjAVA2uqnrYidLMnM7vpDDLCDWujFTt": 1
    },
    "5": {
      "Waves": 100000
    },
    "6": {
      "Waves": 100000
    },
    "7": {
      "Waves": 100000
    },
    "8": {
      "Waves": 100000
    },
    "9": {
      "Waves": 100000
    }
  }
}
```

Let's talk about each of the options in more detail.

` {"p2p": {` - this section describes the network settings node.

`   "nodeName": "",` - visible name of the node that others can request.

`   "bindAddress": "0.0.0.0",` - local ip address of the interface on which node will wait for external connections.
> in other parts of this document you explain whether it makes sense to change values and in which situation. Maybe you could expand here also. Explain if the node admin would need to modifiy this value and why, and give examples if it makes sense.

`   "myAddress": "",` - external (!) ip address and port of your node, it is necessary to work behind NAT in most cloud hosting, where the machine does not interface directly with the external address. If you do not specify it, then your node connects to the network, but other nodes will not be storing it locally to reconnect later. Other nodes are connected to your node using these data. The format of this parameter is "ip:port".
> the node doesn't detect it own IP address by itself? other coins are doing that (NEM).  
> what if people are running their nodes from home and the ISP provides a dynamic ip? Can this be a DynDNS address?

`   "upnp": false,` - whether to use UPNP. You can use it for port forwarding from your NAT to the port of the node behind NAT. It's useless on most cloud hosting.
> explain a plausible situation where 'true' would make sense

`   "upnpGatewayTimeout": 7000,` - timeout for UPNP.

`   "upnpDiscoverTimeout": 3000,` - timeout for UPNP.

`   "port": 6863,` - port other nodes use to connect to your node. Check that the port is opened, otherwise your node will connect only using outgoing ports[ and explain consequence].
> I'm pretty sure @mx and others said in Slack *multiple* times there was no need to open ports to run a full node. You could clarify if this port needs to be specifically open in a firewall and situations when it's not needed. You could also provide info or a link to diagnose/troubleshooting instructions to verify the node is running correctly.
> You should also clearly mention 6863/testnet vs 6868/mainnet

`   "knownPeers": [...]` - bootstrap nodes to which your node will establish outgoing connections when initializing.

` },`

` "walletDir": “”` - directory where the wallet file will be located. **Attention! Create it yourself in a secure location, or waves/wallet folder will be created in your home directory [isn't this instead 'waves user home folder'?]. Keep your wallet in a safe place and create a backup! Allow the wallet file access only to the user from under which you launch the app.**

` "walletSeed": "",` - wallet seed encoded to Base58. This is the master string used to create all the public and private keys in your wallet. **Attention! Keep it in the safest place possible! ** You can paste it here if you want to recreate an existing Waves wallet. Then it is recommended to remove the seed from the config file, since it will be stored (encrypted if you use a password) in the wallet file. If you don't have any wallet in the wallet directory, running the waves app for the first time will create a seed for you and also a wallet file. In this case, the seed will be displayed in the output as the node starts. If you miss it or if you don't want to check the log files, it will also be available in Swagger using the wallet/seed method. **If an attacker gains access to this seed string, he has access to all the balances on all your addresses!**

` "walletPassword": "...",` - password to unlock the wallet file. **Attention! Keep it safe! If an attacker gets your wallet file and password, he will get full access to your funds.** If you don't have any wallet in the wallet directory, running the waves app for the first time will create a new wallet file with this password. If you don't set a password during wallet creation, the wallet file will be [unprotected/unencrypted]. In case your wallet file is password-protected, you should set the password here to be able to make transactions. The wallet seed is not necessary to generate new addresses, just this password is enough for that.

` "dataDir": "...",` - directory where the blockchain file will be located. It's better to set it yourself, otherwise it will be created in the [waves / data folder in your home directory.]
> describe the default locations for Linux, Windows and Mac?

` "rpcEnabled": false,` - RPC api switch flag.

` "rpcPort": 6869,` - RPC port.

` "rpcAddress": "127.0.0.1",` - IP address of the available API. **Attention! For better security, do not change it from 127.0.0.1 if you do not know what you're doing! For external access you should use instead [Nginx's proxy_pass module](http://nginx.org/ru/docs/http/ngx_http_proxy_module.html) or [SSH port-forwarding](http://blog.trackets.com/2014/05/17/ssh-tunnel-local-and-remote-port-forwarding-explained-with-examples.html).**

` "blockGenerationDelay": 15000,` - trying to create a block every N milliseconds after the statistically calculated time. It makes no sense to change it.

` "historySynchronizerTimeout": 15,` - the maximum waiting time for a response from a remote server at block synchronization.

` "cors": true,` - it allows to safely resolve queries to other domains outside the one running the node. It's necessary for swagger and lite client. You can read about it [here](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing).

` "maxRollback": 100,` - the maximum size of the chain, which is possible to roll back the forks blocks.

` "apiKeyHash":"...",` - secure hash of apiKey. You can obtain the hash from your chosen apiKey using the [API method /utils/hash/secure](https://github.com/wavesplatform/Waves/wiki/Waves-Node-REST-API#post-utilshashsecure). **ApiKey is transmitted in the HTTP Header as unprotected plain text! An attacker could intercept it in network transit and use it to transfer your money to any address! So you have to protect the transmission using HTTPS or use SSH port forwarding.**

` "history": "blockchain",` - history storage type.

` "offlineGeneration": false,` - generate blocks, if not connected to the network.

` "testnet": false,` - option to set the node for mainnet or testnet use.

` "loggingLevel": "info",` - the level of application logging. It may be useful for developers. It can have values: "all", "trace", "debug", "info", "warn"", "error", "off"

` "genesisSignature": "...",` - signature of the genesis block. It makes no sense to change it.

` "checkpoints": {`

`   "publicKey": "..."` - checkpoints public key. It makes no sense to change it.

` },`

`"feeMap": {` - the object with minimal fee by transaction type

`    "2": {` - payment tx

`      "Waves": 100000` - 0.01 WAVES

`    },`

`    "3": {` - issue tx

`      "Waves": 100000000` - 1 WAVES

`    },`

`    "4": {` - transfer tx

`      "Waves": 100000,` - 0.01 WAVES

`      "4764Pr9DpKQAHAjAVA2uqnrYidLMnM7vpDDLCDWujFTt": 1` - 1 asset example, you can add many like this

`    },`

`    "5": {` - reissue tx

`      "Waves": 100000` - 0.01 WAVES

`    },`

`    "6": {` - burn tx

`      "Waves": 100000` - 0.01 WAVES

`    },`

`    "7": {` - exchange tx

`      "Waves": 100000` - 0.01 WAVES

`    },`

`    "8": {` - lease tx

`      "Waves": 100000` - 0.01 WAVES

`    } ,`

`    "9": {` - lease cancel tx

`      "Waves": 100000` - 0.01 WAVES

`    } }`

`}`
