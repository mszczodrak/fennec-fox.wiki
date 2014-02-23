Cape Fox is a simulator, build as an extension to TinyOS's [TOSSIM](http://tinyos.stanford.edu/tinyos-wiki/index.php/TOSSIM) simulator. 

Besides TOSSIM functionality, Cape Fox also provides:

* support for simulation of the MAC protocol logic
* enhancements to [TOSSIM Live extension](http://tinyos.stanford.edu/tinyos-wiki/index.php/TOSSIM_Live)
* interface for inserting real-time sensor data or sensor data traces
* interface for reading actuation signals 

The Cape Fox source code comes with Fennec Fox. It is located in [src/support/cape](https://github.com/mszczodrak/fennec-fox/tree/master/src/support/cape). Examples of the simulator control scripts can be found in **sim** directory.



![Target System Architecture](images/target_hardware.png)

![Simulated System Architecture](images/target_sim.png)
![Cape Fox Simulator](images/cape_architecture.png)