**Tools:** xfreerdp, Nmap.

Check RDP:

```
nmap -sV -p3389 <TARGET>
```

Connect with FreeRDP:

```
xfreerdp /v:<TARGET> /u:<USERNAME> /cert:ignore
```

It will prompt for credentials depending on your version/configuration.