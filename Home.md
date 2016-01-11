## Guides

* [NASpberry Pi](http://www.naspberrypi.com) - Designed for the Raspberry Pi and PogoPlug, but it can work on anything that runs Debian Linux.
* [Headless Deluge for Debian](https://docs.google.com/document/d/1cARrPUryp-X37QZy29hCMA3zVddDCg4NmBCIZEflel8/edit?pli=1)
* [Lifehacker - Turn an Old Computer into a Networked Backup Streaming or Torrenting Machine with Ubuntu](http://lifehacker.com/5919558/turn-an-old-computer-into-a-networked-backup-streaming-or-torrenting-machine-with-ubuntu)

## Enable Static IP

The first thing you are strongly recommended to do for a server is to give it a static IP address. This IP is only used with the router, and is not related to the global IP address actually used to access the server from afar. 

Without a static IP, you would be forced to change the router port forward settings every single time the computer was disconnected, so it is very useful.

In Debian, edit `/etc/network/interfaces` and add the following:

> **Note:** Make sure to change `address` to the IP address that you want (since this is a router subnet, it must be `192.168.1.x`, and must not be in use).   
> Make sure that `gateway` points to the router's IP address, which is usually `192.168.1.1`, but may differ.

```
# static IP settings
auto eth0
allow-hotplug eth0
iface eth0 inet static
    address 192.168.1.11
    netmask 255.255.255.0
    gateway 192.168.1.1
```

Now restart the server, and the server should now be using the static IP in question (unless there was a conflict, if the address was already in use).

* [eLinux - RPi: Setting up a Static IP in Debian](http://elinux.org/RPi_Setting_up_a_static_IP_in_Debian)
* [Debian Wiki - Configuring the interface manually](https://wiki.debian.org/NetworkConfiguration#Configuring_the_interface_manually)

## SSH Access
If you're using Raspbian on the RPi, the SSH server is automatically set up. Otherwise, you must install it.

Make sure [to install `ufw`](https://help.ubuntu.com/community/UFW) as the primary firewall and allow it with this command:

    sudo ufw allow ssh

Next, install openssh:

    sudo apt-get install openssh-server 

Configure SSH by editing the SSH config file:

    sudo nano /etc/ssh/sshd_config (use CTRL + x to save and exit)


* [Ubuntu - SSH/OpenSSH/Configuring](https://help.ubuntu.com/community/SSH/OpenSSH/Configuring)

### SSH Tunneling

SSH Tunneling makes it possible to use your home network as a secure proxy server. 

This way, you can use it to bypass network restrictions (such as anti-torrent policies), or access the internet in a safe, encrypted manner (to keep your browsing packets secret at Starbucks unsecured WiFi).

On the SSH Server, edit the `/etc/ssh/sshd_config` and add this line at the end to enable SSH Tunneling:

    AllowTcpForwarding  yes

Run this command in a Linux terminal to start SSH Tunneling (add your own username and server address):

    ssh -D 9999 YourUsername@YourServerOrIP.domain 

Login to the SSH session, and a terminal session will begin. SSH Tunneling has also been enabled.

To use SSH Tunneling, point your browser's SOCKS proxy settings at `127.0.0.1:9999`. On Firefox, for example:

![](http://i.kinja-img.com/gawker-media/image/upload/s--_iCqi1I---/c_fit,fl_progressive,q_80,w_320/18s04c2psx9lkpng.png)

To tunnel other programs (torrent clients, Skype, etc.) you can also set their SOCKS proxy settings to `127.0.0.1:9999`.

### X11 Forwarding

SSH has a little known feature that allows it to transmit a graphical X11 session over SSH as well, so you can run graphical applications (only if you're using Linux or Mac).

First, on your SSH server, edit the `/etc/ssh/sshd_config` file, and uncomment the following line:

       X11Forwarding Yes

Now, as a client session, add the `-X` argument to the SSH command to access the server with X11 privileges.

       ssh -X user@example.org

Check that the X11 transmission is actually working by looking at the `$DISPLAY` variable

       echo $DISPLAY

You should receive output stating something like `localhost:10.0`. If not, check your server's configuration.

You can now send a command to run any X11 application and it will appear on your computer. Such as `xclock`. Though it might not be feasible to transmit gigantic applications, such as Firefox, so try lighter browsers such as Midori.

I usually do SSH X11 Forwarding to access the local network's router administration console, which is not accessible to the public internet. However, this can be horrifically slow if you are far away from the router, so SSH Tunneling is strongly recommended instead.

* [ITG Indiana - Configuring OpenSSH with X11 Support](http://itg.chem.indiana.edu/inc/wiki/software/openssh/200.html)

## External Hard Drive Storage

If you're using a Raspberry Pi or other ARM board for your server, you will want an external hard drive for larger data storage. Here's how you mount it to a specific directory at every boot.

First, make sure you have all the necessary parts.

* If your hard drive comes straight out of a desktop or laptop, you will need to buy a USB enclosure. These USB 3.0 enclosures are backwards compatible with USB 2.0: [2.5-inch](http://smile.amazon.com/Sabrent-2-5-Inch-External-Enclosure-EC-UM30/dp/B00MQ97QGE/), [3.5-inch](http://smile.amazon.com/Sabrent-3-5-Inch-Aluminum-Enclosure-EC-3US35/dp/B003CJQ69A/)
  * If your board supports SATA, obviously you can just connect it directly. You need a $10 [external power source](http://smile.amazon.com/AGT-External-Power-Supply-Adapter/dp/B00B42UTFO/) though.
* If the external hard drive has it's own power supply, just plug it in, you're good to go.
  * If not, you will need to use [a Powered USB hub](http://smile.amazon.com/Rosewill-4-Port-Power-Adapter-RHUB-210/dp/B00552PMN8), since the Raspberry Pi probably can't supply enough power to keep a hard drive running.

Before setting up the hard drive with the server, make sure to format it to EXT4 filesystem format, using GParted on Linux. If you really need to, you [could try NTFS](http://www.techjawab.com/2013/06/how-to-setup-mount-auto-mount-usb-hard.html), but EXT4 is native to Linux and has significantly higher performance.

Next, plug in the drive and make sure it is detected by the server. Check the `dmesg` command for any new drives:

    dmesg | tail

After that, look for the drive's UUID number. Usually, the hard drive will be named `/dev/sda` (drive letter will vary).-

    sudo blkid

This output will appear. In this example, the first entry is `sda1`, so grab the UUID from that.

```
/dev/sda1: UUID="13d368bf-6dbf-4751-8ba1-88bed06bef77" TYPE="ext4"
/dev/sda2: SEC_TYPE="msdos" LABEL="boot" UUID="15CD-3B79" TYPE="vfat"  
/dev/sdb1: LABEL="Sandisk Cruzer" UUID="8B22-130D" TYPE="vfat" 
```

Now, as root, create a folder (we'll call it `/media/usbdisk`) to automatically mount the hard drive into at boot:

    sudo mkdir /media/usbdisk

### fstab mount

Next, edit the `/etc/fstab` file as root.

    sudo nano /etc/fstab

Add this entry to the bottom of the `fstab` to mount the drive at boot every time at `/media/usbdisk`. (Replace the UUID with your drive's UUID):

    UUID=13d368bf-6dbf-4751-8ba1-88bed06bef77 /media/usbdisk ext4 noatime,relatime 0 0

> **Note:** If your drive uses a different filesystem from ext4, you can replace it with `ntfs-3g` for NTFS, `vfat` for FAT16/FAT32, or others.

Notice that you will need permissions to write to the usb disk. If you're not security conscious, you can give the `pi` user ownership of the entire disk. If you are, skip this step.

    sudo chown pi:pi /media/usbdisk
    sudo chmod 777 /media/usbdisk

But for forward-facing internet servers, it's much safer to create bind-mounted folders, where ownership is explicitly given to the user that runs a program (such as a torrent server or FTP user). See the following section for instructions.

* Source: [K. Wilson - Force your Raspberry Pi to mount an external USB drive every time it starts up](http://kwilson.me.uk/blog/force-your-raspberry-pi-to-mount-an-external-usb-drive-every-time-it-starts-up/)
* Source: [TechJawab - How to Setup Mount/Auto-Mount USB Hard Drives at Boot](http://www.techjawab.com/2013/06/how-to-setup-mount-auto-mount-usb-hard.html)

### Mounting External Drives

Fstab mount is the most straightforward method to automount devices at boot. Unfortunately, a major downside is that if even a single listed storage device is offline or disconnected, the computer simply won't boot. This is a major problem for external drives on a server that you may be unable to service while away from home. 

A new safer cross-platform mounting method for external drives is to use the `nofail` option and systemd's new unit mount system. If the drive is disconnected or has failed, systemd will log the error, but let the server continue running.

The following fstab line adds the `nofail` option and the `x-systemd.device-timeout=1` option (which is necessary because as of Systemd 219 the default timeout if unavailable is 90 seconds).
```
/dev/sdg1        /media/backup    jfs    defaults,nofail,x-systemd.device-timeout=1    0  2
```

* [Freedesktop - Systemd.mount](http://www.freedesktop.org/software/systemd/man/systemd.mount.html)
* [Stackexchange Superuser - Systemd Unit Mount](http://superuser.com/a/827886)
* [Arch Linux Wiki - Fstab: Automount with Systemd](https://wiki.archlinux.org/index.php/Fstab#Automount_with_systemd)

### Bind-mounting Folders

Bind-mounts are more robust than symlinks, especially when dealing with directories on removable storage: they use time-tested failsafe mounting techniques. Bind-mounted directories can also provide special permissions to users that differ from the source directory.

For example, let's say that you want to link a folder on the external USB hard drive to vsftpd's `/var/ftp/pub` folder.

1. First, create the source folder on the external hard drive:

    sudo mkdir /media/usbdisk/ftp

2. Next, (if necessary), create the destination folder on the system:

    sudo mkdir /var/ftp/pub

3. After that, (if necessary) give the target user permissions over this specific directory. In this example, the target user is `ftp`, in group `ftp`. If you don't need to run programs from this folder, use `644`. If you do, use `755`.

    sudo chown ftp:ftp /media/usbdisk
    sudo chmod 644 /media/usbdisk

3. Finally, add this bind mount entry to the `/etc/fstab`, so it will be mounted on boot every time.

    /media/usbdisk/ftp           /var/ftp/pub                 none    bind    0 0

* Source: [Backdrift - How to use Bind-Mounts in Linux](http://backdrift.org/how-to-use-bind-mounts-in-linux)
* Source: [Ducea - Allowing FTP Access to files outside the home directory chroot](http://www.ducea.com/2006/07/27/allowing-ftp-access-to-files-outside-the-home-directory-chroot/)
* Source: [G-Loaded.eu - Set up an anonymous FTP server with vsftpd in less than a minute](http://www.g-loaded.eu/2008/12/02/set-up-an-anonymous-ftp-server-with-vsftpd-in-less-than-a-minute/)
http://www.g-loaded.eu/2008/12/02/set-up-an-anonymous-ftp-server-with-vsftpd-in-less-than-a-minute/)
* Source: [Man and Keyboard - Owncloud and an External Hard Drive](https://manandkeyboard.wordpress.com/2014/09/15/owncloud-and-an-external-hard-drive/)

## Torrent Server

### Torrent Client

Since all Linux torrent clients use `libtorrent` at their core, base performance will be similar. However, each client brings with it special features that can increase CPU or memory usage, so choose the client that fits the strength of your seedbox.

[From this performance chart](http://www.raspberrypi.org/forums/viewtopic.php?f=7&t=881), most torrent clients will consume less than 80MBs of RAM.

* **Transmission** - Best lightweight torrent client, ideal for the Raspberry Pi. A bit lightweight on features, but good enough for the basics and easy to install.
  * [Install](http://www.naspberrypi.com/transmission.html)
  * [Change Username/Password](http://superuser.com/a/113652)
* **rtorrent** + rutorrent - `rtorrent` is a command-line based torrent client with a huge load of features. `rutorrent` is a Web interface for `rtorrent`, which presents all options in a charming GUI. However, it can be very difficult to install and configure, and consumes slightly more processing power than Transmission.
* [**Deluge**](http://geeks.noeit.com/use-your-raspberry-pi-as-an-always-on-bittorrent-box/) - A good balance of features and weight over Tranmission. If you can definitely spare 50MBs of RAM, this is what you want. Easy to install.
* **QBittorrent** - A uTorrent-style client for Linux.

### Deluge Configuration

For Deluge, you should provide two means of access: the WebUI, and the Deluge Thin Client. The WebUI can be accessed in the web browser, while the Thin Client uses a deluge program on the client for more effective configuration.

http://dev.deluge-torrent.org/wiki/UserGuide/ThinClient#EnableRemoteConnection

Also, if you want to have the core Deluge daemon run on a different port, edit `~/.config/deluge/core.conf` (for the user running the daemon, usually `deluge`) and change as necessary. You will also have to set this port on the WebUI's Connection Manager next time you access it.

Quick and easy setup script: http://www.sonicboxes.com/scripts/deluge_webui.sh

### Blacklists

Usually, the only way DMCAs can be issued against torrent peers is by connecting to the network and recording every single IP address.

One way to combat this is to install a public blacklist, which refuses to connect to peers associated with DMCA-issuing activity. 

* [iBlocklist](https://www.iblocklist.com/) - Best free blocklist directory. 
* Tranmission Blacklist - https://giuliomac.wordpress.com/2014/02/19/best-blocklist-for-transmission/

### Torrent Encryption

If your ISP is deliberately slowing down, scanning, or blocking torrents, you can obfuscate torrent data by enabling encryption. It takes up more CPU power, and needs a bit more time, but that's nothing compared to throttling.

Transmission generally prefers peers with encryption enabled, but you can require peers to have it. 

> **Note:** This does not anonymize or hide your IP Address! If that is necessary, [you will need a good VPN](http://www.naspberrypi.com/openvpn.html) that allows torrents.

## Port Forwarding Guide
Due to the many variations in router software, port forwarding is different for each router, therefore we recommend you use [http://portforward.com/](portforward.com) to help port forward your router.

## WebDAV

**WebDAV**: easier, safer, faster, and more accessible alternative to FTP and SFTP, using HTTP with Apache for speed and convenience.

Since WebDAV runs on an HTTP server, the port is naturally Port 80 by default. You should probably bind mount another folder to /var/www/webdav/ (or whatever it is named, see below for info).

Make sure you have Apache installed.

    sudo apt-get update
    sudo apt-get install apache2

You wiil need to setup a directory to store WebDAV, lets put it in /var/www/webdav. You also need to allow Apache to access the files.

    sudo mkdir /var/www/webdav
    sudo chown -R www-data:www-data /var/www/

Enable the WebDAV modules using a2enmod

    sudo a2enmod dav
    sudo a2enmod dav_fs

Open or create the config file at /etc/apache2/sites-available/000-default.conf

    sudo nano /etc/apache2/sites-available/000-default.conf

Type `DavLockDB /var/www/DavLock` on the first line to add the DavLockDB directive config.

Add Alias and Directory directives inbetween `<VirtualHost>` and `</VirtualHost>`.

    Alias /webdav /var/www/webdav

    <Directory /var/www/webdav>
        DAV On
    </Directory>

Your file should now look like this:

    DavLockDB /var/www/DavLock
    <VirtualHost *:80>
            # The ServerName directive sets the request scheme, hostname and port that
            # the server uses to identify itself. This is used when creating
            # redirection URLs. In the context of virtual hosts, the ServerName
            # specifies what hostname must appear in the request's Host: header to
            # match this virtual host. For the default virtual host (this file) this
            # value is not decisive as it is used as a last resort host regardless.
            # However, you must set it for any further virtual host explicitly.
            #ServerName www.example.com
    
            ServerAdmin webmaster@localhost
            DocumentRoot /var/www/html
    
            # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
            # error, crit, alert, emerg.
            # It is also possible to configure the loglevel for particular
            # modules, e.g.
            #LogLevel info ssl:warn
    
            ErrorLog ${APACHE_LOG_DIR}/error.log
            CustomLog ${APACHE_LOG_DIR}/access.log combined
    
            # For most configuration files from conf-available/, which are
            # enabled or disabled at a global level, it is possible to
            # include a line for only one particular virtual host. For example the
            # following line enables the CGI configuration for this host only
            # after it has been globally disabled with "a2disconf".
            #Include conf-available/serve-cgi-bin.conf
     
            Alias /webdav /var/www/webdav

            <Directory /var/www/webdav>
                DAV On
            </Directory>
    </VirtualHost>
    
    # vim: syntax=apache ts=4 sw=4 sts=4 sr noet

Now restart the server using `sudo service apache2 restart`.

### Adding Authentication

To start, generate a file called `users.password` to store the passwords for users.
But first, make sure to install apache utils

    sudo apt-get install apache2-utils

Assuming that your username is `antonizoon` put in a password and make the password file.

    sudo htdigest -c /etc/apache2/users.password webdav antonizoon

* If you want to add more users, just remove the `-c` from the command above and replace the username to the user you are adding.

Give Apache access to the password file.

    sudo chown www-data:www-data /etc/apache2/users.password

Edit the apache configuration

    sudo nano /etc/apache2/sites-available/000-default.conf

Add these lines between `<Directory /var/www/webdav>` and `</Directory>` **without** deleting `DAV on`

    AuthType Digest
    AuthName "webdav"
    AuthUserFile /etc/apache2/users.password
    Require valid-user

Now enable digest mode and restart apache

    sudo a2enmod auth_digest
    sudo service apache2 restart

You probably want to bind mount your hard drive or your downloads folder to the webdav folder, so check [this](https://github.com/BASLQC/BASLQC/wiki/Home-Server#bind-mounting-folders) out.

* [DigitalOcean - Setting up WebDAV access on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-configure-webdav-access-with-apache-on-ubuntu-14-04)

## SFTP

The SSH server provides a secure, easy-to-use alternative to FTP transfer. Just install SSH, and the server works out of the box, through the SSH port.

Then, on [a FTP Client such as Filezilla](https://it.unh.edu/sftp/filezilla.html), just set SFTP and connect, and you're done.

Of course, since encrypted data is sent a bit slower, good ol' FTP connection might be worth the trouble for unclassified files. Or you can try [Barracuda Drive WebDAV.](https://barracudadrive.com/RaspberryPi.lsp)

* [Raspberry Pi Documentation - SFTP](http://www.raspberrypi.org/documentation/remote-access/ssh/sftp.md)

## Read-Only FTP

You can use FTP, the fastest way to download files. However, it can be a bit difficult to set up, so it's only necessary if download speed is a high priority (such as with video streaming).

An easier, safer, more accessible alternative would be WebDAV (such as [BarracudaDrive](https://barracudadrive.com/RaspberryPi.lsp)).

> **Note:** Make sure your FTP server is read-only. It is not recommended to use FTP to write files (use SFTP instead).

You have the option of either making the FTP anonymous (anybody in the world can download), or login required (using a special FTP user with a password).

[VSFTP Setup Guide](http://www.techrapid.co.uk/raspberry-pi/setup-ftp-server-raspberry-pi-vsftpd/)

### Streaming Video from FTP Server

First, open the FTP server in a browser using `ftp://` . Next, copy the URL of the video to play. Finally, follow these instructions to stream them in your favorite media player.

* VLC or Media Player Classic 
  * First, open the FTP server in a browser. You can do this using `ftp://` .
  * Next, copy the URL of the video to play. 
  * Finally, click **Open Network Stream** (or Open File?), and paste the video URL.
* [Android + MX Player](http://www.techlife.net/2014/05/how-to-stream-movies-from-your-pc-to-your-phone-or-tablet.html)

### Anonymous FTP Server

In an Anonymous FTP Server, anyone in the world can access and download from the FTP server (but cannot upload).

http://www.g-loaded.eu/2008/12/02/set-up-an-anonymous-ftp-server-with-vsftpd-in-less-than-a-minute/

### Create FTP User

Alternatively, if you don't want public access, you can create a read-only FTP account (with no SSH privileges). Create such a user with this command:

    sudo useradd -m -G ftp -s /sbin/nologin -d /home/ftpuser ftpuser

VSFTP's most famous security feature is the user chroot, which ensures that FTP users can only access their own home directory. This is absolutely critical if your server is exposed to the outside internet, functioning as a second line of defense in case your user password is compromised.

Add these lines to the end of `/etc/vsftpd.conf` .

    chroot_local_user=YES
    allow_writeable_chroot=YES

### Dynamic DNS Address

If you are using a Dynamic DNS address instead of an IP, make sure to specify it in `/etc/vsftpd.conf` :
 
    # Dynamic DNS Address
    pasv_addr_resolve=YES
    pasv_address=yourserver.com

### Enable FTP Passive Mode

FTP Passive Mode uses multiple ports (for [various reasons](http://slacksite.com/other/ftp.html)) instead of just TCP Port 21, and it is strongly recommended to enable it.

However, you will need to port forward a large port range to make this possible.

First, edit `/etc/vsftpd.conf`, and add these settings to set a specific port range for FTP Passive Mode.

    port_enable=YES
    pasv_min_port=65400
    pasv_max_port=65534

Next, if you are using a router (if it can transmit WiFi, it is a router), make sure to port forward TCP Port 21 and the port range selected (in this case, TCP `65400-65534`). After you restart VSFTP, FTP Passive Mode will work.

## Dynamic DNS with DuckDNS

Since IP Addresses are difficult to remember, and often change weekly, it is strongly recommended to use a Dynamic DNS to access your server instead of a bare IP Address.

We chose DuckDNS because it was well documented, easy to use, and free. But any other Dynamic DNS service could work. You can even host a basic website this way (though too much traffic might be in violation of your home broadband policy).

[Follow the installation guide here.](https://www.duckdns.org/install.jsp)

## OpenVPN Server

SSH Tunneling can be a hassle to work with, especially on Windows and Android. A VPN has better cross-platform support, so try OpenVPN.

* [OpenVPN Install Script](https://github.com/Nyr/openvpn-install)

Run the OpenVPN install script on your home server's command line as root.

     ./openvpn-install.sh

Press Enter to everything until it asks you for a client name. Choose a name for your first OpenVPN username.

This command will run for quite a long time. Don't worry if you come back from making a sandwich or something and seeing (-) and (+) filled on your screen, it's generating the RSA primes.

When it is done generating  RSA public key primes, it may ask you for an IP address if your server is NATed. This typically means you have a modern/router. Just enter your router/modems IP address. You can figure out this address by searching "what is my IP address" on Google.

Now you need to copy the .ovpn file to the device you plan to use the OpenVPN client on. Make sure your device has the OpenVPN client installed. Then import the .ovpn file and then you're ready to rumble!

You can run the script again if you ever want to generate another account.

## Disabling auto suspend with laptop lid down

Most laptops suspend when the lid is down and in order to solve this problem for a laptop server, it's better to fix this problem on the init.d level.
 
Edit `/etc/systemd/logind.conf` 

    sudo nano /etc/systemd/logind.conf

Set `HandleLidSwitch=ignore`

Restart systemd-logind

    sudo systemctl restart systemd-logind

* [How to disable auto suspend when I close laptop lid? - Unix & Linux Stack Exchange](http://unix.stackexchange.com/questions/52643/how-to-disable-auto-suspend-when-i-close-laptop-lid)