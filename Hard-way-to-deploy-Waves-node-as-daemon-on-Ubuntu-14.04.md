## Ubuntu Server 14.04

#####Update OS
`sudo apt-get update`

`sudo apt-get upgrade`

#####Install Oracle Java8 JDK:
`sudo su`

`echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu precise main" | tee -a /etc/apt/sources.list`

`echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu precise main" | tee -a /etc/apt/sources.list`

`apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886`

`apt-get update`

`apt-get install oracle-java8-installer`

and agree with the license terms.

Exit sudo session:

`exit`

#####Install Waves node

Download .deb package from [releases](https://github.com/wavesplatform/Waves/releases)

Install downloaded package using `sudo dpkg -i <package_name.deb>` command

Download Waves settings file, also from [releases](https://github.com/wavesplatform/Waves/releases) to `/etc/waves/waves-testnet.json`

Edit waves-testnet.json with your settings. 

Indicate the working directories, if you don't want to use the defaults. Default locations are /home/waves/ and /home/waves/wallet.
```json
...
  "walletDir": "/home/waves/.waves/wallet",
  "dataDir": "/home/waves/.waves/data"
...
```

Don't forget to put **your** `walletSeed` base58 string into the settings file, in case you already have a wallet and want to recreate it for this node. You should set a wallet password at the same time. You should also remove the seed string after the wallet file is created during the first run, save it in a secure location and create a backup.

If you wish to create a new wallet, leave `walletSeed` empty and just fill `walletPassword` with your chosen password. The seed for this new wallet will be displayed in the output at the start of running the waves node and it will also be retrievable at any time in Swagger using the `wallet/seed method`.

If you already have a wallet file, just copy it over to the wallet directory and set only the password in `walletPassword`.

```json
...
"walletSeed": "FQgbSAm6swGbtqA3NE8PttijPhT4N3Ufh4bHFAkyVnQz",
"walletPassword": "ridethewaves!",
...
```

#####Create user

`sudo groupadd -g 999 waves`

`sudo useradd -c waves-daemon-user -m -s /bin/false -d /home/waves -u 999 -g 999 waves`

#####Configure upstart

Create the file `/etc/init/waves.conf`:
`sudo nano /etc/init/waves.conf`

Add this:
 
```#!/bin/bash
start on runlevel [345]
stop on runlevel [S016]
respawn
setuid waves
setgid waves
chdir /home/waves
exec 2>&1
exec /usr/bin/waves /etc/waves/waves-testnet.json | logger -t waves
```

#####Run node

You can now use `sudo start waves` and `sudo stop waves`.

#####Syslog configuration

`sudo mkdir /var/log/waves`

`sudo touch /var/log/waves/waves.log`

`sudo chown syslog:adm /var/log/waves/waves.log`
 
Create the file `/etc/rsyslog.d/waves.conf`:

`sudo nano /etc/rsyslog.d/waves.conf`

```#!/bin/bash
0644
:syslogtag, startswith, "waves" /var/log/waves/waves.log
& ~
0644
```

`sudo service rsyslog restart`

#####Log rotation

Create the file `/etc/logrotate.d/waves`:

`sudo nano /etc/logrotate.d/waves`

```#!/bin/bash
/var/log/waves/waves.log {
        daily
        missingok
        rotate 52
        compress
        delaycompress
        notifempty
        sharedscripts
        postrotate
        invoke-rc.d rsyslog rotate > /dev/null
        endscript
}
```
