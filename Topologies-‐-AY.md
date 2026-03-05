Types of Networks:
- Wide Area Network (WAN) 
    Country: 100km, Continent: 1,000km
- Metropolitan Area Network (MAN)
    10km - City
- Local Area Network (LAN)
    10m - Room, 100m - Building, 1km - Campus
- Personal Area Network (PAN)
    1 square meter (around a person)

LANs: Computer network that interconnects computers within an area such as a residence, school, lab, uni campus, office building, etc.
- Ethernet: Protocol and standards used for wired comms.
- Wifi: Protocol and standards used for wireless comms.

Bus Topology:
<img width="487" height="282" alt="image" src="https://github.com/user-attachments/assets/c0f51d11-6417-4ef9-82ea-8e7579d1935d" />
- Common in original Ethernet networks that used coaxial cable
- Cable strings one device to the next
- Pros: Simple, less cable
- Cons: Break in cable results in whole network going down

Ring Topology:
<img width="283" height="219" alt="image" src="https://github.com/user-attachments/assets/a784c73d-c589-450e-b25d-fdb16f64b6ad" />
- Uncommon in traditional LANs
- May be found in factories and other specialized networks
- Pros: Every system gets their turn, no collisions and predictable
- Cons: Many systems often idle, resulting in inefficiency on bursty nets

Mesh Topology:
<img width="343" height="289" alt="image" src="https://github.com/user-attachments/assets/104ec47d-1e4b-4c51-a26f-58ac488909f3" />
- Devices are heavily interconnected
- Pros: Lots of cables gives topology tolerance to failure
- Cons: Complicated cabling, does not scale well

Star Topology:
<img width="319" height="271" alt="image" src="https://github.com/user-attachments/assets/7c57cbb1-5e6f-42b8-b7d3-2a09a776fb17" />
- Very common in modern LANs
- Pros: Cable break only affects one node, nodes don't have to share cable to central device
- Cons: Uses lots of cabling, if central device fails - network is down

Star-Mesh Hybrid Topology:
<img width="196" height="258" alt="image" src="https://github.com/user-attachments/assets/26f8213f-5495-4f81-91f2-a85c2ae4b241" />
- Modern Enterprise Networks use Star-Mesh Hybrid
- Balance of efficiency and redundancy
- Star used to connect user devices
- Backbone devices are meshed