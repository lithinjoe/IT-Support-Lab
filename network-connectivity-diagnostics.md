# Network Connectivity Diagnostics

I tested the network connection on my Windows 11 laptop using Command Prompt.

## Network configuration

    ipconfig

Checked the IP configuration, subnet mask and default gateway. Ethernet was connected and Wi-Fi was disconnected.

## Connectivity test

    ping 8.8.8.8

Results:

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 12 ms

The external IP address was reachable.

## DNS test

    nslookup google.com

The DNS server successfully returned both IPv4 and IPv6 addresses for google.com.

## Network route

    tracert google.com

The destination was reached in 13 hops. One intermediate probe timed out, but the trace completed successfully.

## Result

All four tests were successful. No connectivity or DNS problems were detected during the checks.

These commands can help identify whether a connection problem is related to local network settings, external connectivity or DNS.
