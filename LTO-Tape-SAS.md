## Connecting the LTO Drive

http://www.smallersystems.com/blog/2014/03/bridging-expresscard-pcie-lto/

### PCI to SAS Card

Server techs actually use these cards to test out server tapes and drives on ordinary desktops before putting them in production. We can use this with an eGPU to make these drives work. Unfortunately, these seem to be [incredibly expensive when brand new.](http://www.pc-pitstop.com/sas_controllers/) But maybe I can find one on a scrap server?

Lucky me, because SAS is a common component on Dell PowerEdge servers.

http://pages.ebay.com/link/?nav=item.view&id=261957356796&alt=web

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

## Usage in Linux

### lsscsi

Use lsscsi to detect all connected SCSI/SAS devices. Just grab from debian and go.

```
sudo apt-get install lsscsi
sudo lsscsi
```

### sas2flash

You can install a new LSI firmware using this tool.

* SAS1068E Firmware - https://lime-technology.com/forum/index.php?topic=12767.0

### LSITools

LSITool is the official configuration tool from LSI. You can use it to configure the HBA and install new firmwares.

Configuration of the HBA may be necessary on linux using proprietary or open source tools

* http://hwraid.le-vert.net/wiki/LSIFusionMPT
* http://www.dzhang.com/blog/2013/03/22/where-to-get-download-lsiutil
* https://www.thomas-krenn.com/de/wikiDE/images/4/44/Lsi_userguide_2006_20130528.pdf