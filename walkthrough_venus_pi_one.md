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
apt-get install apt-transport-https screen mosh connman python-lxml libxslt1.1 libevent-dev libdbus-1-dev gir1.2-glib-2.0 libdbus-glib-1-2 libgirepository-1.0-1 python-dbus python-gi
dpkg -i dbus-cli_0.1_all.deb
mkdir -p /data/{conf,db}
apt-get install -y --allow-unauthenticated vrmlogger
```

Use `raspi-config` to set the timezone in Localization Options (so the date and time of files is correct) and enable SSH in Interfacing Options.

edit the file `/usr/local/share/ca-certificates/ccgx-ca.crt`
and put the text:
```
-----BEGIN CERTIFICATE-----
MIIECTCCAvGgAwIBAgIJAM+t3iC8ybEHMA0GCSqGSIb3DQEBCwUAMIGZMQswCQYD
VQQGEwJOTDESMBAGA1UECAwJR3JvbmluZ2VuMRIwEAYDVQQHDAlHcm9uaW5nZW4x
HDAaBgNVBAoME1ZpY3Ryb24gRW5lcmd5IEIuVi4xIzAhBgNVBAsMGkNDR1ggQ2Vy
dGlmaWNhdGUgQXV0aG9yaXR5MR8wHQYJKoZIhvcNAQkBFhBzeXNhZG1pbkB5dGVj
Lm5sMCAXDTE0MDkxNzExNTQxOVoYDzIxMTQwODI0MTE1NDE5WjCBmTELMAkGA1UE
BhMCTkwxEjAQBgNVBAgMCUdyb25pbmdlbjESMBAGA1UEBwwJR3JvbmluZ2VuMRww
GgYDVQQKDBNWaWN0cm9uIEVuZXJneSBCLlYuMSMwIQYDVQQLDBpDQ0dYIENlcnRp
ZmljYXRlIEF1dGhvcml0eTEfMB0GCSqGSIb3DQEJARYQc3lzYWRtaW5AeXRlYy5u
bDCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAKVdbAUAElbX+Sh0FATX
yhlJ6zqYMHbqCXawgsOe09zHynDCT4GTXuSuoH2kR/1jE8zvWNLHORXa/eahzWJP
V4WpXuYsFEyU3r8hxA6y+SR06IT7WHdfN6LXN+qt5KLQbmQLxeb1zElMKW4io/WE
N+SWpo5dklXAS6vnq+VRTNwRYnPOUIXKduhvTQp6hEHnLBjYC/Ot8SkC8KtL88cW
pH6d7UmeW3333/vNMEMOTLWlOWrR30P6R+gTjbvzasaB6tlcYqW+jO1YDlBwhSEV
4As4ziQysuy4qvm41KY/o4Q6P6npsh8MaZuRmi/UTxU2DHAbs/on7qaRi6IkVgvg
o6kCAwEAAaNQME4wHQYDVR0OBBYEFPjmM5NYXMw7Wc/TgbLtwPnMAfewMB8GA1Ud
IwQYMBaAFPjmM5NYXMw7Wc/TgbLtwPnMAfewMAwGA1UdEwQFMAMBAf8wDQYJKoZI
hvcNAQELBQADggEBAEFTeGcmxzzXJIfgUrfKLki+hi2mR9g7qomvw6IB1JQHefIw
iKXe14gdp0ytjYL6QoTeEbS2A8VI2FvSbusAzn0JqXdZI+Gwt/CuH0XH40QHpaQ5
UAB5d7EGvbB2op7AA/IyR5TwF/cDb1fRbTaTmwDOIo3kuFGEyNCc+PFrN2MvtPHn
hHH7fo7joY7mUKdP573bJXFsLwZxlqiycJreroLPFqYwgChaMTStQ71rP5i1eGtg
ealQ7kPVtlHmX89tCkfkK77ojm48qgl4gwsI01SikstaPP9fr4ck+U/qIKhSg+Bg
nc9OImY9ubQxe+/GQP4KFme2PPqthEWys7ut2HM=
-----END CERTIFICATE-----
```

back to commands:
```
update-ca-certificates

cd /opt/victronenergy/vedirect-interface
mv vedirect-dbus old_vedirect-dbus
mv /tmp/vedirect-dbus .
chmod +x vedirect-dbus

mkdir /data/services
cp -r /opt/victronenergy/vedirect-interface/service /data/services/vedirect00
rm /data/services/vedirect00/down
rm /data/services/vedirect00/log/down
```

edit `/data/services/vedirect00/run` and change to:
```
#!/bin/sh
exec 2>&1
exec /opt/victronenergy/vedirect-interface/vedirect-dbus -v --log-before 25 --log-after 25 -t30 --banner -s /dev/ttyUSB0
```

edit `/data/services/vedirect00/log/run` and change to:
```
#!/bin/sh
exec 2>&1
exec multilog t s99999 n8 /var/log/vedirect00
```

link the service:
```
ln -s /data/services/vedirect00 /etc/service/vedirect00
```

At this point your system might be sending data from a BMV Battery Monitor into the Victron VRM Portal.

Get your MAC address with
```
ip link ls dev eth0 | grep ether
```
Take the string similar to `b8:27:eb:11:22:33`, remove the colons, navigate to https://vrm.victronenergy.com/site/add (create a VRM user if you don't have one yet) and see if you can add your site, and start monitoring it!


# issue

My present issue with the Pi Zero or Pi (1) B+ is on reboot I get the error
```
MainThread-vrmlogger: get_announce() => exception while opening /tmp/last_boot_type: [Errno 2] No such file or directory: '/tmp/last_boot_type'.
```

in the file `/var/log/vrmlogger/current`

I can get it to work temporally with
```
svc -d /etc/service/vrmlogger
touch /tmp/last_boot_type
svc -u /etc/service/vrmlogger
```

But I haven't been able to work around the issue such that every time the Pi boots it works.

The relevant code seems to be in `svc -d /etc/service/vrmlogger/vrmlogger.py`:

```
        try:
                with open('/tmp/last_boot_type', 'r+') as fileObject:
                        line = fileObject.readline()
                        boot_type = line.rstrip('\n')
                        if boot_type != '-3':
                                fileObject.seek(0,0)
                                fileObject.truncate()
                                fileObject.write('-3\n')  # Write to the file that we have already read it.
        except Exception, ex:
                logger.error('get_announce() => exception while opening /tmp/last_boot_type: %s.' % ex)
                boot_type = '-2'


```