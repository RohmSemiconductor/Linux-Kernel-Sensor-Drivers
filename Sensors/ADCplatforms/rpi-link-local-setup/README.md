---
permalink: /Sensors/ADCplatforms/rpi-link-local-setup/
markdownhint: If you're reading the raw-text, you can find the included stuff from the _includes folder. Or, you can head to the pages in https://rohmsemiconductor.github.io/Linux-Kernel-Sensor-Drivers/Sensors/ADCplatforms/
---

# Unofficial guide to enabling link-local address on RPi4

As a word of warning, this is what we once did successfully. World is however constantly changing. Hence there is no guarantee that what worked October 2026, would still work. 

## Write Raspbian (Raspberry Pi OS) to SD card

We flashed the 32-bit Raspbian 13 Trixie to SD card using [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on a Windows PC. After the SD card was written, but before it was removed from the reader, the SD card was visible in Windows as a storage drive 'bootfs'.

## Modify RPi config files before booting the RPi using the SD card

In the root of this 'bootfs' storage were files 'user-data' and 'network-config'. These are files we modified to enable the use of link-local address so we could avoid configuring the host PC interfaces (which may be hard in corporate environment). In the user-data file, we added a 'write_files' section below tyhe 'timezone' section:

´´´
write_files:
- path: /etc/NetworkManager/system-connections/eth0-linklocal.nmconnection
permissions: '0600'
owner: root:root
content: |
   [connection]
   id=eth0-linklocal
   type=ethernet
   interface-name=eth0
   autoconnect-priority=-100

   [ipv4]
   method=link-local

   [ipv6]
   method=link-local
´´´

Additionally, in the 'runcmd' section, we added one more command:

´´´
runcmd:
- [ nmcli, connection, reload ] # <-- tämä lisätään ensimmäiseksi komennoksi
- [ systemctl, enable, --now, ssh ]
...
´´´

Finally, the network-config file had a commented-out lines which we enabled by removing the comment markings, resulting:

´´´
network:
version: 2
ethernets:
   eth0:
     dhcp4: true
     optional: true
´´´

After this the changes were saved and we used the SD card to boot-up the RPi4. Please note, the first boot will do quite a bit of work so we had to wait nearly 5 minutes until the RPi4 responded to our ssh attempt using the link-local address "hostname.local". So, if you just started your RPi4 with the freshly flashed SD card, you may want to go and have a coffee while waiting :)

We do hope this makes your engineering tasks a tad simpler!


