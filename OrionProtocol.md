# Orion Protocol Command Reference

> **Disclaimer:** This protocol is under active development and may evolve. Always refer to the latest source files:
>
> - [`OrionProtocol.h`](https://github.com/TheIgorMC/orionPnP/blob/main/Feeder/OrionProtocol/OrionProtocol.h)
> - [`OrionProtocol.cpp`](https://github.com/TheIgorMC/orionPnP/blob/main/Feeder/OrionProtocol/OrionProtocol.cpp)
>
> for authoritative definitions.

---

## Overview

OrionProtocol is a lightweight, binary serial protocol designed for deterministic communication between a host and RS485-connected feeders. Each packet is 9 bytes and includes a command, payload, and CRC for integrity.

Communication is unidirectional per transaction: host → feeder, then feeder → host. All devices listen to the bus but only respond to commands addressed to them.

---

## Packet Structure

| Field     | Size  | Description                        |
|-----------|-------|------------------------------------|
| Start     | 1 B   | `0xAA` fixed start byte             |
| Address   | 2 B   | 16-bit destination address (`0x0000` for unassigned) |
| Version   | 1 B   | Protocol version (currently `0x01`) |
| Command   | 1 B   | Command code                        |
| Payload   | 2 B   | Command-specific data               |
| CRC       | 2 B   | CRC16 over all previous bytes       |

---

## Command List

| Command Name         | Code  | Direction       | Description                                      |
|----------------------|-------|------------------|--------------------------------------------------|
| `CMD_ADDR_ASSIGN`    | 0x01  | Host → Device     | Assign address to a feeder (payload = new addr)  |
| `CMD_ADDR_CONFIRM`   | 0x02  | Device → Host     | Confirm address assignment (payload = addr)      |
| `CMD_POLL`           | 0x03  | Host → Device     | Periodic check for feeder presence               |
| `CMD_FEED_FORWARD`   | 0x10  | Host → Device     | Advance tape forward by N steps (payload = steps)|
| `CMD_FEED_BACKWARD`  | 0x11  | Host → Device     | Reverse tape by N steps                          |
| `CMD_LOAD_TAPE`      | 0x12  | Host → Device     | Load tape (automatic motion sequence)            |
| `CMD_UNLOAD_TAPE`    | 0x13  | Host → Device     | Unload tape (automatic motion sequence)          |
| `CMD_REQ_STATUS`     | 0x20  | Host → Device     | Request current feeder status (reserved)         |
| `CMD_ERROR_REPORT`   | 0x21  | Device → Host     | Send error code or fault event                   |
| `CMD_ACK`            | 0xA0  | Device → Host     | Acknowledge command                              |
| `CMD_NACK`           | 0xA1  | Device → Host     | Command failed or not accepted                   |

---

## ACK Payload Meanings

| Payload Value      | Meaning               |
|--------------------|------------------------|
| `0x0001`           | ACK_GENERIC            |
| `0x0002`           | ACK_BUSY               |
| `0x0003`           | ACK_DONE               |
| `0x0004`           | ACK_QUEUED             |
| `0x0005`           | ACK_BUFFER_FULL        |

Feeder will respond to `CMD_POLL` with `CMD_ACK + ACK_GENERIC`.

---

## Address Assignment Flow

1. Host sends `CMD_ADDR_ASSIGN` to `0x0000` with payload = new address
2. Device sets its internal address, writes it to EEPROM
3. Device replies with `CMD_ADDR_CONFIRM` to `0xFFFF` (host) with payload = assigned address
4. Host uses command ID to track success

No ACK is sent for assignment — confirmation replaces it.

---

## Notes

- All packets are fixed at 9 bytes
- CRC is CRC16 over bytes 0–6
- Only one device should respond at a time
- Devices only act on packets addressed to them, or `0x0000` during assignment

---

## See Also

- [Software Overview](./Software-Overview)
- [Feeder Implementation](./Feeder-Design)
- [Host Logic](./Host-Overview)

