This page introduces a couple of concepts that it helps to be familiar with. `LibBBRemotes` uses some abstractions and terms that work together. Every participant in a network is a **Node**. The main classes to create a node network are **Protocols**, **Receivers** and **Transmitters**. **Transmitters** define **Axes**, **Receivers** define **Inputs**, and they work together to map **Axes** to **Inputs** via **Mixes**. **Protocols** define how communication is handled, and pair **Transmitters** to **Receivers**.

## Nomenclature

* **Node:** A participant (willing or not) in the BBRemotes network.
* **Protocol:** A software abstraction for a specific communication stack. Central to BBRemotes. One node can only have one Protocol abstracting each communication stack, although it can run several Protocols at the same time. Eg you can only have one Monaco/XBee protocol active at any time, but you can have an additional Monaco/ESPnow protocol and a DroidDepot/BLE protocol running at the same time.
* **Transmitter:** Short for "control transmitter". A software abstraction for something that gets programmatically filled with control values, then sends them via a Protocol on to one or more receivers.
* **Receiver:** Short for "control receiver". A software abstraction for something that receives data from the network, then unpacks it and passes it on to the surrounding software as control values.
* **Monaco Protocol:** The packet protocol the BBRemotes library can run over different communication stacks.

## Collaborating Classes

### Protocols

The Protocol is the master class, and needs to be created first. It defines what communication mechanism is used (e.g. XBee, ESPNow or Bluetooth LE), can discover other nodes, handles pairing and other things. It can also be used to create a Transmitter and/or Receiver object. The following protocols are currently implemented:

* `MESPProtocol`: Monaco protocol via ESPNow -- transmitter & receiver implementation
* `SpheroProtocol`: Sphero droid protocol (commercial R2 and BB droids manufactured by Sphero) via Bluetooth LE -- transmitter only, receiver is in the commercial droid
* `DroidDepotProtocol`: Droid Depot droid protocol (various commercial droids manufactured by Disney and sold in the Droid Depot workshops at Disneyworld/Disneyland as well as in the US Disney online store) via Bluetooth LE -- transmitter only, receiver is in the commercial droid

The following protocols are upcoming:
* `MXBeeProtocol`: Monaco protocol via XBee -- transmitter & receiver
* `MBLEProtocol`: Monaco protocol via BLE -- transmitter & receiver
* `MUDPProtocol`: Monaco protocol via UDP/IP -- transmitter & receiver
* `SpektrumProtocol`: Monaco protocol via UDP/IP -- receiver only, transmitter is one of the Spektrum series

In a given network, every node only has one Protocol, although one microcontroller can be part of multiple networks. E.g. the left/right remotes of the Monaco system always communicate using `MBLEProtocol`, but can talk to the droid using a different protocol.

### Transmitter

The transmitter obj

## Getting Control Values to Droids

### Axes

### Inputs

### Mixes