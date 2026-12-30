
```
# Wireshark — filters to memorize
http
http.request.method == "POST"
tcp.port == 80
ip.addr == 192.168.1.10
http contains "password"
ftp
smtp
dns

# tcpdump
tcpdump -i eth0 -w capture.pcap
tcpdump -i eth0 port 80
tcpdump -i eth0 -A port 21          # show ASCII (plaintext FTP creds etc.)
tcpdump -i eth0 host target

# Ettercap — ARP spoofing / MITM
ettercap -T -M arp:remote /target1// /target2//
ettercap -G                          # GUI mode if available
```