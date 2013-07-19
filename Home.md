# Minecraft Server Control Script

A powerful command-line control script for Linux-powered Minecraft servers.

## Features
* Run multiple Minecraft worlds.
* Supports CraftBukkit in addition to the standard Mojang server distribution.
* Users automatically notified of important server events.
* Keep track of users logged into the world servers.
* Display a Message Of The Day (MOTD) to users logging into a world server.
* Start, stop, and restart single or multiple worlds.
* LSB-compatible init script, allows for seamless integration with your server's startup and shutdown sequences.
* Map worlds using the overviewer mapping software.
* [Backup](wiki/Backup-and-Restore) worlds, and remove backups older than X days.
* Update the server software and installed addons.
* Send commands to a world server from the command line.

See the Usage section below for a description on how to use these features.



## Installation
To get your server to run the script on startup, and cleanly down the server on shutdown, you need to copy the script to `/etc/init.d`, set execute permissions on the file, and instruct the system to use the script on startup and shutdown.

The following commands will work in Debian and Ubuntu like environments, ymmv in others.

    sudo cp minecraft_server /etc/init.d/minecraft_server
    sudo chmod 755 /etc/init.d/minecraft_server
    sudo update-rc.d minecraft_server defaults

For security reasons, the script uses a user account named `minecraft` rather than `root`. As such, you need to create the user before using this script:

    sudo adduser minecraft

If the Minecraft server software is not located when the server start command is issued, the software will be downloaded to the proper location

    /home/minecraft/minecraft_server/minecraft_server.jar



##Requirements
We've made an attempt to utilize only features that are normally installed in most Linux and UNIX environments in this script, but there are a few requirements that this script has that may not already be in place:
* Java 6/7 JRE - The Minecraft server software requires this.
* Perl 5 - Most, if not all, Unix and Linux like systems have this preinstalled.
* Python 2/3 - Required by the Minecraft Overviewer mapping software.
* GNU screen - Allows the script to run the Java server process as a background daemon and send commands to the server.
* GNU wget - Allows the script to download software updates via the internet.
* rdiff-backup - Used for the incremental [backups](wiki/Backup-and-Restore).
* iptables - Although not explicitly required, a good firewall should be installed.

If you are running Debian or Ubuntu, you can make sure that these are installed by running:

    sudo apt-get install openjdk-7-jre perl python screen wget rdiff-backup iptables



## Mapping Software
The script uses the [Minecraft Overviewer](http://overviewer.org) mapping software to generate maps of your worlds.<br>
The Minecraft Overviewer is a command-line tool for rendering high-resolution maps of Minecraft worlds. It generates a set of static html and image files and uses the Google Maps API to display a nice interactive map.

You can download premade binaries for supported systems (Debian/Ubuntu, CentOS/RHEL/Fedora), or build your own binary from source if needed.



## Multiple Worlds
The script can handle running multiple Minecraft world servers, just add each server to the `/home/minecraft/worlds.conf` file that will be generated on the first run.

Example worlds.conf file for two worlds named alpha, beta, gamma, delta, and epsilon and the ports that they run on:

    # Minecraft world configuration file
    # <world> <port> <ip>
    alpha 25565
    beta 25566
    gamma 25567
    delta 25568
    epsilon 25569

Note: The world name should not contain a space. Leave the IP address blank if it is not needed.


## Firewall / NAT
If you have a firewall installed on your computer, or a router using NAT installed in your network, you will need to route some ports to your server.<br>
Instructions on how to accomplish this are beyond the scope of this page, but here are some things you will need to know:

    The default port for the Minecraft server is: 25565.
    If you wish to run multiple world servers using this script, you will want to open a range of ports (for example 25565 - 25575).

See [Firewall Examples](wiki/Firewall-Examples) for more details.


## Usage
All commands below assume that you are running them as either the minecraft user or as root (through sudo).

Note: If the script is run as the root user, all important server processes will be started using the minecraft user for security purposes.

    su minecraft
    /etc/init.d/minecraft_server <option>

or

    sudo /etc/init.d/minecraft_server <option>

You can also add this line to your `~/.bash_aliases` for ease of use

    alias minecraft="sudo /etc/init.d/minecraft_server"

This way, you can just use minecraft `<option>`

## Options
<dl>
<dt>start [world]</dt>
<dd>Start the Minecraft world server. Starts all world servers by default.</dd>
<dt>stop [world]</dt>
<dd>Stop the Minecraft world server. Stops all world servers by default.</dd>
<dt>force-stop [world]</dt>
<dd>Forcibly stop the Minecraft world server. Forcibly stops all world servers by default.</dd>
<dt>restart [world]</dt>
<dd>Restart the Minecraft world server. Restarts all world servers by default.</dd>
<dt>force-restart [world]</dt>
<dd>Forcibly restart the Minecraft world server. Forcibly restarts all world servers by default.</dd>
<dt>status [world]</dt>
<dd>Display the status of the Minecraft world server. Display the status of all world servers by default.</dd>
<dt>send [world] [command]</dt>
<dd>Send a command to a Minecraft world server.</dd>
<dt>screen [world]</dt>
<dd>Connect to the Screen holding the world's console. See more detailed notes below.</dd>
<dt>watch [world]</dt>
<dd>Watch the log file for the Minecraft world server.</dd>
<dt>sync [world]</dt>
<dd>Synchronize the data stored in the mirror images of the Minecraft world server. Synchronizes all of the world servers by default. This option is only available when the mirror image option is enabled.</dd>
<dt>logrotate [world]</dt>
<dd>Rotate the server.log file. Rotates the server.log file for all worlds by default.</dd>
<dt>backup [world]</dt>
<dd>Backup the Minecraft world. Backup all worlds by default.<br>
You can find more info about backups and how to restore [here](wiki/Backup-and-Restore)</dd>
<dt>map [world]</dt>
<dd>Run the Minecraft Overviewer mapping software on the Minecraft world. Maps all worlds by default.</dd>
<dt>update</dt>
<dd>Update the client and server software packages.</dd>
</dl>

### Examples
To start all of the world servers, issue the command:

    /etc/init.d/minecraft_server start

To start just the world named alpha, issue the command:

    /etc/init.d/minecraft_server start alpha

To send a command to a world server, issue the command:

    /etc/init.d/minecraft_server send <world> <command>

ie.

    /etc/inid.d/minecraft_server send alpha say Hello world!



## Screen
The screen option allows an admin to connect to and interact with the Screen holding the Minecraft world server's console. To exit out of this Screen requires the admin to hit `Ctrl-A`, followed the letter `d`.

Screen needs read/write permission to the terminal window that you are currently connected to. If you ssh onto your server using the same user name (minecraft) that this script is using, you should have no problem. If you use a different user to login, you might find yourself with the following error message:

    Cannot open your terminal '/dev/pts/2' - please check.

You can easily fix this problem with:

    sudo chmod o+rw /dev/pts/2

Just be sure to change /2 to the number the error reffers to.



## Message of the Day (MOTD)
To whisper a message of the day to users as they log into the world, you can add a file called `motd.txt` to the `/home/minecraft` directory.

You can also specify a per-world message of the day by making a ``<worldname>`.motd` file in the `/home/minecraft/worlds` directory.


### Global MOTD
This MOTD file will be wispered to anyone on all worlds.

    editor /home/minecraft/motd.txt


### World Specific MOTD
This MOTD file will be whispered to anyone on the 'alpha' world.

    editor /home/minecraft/worlds/alpha.motd



## Colors
To add colors to your Help or MOTD files, insert the following color codes into your text:

    §0 - black
    §1 - blue
    §2 - deep green
    §3 - aqua
    §4 - deep red
    §5 - purple
    §6 - gold
    §7 - gray
    §8 - dark gray
    §9 - light blue
    §a - green
    §b - teal
    §c - red
    §d - magenta
    §e - yellow
    §f - white


### Example motd.txt:

    §fWelcome to Minecraft!
    §fToday's theme is §4red§f.
    §fLook out for those §2creepers§f!



## CraftBukkit
To use the CraftBukkit server distribution instead of the default Mojang server, modify the following lines of code in `/etc/init.d/minecraft_server`:

    ## Minecraft server options.

    # Choose only one server distribution, leave the other commented out.

    # Default Mojang server distribution.
    SERVER_URL="http://www.minecraft.net/download/minecraft_server.jar"
    SERVER_JAR="minecraft_server.jar"
    SERVER_ARGS="nogui"

    # CraftBukkit server distribution.
    # SERVER_URL="http://ci.bukkit.org/job/dev-CraftBukkit/promotion/latest/Recommended/artifact/target/craftbukkit-0.0.1-SNAPSHOT.jar"
    # SERVER_JAR="craftbukkit-0.0.1-SNAPSHOT.jar"
    # SERVER_ARGS=""

Bukkit plugins are world specific and are contained within the plugins directory of the world. ie.

    /home/minecraft/worlds/alpha/plugins


If you would prefer to use the same plugins directory for all of your worlds, you can create symlinks for each world. ie.

    mkdir /home/minecraft/plugins
    ln -s /home/minecraft/plugins /home/minecraft/worlds/alpha/plugins
    ln -s /home/minecraft/plugins /home/minecraft/worlds/beta/plugins



## Lib Notify
On systems that support lib notify, you can modify the script to print a message on your desktop of important server events.

First, you need to know the name of the display you want to route the messages to. This is usually ":0.0", but it may be something different on your system.

    glxinfo | grep "name of display"


If your username is different than the user used for the Minecraft server, replace `$USER_NAME` in `LIBNOTIFY_USER_NAME=$USER_NAME` with the correct username.

Modify the following lines of code in the script.

    ## Lib-notify configuration

    # To use lib-notify to print a message on your desktop of important server events, change the following to a 1.
    USE_LIBNOTIFY=0

    # The username and display that notifications will be routed to.
    LIBNOTIFY_USER_NAME=$USER_NAME
    LIBNOTIFY_DISPLAY=":0.0"



## Issues
We have only tested this code in a Debian/Ubuntu environment, but there is no reason that it shouldn't work in any appropriately configured UNIX-like environment, including Apple Mac OSX and the other BSD variants, with only minor modifications.

If you experience errors running this script, please post a copy of the error message and a note detailing the operating environment where the error occurs to the support thread, and we will try to work out a solution with you.

Support thread:  http://www.minecraftforum.net/viewtopic.php?f=10&t=129833<br>
Github Issues:  https://github.com/sandain/MinecraftServerControlScript/issues



## License
See [LICENSE](https://github.com/sandain/MinecraftServerControlScript/blob/master/LICENSE)