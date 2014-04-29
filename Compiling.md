### Setting permissions
Sometimes during loading a firmware into a mote's memory, we receive a permission error.
In those cases, please follow [these rules](Ubuntu-Udev-Rules).

### IntelMote2

`$ fennec intelmote2`

Default Serial Rate is 115200

### TelosB

`$ fennec telosb install,<node_id>`

or 

`$ fennec telosb cc2420x install,<node_id>`

to use cc2420x implementation

Default Serial Rate is 115200

### UCProtonB

`$ fennec ucprotonb install,<node_id> avr109,/dev/ttyACM0`

Default Serial Rate is 57600

FAQ:

1. **I'm getting this error: "Connecting to programmer: .avrdude: butterfly_recv(): programmer is not responding"** : Try to uninstall modem-manager from your OS. Ex. in Ubuntu do `sudo apt-get remove modemmanager`

### Z1

`$ fennec z1`

Default Serial Rate is 115200

### Opal

`$ fennec opal`

FAQ:

1. **Cannot find /dev/ttyACM0** : Make sure that USB cables are connected to debug board and the opal board
2. **Still cannot find /dev/ttyACM0** : Run opal-erase-and-reset
3. **I get this error: unable to open ftdi device: inappropriate permissions on device** : Make sure that [the udev rules are setup](Ubuntu-Udev-Rules).

### TOSSIM simulator

`$ fennec micaz sim`


### CapeFox simulator

`$ fennec micaz cape`

Default Serial Rate is 115200