### Application Layer Modules

* provides interface [SplitControl](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/SplitControl.nc);
* uses interface [< application_module_name >](https://github.com/mszczodrak/fennec-fox/wiki/Modules#module-parameters)Params;
* uses interface [AMSend](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/AMSend.nc) as SubAMSend;
* uses interface [Receive](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Receive.nc) as SubReceive;
* uses interface [Receive](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Receive.nc) as SubSnoop;
* uses interface [AMPacket](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/AMPacket.nc) as SubAMPacket;
* uses interface [Packet](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Packet.nc) as SubPacket;
* uses interface [PacketAcknowledgements](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketAcknowledgements.nc) as SubPacketAcknowledgements;
* uses interface [PacketField < uint8_t > ](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) as SubPacketLinkQuality;
* uses interface [PacketField < uint8_t > ](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) as SubPacketTransmitPower;
* uses interface [PacketField < uint8_t > ](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) as SubPacketRSSI;

### Network Layer Modules

* provides interface [SplitControl](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/SplitControl.nc);
* provides interface [AMSend](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/AMSend.nc) as AMSend;
* provides interface [Receive](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Receive.nc) as Receive;
* provides interface [Receive](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Receive.nc) as Snoop;
* provides interface [AMPacket](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/AMPacket.nc) as AMPacket;
* provides interface [Packet](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Packet.nc) as Packet;
* provides interface [PacketAcknowledgements](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketAcknowledgements.nc) as NetworkPacketAcknowledgements;
* provides interface [PacketField < uint8_t > ](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) as PacketLinkQuality;
* provides interface [PacketField < uint8_t > ](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) as PacketTransmitPower;
* provides interface [PacketField < uint8_t > ](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) as PacketRSSI;
* uses interface [< network_module_name >](https://github.com/mszczodrak/fennec-fox/wiki/Modules#module-parameters)Params;
* uses interface [AMSend](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/AMSend.nc) as MacAMSend;
* uses interface [Receive](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Receive.nc) as MacReceive;
* uses interface [Receive](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Receive.nc) as MacSnoop;
* uses interface [AMPacket](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/AMPacket.nc) as MacAMPacket;
* uses interface [Packet](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Packet.nc) as MacPacket;
* uses interface [PacketAcknowledgements](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketAcknowledgements.nc) as MacPacketAcknowledgements;
* uses interface [LinkPacketMetadata](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/LinkPacketMetadata.nc) as MacLinkPacketMetadata;
* uses interface [PacketField < uint8_t > ](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) as SubPacketLinkQuality;
* uses interface [PacketField < uint8_t > ](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) as SubPacketTransmitPower;
* uses interface [PacketField < uint8_t > ](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) as SubPacketRSSI;

### MAC Layer Modules

* provides interface [SplitControl](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/SplitControl.nc);
* provides interface [AMSend](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/AMSend.nc) as MacAMSend;
* provides interface [Receive](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Receive.nc) as MacReceive;
* provides interface [Receive](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Receive.nc) as MacSnoop;
* provides interface [AMPacket](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/AMPacket.nc) as MacAMPacket;
* provides interface [Packet](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Packet.nc) as MacPacket;
* provides interface [PacketAcknowledgements](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketAcknowledgements.nc) as MacPacketAcknowledgements;
* provides interface [LinkPacketMetadata](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/LinkPacketMetadata.nc) as MacLinkPacketMetadata;
* uses interface [< mac_module_name >](https://github.com/mszczodrak/fennec-fox/wiki/Modules#module-parameters)Params;
* uses interface [Resource](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Resource.nc) as RadioResource;
* uses interface [RadioPacket](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioPacket.nc);
* uses interface [RadioBuffer](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioBuffer.nc);
* uses interface [RadioSend](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioSend.nc);
* uses interface [RadioReceive](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioReceive.nc);
* uses interface [PacketField](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) < uint8_t > as PacketTransmitPower;
* uses interface [PacketField](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) < uint8_t > as PacketRSSI;
* uses interface [PacketField](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) < uint32_t > as PacketTimeSync;
* uses interface [PacketField](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) < uint8_t > as PacketLinkQuality;
* uses interface [RadioState](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioState.nc);
* uses interface [LinkPacketMetadata](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/LinkPacketMetadata.nc) as RadioLinkPacketMetadata;
* uses interface [RadioCCA](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioCCA.nc);


### Radio Layer Modules

* provides interface [SplitControl](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/SplitControl.nc);
* provides interface [Resource](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/Resource.nc) as RadioResource;
* provides interface [RadioPacket](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioPacket.nc);
* provides interface [RadioBuffer](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioBuffer.nc);
* provides interface [RadioSend](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioSend.nc);
* provides interface [RadioReceive](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioReceive.nc);
* provides interface [PacketField](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) < uint8_t > as PacketTransmitPower;
* provides interface [PacketField](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) < uint8_t > as PacketRSSI;
* provides interface [PacketField](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) < uint32_t > as PacketTimeSync;
* provides interface [PacketField](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/PacketField.nc) < uint8_t > as PacketLinkQuality;
* provides interface [RadioState](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioState.nc);
* provides interface [LinkPacketMetadata](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/LinkPacketMetadata.nc) as RadioLinkPacketMetadata;
* provides interface [RadioCCA](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/RadioCCA.nc);
* uses interface [< radio_module_name >](https://github.com/mszczodrak/fennec-fox/wiki/Modules#module-parameters)Params;
