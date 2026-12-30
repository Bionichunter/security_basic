**Tools:** Nmap, FTP client.

Check FTP:

```
nmap -sV -p21 <TARGET>
```

Check anonymous access:

```
nmap -p21 --script ftp-anon <TARGET>
```

Connect:

```
ftp <TARGET>
```

Useful FTP commands:

```
help
pwd
ls
cd
get filename
bye
```