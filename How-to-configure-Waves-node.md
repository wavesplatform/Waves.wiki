# Installation

## Ubuntu Server

#####Install Oracle Java8 JDK:

`echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu precise main" | tee -a /etc/apt/sources.list`

`echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu precise main" | tee -a /etc/apt/sources.list`

`apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886`

`apt-get update`

`apt-get install oracle-java8-installer`

and agree with the license terms.

Exit sudo session:

`exit`

#####Install Waves

Download .deb package from [releases](https://github.com/wavesplatform/Waves/releases).

Install downloaded package using `sudo dpkg -i <package_name.deb>` command.

Download Waves settings file, also from [releases](https://github.com/wavesplatform/Waves/releases) to `/etc/waves/waves-testnet.json`.

# Configuration

Edit waves-testnet.json: 
`nano /etc/waves/waves-testnet.json`. Adjust path if you placed the file in another location.

If there is already a wallet you want to use, you can set `walletSeed` to that wallet's seed. You can also copy any existing wallet's file over and skip adding `walletSeed` to waves-testnet.json.

If you don't have or don't want to use an existing wallet, set `walletSeed` and `apiKeyHash` in `waves-testnet.json` to an empty string. You can set `walletPassword` in order to encrypt the wallet file that is going to be created during the first run.

If you'd like to interact with the node via RPCs and Swagger, set `"rpcEnabled": true,`.

Run node with `waves waves-testnet.json`.

The node should be running now. If the node is on a remote public server and you want to safely interact with it via RPCs and use Swagger, you can use a proxy tunnel through SSH or allow only certain methods using [Nginx's proxy_pass module](http://nginx.org/ru/docs/http/ngx_http_proxy_module.html)

After the node initialises go to http://127.0.0.1:6869 and call `/wallet/seed` using http get method. This will show you the wallet's seed, if you don't have it already. This is your `walletSeed` string that ultimately allows for the spending of coins and recreating the wallet file whenever necessary - make sure you store it securely.

Create an API key string. Think of it as a password that you have to input in order to access each POST request on your node: 

Call `/utils/hash/secure` and enter the API key you chose in the field then press "Try it out". The response will contain a field called : `apiKeyHash`. Copy this value.

Stop the node, for example by calling /scorex/stop using http post method.

Paste the `apiKeyHash` value into waves-testnet.json.

Run `waves waves-testnet.json`again.

**Swagger UI**

Before starting to interact with the Swagger UI, type the plain text API key that you created a few steps above in the field provided on the top right of the swagger UI and press Enter or hit 'Explore'. You'll need this key to authorize POST requests.

**Create new Address**

Use http://127.0.0.1:6869/#!/addresses/create and hit 'Try it out'

**Get Coins for Testnet**

http://testnet.wavesexplorer.com/faucet

**Send new Payment**

Use http://127.0.0.1:6869/#!/payment/payment. Fill the body with correct sender address and recipient address.

**Check your balance**

Use http://127.0.0.1:6869/#!/addresses/balance

** Check how many blocks your node has generated **

Total number of blocks:

`grep "New block(local: true)" logs/waves.log | wc -l`

Number of blocks carrying fees above 0:

`grep "New block(local: true)" logs/waves.log | grep -v \"fee\"\:0 | wc -l`   
