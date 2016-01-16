Most laptops suspend when the lid is down and in order to solve this problem for a laptop server, it's better to fix this problem on the `systemd` level.
 
Edit `/etc/systemd/logind.conf` 

    sudo nano /etc/systemd/logind.conf

Set `HandleLidSwitch=ignore`

Restart `systemd-logind` :

    sudo systemctl restart systemd-logind

* [How to disable auto suspend when I close laptop lid? - Unix & Linux Stack Exchange](http://unix.stackexchange.com/questions/52643/how-to-disable-auto-suspend-when-i-close-laptop-lid)

## xfce4-power-manager (Crunchbang)

Sometimes, due to the intervention of graphical utilities, you will need to do a second step: open Power Manager and modify the settings.