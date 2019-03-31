### Purpose:
The purpose of this document is to walk the reader through the process of installing and configuring the Victron Venus Package on a Raspberry Pi Zero, configuring tools for troubleshooting the dbus, and reading data from VE.Direct devices.  There also exist official walk-throughs from Victron for the Package and OS.  If you are doing this on a Pi 2 or 3 and you are unsure which to use, you might be better off with their instructions for the Venus OS on a Raspberry Pi.  This team chose to use the Venus Package, and to us a Pi Zero, which was unsupported when we started.

Venus Package https://github.com/victronenergy/venus/wiki/raspberrypi-install-venus-packages
Venus OS https://github.com/victronenergy/venus/wiki/raspberrypi-install-venus-image


### Credit:
Thanks to [[Victron Energy|https://www.victronenergy.com/]] for their great products, and openness to working with the community.  Thanks to Izak Burger for first porting Venus to the Raspberry Pi: https://www.victronenergy.com/blog/2017/09/06/raspberry-pi-running-victrons-venus-firmware/ 


### Hardware
Our work is with the Raspberry Pi Zero.  You can substitute a Zero W[H] or Rasbperry Pi (1) B+ or similar.  The Raspberry Pi (1) and Zero have an ARMv6 processor, which sometimes causes issues when using software targeted at the ARMv7 of the Pi 2/3.

The initial connection to the Pi Zero can be an HDMI monitor and USB keyboard, a USB to TTL Serial cable, or the USB network or serial gadget.  The reliable, name brand cable is the FTDI TTL-232R-3V3 https://www.digikey.com/product-detail/en/ftdi/TTL-232R-3V3/768-1015-ND about $20.  (Yes, a $20 cable to talk to a $5 board.  Welcome to the Embedded world.)


### Operating System
Use Etcher on Linux, MacOS or Windows to write Raspian Lite to the MicroSD card.  At time of writing use the 2018-11 image.  (Or on Linux feel free to use dd.)

Once the card is written with the Raspian image, but before you move it to the Pi, mount it on your computer and edit the file config.txt in the boot partition.

Add lines at the bottom:
```
dtoverlay=enc28j60
enable_uart=1
```
Save the file, eject the card, and boot it on a Pi Zero, preferably with an FTDI cable connecting it to your computer.

## Configure the system
### ...


### install Venus

## troubleshooting
### Services

```
svstat /etc/service/v*
```
might show that vrmlogger and vedirect00 are running, and for how long.

stop and start the vrmlogger service:
```
svc -d /etc/service/vrmlogger
svc -u /etc/service/vrmlogger
```

### database
```
cd /data/db
ls -l
```

is the database updated every minute/log interval?  if so you are getting data, but it isn't going to VRM yet.

```
strings vrmlogger-backlog.sqlite3
```
shows interesting data that is stored in the local database

### last_boot_type

There might be an issue with vrmlogger.py and /tmp/last_boot_type.  (It could also be an issue with a changing IP address or MAC address due to ENC28J60.)

It presents as everything running, an error in /var/log/vrmlogger/current that it can't read /tmp/last_boot_type, and data stacking up in /data/db/vrmlogger-backlog.sqlite3 and the site not contacting VRM.

To work around it manually:
```
svc -d /etc/service/vrmlogger
> /tmp/last_boot_type # create or empty file
svc -u /etc/service/vrmlogger
```

### log files
```
cd /var/log/vrmlogger
ls -l
cat current
```

```
cd /var/log/vedirect00
ls -l
cat current
```

