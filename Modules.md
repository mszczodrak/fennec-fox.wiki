Fennec Fox protocol stack consists of four layers: application, network, MAC and radio. Each layer runs with one or more modules implementing its layer functionality. Different modules from the same layer implement their layer's service in a different way to meet various objectives. For example, one MAC module may minimize power consumption, while another MAC may achieve high throughput. 

Fennec Fox has Standard Library, a set of Fennec Fox modules that are already implemented and ready to be used in a Swift Fox program. The Swift Fox compiles uses library .sfl files to find the location of the Fennec Fox modules' source code. The Fennec Fox Standard Library file is located in [src/support/sfc/fennec.sfl](https://github.com/mszczodrak/fennec-fox/blob/master/src/support/sfc/fennec.sfl) file. Let's look at one example of a Fennec Fox application module: Blink.

The Blink application source code is in [src/Application/tests/Blink](https://github.com/mszczodrak/fennec-fox/tree/master/src/Application/tests/Blink). The [fennec.sfl](https://github.com/mszczodrak/fennec-fox/blob/master/src/support/sfc/fennec.sfl) has the following definition of this application module:

'''

use application blink $(FENNEC_FOX_LIB)/Application/tests/Blink ( 
		uint8_t led=1, 
		uint16_t delay=1024 )
'''

This code from the Fennec Fox standard library says that there is a Fennec Fox module in src/Application/tests/Blink. This module is an application (_use application_) and once it is used in a Swift Fox program, it is called _blink_. The Blink module takes two parameters, each of then is of type uint8_t and by default the parameters have values of 1 and 1024.

Each Fennec Fox module is implemented in nesC. Each Standard Library module 


### Creating New Modules

### Module Parameters

