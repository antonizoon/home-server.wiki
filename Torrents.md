Home Servers work perfectly as a Torrent Seedbox, as it is always on.

## Torrent Client

Since all Linux torrent clients use `libtorrent` at their core, base performance will be similar. However, each client brings with it special features that can increase CPU or memory usage, so choose the client that fits the strength of your seedbox.

[From this performance chart](http://www.raspberrypi.org/forums/viewtopic.php?f=7&t=881), most torrent clients will consume less than 80MBs of RAM.

* **Transmission** - Best lightweight torrent client, ideal for the Raspberry Pi. A bit lightweight on features, but good enough for the basics and easy to install.
  * [Install](http://www.naspberrypi.com/transmission.html)
  * [Change Username/Password](http://superuser.com/a/113652)
* **rtorrent** + rutorrent - `rtorrent` is a command-line based torrent client with a huge load of features. `rutorrent` is a Web interface for `rtorrent`, which presents all options in a charming GUI. However, it can be very difficult to install and configure, and consumes slightly more processing power than Transmission.
* [**Deluge**](http://geeks.noeit.com/use-your-raspberry-pi-as-an-always-on-bittorrent-box/) - A good balance of features and weight over Tranmission. If you can definitely spare 50MBs of RAM, this is what you want. Easy to install.
* **QBittorrent** - A uTorrent-style client for Linux.

## Deluge

For Deluge, you should provide two means of access: the WebUI, and the Deluge Thin Client. The WebUI can be accessed in the web browser, while the Thin Client uses a deluge program on the client for more effective configuration.

http://dev.deluge-torrent.org/wiki/UserGuide/ThinClient#EnableRemoteConnection

Also, if you want to have the core Deluge daemon run on a different port, edit `~/.config/deluge/core.conf` (for the user running the daemon, usually `deluge`) and change as necessary. You will also have to set this port on the WebUI's Connection Manager next time you access it.

Quick and easy setup script (Debian): http://www.sonicboxes.com/scripts/deluge_webui.sh

CentOS instructions: https://gist.github.com/dasgoll/111f6f3364e2ab97bc08

### Blacklists

Usually, the only way DMCAs can be issued against torrent peers is by connecting to the network and recording every single IP address.

One way to combat this is to install a public blacklist, which refuses to connect to peers associated with DMCA-issuing activity. 

* [iBlocklist](https://www.iblocklist.com/) - Best free blocklist directory. 
* Tranmission Blacklist - https://giuliomac.wordpress.com/2014/02/19/best-blocklist-for-transmission/

## Torrent Encryption

If your ISP is deliberately slowing down, scanning, or blocking torrents, you can obfuscate torrent data by enabling encryption. It takes up more CPU power, and needs a bit more time, but that's nothing compared to throttling.

Transmission generally prefers peers with encryption enabled, but you can require peers to have it. 

> **Note:** This does not anonymize or hide your IP Address! If that is necessary, [you will need a good VPN](http://www.naspberrypi.com/openvpn.html) that allows torrents.

## Transmission

### Creating Torrents with Transmission-cli

Sometimes you will need to send large files from a server. However, this is no small feat without a graphical interface.

Key to this method is using the transmission daemon. Remember, to use it with Transmission-remote you need the username and password given using the option `-n`. Here's a script that will set you up (using the default password):

```
#!/bin/bash
TRANSDIR=/var/lib/transmission-daemon
cp -p $1 $TRANSDIR/downloads/
transmission-create $TRANSDIR/downloads/$1 -t udp://tracker.openbittorrent.com:80 -o $HOME/$1.torrent
transmission-remote -n transmission:transmission --add $HOME/$1.torrent
```

* [Debian Wiki - Transmission](https://wiki.debian.org/BitTorrent/Transmission)
* [How to Create and Seed Torrent using Ubuntu Transmission](https://evpo.wordpress.com/2015/01/11/how-to-create-seed-torrent-ubuntu-transmission/)

## Rutorrent

http://www.filesharingguides.com/torrent-guide-install-rutorrent-seedbox-redhat-centos/

## Create and Share tons of data with Torrents

Torrents are the most reliable way to transmit large amounts of data. All items are checksummed, you can stop and continue anytime and if there are a lot of people downloading, that simply increases the download speed.

```
mktorrent -a tracker.ccc.de:80 -o my-really-long-novel.torrent my-really-long-novel.pdf
```

You will want to use an open tracker to seed. http://coppersurfer.tk/

https://www.maketecheasier.com/make-your-own-torrent/

## Sources

* [Headless Deluge for Debian](https://docs.google.com/document/d/1cARrPUryp-X37QZy29hCMA3zVddDCg4NmBCIZEflel8/edit?pli=1)
* [Lifehacker - Turn an Old Computer into a Networked Backup Streaming or Torrenting Machine with Ubuntu](http://lifehacker.com/5919558/turn-an-old-computer-into-a-networked-backup-streaming-or-torrenting-machine-with-ubuntu)