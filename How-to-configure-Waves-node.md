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

After node initialises go to http://127.0.0.1:6869 and call `/wallet/seed` using http get method.

Write down seed value. This is your `walletSeed` - make sure you store it securely.


Create your API key, think of it as a password that you have to input in order to access each POST request on your node. 

Call `/utils/hash/secure` and write the API key you chose in the field then press "Try it out". The response will contain a field called : `apiKeyHash`, copy this value and paste it in your waves-config.json as the value for the `apiKeyHash` attribute.


Call /scorex/stop using http post method to stop node.

Put your `walletSeed` and `apiKeyHash` values into waves-testnet.json.

Run `waves waves-testnet.json`.

**Swagger UI**

Prior to using the swagger UI, type your plain text API key that you created a few steps above in the field provided on the top right of the swagger UI.

**Create new Address**

Use http://127.0.0.1:6869/#!/addresses/create and hit 'Try it out'

Get Coins for Testnet

http://testnet.wavesexplorer.com/faucet

Send new Payment

Use http://127.0.0.1:6869/#!/payment/payment. Fill the body with correct sender address and recipient address.

Check your balance

Use http://127.0.0.1:6869/#!/addresses/balance
