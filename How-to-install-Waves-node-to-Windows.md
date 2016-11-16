# install the JRE 1.8

Windows users can install the Oracle JRE 8 from [http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html](the official site)

You must add a line `;JAVA_HOME/bin` to your existing PATH environment variable to access the JRE from the command line. 
You can find detailed instructions on this step [here](https://docs.oracle.com/javase/tutorial/essential/environment/paths.html).

# download Waves package and configure the application

Download latest version of waves.jar and required configuration file (for mainnet or testnet) to any folder, for example `C:/waves`.

Check out the configuration json file, it is very important! On this depends **the safety of your wallet and money**. Just open it via your favorite text editor, pour a cup of tea and read the documentation of the configuration file **(TODO LINK)**.

Then start Windows Command line app `cmd.exe`, navigate to the folder with the jar file with the command `cd C:/waves` and start waves node with command `java -jar waves.jar waves-config.json`.