MAC Address:
- Used to determine destination and source addresses for data in a LAN
- NIC: Network Interface Card - contains MAC address
- 6 bytes (48 bits) in length
- displayed in 12 hexadecimal digits (33:c4:d8:90:e2:fb)
- first 6 hexadecimal digits used to indicate NIC vendor
- last 6 hexadecimals = unique numbers assigned by vendor
    - provides info that allows data to reach destination in LAN
- Layer 2 in OSI

Network Addressing: 
- 3 components to network address
1. Network ID: First part of IP
* Think ZIP code
2. Host ID: Second part
* Street Address
3. MAC Address

IP Address: 32 bit number
- typically displayed as four 8-bit numbers separated by dots: 129.170.18.220
- Contains both Network ID and Host ID, Net ID always at beginning of address
- Net ID: 8-30 bits
- Host ID: Whatever is left over
- Subnet Mask: Defines how many bits are in Net ID
    /24 subnet mask = first 24 bits of IP addr. are Net ID