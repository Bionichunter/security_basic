```
# Nmap — core
nmap -sn 192.168.1.0/24                   # host discovery
nmap -sS -Pn target                       # SYN scan
nmap -sV -O target                        # service + OS detection
nmap -p- target                           # all ports
nmap -sU --top-ports 20 target            # UDP top ports
nmap -A target                            # aggressive (OS, version, script, traceroute)
nmap --script vuln target                 # vuln NSE scripts
nmap -sC -sV -oN scan.txt target          # default scripts + save output

# Hping3
hping3 -S target -p 80 -c 3               # SYN probe
hping3 --flood -S target                  # DoS-style flood (lab only!)

# Netdiscover
netdiscover -r 192.168.1.0/24

# SMB enumeration
enum4linux -a target
smbclient -L //target -N
smbclient //target/share -U user

# RPC
rpcclient -U "" target

# SNMP
snmpwalk -v2c -c public target
onesixtyone -c community.txt target

# LDAP
ldapsearch -x -h target -b "dc=domain,dc=com"

# DNS enumeration
dnsenum target.com
dnsrecon -d target.com
```