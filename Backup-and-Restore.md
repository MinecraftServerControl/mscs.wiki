## Introduction

The MinecraftServerControlScript uses rdiff-backup to backup all of the Minecraft world servers and their data.

rdiff-backup is used since it is incremental. This means your backups will not grow any larger than the amount of changes that have occurred in the directory you are backing up.

<blockquote>
rdiff-backup backs up one directory to another, possibly over a network. The target directory ends up a copy of the source directory, but extra reverse diffs are stored in a special subdirectory of that target directory, so you can still recover files lost some time ago. The idea is to combine the best features of a mirror and an incremental backup. rdiff-backup also preserves subdirectories, hard links, dev files, permissions, uid/gid ownership, modification times, extended attributes, acls, and resource forks. Also, rdiff-backup can operate in a bandwidth efficient manner over a pipe, like rsync. Thus you can use rdiff-backup and ssh to securely back a hard drive up to a remote location, and only the differences will be transmitted. Finally, rdiff-backup is easy to use and settings have sensical defaults.
</blockquote>

Here are some examples on the usage of rdiff-backup:<br>
http://www.nongnu.org/rdiff-backup/examples.html


## Using Backup
This is the easy part.

    /etc/init.d/minecraft_server backup <world>

Where `<world>` is the world to backup. Leaving `<world>` off will back up all worlds.


### Using crontab
Run the backup hourly.

    # Minecraft backup worlds
    0 * * * * /etc/init.d/minecraft_server backup

Run the backup every 2 hours.

    # Minecraft backup worlds
    0 */2 * * * /etc/init.d/minecraft_server backup

Run the backup every day at midnight.

    # Minecraft backup worlds
    0 0 * * * /etc/init.d/minecraft_server backup

For you specific backup needs, do some [research on cron jobs](https://www.google.com/search?q=cron+examples).

Be sure to adjust `BACKUP_DURATION` in `/etc/init.d/minecraft_server` to fit your backup needs!


## Restoring From a Backup
This is where it gets a bit tricky...<br>
Zanix is working on an interface that would display a list and ask which one you would like to restore from.

But for now, it's not too hard to restore from the command line.<br>
http://www.nongnu.org/rdiff-backup/examples.html#restore

As you can see, it can be as simple as copying the contents of the directory and you get the most current backup.

    cp -a /home/minecraft/backups/steve /home/minecraft/worlds/steve

You can also specify how long ago you want to restore.

<blockquote>In the following examples, the Minecraft world is named `steve`</blockquote>

Restore the latest backup to the destination directory.

    rdiff-backup -r now /home/minecraft/backups/steve /home/minecraft/worlds/steve/

Restore from a backup made 10 days ago.

    rdiff-backup -r 10D /home/minecraft/backups/steve /home/minecraft/worlds/steve/

Other acceptable time strings include `5m4s` (5 minutes and 4 seconds) and `2013-03-05` (March 5th, 2013).

    rdiff-backup -r 5m4s /home/minecraft/backups/steve /home/minecraft/worlds/steve/
    rdiff-backup -r 2013-03-05 /home/minecraft/backups/steve /home/minecraft/worlds/steve/

If you want something a bit more specific, such as the exact backup made, you can get a list of all the increments in the backup.

    rdiff-backup -l /home/minecraft/backups/steve

An example increment list when doing hourly backups.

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

`steve` by itself takes 475M

    du -skh /home/minecraft/worlds/steve/
    475M /home/minecraft/worlds/steve/

The 631 increments take up 1.1G

    du -skh /home/minecraft/backups/steve/
    1.1G /home/minecraft/backups/steve/

If we were using full tar/gzip backups, the backup directory would be well over 20G, and that is just for this one world.

We can use this increment list above to restore a specific backup.<br>
Lets say I want to restore from Sun Jul 29 16:00:22 2012

    [...]
    increments.2012-07-29T16:00:22-06:00.dir Sun Jul 29 16:00:22 2012
    [...]

To restore with this timestamp, use the time code in between `increments.` and `.dir` in our restore command

    rdiff-backup -r 2012-07-29T16:00:22-06:00 /home/minecraft/backups/steve /home/minecraft/worlds/steve/

This will restore the backup made Sun Jul 29, 2012 at 16:00:22

This is just the exact timestamp of the backup, using the increment list makes it easier to get a specific backup made at a specific time.

## Time Formats
Text is from `man rdiff-backup`

rdiff-backup uses time strings in two places. Firstly, all of the increment files rdiff-backup creates will have the time in their filenames in the w3 datetime format as described in a w3 note at http://www.w3.org/TR/NOTE-datetime. Basically they look like `2001-07-15T04:09:38-07:00`, which means what it looks like. The `-07:00` section means the time zone is 7 hours behind UTC.<br>
Secondly, the `-r`, `--restore-as-of`, and `--remove-older-than` options take a time string, which can be given in any of several formats:

1. the string `now` (refers to the current time)
2. a sequences of digits, like `123456890` (indicating the time in seconds after the epoch)
3. A string like `2002-01-25T07:00:00+02:00` in datetime format
4. An interval, which is a number followed by one of the characters `s`, `m`, `h`, `D`, `W`, `M`, or `Y` (indicating seconds, minutes, hours, days, weeks, months, or years respectively), or a series of such pairs. In this case the string refers to the time that preceded the current time by the length of the interval. For instance, `1h78m` indicates the time that was one hour and 78 minutes ago. The calendar here is unsophisticated: a month is always 30 days, a year is always 365 days, and a day is always 86400 seconds.
5. A date format of the form `YYYY/MM/DD`, `YYYY-MM-DD`, `MM/DD/YYYY`, or `MM-DD-YYYY`, which indicates midnight on the day in question, relative to the current timezone settings. For instance, `2002/3/5`, `03-05-2002`, and `2002-3-05` all mean March 5th, 2002.
6. A backup session specification which is a non-negative integer followed by `B`. For instance, `0B` specifies the time of the current mirror, and `3B` specifies the time of the 3rd newest increment.