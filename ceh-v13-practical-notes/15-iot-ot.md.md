
```
# Shodan — device/exposure discovery
shodan search "default password" webcam
shodan host <ip>

# Nmap — device fingerprinting (low exam weight, conceptual)
nmap -sV -p 80,443,502,102 target     # 502=Modbus, 102=S7comm (ICS ports)

# Mostly scenario/theory questions on the practical — expect to
# identify protocols/ports rather than exploit live IoT/OT gear.
```