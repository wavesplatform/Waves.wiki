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

and agree with license terms

Exit sudo session

`exit`

#####Install Waves node

Download deb package from [releases](https://github.com/wavesplatform/Waves/releases)

Install downloaded package using `sudo dpkg -i` command

Put Waves settings file to `/etc/waves/waves-testnet.json`

Configure necessary directories:
```json
...
  "walletDir": "/home/waves/.waves/wallet",
  "dataDir": "/home/waves/.waves/data"
...
```

Don't forget to put **your** `walletSeed` base58 into settings file.

```json
...
"walletSeed": "FQgbSAm6swGbtqA3NE8PttijPhT4N3Ufh4bHFAkyVnQz",
...
```

#####Create user

`sudo groupadd -g 999 waves`

`sudo useradd -c waves-daemon-user -m -s /bin/false -d /home/waves -u 999 -g 999 waves`


#####Configure upstart




Create file `/etc/init/waves.conf`:

```bash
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

You can use `sudo start waves` and `sudo stop waves` now


#####Syslog configuration

`sudo mkdir /var/log/waves`

`sudo touch /var/log/waves/waves.log`

`sudo chown syslog:adm /var/log/waves/waves.log`
 
Create file `/etc/rsyslog.d/waves.conf `:

```bash
0644
:syslogtag, startswith, "waves" /var/log/waves/waves.log
& ~
0644
```

`sudo service rsyslog restart`

#####Log rotation

Create file `/etc/logrotate.d/waves`:

```bash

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