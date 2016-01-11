Most laptops suspend when the lid is down and in order to solve this problem for a laptop server, it's better to fix this problem on the `systemd` level.
 
Edit `/etc/systemd/logind.conf` 

    sudo nano /etc/systemd/logind.conf

Set `HandleLidSwitch=ignore`

Restart `systemd-logind` :

    sudo systemctl restart systemd-logind

* [How to disable auto suspend when I close laptop lid? - Unix & Linux Stack Exchange](http://unix.stackexchange.com/questions/52643/how-to-disable-auto-suspend-when-i-close-laptop-lid)