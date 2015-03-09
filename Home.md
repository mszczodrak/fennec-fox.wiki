Fennec Fox is a platform for low-power wireless embedded devices requiring dynamic network reconfiguration and communication service adaption. Fennec Fox provides network reconfiguration mechanism. The platform consists of a three-layer network protocol stack, where at run-time various library modules support each layer service. Fennec Fox also provides mechanisms ensuring that all nodes within a network are configured in the same way.

The current version is **1.0.0 alpha**.
- introduces network cache, which stores Swift Fox variables that have network scope
- Best Effort Data Synchronization (BEDS) protocol for synchronizing data across the network
- allows programmers to specify variables' semantic to deterministically synchronize network variables
- Estimate the End of Dissemination (EED) protocol for synchronous context-switch across the network
- and various bug fixes

[All Versions](wiki/Releases)
Older versions were: 
* 0.90.0
- custom version for NSF smart building climate data collection (w/o state transition support) 
* 0.80.0
- first public release of Fennec Fox and Swift Fox
- support state transition
- includes applications and protocol for execution of multiple heterogenous applications on a single WSN deployment

1. [Intro](wiki/Intro)
2. [Installation](wiki/Installation)
3. [Dive Into Fennec Fox](wiki/Dive-Into-Fennec-Fox)  ( version  0.90.0 is [here](wiki/Dive-Into-Fennec-Fox_v0.90.0) ; version  0.80.0 is [here](wiki/Dive-Into-Fennec-Fox_v0.80.0) )
4. [Modules](wiki/Modules)   ( version  0.90.0 is [here](wiki/Modules_v0.90.0) ; version  0.80.0 is [here](wiki/Modules_v0.80.0) )
5. [Interfaces](wiki/Interfaces)  ( version  0.80.0 is [here](wiki/Interfaces_v0.80.0) )
6. [Compiling](wiki/Compiling)
7. [Debugging](wiki/Debugging-with-SerialDbgs) 
8. [Cape Fox Simulator](wiki/Cape Fox-Simulator) ( only for version 0.80.0 )
9. [Coding Style](wiki/Coding-Style)   ( version  0.80.0 is [here](wiki/Coding-Style_v0.80.0) )
10. [License](wiki/License)
11. [Publications](wiki/Publications)
12. [Acknowledgments](wiki/Acknowledgments)

Fennec Fox have been tested on the following platforms:
- TelosB ![TelosB](wiki/images/telosb_small.jpg)
- Zolertia Z1 ![Zolertia Z1](wiki/images/zolertia_Z1_small.jpg)
- IntelMote2 ![IntelMote2](wiki/images/intelMote_small.jpg)
- UCProtonB ![UCProtonB](wiki/images/ucprotonb_small.jpg)
- Opal ![Opal](wiki/images/opal_small.jpg)

Version 1.0.0 was testbed only on TelosB and Zolertia Z1, with TinyOS from January 2015.