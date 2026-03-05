IP Place Values:
- Highest value in an octet is 255 (128+64+32+16+8+4+2+1 = 255)
<img width="335" height="160" alt="image" src="https://github.com/user-attachments/assets/3d12c659-d635-496c-80e1-aa18fac58eeb" />

Subnet Mask: Uses 1 and 0 bits to differentiate Net and Host ID
1 = Network ID
0 = Host ID
<img width="620" height="141" alt="image" src="https://github.com/user-attachments/assets/19d687d2-9678-4bcf-bee5-eb4297f682d9" />

<img width="387" height="305" alt="image" src="https://github.com/user-attachments/assets/49061306-95da-4b28-b48a-2c117fce9a41" />

Prefix Mask: CIDR Notation
- comes after IP addr. (192.168.10.2./24)
- CIDR = number after the dash (/24)
- /24 = first 24 bits are Net ID and last 8 are Host ID
- Organizations are assigned a network address for the internet - all IPs under organization start with same # of bits
- Orgs. can use some of their host bits to create new networks

Subnet Table: 
<img width="538" height="282" alt="image" src="https://github.com/user-attachments/assets/9810805a-6e36-454d-bcd8-96247492217b" />

IP Addr. Classes: A, B, C, D and E
- A: 1.0.0.0 - 127.255.255.255 /8 (Typically for ISPs and large corporations)
- B: 128.0.0.0 - 191.255.255.255 /16 (Universities and medium-sized businesses)
- C: 192.0.0.0 - 223.255.255.255 /24 (Small businesses and home networks
- D and E: Multicasting (streaming, stock market data, research)