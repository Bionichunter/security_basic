**Tools:** Nmap, Netstat.

First identify listening services:

```
nmap -sV -p- <TARGET>
```

On a Linux system you administer:

```
ss -tulpn
```

On Windows:

```
netstat -ano
```

Check a particular service:

```
nmap -sV -p <PORT> <TARGET>
```

Remember: distinguish between a service name, process name and network port.