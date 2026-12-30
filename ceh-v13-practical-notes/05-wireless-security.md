**Tools:** Wireshark, Aircrack-ng.

List wireless interfaces:

```
iw dev
```

Check wireless interface:

```
iwconfig
```

Inspect a supplied capture file:

```
aircrack-ng capture.cap
```

Open a capture in Wireshark:

```
wireshark capture.cap
```

Useful Wireshark display filters:

```
wlan
eapol
wlan.fc.type_subtype == 0x08
```