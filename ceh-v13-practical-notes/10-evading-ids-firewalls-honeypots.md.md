```
# Nmap evasion
nmap -f target                       # fragment packets
nmap -D RND:10 target                # decoy scan
nmap --source-port 53 target         # source port spoofing
nmap -sS -T2 target                  # slow timing to evade IDS
nmap --data-length 25 target         # pad packet size
nmap -Pn target                      # skip host discovery (evade ping block)

# hping3 fragmentation
hping3 -f -S target -p 80
```