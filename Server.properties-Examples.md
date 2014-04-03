Here are some custom server.properties setting examples for the Minecraft Server Control Script

If you want the custom settings before your world is created, be sure to edit `server.properties` after you create a new world and before you start it for the first time.

## Specific Minecraft Version
The version must exist in `https://s3.amazonaws.com/Minecraft.Download/versions/versions.json`

    mscs-client-version=1.6.4
    mscs-server-version=1.6.4

Snapshot?

    mscs-client-version=14w11b
    mscs-server-version=14w11b

Currently there is no way to specify the latest snapshot version. You can just keep updating the client and server version number in `server.properties`, stop the server, then start it again.

## Custom Java parameters
Do you want a crazy Java command? You can do it with `mscs-server-command`!

    mscs-server-command=$JAVA -Xms$INITIAL_MEMORY -Xmx$MAXIMUM_MEMORY -Xincgc -XX\:NewRatio\=3 -XX\:+UseThreadPriorities -XX\:CMSFullGCsBeforeCompaction\=1 -XX\:SoftRefLRUPolicyMSPerMB\=2048 -XX\:+CMSParallelRemarkEnabled -XX\:+UseParNewGC -XX\:+UseAdaptiveSizePolicy -XX\:+DisableExplicitGC -Xnoclassgc -oss4M -ss4M -XX\:+UseFastAccessorMethods -XX\:CMSInitiatingOccupancyFraction\=90 -XX\:+UseConcMarkSweepGC -XX\:UseSSE\=4 -XX\:+UseCMSCompactAtFullCollection -XX\:ParallelGCThreads\=8 -XX\:+AggressiveOpts -Djava.awt.headless\=true -jar $SERVER_LOCATION/$SERVER_JAR $SERVER_ARGS

Yes, you can use this command if you want to, but we don't guarantee that it will work or that it will make your server any faster/better/harder/stronger.

## Attack of the B-Team!
http://www.technicpack.net/attack-of-the-bteam  
Written for B-Team version 1.0.9c

This also works for many of the Tekkit based modpacks. You may need to adjust some settings for different modpacks.

Create the world

    /etc/init.d/minecraft_server create bteam 25565

You can replace `bteam` with whatever you want  
Make sure the port `25565` is an unused port

This will create a new world in the worlds directory as well as a `server.properties` file  
You can use these settings in case you overwrote or deleted your `server.properties`

    level-name=bteam
    server-port=25565
    server-ip=
    enable-query=true
    query.port=25565

Change to the world you just created

    cd /home/minecraft/worlds/bteam

Rename server.properties to `server.mscs` so we have a back up of these settings

    mv server.properties server.mscs

Download the mod pack to the world directory

    wget http://mirror.technicpack.net/Technic/servers/bteam/<current_version>.zip

Unzip the mod pack

    unzip <current_version>.zip

While unzipping, it may ask you to overwrite `server.properties`  
If you first renamed `server.properties` to `server.mscs` it should not ask you this

Move or remove the zip

    mv <current_version>.zip /path/to/final/location/

    rm <current_version>.zip

Insert these into `server.properties`  
If a setting already exists in `server.properties`, replace it with these

    mscs-client-version=1.6.4
    mscs-initial-memory=2G
    mscs-maximum-memory=3G
    mscs-server-jar=BTeam.jar
    mscs-server-location=/home/minecraft/worlds/bteam

    level-name=bteam
    server-port=25565
    server-ip=
    enable-query=true
    query.port=25565

`/home/minecraft/worlds/bteam` is the location of the world you created, be sure to replace `bteam` with the name you used to create the world.

Start the server

     /etc/init.d/minecraft_server start bteam

The server should start up and run  
You can monitor the server startup with

    /etc/init.d/minecraft_server console bteam

Once you are done watching the server boot up, you can press `<Ctrl-D>` to detach.