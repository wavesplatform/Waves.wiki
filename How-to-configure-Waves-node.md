# Installation

## Ubuntu Server

#####Install Oracle Java8 JDK:

`echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu precise main" | tee -a /etc/apt/sources.list`

`echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu precise main" | tee -a /etc/apt/sources.list`

`apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886`

`apt-get update`

`apt-get install oracle-java8-installer`

and agree with license terms


#####Install Waves

Download deb package from [releases](https://github.com/wavesplatform/Waves/releases)

Install downloaded package using `sudo dpkg -i` command


# Configuration

Set `walletSeed` and `apiKeyHash` in `waves-testnet.json` to empty string.

Run node with `waves waves-testnet.json`.

When prompted 'Please type your wallet seed or type Enter to generate random one', press Enter. 
[NB: should be 'press Enter in dialogue']

After node initialises go to http://127.0.0.1:6869 and call /wallet/seed using http get method.

Write down seed value. This is your `walletSeed` - make sure you store it securely.

Decide what `api_key` you require and call **/utils/hash/secure** using http method to calculate `apiKeyHash`.

Write down your `apiKeyHash`.

Call /scorex/stop using http post method to stop node.

Put your `walletSeed` and `apiKeyHash` values into waves-testnet.json.

Run `waves waves-testnet.json`.

**Create new Address**

Use http://127.0.0.1:6869/#!/addresses/create and hit 'Try it out'

Get Coins for Testnet

http://testnet.wavesexplorer.com/faucet

Send new Payment

Use http://127.0.0.1:6869/#!/payment/payment. Fill the body with correct sender address and recipient address.

Check your balance

Use http://127.0.0.1:6869/#!/addresses/balance
