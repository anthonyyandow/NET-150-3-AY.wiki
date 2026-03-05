Hubs: "Dumb" Layer 1 Devices
- dont inspect any packet addresses - just sends all packets out all ports
- NICs accept or discard based on MAC

Switches: Layer 2 devices
- inspect packets for MAC addresses
- store MAC address and port info on a lookup table (CAM, MAC, lookup tables)
- when first turned on, acts like a hub until table is built
- when switch doesnt know a MAC: floods out all ports like a hub