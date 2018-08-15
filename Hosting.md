It is easy to host your own bot. All you need to do is download the latest jar file, ensure that you have Java 8 installed, add your own configuration file, and then set up your own Discord bot.

# Set Up Discord Bot
Follow these instructions in order to set up your own Discord bot. You will need the bot token from this stage later on when you create the configuration file.

1. Head over to the [applications page](https://discordapp.com/developers/applications/).
2. Click “Create An Application”.
3. Give it a name, picture and description. Keep in mind that this is still an instance of torRpgBot, so the name, picture, and description should reflect that, although you can customize it to whatever you like. When you are done, click on "Save Changes".
![discordapp](https://user-images.githubusercontent.com/42014971/44146843-7a4e10a6-a05f-11e8-9af1-24e8f66be1fe.png)
4. Select "Bot" on the left side-bar, then click on "Add Bot" and verify in the pop-up box.
![discordbot](https://user-images.githubusercontent.com/42014971/44146882-a096d450-a05f-11e8-8080-73bc6785b9ec.png)
5. Click on the "Copy" button under the token. This will copy the token to your clipboard, and is what needs to be placed in the configuration file (see below).
![bot2](https://user-images.githubusercontent.com/42014971/44146954-e42ca848-a05f-11e8-8865-bc5e81e079e3.png)

# Install Java 8
1. Download the latest version of Java 8 JDK from [this link](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
2. Follow regular installation of Java onto your machine, using defaults.

# Download Latest torRpgBot Jar
1. Go to the [Code page](https://github.com/Seosaidh/torRpgBot) for the torRpgBot repository.
2. On the branch pull-down, select the tags tab and then select the latest release tag.
![release](https://user-images.githubusercontent.com/42014971/44147069-73ca8074-a060-11e8-8169-39d2e06ef9ab.png)
3. Download the repository by clicking on Clone or download and then on Download Zip
![download](https://user-images.githubusercontent.com/42014971/44147104-9c785dfc-a060-11e8-9832-d10332dc22a1.png)
4. Unzip the repository
5. In the unzipped folder, you should be able to find a bin folder that contains two files:
* log4j2.xml
* torRpgBot.jar
6. The torRpgBot.jar is the Java executable that will run the bot.

# Configuration File
The configuration file goes in the bin folder along with the log4j2.xml and torRpgBot.jar files. Below, find an example of a configuration file:

> {
>   "botToken": "PLACE_TOKEN_FROM_BOT_SETUP_HERE",
>
>   "commandFlags": [
>
>     {
>
>       "server": "default",
>
>       "commandFlag": "!"
>
>     }
>
>   ]
>
> }