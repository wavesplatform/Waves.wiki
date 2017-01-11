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
  }
}
```

Let's talk about each of the options in more detail.

` {"p2p": {` - this section describes the network settings node

`   "nodeName": "",` - visible name of the node that others can request

`   "bindAddress": "0.0.0.0",` - local ip address of the interface on which node will wait for external connections

`   "myAddress": "",` - external (!) ip address and port of your node, it is necessary to work behind NAT in most cloud hosting, where the machine does not interface directly with the external address. If you do not specify it, then your node connects to the network, but other nodes will not be storing it locally to reconnect later. Other nodes are connected to your node using these data. The format of this parameter is "ip:port".

`   "upnp": false,` - whether to use UPNP. You can use it for port forwarding from your NAT to the port of the node behind NAT. It's useless on most cloud hosting.

`   "upnpGatewayTimeout": 7000,` - timeout for UPNP

`   "upnpDiscoverTimeout": 3000,` - timeout for UPNP

`   "port": 6863,` - the port through which other nodes can connect to your node. Check whether the port is open, otherwise your node will only work through outgoing ports. For main net use port 6868.

`   "knownPeers": [...]` - the node to which your node will establish outgoing connection when downloading

` },`

` "walletDir": “”` - folder in which you store your wallet. **Attention! Create it yourself in secure place and set this folder here, or waves/wallet folder will be created in your home directory. Keep your wallet in a safe place! Allow access only to the user who runs the node.** Windows users: use forward slashes (c:/waves) instead of backslashes in path (c:\waves), otherwise you'll get an error: 'Unable to read whatever-configuration.json, closing'

` "walletSeed": "",` - Base58 encoded seed of your wallet. You can get it from your Lite Client: Backup option - ENCODED SEED. This string is used to create all the public and private keys of your wallet. **Attention! Keep it in the safest place! This should be used only once when you create the waves wallet! Then it is recommended to remove it from the config file! This encoded seed will be stored in the encrypted wallet file! If an attacker gets this seed string, he gains access to all balances on all of your addresses!**

` "walletPassword": "...",` - password to the encrypted wallet file (wallet.s.dat). **Attention! Keep it safe! If an attacker gains access to your wallet file and password, he will get full access to your funds.**

` "dataDir": "...",` - folder with the file blockchain (blockchain.dat). It's better to set it or will be created waves / data folder in your home directory. Windows users: use forward slashes (c:/waves) instead of backslashes in path (c:\waves), because otherwise you'll get an error: 'Unable to read whatever-configuration.json, closing'


` "rpcPort": 6869,` - RPC port

` "rpcAddress": "127.0.0.1",` - ip address of the available API. **Attention! For better security, do not change it from 127.0.0.1 if you do not know what you're doing! To allow external access it's better to you use [Nginx's proxy_pass module](http://nginx.org/ru/docs/http/ngx_http_proxy_module.html) or [SSH port-forwarding](http://blog.trackets.com/2014/05/17/ssh-tunnel-local-and-remote-port-forwarding-explained-with-examples.html).**

` "blockGenerationDelay": 15000,` - trying to create a block every N milliseconds after the statistically calculate time. It makes no sense to change it.

` "historySynchronizerTimeout": 15,` - the time for a waiting for a response from a remote server at blocks synchronization

` "cors": true,` - it's need to resolve queries not with the domain that is running the node. It's used for swagger and lite client. You can read about it [here](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing).

` "apiKeyHash":"...",` - secure hash of apiKey. You can do it using the [API method /utils/hash/secure](https://github.com/wavesplatform/Waves/wiki/Waves-Node-REST-API#post-utilshashsecure). **Api key is transmitted as HTTP Header as unprotected plaintext! An attacker could intercept it in network transit and use it to transfer your money to your address! So you have to protect the transmission using HTTPS or use SSH port forwarding.**

` "testnet": false,` - use mainnet or testnet options

` "loggingLevel": "info",` - the level of logging applications. It may be useful for developers

` "genesisSignature": "...",` - signature of genesis block. It makes no sense to change it.

` "checkpoints": {`

`   "publicKey": "..."` - checkpoints public key. It makes no sense to change it

` }}`
