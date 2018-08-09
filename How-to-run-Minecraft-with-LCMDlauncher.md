# 1. Download launcher #
Go to [launcher page](https://github.com/lelik01/mcBatchLauncher/releases/download/1.12/mcBatchLauncher1.12_en.bat).
The file is downloaded automatically, then move it to the desktop.

## 2. Minecraft Customer ##
By default, the script is configured to run Minecraft from the standard directory `%APPDATA%\.minecraft`.
If you do not have a Minecraft client, download from any launcher or [here](https://github.com/lelik01/mcBatchLauncher/releases/download/1.12/minecraft1.12.zip).
Download the downloaded archive in `%APPDATA%\.minecraft`.

## 3. Setting ##
This launcher can be customized. The setting is made by changing the parameters in the source code of the launcher.
To do this, right-click on the launcher file and select **Edit**.

**The list of parameters and their meanings are presented below:**

+ `%MINECRAFT_DIR%` - directory with the Minecraft client. The default is `%APPDATA%\.minecraft`.
+ `%GAME_DIR%` - directory with user files. Resource packs, save, screenshots, etc. *(do not need to be changed)*
+ `%ASSETS_DIR%` - directory with libraries. Change only if you understand what you want. *(Do not need to be changed)*
+ `%NATIVES_DIR%` - directory with the libraries that are required to run the game under Windows. *(Do not need to be changed)*
+ `%PLAYER%` - the name of the player. Default is **guest**.
+ `%WIDTH%` - the width of the window in windowed mode.
+ `%HEIGHT%` - the height of the window in windowed mode.
+ `%ARGUMENTS%` - arguments for running Minecraft, but the number of RAM to register MANDATORY! The allocated RAM will use the JVM, how much you've allocated, how much and the JVM will use. The default is **-Xmx1G**. RAM in megabytes = **Xmx512M**, in gigabytes = **-Xmx1G**.
In 32-bit Java, only up to 1 GB will be available, in 64 - from 1.5 GB.