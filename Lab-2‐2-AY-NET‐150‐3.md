In this lab I learned how to find the source and destination MAC addresses from pinging another computer in Wireshark.
To find source and destination MAC addresses in Wireshark, first find a request ping, click on it, click on the Ethernet tab, in the dropdown it will display the source and destination.
Important commands used:
ipconfig /all - gives you your default gateway, IP, MAC addresses, etc.
ip route show - same command but for linux

MAC Address: A network address used to determine destination and source from data being sent over a LAN.
-6 bytes: 48 bits
-Displayed in 12 hexadecimal digits, first 6 ID the NIC vendor, last 6 ID the computers vendor

Wireshark: sniffing tool for network traffic
