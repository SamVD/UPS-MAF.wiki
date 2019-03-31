Walk-through of the Victron Energy Venus Package onto a 2014 Raspberry Pi Model B+. (AKA a Pi 1.)
See https://github.com/victronenergy/venus/wiki/raspberrypi-install-venus-packages

## Get Started
Use Etcher to write 2018-11-13-rapsian-stretch-lite.img to a 4G+ microSD card.

add
```
enable_uart=1
```
to the bottom of config.txt in the boot partition.

Eject the card, boot it in the Pi, with an FTDI 3.3V USB to TTL Serial cable.

Use a serial terminal program at 115,200 bits per second, 8n1, no flow control to communicate with the Pi.  If you don't see text scroll by as it boots, hit enter and see if a login prompt comes up.  Try putty on Windows, or use screen on OS X.  If you are on Linux you presumably don't need advice.

Set a secure password with the `passwd` command.  (The default login is user pi, password raspberry.)

Use `ifconfig` to see if the eth0 network adapter has an IP address, and make a note of it.

See if you can ping a host on the internet, such as 4.2.2.1 or ccgxlogging.victronenergy.com.

If you don't have internet access, google and solve it.


## Start the Install
```
sudo -i
apt-get update
apt-get install apt-transport-https
echo "deb https://updates.victronenergy.com/feeds/venus/release/packages/raspbian-jessie jessie main" > /etc/apt/sources.list.d/victronenergy.list
apt-get update
apt-get install apt-transport-https screen mosh connman python-lxml libxslt1.1 libevent-dev libdbus-1-dev
```

