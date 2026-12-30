**Tools:** Nmap, smbclient.

Check SMB:

```
nmap -sV -p139,445 <TARGET>
```

Enumerate shares where authorized:

```
smbclient -L //<TARGET>/ -U <USERNAME>
```

Connect to an authorized share:

```
smbclient //<TARGET>/<SHARE> -U <USERNAME>
```

Inside smbclient:

```
ls
pwd
cd directory
get filename
exit
```