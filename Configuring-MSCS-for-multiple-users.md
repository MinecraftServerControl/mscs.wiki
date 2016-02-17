<p align="center">
  <img src="http://imgur.com/xq6yPTv.png" />
</p> 

# Index
* [Introduction](#introduction)
* [Setup](#setup)
* [Adjusting server properties on a user-by-user basis](#adjusting-server-properties-on-a-user--by--user-basis)

## Introduction
MSCS has the ability to store server and world data on a user-by-user basis, allowing multiple users to run their respective worlds while preserving the data of other user worlds.

For example, say I had two user accounts on my computer: `Bob` and `Jason`. I want `Bob` to only run and modify Bob's worlds and `Jason` to only run and modify Jason's worlds. MinecraftServerControlScript has the capability to do this!

## Setup
To accomplish this, simply direct your users to use `msctl` in place of `mscs` when running commands (see [command reference](https://github.com/sandain/MinecraftServerControlScript/blob/master/README.md#command-reference)). That's it! 

For instance, to create a world named `world`:
    
    msctl create world 25565

To start `world`:

    msctl start world

As one can see, you simply replace the `mscs` prefix with `msctl`.

The location of the worlds will be saved within the `/home/USER/mscs/worlds` directory, where `USER` is the name of the user. So if you're logged in as Bob it'll be saved to `/home/Bob/mscs/worlds`.

**Please note: all users still need to coordinate ports that are being used, so that they don't overlap.** 

## Adjusting server properties on a user-by-user basis
We mentioned in the [README](https://github.com/sandain/MinecraftServerControlScript/blob/master/README.md) that you can adjust server properties by creating a `mscs` file in the `/etc/default/` folder. However, you can actually adjust server properties for each user, allowing full customization for every user to modify their server.

Simply direct the user to create a file in one of the following places:
1. `$HOME/mscs.conf` 

2. `$HOME/.config/mscs/mscs.conf`

It doesn't matter where you create the file, as long as you put it in one of 
the above places.

Please note: `$HOME` represents the home directory of the user that is 
responsible for the script--in the example above, it would be `Jason` or `Bob` depending
on what user was logged in. Once you've created the file, 
you can then populate it with a list of properties
[here](https://github.com/sandain/MinecraftServerControlScript/wiki/Global-Server-Settings).
These individual user properties will take precedent over the global properties found in `/etc/default/mscs` file for the respective user.

