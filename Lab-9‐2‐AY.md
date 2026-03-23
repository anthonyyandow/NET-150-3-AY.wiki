Key terms:
wildcard mask: opposite of subnet mask
ex: subnet /24 wildcard mask would be: 0.0.0.255

area ID: which area a router is in, can be from 0 to 4294967295, areas are only important if you don't want all networks to have access to the same data, different areas receive only summarized info.
- Area 0 is the backbone area, which all OSPF areas must connect with.

Configuring OSPFv2 in Cisco PT:
In your routers CLI: enable > config mode > router ospf 1 > network (default gateway of network you want to connect to) (wildcard mask) (area ID) > exit > exit
** Only connect to networks the router has a connection with, use other routers to get past this. **

** If you mess up coding in CLI, use the cmnd: "no" followed by the cmnd you want to revert. **
** If you messed up with a typo and the CLI says its invalid, just redo it, everythings fine. **