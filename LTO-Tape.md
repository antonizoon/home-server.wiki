Tapes are dirt cheap, but the tape drives are expensive and require SAS... Thankfully, there are always server blades at Lion Surplus, so check those for LTO drives. 

Maybe the reason I didn't see any at Lion Surplus was because I wasn't examining the blades all that much. And in fact, I could be missing the blades that are actually giant tape libraries: as would be standard. If I see one of those blades, I should attempt to use my largest luggage to carry it over.

Maybe I could partner up with the Penn State Library? Also, maybe I could make a wikibook detailing how it all works?

Target LTO-4, which has 800GB/1.4TB Compression, and is $20 per tape.

Also LTO-3 would work nicely.

Notice that used drives may be problematic, since these are devices that see a lot of use and mechanical wear. Make sure to use an LTO cleaning tape (i found one for free).

## Why use Tapes for Archival/Backup?

You could take a hammer to a tape drive and rewind it on to a new tape. You'd lose what ever part got damaged but anything else would be salvageable.

They survive drops and falls much better than 4TB hard drives. They're easy to send off site. LTO tapes are backwards compatible for 3 generations.

There's a reason some very important stuff is backed up to Tape. I'll use 4 TB drives to back up archived movies. I'll use tapes to back up family photos.

https://youtu.be/RIDa2EobXqo

### Is LTO Tape right for me?

Notice that with each increasing LTO level, the minimum drive read speed increases as well. LTO-3 requires 40MB/s, while LTO-4 requires 100MB/s, and that's just uncompressed.

Modern 2TB SATAII Hard drives with PCI-E backplanes should easily satisfy this requirement, so make sure you have a good desktop that can keep things running efficiently.

You will also want lots of RAM during the push.

### Data Migration

One aspect to watch out for is obseletion.

It's not hard to fight obseletion. Here's how you do it:

1. **Don't use proprietary software/standards.** Stick to `tar`, which have been around forever and won't stop being supported on Linux, or on LTO-5 and up, `LVDS`. This way, you know what format your tapes used and you can recover a piece even if they are sliced up (not ideal, but try that with a hard drive).
2. **Migrate your old tapes if you're upgrading to a new Standard** -  You shouldn't be too worried about the coming of the next LTO standard. They have read backwards compatibility up to two generations back. In addition, an LTO tape one generation up can store 2 times the data, and 4 times for two generations up. Your old backups will just get smaller upon transfer.

## Alternatives

https://www.digitalrebellion.com/blog/posts/backup_options_for_filmmakers

* Hard drives are out of the question, since there's been big issues 

## LTO Types

Note that all standards LTO-4 and lower must use tarballs for spitting data. No need to compress, it does hardware compression on it's own. LTO-5 and up supports "partitioning" and can utilize LTFS, an open backup format which is incredibly easy to work with.

### Blu-ray

The first step is to compare against the price of typical Blu-ray. It's not an exact comparison, but it's a good marker. While you do have to switch out disks and use DVDisaster using Blu-ray, that compares easily against the non-intuitiveness of tapes. Thus, to be practical, the tape price must beat the cost per gigabyte

* $23 - Plexdisc 50 pack, 1,250GB, 1.84 cents per gigabyte, 54GB for $1, 46 cents per 25GB disc.

### LTO-3

The absolute minimum you should go for. It's 3.75 cents per gigabyte at $15, or [$1 for 22-45GB](http://www.amazon.com/HP-C7973A-Compressed-Transfer-Cartridge/dp/B0006N3ETK). That's actually not that cost effective against Blu-rays (LTO-4 would be much better value), but if the data is compressible you can fit more, at least the drives are significantly cheaper, and what you get is volume and longevity over burned Blu-Rays.

I could in fact salvage one for Justin, get all the parts except for the drive (which he buys himself). Most importantly, a second PCIe to SCSI card from a Dell PowerEdge.

* Examples
  * https://www.youtube.com/watch?v=zmYq71gKDd8
  * https://www.reddit.com/r/freenas/comments/30cbpd/any_one_else_backup_their_server_to_lto_tape/

* [Configuration Guide for Linux](http://h10032.www1.hp.com/ctg/Manual/c04571431.pdf)
* Parts - Rings up to about $50-70, depending on which items you already have.
  * [Drive Comparison](http://www.ebay.com/gds/Top-5-LTO-3-Tape-Drives-/10000000177715643/g.html)
  * $33 [HP StorageWorks 960](http://www.ebay.com/itm/410645-001-HP-StorageWorks-960-LC-UF6QC-HP-LTO-3-Ultrium-Tape-Drive/151663976187) - This drive is dirt cheap and uses SCSI (68-pin Internal).
  * $30 - [LSI Logic PCI-E to SCSI Adapter](http://www.ebay.com/itm/HP-439946-001-LSI-Logic-LSI20320IE-PCIe-x4-U320-SCSI-HBA-Card-L3-01130-05D-/321861120942?hash=item4af06af3ae) - This is used to connect to the drive in question. If you want to be extra cheap, find a 2000s era computer and buy a PCI-X SCSI card for just $10.
    * I'm going to need to find more of these at the scrapyard, they're so valuable. Find at least two more.
* $10 [Internal SCSI Cable with built-in Terminator](http://www.ebay.com/itm/NEW-Dell-Precision-Workstation-360-370-68-Pin-SCSI-Cable-Assembly-J0957-0J0957-/381211649336) - If you're using an internal drive, this is what you need.
* $10 [68pin to VHDCI SCSI cable](http://www.ebay.com/itm/Genuine-Dell-SCSI-68-PIN-TO-VHDCI-4m-Large-Cable-JJ003-0JJ003-/331567913512?hash=item4d32fcda28) - If you're lucky enough to have a drive equipped to work externally (with it's own terminator), this cable allows you to wire up the drive with the SCSI board to the small VHDCI port.
  * $0 - Molex Power Supply - Use a good ol' PC Power supply to fire it up.

### Other LTO Types

* **LTO-4** - The best value when it comes to media, at 1.85 cents per gigabyte, and [$1 for 40-80GB.](https://www.tape4backup.com/lto-4-tapes.php) This handily beats Blu-ray. The drives are more expensive than LTO-3 at $200, but if you bid you might get lucky with $50-100. At least you're not scraping the bottom of the barrel.
  * Think about it: you have double the storage at the same price as LTO-3, so it you would save $15 per tape. Weigh that against the cost of an LTO-4 drive.
* **LTO-5** - [$1 for 75-150GB](https://www.tape4backup.com/lto-5-tapes.php) - At this point, the price of drives starts to climb up significantly, to $500. Whether that will pay for itself in a year is your challenge. Hopefully we can find it on a Dell PowerEdge blade, but don't push your luck.
* **LTO-6** [Photographers and Moviemakers](https://library.creativecow.net/kobler_helmut/LTO6-Review/1) have been using external LTO drives for years. 

## Connecting the LTO Drive

Wiring up the drive will be a challenge. There aren't any reliable SCSI to expresscard adapters, and the SAS adapters are expensive. The best bet is to extract an HBA card from a Dell server blade, which I see all the time at Lion Surplus. But what exactly is that?

http://www.smallersystems.com/blog/2014/03/bridging-expresscard-pcie-lto/

### PCI to SAS Card

Server techs actually use these cards to test out server tapes and drives on ordinary desktops before putting them in production. We can use this with an eGPU to make these drives work. Unfortunately, these seem to be [incredibly expensive when brand new.](http://www.pc-pitstop.com/sas_controllers/) But maybe I can find one on a scrap server?

Lucky me, because SAS is a common component on Dell PowerEdge servers.

http://pages.ebay.com/link/?nav=item.view&id=261957356796&alt=web

### PCI to SCSI

> **Warning:** Some SCSI cards [don't work well with LTO drives](http://serverfault.com/questions/311319/slow-lto4-tape-drive), giving you a measly 10MB/s push rate, which causes shoe shining. Some have said that RAID cards don't mix with LTO drives (use non-RAID HBAs instead), which can be an issue as most SCSI HBAs are only available in PCI-X. Others have said that Adaptec cards cause trouble, so find LSI instead.

Next component to look for is a PCIe to SCSI card. This is necessary for legacy LTO-3 or LTO-4 drives, though SAS is preferable. I've found it, a PCI-E card, equipped on a Dell PowerEdge.

http://pages.ebay.com/link/?nav=item.view&id=201396887024&alt=web

It looks like this person has put together a setup involving [that same SCSI to PCIe card, a cable, an SCSI Terminator, and an external HP Ultrium 960.](http://www.ebay.com/itm/HP-Ultrium-960-LTO3-External-Tape-Drive-Q1539B-w-LSI20320IE-Cables-New-Tape-/271981729786)

Another option is Cardbus to SCSI. This can be put into a ThinkPad. $20. Though I doubt it can push 80GB/s.

http://pages.ebay.com/link/?nav=item.view&id=301725617647&alt=web

Now that I have the SCSI adapter card, I can use an LTO3 SCSI drive.

http://www.ebay.com/itm/ORIGINAL-IBM-95P2012-LTO3-LTO-3-ULTRIUM-TAPE-DRIVE-23R4762-TESTED-/281792837561?hash=item419c2977b9

http://www.ebay.com/itm/HP-StorageWorks-Ultrium-960-LTO-3-SCSI-Tape-Drive-Q1538A-Q1538-69201-378463-001/381365302764

### Quantum Fiber Channel Card

Actually, one of the items I bought from the Scrapyard might be a compatible HBA card. This would work for this LTO-4 drive. Unfortunately, it is PCI-X, which would require me to buy another eGPU sub card that I don't even know if it would work.

http://www.ebay.com/itm/HP-Ultrium-1840-FC-LTO-4-Tape-Drive-Module-447791-001-LC-UFBQC-HP-Rev-L-/181777366452?hash=item2a52c67db4

Or would it? Looks like my fiber channel card has only one lane, and two may be required... Or is that actually a SCSI-style passthrough? Look for a two lane fiber channel card at Lion Surplus.

This one has a protector stuffed into the right-side slot. Does that mean only one lane is needed?

http://www.ebay.com/itm/HP-StorageTek-Ultrium-LTO-3-Tape-Drive-BRSLA-0402-DC-3148285-3-PD078-20600-/291166354000?hash=item43caddfa50

## Running the LTO Drive

Impprt the comments from here: https://trello.com/c/O4YZf4vc/29-lto-tape-drives

### PCI-E to Expresscard Slot (from eGPU)

I could use the eGPU's PCI-E slot to plug in the SCSI Card, so I can work with it from my laptops.

### 3Gb/s LSI PCI-e SAS HBA (non-RAID)

The most cost effective way to get SAS ports on a desktop computer is to buy a non-RAID HBA. RAID is not necessary for the LTO drive (unless you are already running a RAID). In fact, sometimes it can even be detrimental. 3Gb/s Non-RAID SAS cards can be usually found for around $10-20 used on eBay, as they are often found on old server blades from 2010-2012. 

Notice that these SAS cards are cheap because they have a 2TB hard disk size limit, though that won't affect the LTO drive. Make the drive you attach is under that limit. A good choice would probably be the Hitachi 7K2000 2TB refurb drive, which goes for around $50.

LTO-4 and lower should work comfortably on 3Gb/s SAS. LTO-5 and above may require 6Gb/s SAS for better performance.

* [Lenovo Shop - Tandberg Data LTO-4 External Drive](http://shop.lenovo.com/ro/ro/itemdetails/0B33099/460/ABB0F4BA0CE14B2E9B8EFBA7F567C9F7) - Recommends a LSI SAS3081E.

### Silicon Mechanics Server 

The best way is to get a mini SATA server to run the tape library. This little blade server is the ideal system 

Upgrades will be duly necessary:

* **2TB Hard Drive** - The Hard Drive functions as the data cache, while the data is being written over.
* **4Gigabit Fiber Channel HBA** - I already have one of these, and 
  * LTO-5 Effect - It looks like LTO-5 will only saturate to 150mbps, so [4GB is more than enough.](http://www.veritas.com/community/forums/impact-lto-5-or-6-connected-4-gb-fc-port)

Usage
=====

## Prequisities

`tar` and `mt` come by default with all Linux systems. However, you will want the `mt-st` and `mtx` packages to provide more detailed tapeinfo, and control robotic autochangers (if equipped).

We will also want `pv` to view progress, and `mbuffer` to buffer the data before pushing.

```
sudo apt-get install mtx mt-st pv mbuffer
```

## mtx Tapeinfo

We want to figure out specific information about the tape drive we're using, so let's run the following command to get a status report:

```
# tapeinfo -f /dev/nst0

Product Type: Tape Drive
Vendor ID: 'HP      '
Product ID: 'Ultrium 3-SCSI  '
Revision: 'G63W'
Attached Changer API: No
SerialNumber: 'HU1061001U'
MinBlock: 1
MaxBlock: 16777215
SCSI ID: 3
SCSI LUN: 0
Ready: yes
BufferedMode: yes
Medium Type: Not Loaded
Density Code: 0x44
BlockSize: 0
DataCompEnabled: yes
DataCompCapable: yes
DataDeCompEnabled: yes
CompType: 0x1
DeCompType: 0x1
BOP: yes
Block Position: 0
Partition 0 Remaining Kbytes: 400308
Partition 0 Size in Kbytes: 400308
ActivePartition: 0
EarlyWarningSize: 0
NumPartitions: 0
MaxPartitions: 0
```

## `tar` and `mt`

LTO-4 drives and lower only support classic UNIX tarballs. Yeah, you got that right: `tar` stands for Tape ARchive, and is a sequential archive format as a result.

You will also need the `mt` command to operate the drive (our version provided by the package `mt-st`), such as checking status or rewinding.

### /dev/st0 and /dev/nst0

> The major difference is after perform a task, /dev/st0 will rewind to begining of tape, but the /dev/nst0 won't. normally we use nst0 for daily backup(unchange tape), st0 for weekly/monthly backup (using single tape for each backup).

* Use `/dev/st0` if you only want to push a single directory to fill the entire tape (it rewinds upon completion).
* Use `/dev/nst0` if you want to add multiple directories to the tape incrementally.

> **Note:** The moment you use `/dev/st0`, when a command completes the system will automatically rewind it.

### Operation

> **Note:** Run all commands as root.

Before loading a new tape (at least for an HP LTO3 Drive), you need to run the following to set up `mt-st`:

```
# mt -f /dev/nst0 stsetoptions scsi2logical
```

Rewind the tape:

```
# mt -f /dev/nst0 rewind
```

Figure out what block you are at:

```
# mt -f /dev/nst0 tell
```

Now send a folder to the tape drive using tar:

> **Tip:** We don't need to set software compression with tar, because the LTO drive will do hardware compression on its own.

```
# tar -cvf /dev/nst0 /path/to/dir
```

### Buffered Writes

Notice that writing tons of small files may cause "shoe shining", where not enough data is being pushed to fill the LTO drive's buffer, and the head has to stop or rewind the tape to wait. This can cause serious wear to both tape and drive.

Instead, a better method is to buffer the tar to at least 4GB (8GB for LTO 4) before pushing (of course, this means you need that much free space). 

We also want to make checksums of the tar to ensure that everything went well.

Here's a good one-liner (check the source link for more info about what it does). First, go to the directory where you want to store the write logs. 

Enter a name in `bkname="Backup1"`, enter folders/files in `tobk="/home /var/www"`.

Finally, run the following command.

```
bkname="test"; tobk="*" ; totalsize=$(du -csb $tobk | tail -1 | cut -f1) ; tar cvf - $tobk | tee >(sha512sum > $bkname.sha512) >(tar -tv > $bkname.lst) | mbuffer -m 2.5G -P 100% | pv -s $totalsize -w 100 | dd of=/dev/nst0 bs=256k
```

> **Warning:** Mbuffer will take up 4GBs of RAM in the above example. If you only have exactly 4GBs of RAM, or not even enough, performance will actually suffer, not improve. Reduce the buffer size to fit your RAM amount: or buy more RAM.

* [Command Line Fu - Backup to LTO Tape with Progress, Checksums, and buffering](http://www.commandlinefu.com/commands/view/13582/backup-to-lto-tape-with-progress-checksums-and-buffering)
* http://dampfnudel.blogspot.com/2007/10/tape-backups.html

### Checking the contents of a tape

You can then check what was written to the tape by rewinding, and then sequentially reading it off using tar.

```
# mt -f /dev/nst0 rewind
# tar -xvf /dev/nst0 /path/to/dir
```

### Tape Record Navigation

> **Tip:** Always write down a sequential, numbered list of each record you've pushed to the tape (the plastic case usually has a notepad). That way you'll be able to figure out which record to access by index number.

Once you have multiple records on the tape, you can navigate between them using the following commands:

Forward 1 record:

```
# mt -f /dev/nst0 fsf 1
```

Go to previous record:

```
# mt -f /dev/nst0 bsfm 1
```

Go to the last written byte of the tape:

```
# mt -f /dev/nst0 eod
```

> **Caution:** If you're appending a record to a previously written tape, make sure to wind to the last written byte of the tape (`eod`), or you will overwrite existing data.

### Extracting the contents of a tape

Now, using the previously mentioned `mt` navigation commands, wind to a record of your choice, and extract it to your hard drive.

```
# mt -f /dev/nst0 fsf 1
# tar -xf /dev/nst0 /path/to/dest/
```

### Hardware Compression

> **Note:** If you're having performance problems relating to data throughput not reaching 40MB/s (for LTO-3), hardware compression doesn't help, as it could cause the throughput required to increase to 80MB/s at most.

The LTO Drives support very fast hardware compression algorithms, burned into the chips of the tape drive. This way, you don't have to compress your data before putting it in the drive, the drive will do it for you. You also don't have to decompress.

For the most part, the LTO drive has compression on by default, but if it is off for some reason, run the following commands to enable them.

Enable compression until drive is turned off:

```
# mt -f /dev/nst0 compression 1
```

Enable compression for all writes by default:

```
# mt -f /dev/nst0 defcompression 1
```

Note that only some kinds of data will compress well enough for 2:1 compression ratio (as they advertise to transform 400GB to 800GB). This includes text, logs, documents, etc. 

Since images and video are already compressed, further compression is much less effective.

### Sources

* [Ubuntu Forums - mt-st HP LTO Input/Output Error](http://ubuntuforums.org/showthread.php?t=1437815)
* http://www.cyberciti.biz/faq/linux-tape-backup-with-mt-and-tar-command-howto/
* http://www.linuxquestions.org/questions/linux-hardware-18/difference-between-dev-st0-and-dev-nst0-493760/

## LTFS

LTO-5 tapes and after support tape partitioning, with the open source LTFS filesystem. This makes the tape look like an ordinary filesystem, rather than tape archives back to back, making it easier to deal with.

The flip side of this is that tape is still a sequential medium, so beware if you try to use it like a disk. Avoid random reads and just push and pull data sequentially.

### Sources

* https://www.cs.swarthmore.edu/~knerr/helps/lto5.html

## LTO Autoloaders using MTX

http://surf.ml.seikei.ac.jp/~nakano/dump-restore/dump-restore-mini-HOWTO.en.html#ss2.2