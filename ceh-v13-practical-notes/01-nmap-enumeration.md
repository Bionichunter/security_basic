## **1. Domain Controller product/version identification**

**Tools:** Nmap, LDAP, SMB.

```
nmap -sV -sC -p 53,88,135,139,389,445,636,3268,3269 <TARGET>
```

Check SMB information:

```
nmap -p445 --script smb-os-discovery <TARGET>
```

Check LDAP:

```
nmap -p389 --script ldap-rootdse <TARGET>
```

Look for:

- Windows Server version.
- Domain name.
- LDAP naming context.
- SMB operating-system information.

**Ping Scan** → `nmap -sn 192.168.0.0/24` → checks for active hosts in the network

```

sudo nmap -sn 192.168.110.0/24 -oG - | awk '/Status: Up/{print $2}'

sudo nmap -sn 192.168.110.0/24 -oG scan.txt
```

- `arp-scan -l` OR `netdiscover -i eth0`
    
- **Ping-Sweep whole network** (-sP, `nmap -sP 10.10.10.0/24` OR `nmap -sP 10.10.10.*`)→ **simple scan IPs** (OR -sS/stealthy scan, `nmap -sS 10.10.10.12`, `nmap -sSV -O 10.10.10.12 -oN Enumeration.txt`) → **aggressive scan on ports (-A)** → **all ports scan (if required)** **(-p-)** → **aggressive scan on ports (-A)**
    
- **NOTE:** Ping-Sweep and Ping Scan are same. -sn (new) has replaced -sP (old)
    
- Check list of NSE Scripts- [**NSEDoc](https://nmap.org/nsedoc/), /usr/share/nmap/scripts**
    
- **SYN scans (-sS)** are the default scans used by Nmap if run with sudo permissions. If run without sudo permissions, Nmap defaults to the **TCP Connect scan (sT)**.
    
- `nmap -p443,80,53,135,8080,8888 -A -O -sV -sC -T4 -oN nmapOutput 10.10.10.10`
    
- `-n` (No DNS resolution) - Tells Nmap to never do reverse DNS resolution on the active IP addresses it finds. Since DNS can be slow even with Nmap's built-in parallel stub resolver, this option reduces scanning times.

|Port|Service|Purpose|
|---|---|---|
|53|DNS|Domain name resolution|
|88|Kerberos|Authentication|
|135|MS-RPC|Windows RPC|
|389|LDAP|Directory services|
|445|SMB|Windows file sharing|
|464|Kerberos|Password operations|
|636|LDAPS|Secure LDAP|
|3268|Global Catalog|AD directory queries|
|3269|Global Catalog SSL|Secure directory queries|
This checks the typical AD-related ports on your discovered hosts.
```
sudo nmap -sV -p 53,88,135,389,445,464,636,3268,3269 \
-iL live_ips.txt -oA ad_discovery
```