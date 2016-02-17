<p align="center">
  <img src="http://imgur.com/xq6yPTv.png" />
</p>

# Index
* [Overview](#overview)
* [Specific Minecraft Version](#specific-minecraft-version)
  * [Use a specific Release version](#use-a-specific-release-version)
  * [Use a specific Snapshot version](#use-a-specific-snapshot-version)
  * [Use the latest Snapshot version](#use-the-latest-snapshot-version)
* [Custom Java parameters](#custom-java-parameters)
* [Forge](#forge)
* [SpigotMC](#spigotmc)
* [BungeeCord](#bungeecord)
* [Technic/Tekkit Pack](#technictekkit-pack)

## Overview

Here are some custom `mscs.properties` examples for the Minecraft Server Control Script

If you want the custom settings before your world is created, be sure to edit `mscs.properties` after you create a new world and before you start it for the first time.

Be sure to check out the [Adjusting World Properties section](https://github.com/sandain/MinecraftServerControlScript/blob/master/README.md#adjusting-world-properties) in the README for a list of all the settings and replacement variables available.


## Specific Minecraft Version
The version must exist in [versions.json](https://s3.amazonaws.com/Minecraft.Download/versions/versions.json).

### Use a specific Release version

    mscs-client-version=1.6.4
    mscs-server-version=1.6.4

### Use a specific Snapshot version

    mscs-version-type=snapshot
    mscs-client-version=14w11b
    mscs-server-version=14w11b

### Use the latest Snapshot version

    mscs-version-type=snapshot


## Custom Java parameters
Do you want a crazy Java command? You can do it with `mscs-server-command`:

    mscs-server-command=$JAVA -Xms$INITIAL_MEMORY -Xmx$MAXIMUM_MEMORY -Xincgc -XX\:NewRatio\=3 -XX\:+UseThreadPriorities -XX\:CMSFullGCsBeforeCompaction\=1 -XX\:SoftRefLRUPolicyMSPerMB\=2048 -XX\:+CMSParallelRemarkEnabled -XX\:+UseParNewGC -XX\:+UseAdaptiveSizePolicy -XX\:+DisableExplicitGC -Xnoclassgc -oss4M -ss4M -XX\:+UseFastAccessorMethods -XX\:CMSInitiatingOccupancyFraction\=90 -XX\:+UseConcMarkSweepGC -XX\:UseSSE\=4 -XX\:+UseCMSCompactAtFullCollection -XX\:ParallelGCThreads\=8 -XX\:+AggressiveOpts -Djava.awt.headless\=true -jar $SERVER_LOCATION/$SERVER_JAR $SERVER_ARGS

Yes, you can use this command if you want to, but we don't guarantee that it will work or that it will make your server any faster/better/harder/stronger.


## Forge

[Forge](http://www.minecraftforge.net/wiki/) versions 1.6.2-9.10.0.818 and greater have an easy to use installer that can be used to install all of the needed files to run a Forge server. To install a version compatible with Minecraft 1.8, run the following as the `minecraft` user: (replace the download file with the version your require)

    sudo su minecraft
    cd /opt/mscs/server
    wget http://files.minecraftforge.net/maven/net/minecraftforge/forge/1.8-11.14.2.1434/forge-1.8-11.14.2.1434-installer.jar
    java -jar forge-1.8-11.14.2.1434-installer.jar --installServer

The installer should download the forge server jar to `/opt/mscs/server/forge-1.8-11.14.2.1434-universal.jar` and a bunch of library files in `/opt/mscs/server/libraries/`.

Now create a new server:

    mscs create forge 25565

You can replace `forge` with whatever you want. Make sure the port `25565` is an unused port

This will create a new world in the worlds directory as well as a `mscs.properties` file:

Change to the world you just created:

    cd /opt/mscs/worlds/forge

Modify the `mscs.properties` file and add/alter these lines, replacing versions and file paths as needed:

    mscs-client-version=1.8.4
    mscs-server-version=1.8.4
    mscs-server-jar=forge-1.8-11.14.2.1434-universal.jar
    mscs-server-url=http://files.minecraftforge.net/maven/net/minecraftforge/forge/1.8-11.14.2.1434/forge-1.8-11.14.2.1434-universal.jar

Start the server:

    mscs start forge

The server should start up and run  
You can monitor the server startup with:

    mscs console forge

Once you are done watching the server boot up, you can press `<Ctrl-D>` to detach.


## SpigotMC

Installing [SpigotMC](https://www.spigotmc.org/wiki/spigot/) is very similar to installing Forge. Change to the `/opt/mscs/server/` directory, download the SpigotMC installer `BuildTools.jar`, and run the installer:

    cd /opt/mscs/server
    wget https://hub.spigotmc.org/jenkins/job/BuildTools/lastSuccessfulBuild/artifact/target/BuildTools.jar
    java -jar BuildTools.jar

This will build the `spigot-X.X.X.jar` server file.

Now create a new server:

    mscs create spigot 25565

You can replace `spigot` with whatever you want  
Make sure the port `25565` is an unused port

Change to the world you just created:

    cd /opt/mscs/worlds/spigot

Modify the `mscs.properties` file and add/alter these lines, replacing versions and file paths as needed:

    mscs-client-version=1.8.7
    mscs-server-version=1.8.7
    mscs-server-jar=spigot-1.8.7.jar
    mscs-server-url=

Start the server:

    mscs start spigot

The server should start up and run  
You can monitor the server startup with

    mscs console spigot

Once you are done watching the server boot up, you can press `<Ctrl-D>` to detach.


## BungeeCord

[BungeeCord](https://www.spigotmc.org/wiki/bungeecord/) is a proxy server that sits between the Minecraft client and server, and allows players on your server to easily transfer between worlds (regardless of whether the world is running on vanilla, Forge, SpigotMC, etc). The setup for BungeeCord can be rather complex, to fully understand the configuration options available you should visit the [BungeeCord Configuration Guide](https://www.spigotmc.org/wiki/bungeecord-configuration-guide/).

Although BungeeCord is not a normal Minecraft server, MSCS is able to control the server as if it were normal with a little work. Lets start by creating a fake world named `lobby` on the default port of `25565`

    mscs create lobby 25565

Change to the world you just created

    cd /opt/mscs/worlds/lobby


Since the MSCS `create` function automatically creates a file named `server.properties` that we don't need for this server, lets delete it.

    rm server.properties

Now, modify the `mscs.properties` file and add/alter these lines:

    mscs-enabled=true
    mscs-server-jar=BungeeCord.jar
    mscs-server-url=http://ci.md-5.net/job/BungeeCord/lastSuccessfulBuild/artifact/bootstrap/target/BungeeCord.jar

Now we need to create a `config.yml` file that will work for two worlds that we will name `alpha` and `beta` on ports `25566` and `25567` respectively. Note, change the name of the admin from `sandain` to your Minecraft player name.
```
groups:
  sandain:
  - admin
disabled_commands:
- disabledcommandhere
player_limit: -1
permissions:
  default:
  - bungeecord.command.server
  - bungeecord.command.list
  admin:
  - bungeecord.command.alert
  - bungeecord.command.end
  - bungeecord.command.ip
  - bungeecord.command.reload
listeners:
- max_players: 20
  fallback_server: alpha
  host: 0.0.0.0:25565
  bind_local_address: true
  ping_passthrough: false
  tab_list: GLOBAL_PING
  default_server: alpha
  tab_size: 20
  force_default_server: false
  motd: 'Message of the day'
  query_enabled: true
  query_port: 25565
timeout: 30000
connection_throttle: 4000
servers:
  alpha:
    address: localhost:25566
    restricted: false
    motd: '&1Alpha MOTD'
  beta:
    address: localhost:25567
    restricted: false
    motd: '&2Beta MOTD'
ip_forward: false
online_mode: true
```

Now lets create the two worlds `alpha` and `beta`. Since both worlds will only be accessed locally by the BungeeCord proxy server, lets use the optional `ip` argument for the MSCS `create` function to limit access to localhost:

    mscs create alpha 25566 127.0.0.1
    mscs create beta 25567 127.0.0.1

Allow the world servers to set themselves up. Note, unless you have already accepted the EULA for each world, the worlds won't actually start.

    mscs start

Now we can edit the `eula.txt` file for both worlds:

    editor /opt/mscs/worlds/alpha/eula.txt
    editor /opt/mscs/worlds/beta/eula.txt

BungeeCord requires that the world servers be in offline mode. But don't worry, BungeeCord handles authentication as long as `online_mode` is set to `true` in the `config.yml` file like the example above. To do this, edit the `server.properties` file for the `alpha` and `beta` worlds and change the values of `online-mode` in both files to `false`.

    editor /opt/mscs/worlds/alpha/server.properties
    editor /opt/mscs/worlds/beta/server.properties

Finally, if everything is correctly setup, we can start the world servers:

    mscs start


## Technic/Tekkit Pack
This example was written for "Attack of the B-Team" version 1.0.9c - http://www.technicpack.net/attack-of-the-bteam

This works for many of the Technic/Tekkit based modpacks, although you may need to adjust some settings for different modpacks.

Create the world:

    mscs create bteam 25565

You can replace `bteam` with whatever you want  
Make sure the port `25565` is an unused port

This will create a new world in the worlds directory as well as a `server.properties` file  
You can use these example settings in case you overwrote or deleted your `server.properties`

    level-name=bteam
    server-port=25565
    server-ip=
    enable-query=true
    query.port=25565

Change to the world you just created

    cd /opt/mscs/worlds/bteam

Rename `server.properties` to `server.properties.bak` so we have a back up of these settings

    mv server.properties server.properties.bak

Download the mod pack to the world directory

    wget http://mirror.technicpack.net/Technic/servers/bteam/<current_version>.zip

Unzip the mod pack

    unzip <current_version>.zip

While unzipping, it may ask you to overwrite `server.properties`  
If you first renamed `server.properties` to `server.properties.bak` it should not ask you this

Move or remove the zip

    mv <current_version>.zip /path/to/final/location/
    rm <current_version>.zip

Insert these into `mscs.properties`  
If a setting already exists in `mscs.properties`, replace it with these

    mscs-client-version=1.6.4
    mscs-initial-memory=2G
    mscs-maximum-memory=3G
    mscs-server-jar=BTeam.jar
    mscs-server-location=/opt/mscs/worlds/bteam

Merge the settings from `server.properties.bak` into the `server.properties` file from the Technic pack.  
You should replace any setting from Technic's `server.properties` with the setting found in your backup `server.properties.bak`

    level-name=bteam
    server-port=25565
    server-ip=
    enable-query=true
    query.port=25565

`/opt/mscs/worlds/bteam` is the location of the world you created, be sure to replace `bteam` with the name you used to create the world.

Start the server

    mscs start bteam

The server should start up and run  
You can monitor the server startup with

    mscs console bteam

Once you are done watching the server boot up, you can press `<Ctrl-D>` to detach.