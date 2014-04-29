Fennec Fox provides a way of reporting, collecting, and processing debugging reports. This mechanism is called [SerialDbgs](https://github.com/mszczodrak/fennec-fox/tree/master/src/support/dbgs). SerialDbgs allows a developer to collect critical information from the firmware running on the motes. Concretely, it provides interface to send to the UART/Serial port short messages formatted as follows:
```
nx_struct debug_msg {
        nx_uint8_t version;
        nx_uint8_t id;
        nx_uint8_t dbg;
        nx_uint16_t d0;
        nx_uint16_t d1;
        nx_uint16_t d2;
};
```
where the version and id fields are set automatically by the SerialDbgs and the rest 7 bytes can be set by the programmer, with the optional rule of setting ```dbg``` field to one of the predefined constants from [SerialDbgs.h](https://github.com/mszczodrak/fennec-fox/blob/master/src/support/dbgs/SerialDbgs.h) file.

To use SerialDbgs, a developer must enable the debugging service and link Fennec module to the SerialDbg module. For example, the [Couter](https://github.com/mszczodrak/fennec-fox/blob/master/src/apps/tests/Counter) test application, wires in [CounterC](https://github.com/mszczodrak/fennec-fox/blob/master/src/apps/tests/Counter/CounterC.nc) to the SerialDbgs as follows:

```
components SerialDbgsC;
CounterP.SerialDbgs -> SerialDbgsC.SerialDbgs[process];
```
where the ```process``` value will by set in the ```debug_msg.id``` field. For example, if process is set to 4, then the debug_msg's coming from the CounterP will have the id field set to 4. Then, the [CounterP](https://github.com/mszczodrak/fennec-fox/blob/master/src/apps/tests/Counter/CounterP.nc) uses the SerialDbg interface by making calls as follows:

```
call SerialDbgs.dbgs(DBGS_MGMT_START, process, 0, 0);
```
as it is used in the SplitControl.start() function in CounterP, to report that the Counter module has started.

Linking to SerialDbgs is not sufficient to enable debugging. By default, the SerialDbgs ignores all the debug calls, unless the ``` __DBGS__ ``` constant is defined at compile time. By default, this constant is undefined, and can be enabled by uncommenting the line
```
PFLAGS+=-D__DBGS__
```
in Fennec Fox [Makefile](https://github.com/mszczodrak/fennec-fox/blob/master/src/Makefile), located in $(FENNEC_FOX_LIB)/Makefile.

SerialDbgs messages can be collected in multiple-ways: 

1. Running local serial logger (```java net.tinyos.tools.Listen -comm serial@/dev/ ... ```)
2. Running serial forwarder and parsing logs with Java (see mig compiled SerialDbgs.class and SerialDbgs.java in $(FENNEC_FOX_LIB)/support/dbgs)
3. Running experiments on remote testbeds (see $(FENNEC_FOX_LIB)/support/sdk/python )

### Other ways of debugging

**TOSSIM**

To use TOSSIM for debugging, use tossim() module at the am layer. For example, a ctp test program written in Swift Fox would like as follows:

```
uint8_t radio_tx_power = 31     # in    [31, 27, 23, 19, 15, 11, 7, 3]
                                # for   [0, -1, -3, -5, -7, -10, -15, -25] dBm
uint8_t radio_channel = 26      # in    [11-26]
uint16_t dest_node = 2
uint16_t src_node = 0xFFFF

process count {
        counter(60, 1024, src_node, dest_node)
        ctp(dest_node)
        tossim(radio_channel, radio_tx_power, 200, 20)
        # channel, power, sleepInterval, sleepDelay
}

state test { count }

start test
```

After compiling the Swift Fox program, compile with fennec as follows:
```
$ fennec micaz sim
```
and run tossim simulator, with the TOSSIM libs located in $(FENNEC_FOX_LIB) directory.


**printf**

To enable printf support, edit Fennec Fox [Makefile](https://github.com/mszczodrak/fennec-fox/blob/master/src/Makefile), located in $(FENNEC_FOX_LIB)/Makefile, and un-comment
```
CFLAGS += -I$(TOSDIR)/lib/printf
...
CFLAGS += -DFENNEC_TOS_PRINTF
```


**COOJA**

To use COOJA simulator, use cc2420 am, and follow the COOJA instructions. 
You will need to download COOJA from github as follows:
```
$ git clone git@github.com:contiki-os/contiki.git
```
and go to ```tools/cooja``` and run
```
$ ant run
```
Then, to enable printf support for COOJA, edit Fennec Fox [Makefile](https://github.com/mszczodrak/fennec-fox/blob/master/src/Makefile), located in $(FENNEC_FOX_LIB)/Makefile, and un-comment
```
CFLAGS += -I$(TOSDIR)/lib/printf
...
CFLAGS += -DFENNEC_COOJA_PRINTF

```