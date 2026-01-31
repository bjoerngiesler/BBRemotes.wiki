# Node identification
# Pairing
## Discovery
* **Configurator** sends `PACKET_TYPE_PAIRING/PAIRING_DISCOVERY_BROADCAST` via the protocol's broadcast mechanism. See 
* **Nodes**:
  * **Nodes** that are already paired with a **Configurator** do not reply.
  * **Nodes** that are not paired with a **Configurator** reply with `PACKET_TYPE_PAIRING/PAIRING_DISCOVERY_REPLY` via the protocol's broadcast mechanism. _Note: It is necessary to send the replies via broadcast due to idiosyncrasies of certain protocols, like ESPnow, that reject packets from unknown peers at protocol level. Since we don't know the peer's address at this stage we can't introduce it to the protocol_.
  * The discovery reply packet contains 
* The **Configurator** adds all replies to a 
		PAIRING_REQUEST             = 2,
		PAIRING_REPLY               = 3,
		PAIRING_INTRODUCTION        = 4


## Initial Pairing
## Re-Pairing after Startup
