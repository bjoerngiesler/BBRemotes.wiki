# Pairing Packets: `PACKET_TYPE_PAIRING`

## Discovery / Discovery Reply

* Packet type: `PAIRING_DISCOVERY_BROADCAST` / `PAIRING_DISCOVERY_REPLY`
* Contents:
  * Builder ID: `uint8_t`
  * Station ID: `uint8_t`
  * Station Detail: `uint8_t`
  * Is Transmitter: `bool`
  * Is Receiver: `bool`
  * Is Configurator: `bool`
  * Name: `string` (max len 10)

## 