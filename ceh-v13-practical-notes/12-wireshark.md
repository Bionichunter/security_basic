**Tools:** Wireshark, tshark.

List protocols:

```
tshark -r capture.pcap -q -z io,phs
```

List HTTP requests:

```
tshark -r capture.pcap -Y http.request
```

Follow TCP stream:

```
tshark -r capture.pcap -q -z follow,tcp,ascii,0
```

Find TCP streams:

```
tshark -r capture.pcap -T fields -e tcp.stream | sort -nu
```

In Wireshark:

1. Open the PCAP.
    
2. Apply `http` filter.
    
3. Select a relevant packet.
    
4. Right-click → Follow → TCP Stream.
    
5. Examine the reconstructed conversation.
    

Only inspect authorized captures.