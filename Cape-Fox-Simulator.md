Cape Fox is a simulator, build as an extension to TinyOS's [TOSSIM](http://tinyos.stanford.edu/tinyos-wiki/index.php/TOSSIM) simulator. 

Besides TOSSIM functionality, Cape Fox also provides:

* support for simulation of the MAC protocol source code implementation
* enhancements to [TOSSIM Live extension](http://tinyos.stanford.edu/tinyos-wiki/index.php/TOSSIM_Live)
* interface for inserting real-time sensor data or sensor data traces
* interface for reading actuation signals 
* support Fennec Fox protocol stack

The Cape Fox source code comes with Fennec Fox. It is located in [src/support/cape](https://github.com/mszczodrak/fennec-fox/tree/master/src/support/cape). Examples of the simulator control scripts can be found in **sim** directory.

Testing and debugging embedded firmware running on a network of motes can be time consuming. Many software design decisions and implementation issues can be evaluated and corrected while running the code in a simulator. The following steps how to test a Swift Fox program collecting sensor measurements over a multihop mesh network at a mote that forwards all the sensor measurements to a PC. The figure below shows a sketch of the target system that we want to implement.

![Target System Architecture](images/target_hardware.png)

The system presented of the figure above can be programmed in Swift Fox with the following code:

```
configuration sense { telosSens(5, 1024)
                        ctp(5)
                        csmaca(5, 0, 10, 10, 1, 1, 1)
                        # always ON, delay_after_receive, backoff, min_backoff
                        # ack, cca, crc
                        cc2420(26, 31, 1, 1)
                        # channel, power, ack, crc
                        }

state test { sense }

start test
```

In this program we assume that the Fennec Fox application module collects measurements from the sensors that are on the TelosB motes. At the picture above, the sink mote is the mote attached through the serial cable to a PC, and it has address ID 5. Sensors' measurements are collected every 1024ms, and they are forwarded to the sink mote (ID 5) over the CTP data collection network protocol. Because TelosB motes use [CC2420](http://www.ti.com/lit/ds/symlink/cc2420.pdf) radio chip for the wireless communication, the Swift Fox _sense_ network process uses the _cc2420_ radio driver, sending packets on the channel 26, with the maximum (31) signal strength (0dBm).

![Simulated System Architecture](images/target_sim.png)
![Cape Fox Simulator](images/cape_architecture.png)