Here are some custom `mscs.properties` examples for the Minecraft Server Control Script

If you want the custom settings before your world is created, be sure to edit `mscs.properties` after you create a new world and before you start it for the first time.

Be sure to check out the [Server Customization section](https://github.com/sandain/MinecraftServerControlScript/blob/master/README.md#server-customization) in the README for a list of all the settings and replacement variables available.

### Specific Minecraft Version
The version must exist in [versions.json](https://s3.amazonaws.com/Minecraft.Download/versions/versions.json).

    mscs-client-version=1.6.4
    mscs-server-version=1.6.4

### Specific Snapshot Version

    mscs-version-type=snapshot
    mscs-client-version=14w11b
    mscs-server-version=14w11b

### Latest Snapshot Version

    mscs-version-type=snapshot


## Custom Java parameters
Do you want a crazy Java command? You can do it with `mscs-server-command`!

    mscs-server-command=$JAVA -Xms$INITIAL_MEMORY -Xmx$MAXIMUM_MEMORY -Xincgc -XX\:NewRatio\=3 -XX\:+UseThreadPriorities -XX\:CMSFullGCsBeforeCompaction\=1 -XX\:SoftRefLRUPolicyMSPerMB\=2048 -XX\:+CMSParallelRemarkEnabled -XX\:+UseParNewGC -XX\:+UseAdaptiveSizePolicy -XX\:+DisableExplicitGC -Xnoclassgc -oss4M -ss4M -XX\:+UseFastAccessorMethods -XX\:CMSInitiatingOccupancyFraction\=90 -XX\:+UseConcMarkSweepGC -XX\:UseSSE\=4 -XX\:+UseCMSCompactAtFullCollection -XX\:ParallelGCThreads\=8 -XX\:+AggressiveOpts -Djava.awt.headless\=true -jar $SERVER_LOCATION/$SERVER_JAR $SERVER_ARGS

Yes, you can use this command if you want to, but we don't guarantee that it will work or that it will make your server any faster/better/harder/stronger.


## Forge

Forge versions 1.6.2-9.10.0.818 and greater have an easy to use installer that can be used to install all of the needed files to run a Forge server.  To install a version compatible with Minecraft 1.8, run the following as the `minecraft` user:

    cd /opt/mscs/server
    wget http://files.minecraftforge.net/maven/net/minecraftforge/forge/1.8-11.14.2.1434/forge-1.8-11.14.2.1434-installer.jar 
    java -jar forge-1.8-11.14.2.1434-installer.jar --installServer

The installer should download the forge server jar to `/opt/mscs/server/forge-1.8-11.14.2.1434-universal.jar` and a bunch of library files in `/opt/mscs/server/libraries/`.

Now create a new server

    mscs create forge 25565

You can replace `forge` with whatever you want  
Make sure the port `25565` is an unused port

This will create a new world in the worlds directory as well as a `server.properties` file

Change to the world you just created

    cd /opt/mscs/worlds/forge

Modify the `mscs.properties` file and add/alter these lines, replacing versions and file paths as needed

    mscs-client-version=1.8.4
    mscs-server-version=1.8.4
    mscs-server-jar=forge-1.8-11.14.2.1434-universal.jar
    mscs-server-url=http://files.minecraftforge.net/maven/net/minecraftforge/forge/1.8-11.14.2.1434/forge-1.8-11.14.2.1434-universal.jar

Start the server

    mscs start forge

The server should start up and run  
You can monitor the server startup with

    mscs console forge

Once you are done watching the server boot up, you can press `<Ctrl-D>` to detach.


## SpigotMC

Installing SpigotMC is very similar to installing Forge.  Change to the `/opt/mscs/server/` directory, download the SpigotMC installer `BuildTools.jar`, and run the installer:

    cd /opt/mscs/server
    wget https://hub.spigotmc.org/jenkins/job/BuildTools/lastSuccessfulBuild/artifact/target/BuildTools.jar
    java -jar BuildTools.jar

This will build the `spigot-X.X.X.jar` server file.

Now create a new server

    mscs create spigot 25565

You can replace `spigot` with whatever you want  
Make sure the port `25565` is an unused port

Change to the world you just created

    cd /opt/mscs/worlds/spigot

Modify the `mscs.properties` file and add/alter these lines, replacing versions and file paths as needed

    mscs-client-version=1.8.7
    mscs-server-version=1.8.7
    mscs-server-jar=spigot-1.8.7.jar
    mscs-server-url=

Start the server

    mscs start spigot

The server should start up and run  
You can monitor the server startup with

    mscs console spigot

Once you are done watching the server boot up, you can press `<Ctrl-D>` to detach.


## Technic/Tekkit Pack
This example was written for "Attack of the B-Team" version 1.0.9c - http://www.technicpack.net/attack-of-the-bteam

This works for many of the Technic/Tekkit based modpacks, although you may need to adjust some settings for different modpacks.

Create the world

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