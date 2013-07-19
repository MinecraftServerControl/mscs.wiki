## Introduction

The MinecraftServerControlScript uses rdiff-backup to backup all of the Minecraft world servers and their data.

rdiff-backup is used since it is incremental. This means your backups will not grow any larger than the amount of changes that have occurred in the directory you are backing up.

<blockquote>
rdiff-backup backs up one directory to another, possibly over a network. The target directory ends up a copy of the source directory, but extra reverse diffs are stored in a special subdirectory of that target directory, so you can still recover files lost some time ago. The idea is to combine the best features of a mirror and an incremental backup. rdiff-backup also preserves subdirectories, hard links, dev files, permissions, uid/gid ownership, modification times, extended attributes, acls, and resource forks. Also, rdiff-backup can operate in a bandwidth efficient manner over a pipe, like rsync. Thus you can use rdiff-backup and ssh to securely back a hard drive up to a remote location, and only the differences will be transmitted. Finally, rdiff-backup is easy to use and settings have sensical defaults.
</blockquote>

Here are some examples on the usage of rdiff-backup<br>
http://www.nongnu.org/rdiff-backup/examples.html

## Using Backup
This is the easy part

    /etc/init.d/minecraft_server backup <world>

Where `<world>` is the world to backup. Leaving `<world>` off will back up all worlds.

### Using crontab
Run the backup hourly

    # Minecraft backup worlds
    0 * * * * /etc/init.d/minecraft_server backup

Run the backup every 2 hours

    # Minecraft backup worlds
    0 */2 * * * /etc/init.d/minecraft_server backup

Run the backup every day at midnight

    # Minecraft backup worlds
    0 0 * * * /etc/init.d/minecraft_server backup

For the best results, do some research on cron jobs.

Be sure to adjust `BACKUP_DURATION` in `/etc/init.d/minecraft_server` to fit your backup needs!


## Restoring From a Backup
This is where it gets a bit tricky...<br>
Zanix is working on an interface that would display a list and ask which one you would like to restore from.

But for now, it's not too hard to restore from the command line.<br>
http://www.nongnu.org/rdiff-backup/examples.html#restore

As you can see, it can be as simple as copying the contents of the directory and you get the most current backup.<br>
You can also specify how long ago you want to restore.

Restore the latest backup to the destination directory

    rdiff-backup -r now /home/minecraft/backups/world /home/minecraft/worlds/world/

Restore from a backup made 10 days ago

    rdiff-backup -r 10D /home/minecraft/backups/world/ /home/minecraft/worlds/world/

You can get a list of all the increments in the backup

    rdiff-backup -l /home/minecraft/backups/world/

An example increment list when doing hourly backups

    $ rdiff-backup -l .
    Found 631 increments:
    increments.2012-07-29T14:53:47-06:00.dir Sun Jul 29 14:53:47 2012
    increments.2012-07-29T15:00:02-06:00.dir Sun Jul 29 15:00:02 2012
    increments.2012-07-29T16:00:22-06:00.dir Sun Jul 29 16:00:22 2012
    increments.2012-07-29T17:00:22-06:00.dir Sun Jul 29 17:00:22 2012
    [...]
    increments.2012-08-24T16:00:22-06:00.dir Fri Aug 24 16:00:22 2012
    increments.2012-08-24T17:00:24-06:00.dir Fri Aug 24 17:00:24 2012
    increments.2012-08-24T18:00:25-06:00.dir Fri Aug 24 18:00:25 2012

`world` by itself takes 475M

    du -skh /home/minecraft/worlds/world/
    475M /home/minecraft/worlds/world/

The 631 increments take up 1.1G

    du -skh /home/minecraft/backups/world/
    1.1G /home/minecraft/backups/world/

If we were using tar.gzip backups, the backup directory would be well over 20G, and that was just for this one world.

We can also use this increment list above to restore a specific backup.<br>
Lets say I want to restore from Sun Jul 29 16:00:22 2012

    [...]
    increments.2012-07-29T16:00:22-06:00.dir Sun Jul 29 16:00:22 2012
    [...]

To do this, we use the time code in between `increments.` and `.dir` in our restore command

    rdiff-backup -r 2012-07-29T16:00:22-06:00 /home/minecraft/backups/world /home/minecraft/worlds/world/

This will restore the backup made Sun Jul 29, 2012 at 16:00:22