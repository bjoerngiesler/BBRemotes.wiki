# Node identification

Note that node identification is not really used at the moment. It will be in the future; the mechanism will be integrated with PlatformIO to ask for the relevant information in a manifest file before the build.

## Builder ID
The Builder ID is a simple way of distinguishing between different droid _owners_. It is not intended to be a security mechanism, rather a way to help identify droids in a pairing list e.g. at conventions where many builders come together. 

## Station ID
An 8-bit number to distinguish between individual droids owned by a builder identified by the Builder ID.

## Station Detail
An 8-bit number that gives some detail about the station we are looking at: Is it a remote, droid, or PC? If it's a droid, is it a differential driven one (like R2), a ball / counterweight driven one (like BB8), a holonomous one (like B2Emo), a 4-legged one, a 2-legged one (like Ducklings), a humanoid (like K2)?

The combination Builder/Station ID should be precise enough to identify any droid at a convention good enough so that remaining clashes can be understood and solved easily.

## Pairing Secret:
An additional 32-bit safety mechanism that you can set in the code if desired. If the pairing secret does not match, pairing packets will be ignored.

# Pairing

Please refer to [packet descriptions](https://github.com/bjoerngiesler/BBRemotes/wiki/31-Packet-Descriptions) for packet details.

## Discovery
* **Configurator** sends `PACKET_TYPE_PAIRING/PAIRING_DISCOVERY_BROADCAST` via the protocol's broadcast mechanism. 
* **Nodes**:
  * **Nodes** that are already paired with a **Configurator** do not reply.
  * **Nodes** that are not paired with a **Configurator** reply with `PACKET_TYPE_PAIRING/PAIRING_DISCOVERY_REPLY` via the protocol's broadcast mechanism. _Note: It is necessary to send the replies via broadcast due to idiosyncrasies of certain protocols, like ESPnow, that reject packets from unknown peers at protocol level. Since we don't know the peer's address at this stage we can't introduce it to the protocol_.
  * **Nodes** that need adding addresses to the peer list at this point add the **Configurator**'s address to the peer list.
* **Configurator** receives discovery reply packet and adds the peer's information to the `discoveredNodes` array. If mandated by the protocol it also adds the sending **Node**'s address to the peer list.

## Initial Pairing
* From the menu, user selects **Node** to be paired with.
* **Configurator** sends `PACKET_TYPE_PAIRING/PAIRING_REQUEST` to the **Node** using the protocol's unicast mechanism.
* **Node**:
  * replies with a `PACKET_TYPE_PAIRING/PAIRING_REPLY` to the **Configurator** using the protocol's unicast mechanism. The reply's result flag is set to
    * `PAIRING_REPLY_OK` if everything went OK,
    * `PAIRING_REPLY_INVALID_SECRET` if the packet's pairing secret doesn't match the protocol's,
    * `PAIRING_REPLY_INVALID_ARGUMENT` if the packet specifies pairing as neither configurator, transmitter or receiver,
    * `PAIRING_REPLY_ALREADY_PAIRED` if the **Node** is already paired to the configurator,
    * `PAIRING_REPLY_OTHER_ERROR` in other unspecified error cases.
  * If everything went OK, it adds **Configurator** to the `pairedNodes` array.
* **Configurator**:
  * waits until timeout; if no reply packet received, returns error. 
  * If reply packet received,
    * if the reply's result field is not `PAIRING_REPLY_OK`, the packet is ignored,
    * otherwise, the **Node** is added to the `pairedNodes` array.

## Re-Pairing after Startup
