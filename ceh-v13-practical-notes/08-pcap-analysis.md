**Tools:** Wireshark, tcpdump, strings.

Inspect PCAP:

```
capinfos capture.pcap
```

Extract readable strings from a supplied sample:

```
strings sample.bin | less
```

Inspect network connections:

```
tcpdump -nn -r capture.pcap
```

Useful Wireshark filters:

```
dns
http
tcp
tls
ip.addr == 192.168.1.10
```

Look for suspicious destinations, DNS requests and communication patterns.