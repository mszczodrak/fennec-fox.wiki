Create 60-motes.rules file in /etc/udev/rules.d/

```
sudo vi /etc/udev/rules.d/60-motes.rules
```

and paste the content below. 

```
#ftdi ft232
SUBSYSTEMS=="usb", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", MODE="0666", GROUP="users"
#ftdi ft2332
SUBSYSTEMS=="usb", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6010", MODE="0666", GROUP="users"
#atmel avr dragon
SUBSYSTEMS=="usb", ATTRS{idVendor}=="03eb", ATTRS{idProduct}=="2107", MODE="0666", GROUP="users"
#microchip mcp2200 (hid and vcp)
SUBSYSTEMS=="usb", ATTRS{idVendor}=="04d8", ATTRS{idProduct}=="00df", MODE="0666", GROUP="users", ENV{ID_MM_DEVICE_IGNORE}="1"
#silabs cp2102
SUBSYSTEMS=="usb", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", MODE="0666", GROUP="users"
#ftdi ft230x
SUBSYSTEMS=="usb", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6015", MODE="0666", GROUP="users"
#at91sam SAMBA bootloader
SUBSYSTEMS=="usb", ATTRS{idVendor}=="03eb", ATTRS{idProduct}=="6124", MODE="0666", GROUP="users"
```

and restart udev rules as follows:

```
sudo restart udev
```

Also, add your account to the groups: dialout and plugdev in /etc/group .


These rules are based on the rules shared by András Bíró.