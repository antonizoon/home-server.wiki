It is recommended to stress test all hardware capabilities of the server before using it in production. This can take a day for the long SMART test, so do it as soon as you get the server.

For the most part, the RAM, the motherboard, and the CPU should be fine to use, just run a self test on everything. Even though they're desktop models.

The one thing you should be really worried about is the hard drives. Make sure to RAID them, make good backups, and alert support about any bad sectors or bad SMART reports.

https://vpsboard.com/topic/158-simple-testing-server-performance/

> I got one of the 31 EUR servers a fews days ago. Both disks had a lot of errors. Ticket to Hetzner with smartctl output, they replaced them 1 hour later, downtime 30 minutes. All this on a Friday evening (those living in Germany know what I mean ;-)

You can run SMART tests to check the usage lifetime, and how healthy the hard drives are.

> **Warning**: SMART tests are not an exact gauge of drive heath. A rule of thumb is that if SMART finds errors, the hard drive may be dying: but even if it doesn't, the drive may still have unreported problems.

Run a short SMART test to figure out how long the drive has been active in the past.

```
smartctl -t short /dev/sda
```

Run a longer SMART test to gauge the health of the drive.

```
smartctl -t log /dev/sda
```