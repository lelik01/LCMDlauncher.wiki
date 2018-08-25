# 1. Download launcher #
Go to [launcher page](https://github.com/lelik01/LCMDlauncher/releases) and select the client version.

## 2. Minecraft Customer ##
By default, the script is configured to run Minecraft from the standard directory `%APPDATA%\.minecraft`.
The downloaded archive can be unpacked to any folder.

## 3. Setting ##
This launcher can be customized. The setting is done by changing the parameters in the batch file using the editor.
To do this, right-click on the launcher file and select **Edit**.

**The list of parameters and their meanings are presented below:**

+ `%MINECRAFT_DIR%` - directory with the Minecraft client, here all resourcepacks, save, screenshots, mods, etc. The default is `%APPDATA%\.minecraft`.
+ `%PLAYER%` - the name of the player. Default is **Steve**.
+ `%WIDTH%` - the width of the window in windowed mode.
+ `%HEIGHT%` - the height of the window in windowed mode.
+ `%ARGUMENTS%` - arguments for running Minecraft, but the number of RAM to register MANDATORY! The allocated RAM will use the JVM, how much you've allocated, how much and the JVM will use. The default is **-Xmx1G -Xms512M**. RAM in megabytes = **Xmx1024M**, in gigabytes = **-Xmx1G**.