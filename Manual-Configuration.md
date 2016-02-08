<p align="center">
  <img src="http://imgur.com/xq6yPTv.png" />
</p> 

**If the automatic configuration didn't work (`sudo make install`) or if you want to install the script manually, follow the instructions below.**

To get your server to run the script on startup, and cleanly down the server on shutdown, the `mscs` script must be copied to `/usr/local/bin/`, have its execute permissions set, and the system must be instructed to use the script on startup and shutdown. For Bash programmable completion support, the `mscs.completion` script must be copied to `/etc/bash_completion.d/`. For security reasons, the script uses a user account named `minecraft` rather than `root` and the account must be created before the script is used.

You can manually add the `minecraft` user and install the script with the following commands:

    sudo adduser --system --group --home /opt/mscs --quiet minecraft
    sudo install -m 0755 msctl /usr/local/bin/msctl
    sudo install -m 0755 mscs /usr/local/bin/mscs

To manually link the script to your server's startup and shutdown sequences when using systemd (ie. Ubuntu 15.04+):

    sudo install -m 0644 mscs.service /etc/systemd/system/mscs.service
    sudo systemctl -f enable mscs.service

To manually link the script to a server using a SysV-style init system (or something compatible like Upstart in Ubuntu 14.10):

    sudo ln -s /usr/local/bin/mscs /etc/init.d/mscs
    sudo update-rc.d mscs defaults

To manually add Bash Completion support:

    sudo install -m 0644 mscs.completion /etc/bash_completion.d/mscs

The Minecraft server software will be automatically downloaded to the
following location on the first run:

    /opt/mscs/server/
