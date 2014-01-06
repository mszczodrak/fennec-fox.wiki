### Network Layer to Application



### MAC Layer to Network




### Radio Layer to MAC

* provides interface [SplitControl](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/SplitControl.nc);
* provides interface [Resource](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Resource.nc) as RadioResource;
* provides interface [RadioPacket](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioPacket.nc);
* provides interface [RadioBuffer](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioBuffer.nc);
* provides interface [RadioSend](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioSend.nc);
* provides interface [RadioReceive](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioReceive.nc);
* provides interface [PacketField](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) < uint8_t > as PacketTransmitPower;
* provides interface [PacketField](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) < uint8_t > as PacketRSSI;
* provides interface [PacketField](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) < uint8_t > as PacketTimeSyncOffset;
* provides interface [PacketField](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) < uint8_t > as PacketLinkQuality;
* provides interface [RadioState](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioState.nc);
* provides interface [LinkPacketMetadata](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/LinkPacketMetadata.nc) as RadioLinkPacketMetadata;
* provides interface [RadioCCA](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioCCA.nc);
* uses interface [ < radio_module_name > RadioParams](https://github.com/mszczodrak/fennec-fox/wiki/Modules#module-parameters);

