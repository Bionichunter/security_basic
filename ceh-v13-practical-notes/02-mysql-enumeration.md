**Tools:** Nmap, Netcat.

```
nmap -sV -p3306 <TARGET>
```

MySQL service detection:

```
nmap -sV --script mysql-info -p3306 <TARGET>
```

Check service banner:

```
nc -nv <TARGET> 3306
```

Remember: MySQL version does not necessarily identify the underlying operating system. Look for additional OS fingerprints.