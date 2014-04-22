### Application Layer Modules

* provides interface [SplitControl](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/SplitControl.nc);
* uses interface [< application_module_name >](https://github.com/mszczodrak/fennec-fox/wiki/Modules#module-parameters)Params;
* uses interface [AMSend](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/AMSend.nc) as SubAMSend;
* uses interface [Receive](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/Receive.nc) as SubReceive;
* uses interface [Receive](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/Receive.nc) as SubSnoop;
* uses interface [AMPacket](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/AMPacket.nc) as SubAMPacket;
* uses interface [Packet](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/Packet.nc) as SubPacket;
* uses interface [PacketAcknowledgements](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/PacketAcknowledgements.nc) as SubPacketAcknowledgements;
* uses interface [PacketField < uint8_t > ](https://github.com/tinyos/tinyos-main/tree/master/tos/lib/rfxlink/util/PacketField.nc) as SubPacketLinkQuality;
* uses interface [PacketField < uint8_t > ](https://github.com/tinyos/tinyos-main/tree/master/tos/lib/rfxlink/util/PacketField.nc) as SubPacketTransmitPower;
* uses interface [PacketField < uint8_t > ](https://github.com/tinyos/tinyos-main/tree/master/tos/lib/rfxlink/util/PacketField.nc) as SubPacketRSSI;

### Network Layer Modules

* provides interface [SplitControl](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/SplitControl.nc);
* provides interface [AMSend](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/AMSend.nc) as AMSend;
* provides interface [Receive](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/Receive.nc) as Receive;
* provides interface [Receive](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/Receive.nc) as Snoop;
* provides interface [AMPacket](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/AMPacket.nc) as AMPacket;
* provides interface [Packet](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/Packet.nc) as Packet;
* provides interface [PacketAcknowledgements](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/PacketAcknowledgements.nc) as PacketAcknowledgements;
* provides interface [PacketField < uint8_t > ](https://github.com/tinyos/tinyos-main/tree/master/tos/lib/rfxlink/util/PacketField.nc) as PacketLinkQuality;
* provides interface [PacketField < uint8_t > ](https://github.com/tinyos/tinyos-main/tree/master/tos/lib/rfxlink/util/PacketField.nc) as PacketTransmitPower;
* provides interface [PacketField < uint8_t > ](https://github.com/tinyos/tinyos-main/tree/master/tos/lib/rfxlink/util/PacketField.nc) as PacketRSSI;
* uses interface [< network_module_name >](https://github.com/mszczodrak/fennec-fox/wiki/Modules#module-parameters)Params;
* uses interface [AMSend](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/AMSend.nc) as SubAMSend;
* uses interface [Receive](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/Receive.nc) as SubReceive;
* uses interface [Receive](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/Receive.nc) as SubSnoop;
* uses interface [AMPacket](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/AMPacket.nc) as SubAMPacket;
* uses interface [Packet](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/Packet.nc) as SubPacket;
* uses interface [PacketAcknowledgements](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/PacketAcknowledgements.nc) as SubPacketAcknowledgements;
* uses interface [LinkPacketMetadata](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/LinkPacketMetadata.nc) as SubLinkPacketMetadata;
* uses interface [PacketField < uint8_t > ](https://github.com/tinyos/tinyos-main/tree/master/tos/lib/rfxlink/util/PacketField.nc) as SubPacketLinkQuality;
* uses interface [PacketField < uint8_t > ](https://github.com/tinyos/tinyos-main/tree/master/tos/lib/rfxlink/util/PacketField.nc) as SubPacketTransmitPower;
* uses interface [PacketField < uint8_t > ](https://github.com/tinyos/tinyos-main/tree/master/tos/lib/rfxlink/util/PacketField.nc) as SubPacketRSSI;

### Active Message Layer Modules

* provides interface [SplitControl](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/SplitControl.nc);
* provides interface [AMSend [ process_t process_id ] ](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/AMSend.nc);
* provides interface [Receive [ process_t process_id ] ](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/Receive.nc);
* provides interface [Receive as Snoop [ process_t process_id ] ](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/Receive.nc);
* provides interface [AMPacket](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/AMPacket.nc);
* provides interface [Packet](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/Packet.nc);
* provides interface [PacketAcknowledgements](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/PacketAcknowledgements.nc);
* provides interface [LinkPacketMetadata](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/LinkPacketMetadata.nc);
* provides interface [PacketField](https://github.com/tinyos/tinyos-main/tree/master/tos/lib/rfxlink/util/PacketField.nc) < uint8_t > as PacketTransmitPower;
* provides interface [PacketField](https://github.com/tinyos/tinyos-main/tree/master/tos/lib/rfxlink/util/PacketField.nc) < uint8_t > as PacketRSSI;
* provides interface [PacketField](https://github.com/tinyos/tinyos-main/tree/master/tos/lib/rfxlink/util/PacketField.nc) < uint8_t > as PacketLinkQuality;
* provides interface [LowPowerListening](https://github.com/mszczodrak/fennec-fox/blob/master/src/interfaces/LowPowerListening.nc);
* provides interface [RadioChannel](https://github.com/tinyos/tinyos-main/tree/master/tos/lib/rfxlink/util/RadioChannel.nc) as RadioChannel;
* provides interface [PacketTimeStamp < TRadio, uint32_t > ](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/PacketTimeStamp.nc) as PacketTimeStampRadio;
* provides interface [PacketTimeStamp < TMilli, uint32_t > ](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/PacketTimeStamp.nc) as PacketTimeStampMilli;
* provides interface [PacketTimeStamp < T32khz, uint32_t > ](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/PacketTimeStamp.nc) as PacketTimeStamp32khz;
* uses interface [< radio_module_name >](https://github.com/mszczodrak/fennec-fox/wiki/Modules#module-parameters)Params;
* uses interface [StdControl](https://github.com/tinyos/tinyos-main/tree/master/tos/interfaces/StdControl.nc) as AMQueueControl;