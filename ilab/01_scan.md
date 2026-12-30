
Purpose: IP, PORT, Service

## Zone transfer

```javascript
nslookup -type=ns zonetransfer.me
```

```javascript
Server:		8.8.8.8
Address:	8.8.8.8#53

Non-authoritative answer:
zonetransfer.me	nameserver = ns12.zoneedit.com.
zonetransfer.me	nameserver = ns16.zoneedit.com.

Authoritative answers can be found from:
```

```javascript
nslookup
> server ns12.zoneedit.com
> ls -d zonetransfer.me
```

## Common port

- snmp: udp 161

- dns: tcp 53

- smb/netbios: tcp 139, 445

- apache: tcp 80, 8000, 8080

- DC: 53,445,88,3389

## Options

`--open`Only show enabled.

`-n`: no dns

`--packet-trace`Display packet transmission

`--reason`: Detailed description of port status

## xml2html

```bash
xsltproc <nmap-output.xml> -o <nmap-output.html>
```

## sudo differences

- No sudo: TCP connect

```bash
nmap -sn <ip> --packet-trace -n  
```

[![](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled.png)](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled.png)

- 有 sudo: Raw Socket

```bash
sudo nmap -sn <ip> --packet-trace -n 
```

[![](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled%201.png)](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled%201.png)

## Enum SNMP

```bash
snmp-check <ip>
```

```bash
nmap <ip> -sU -p161 --script=snmp-win32-users
```

[![](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled%202.png)](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled%202.png)

## Enum NetBIOS/SMB (Network Neighbor)

### nbtscan

- Computer Name: UDP 137 (to be opened)

- File sharing

```bash
nbtscan 10.10.10.1-254
```

[![](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled%203.png)](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled%203.png)

### nmap

```javascript
nmap 10.10.10.1 -p445 --script=smb-os-discovery
```

## Enum Host Info

- Anonymous List

```bash
enum4linux <ip>
```

- Login list ( `-a`:list all)

```bash
enum4linux -u <username> -p <passwd> -a <ip> 
```

[![](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled%204.png)](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled%204.png)

## Burte force SMB

```bash
hydra -L user.txt -P /usr/share/wordlists/nmap.lst smb://10.10.10.16
```

[![](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled%205.png)](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled%205.png)

## SMB Clinet

- Anonymous login

```bash
smbclient -L 10.10.10.16 -N
```

- Account Login

```bash
smbclient -L 10.10.10.16 -U martin%apple
```

## LDAP Enum

- get ldap user

```javascript
nmap -p 389 --script ldap-search --script-args 'ldap.username="cn=user,cn=CEH,dc=com",ldap.password=,
ldap.qfilter=users,ldap.attrib=sAMAccountName' 10.10.10.25
```

[![](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled%206.png)](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled%206.png)

- get passwrd by brute

```javascript
nmap -p389 --script ldap-brute --script-args ldap.base='"cn=user,dc=CEH,dc=com"' 10.10.10.25
```

[![](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled%207.png)](https://conflick0.github.io/CEH/ceh_practical/01_scan/Untitled%207.png)

- get ldap ver (LDAPv3 or LDAPv2)

```javascript
nmap -p 389 --script ldap-rootdse 10.10.10.25
```