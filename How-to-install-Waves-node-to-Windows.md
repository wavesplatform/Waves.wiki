# install the JRE 1.8

Windows users can install the Oracle JRE 8 from [the official site].(http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html)

You must add a line `;JAVA_HOME/bin` to your existing PATH environment variable to access the JRE from the command line. 
You can find detailed instructions on this step [here](https://docs.oracle.com/javase/tutorial/essential/environment/paths.html).

# download Waves package and configure the application

Download latest version of waves.jar and required configuration file (for mainnet or testnet) to any folder, for example `C:/waves`.

Check out the configuration json file, **it is very important**! On this depends **the safety of your wallet and money**.

Just open it via your favorite text editor, pour a cup of tea and read the documentation of the configuration file **(TODO LINK)**.

Then start Windows Command line app `cmd.exe`, navigate to the folder with the jar file with the command `cd C:/waves` and start waves node with command `java -jar waves.jar waves-config.json`.

# additional security

For added security, it is recommended to store your wallet and configuration applications on an encrypted partition. You can use software like [BitLocker](https://technet.microsoft.com/en-us/library/cc731549(v=ws.10).aspx), [TrueCrypt](http://truecrypt.sourceforge.net/), [AxCrypt](http://www.axcrypt.net/), [DiskCryptor](https://diskcryptor.net/), [FreeOTFE](https://sourceforge.net/projects/freeotfe.mirror/), [GostCrypt](https://www.gostcrypt.org/), [VeraCrypt](https://veracrypt.codeplex.com/) or else. You choose this application **at your own risk**!

Also, you may want to limit the use of these folders only specified users. You can read about it [here](https://technet.microsoft.com/en-us/library/cc754344(v=ws.11).aspx).

If you decide to use RPC, you should protect it with Windows embedded or any other firewall. You can read about it [here](http://www.howtogeek.com/112564/how-to-create-advanced-firewall-rules-in-the-windows-firewall/).

Also, do not forget the anti-virus with the actual database.