<p align="center">
  <img src="http://imgur.com/xq6yPTv.png" />
</p> 

# Index
* [Overview](#overview)
* [Using Backup](#using-backup)
  * [Using crontab](#using-crontab)
* [Restoring From a Backup](#restoring-from-a-backup)


## Overview

The MinecraftServerControlScript uses rdiff-backup to backup all of the Minecraft world servers and their data.

rdiff-backup is used since it is incremental. This means your backups will not grow any larger than the amount of changes that have occurred in the directory you are backing up.

<blockquote>
rdiff-backup backs up one directory to another, possibly over a network. The target directory ends up a copy of the source directory, but extra reverse diffs are stored in a special subdirectory of that target directory, so you can still recover files lost some time ago. The idea is to combine the best features of a mirror and an incremental backup. rdiff-backup also preserves subdirectories, hard links, dev files, permissions, uid/gid ownership, modification times, extended attributes, acls, and resource forks. Also, rdiff-backup can operate in a bandwidth efficient manner over a pipe, like rsync. Thus you can use rdiff-backup and ssh to securely back a hard drive up to a remote location, and only the differences will be transmitted. Finally, rdiff-backup is easy to use and settings have sensical defaults.
</blockquote>

Here are some examples on the usage of rdiff-backup:<br>
http://www.nongnu.org/rdiff-backup/examples.html


## Using Backup

This is the easy part.

    mscs backup <world>

Where `<world>` is the world to backup. Leaving `<world>` off will back up all worlds.


### Using crontab

Run the backup hourly.

    # Minecraft backup worlds
    0 * * * * mscs backup

Run the backup every 2 hours.

    # Minecraft backup worlds
    0 */2 * * * mscs backup

Run the backup every day at midnight.

    # Minecraft backup worlds
    0 0 * * * mscs backup

For your specific backup needs, do some [research on cron jobs](https://www.google.com/search?q=cron+examples).

Be sure to adjust `BACKUP_DURATION` in `/etc/default/mscs` to fit your backup needs!


## Restoring From a Backup

To list the datetime of all available backups for a world named `alpha`:

    mscs list-backups alpha

To restore a specific backup for `alpha`:

    mscs restore-backup alpha 2015-03-25T21:15:11-06:00