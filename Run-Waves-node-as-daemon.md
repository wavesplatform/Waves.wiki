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

######Install Waves node
...todo

######Create user

`sudo groupadd -g 999 waves`

`sudo useradd -c waves-daemon-user -m -s /bin/false -d /home/waves -u 999 -g 999 waves`
