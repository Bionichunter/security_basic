

## **1. Nmap – Network scanning**

**Host discovery**

```
sudo nmap -sn 192.168.110.0/24
sudo nmap -sn 192.168.110.0/24 -oG scan.txt
```

**Extract live IPs**

```
awk '/Status: Up/{print $2}' scan.txt > live_ips.txt
```

**Port and service scanning**

```
sudo nmap -sS <TARGET>
sudo nmap -sV <TARGET>
sudo nmap -sC <TARGET>
sudo nmap -p- <TARGET>
sudo nmap -O <TARGET>
sudo nmap -A <TARGET>
```

**Domain Controller discovery**

```
sudo nmap -sV -p53,88,135,389,445,464,636,3268,3269 <TARGET>
sudo nmap -p445 --script smb-os-discovery <TARGET>
sudo nmap -p389 --script ldap-rootdse <TARGET>
```

**Save results**

```
sudo nmap -sV -oA scan_results <TARGET>
```

## **2. Hydra – Authentication security testing**

High priority

**Installation**

```
sudo apt install hydra -y
hydra -h
```

**Check supported services**

```
hydra -U ssh
hydra -U ftp
hydra -U http-post-form
```

**Understand the options**

|Option|Meaning|
|---|---|
|`-l`|Single username|
|`-L`|Username list|
|`-p`|Single password|
|`-P`|Password list|
|`-s`|Custom port|
|`-V`|Verbose output|
|`-t`|Parallel tasks|
|`-o`|Output file|

For preparation, understand the service modules and authentication failure messages. Avoid running password-guessing commands against real services without explicit authorization.

## **3. SQLmap – SQL injection assessment**

**Installation**

```
sudo apt install sqlmap -y
sqlmap --version
```

**Help**

```
sqlmap -h
sqlmap -hh
```

**Inspect a local lab URL**

```
sqlmap -u "http://127.0.0.1/item.php?id=1" --batch --risk=1 --level=1
```

**Important options**

|Option|Meaning|
|---|---|
|`-u`|Target URL|
|`--data`|POST data|
|`--cookie`|HTTP cookie|
|`--batch`|Automatic answers|
|`--dbs`|Database enumeration|
|`--tables`|Table enumeration|
|`--columns`|Column enumeration|
|`--current-db`|Current database|

Only use database enumeration options in an authorized training environment.

## **4. John the Ripper / Hashcat – Password auditing**

**Installation**

```
sudo apt install john hashcat -y
john --version
hashcat --version
```

**John**

```
john --list=formats
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
john --show hash.txt
```

**Hashcat**

```
hashcat --help
hashcat -I
hashcat --example-hashes
```

Common modes:

|Hash|Mode|
|---|---|
|MD5|0|
|SHA1|100|
|SHA256|1400|
|SHA512|1700|
|NTLM|1000|
|bcrypt|3200|

**Authorized lab auditing**

```
hashcat -m 0 -a 0 hash.txt wordlist.txt
hashcat -m 0 hash.txt --show
```

Remember to identify the hash format before choosing the mode.

## **5. Metasploit / Netcat – Exploitation and network connections**

High priority

### **Metasploit**

**Installation**

```
sudo apt install metasploit-framework -y
msfconsole --version
```

Start console:

```
msfconsole
```

Useful commands:

```
help
search type:auxiliary
search type:exploit
search name:smb
info <MODULE>
use <MODULE>
show options
show payloads
show targets
back
sessions
```

For an authorized lab module, inspect its configuration and compatibility before running it.

Database status:

```
db_status
```

### **Netcat**

**Installation**

```
sudo apt install netcat-openbsd -y
nc -h
```

Check a TCP port:

```
nc -zv 127.0.0.1 22
```

Create a local test listener:

Terminal 1:

```
nc -lv 127.0.0.1 4444
```

Terminal 2:

```
nc 127.0.0.1 4444
```

Send text between the two terminals.

Other useful options:

```
nc -zv 127.0.0.1 1-1000
nc -w 3 127.0.0.1 80
```

## **6. Wireshark / Tcpdump – Packet analysis**

High priority

### **Wireshark**

**Installation**

```
sudo apt install wireshark -y
wireshark --version
```

Open a capture:

```
wireshark capture.pcap
```

### **Useful display filters**

|Filter|Purpose|
|---|---|
|`ip.addr == 192.168.1.10`|Specific IP|
|`tcp`|TCP packets|
|`udp`|UDP packets|
|`dns`|DNS traffic|
|`http`|HTTP traffic|
|`tls`|TLS traffic|
|`ftp`|FTP traffic|
|`smb`|SMB traffic|
|`icmp`|ICMP traffic|
|`tcp.port == 80`|TCP port 80|
|`tcp.stream eq 0`|TCP stream 0|
|`eapol`|EAPOL traffic|

### **Tcpdump**

**Installation**

```
sudo apt install tcpdump -y
tcpdump --version
```

List interfaces:

```
sudo tcpdump -D
```

Capture traffic:

```
sudo tcpdump -i wlp0s20f3
```

Capture specific traffic:

```
sudo tcpdump -i wlp0s20f3 port 53
sudo tcpdump -i wlp0s20f3 host 192.168.110.1
sudo tcpdump -i wlp0s20f3 tcp
```

Save capture:

```
sudo tcpdump -i wlp0s20f3 -w capture.pcap
```

Read capture:

```
tcpdump -nn -r capture.pcap
```

Useful options:

|Option|Meaning|
|---|---|
|`-i`|Interface|
|`-n`|Don't resolve hostnames|
|`-nn`|Don't resolve hostnames or ports|
|`-w`|Write capture|
|`-r`|Read capture|
|`-c`|Packet count|
|`-A`|ASCII output|
|`-X`|Hex and ASCII|

## **7. OpenStego / Steghide / Snow – Steganography**

**Installation**

```
sudo apt install steghide stegsnow binwalk exiftool -y
```

### **Steghide**

```
steghide --version
steghide info image.jpg
steghide extract -sf image.jpg
```

Embed your own test message in a practice image:

```
echo "Hello CEH Practice" > secret.txt
steghide embed -cf image.jpg -ef secret.txt
```

### **Snow**

```
snow -h
snow -C stego.txt
```

Snow examines whitespace-based text steganography.

### **OpenStego**

Launch the graphical application if installed:

```
openstego
```

Use its Extract Data feature with your practice image.

### **General image investigation**

```
file image.png
exiftool image.png
strings image.png
binwalk image.png
xxd image.png | head
```

Remember: Steghide, Snow and OpenStego use different hiding techniques.

## **8. Burp Suite – Web security testing**

High priority

**Launch**

```
burpsuite
```

Or check installation:

```
which burpsuite
```

### **Basic workflow**

1. Start Burp Suite.
    
2. Open a temporary project.
    
3. Start Burp's browser.
    
4. Visit your authorized local web application.
    
5. Inspect requests in Proxy → HTTP history.
    
6. Send a request to Repeater.
    
7. Modify a harmless parameter and observe the response.
    

### **Important modules**

|Module|Purpose|
|---|---|
|Proxy|Intercept HTTP requests|
|Repeater|Manually repeat and modify requests|
|Intruder|Automated request testing|
|Decoder|Encode/decode data|
|Comparer|Compare responses|
|Logger|Review traffic|

### **Useful HTTP concepts**

```
GET / HTTP/1.1
Host: example.local
User-Agent: Mozilla/5.0
```

Common status codes:

|Code|Meaning|
|---|---|
|200|OK|
|301|Redirect|
|302|Temporary redirect|
|400|Bad request|
|401|Unauthorized|
|403|Forbidden|
|404|Not found|
|500|Internal server error|

## **9. VeraCrypt / CrypTool – Cryptography**

### **VeraCrypt**

**Check installation**

```
veracrypt --version
```

List mounted volumes:

```
veracrypt -t -l
```

Mount an authorized practice container:

```
veracrypt -t --mount container.hc /mnt/veracrypt
```

Unmount:

```
veracrypt -t -d /mnt/veracrypt
```

### **OpenSSL**

Useful cryptography commands:

Calculate a file hash:

```
openssl dgst -sha256 filename
```

Base64 decode:

```
base64 -d encoded.txt
```

Base64 encode:

```
base64 filename
```

Inspect an encrypted file:

```
file encrypted_file
xxd encrypted_file | head
strings encrypted_file | head
```

### **CrypTool**

CrypTool 2 is primarily a graphical Windows application.

Official website:

[CrypTool official website](https://www.cryptool.org/?utm_source=chatgpt.com)

Important concepts to recognize:

- Caesar cipher
    
- Vigenère cipher
    
- Substitution cipher
    
- AES
    
- RSA
    
- Base64
    
- Frequency analysis
    
- Symmetric versus asymmetric encryption
    

## **10. HashCalc – Hash analysis**

HashCalc is commonly encountered as a Windows utility.

### **Linux alternatives**

**SHA256**

```
sha256sum filename
```

**MD5**

```
md5sum filename
```

**SHA1**

```
sha1sum filename
```

**OpenSSL**

```
openssl dgst -md5 filename
openssl dgst -sha1 filename
openssl dgst -sha256 filename
openssl dgst -sha512 filename
```

**Compare two files**

```
sha256sum file1 file2
```

Remember:

- Hashing is one-way.
    
- Encryption is reversible with the appropriate key.
    
- Encoding is not encryption.
    
- A matching cryptographic hash is useful for file integrity verification.
    

## **11. WPScan – WordPress vulnerability scanning**

**Installation**

```
sudo apt install wpscan -y
wpscan --version
```

### **Basic WordPress scan**

For your own WordPress lab:

```
wpscan --url http://wordpress.local
```

### **Enumerate WordPress components**

```
wpscan --url http://wordpress.local -e vp
```

Useful enumeration options:

|Option|Meaning|
|---|---|
|`vp`|Vulnerable plugins|
|`vt`|Vulnerable themes|
|`u`|User enumeration|
|`ap`|All plugins|
|`at`|All themes|

### **API token**

WPScan's vulnerability database requires an API token for certain vulnerability details.

```
wpscan --url http://wordpress.local \
--api-token YOUR_API_TOKEN
```

Official documentation:

[WPScan](https://wpscan.com/?utm_source=chatgpt.com)

## **12. Responder – LLMNR / NBT-NS security analysis**

Understand carefully

Responder is used to assess Windows name-resolution security. It can also capture authentication challenge-response information, so restrict testing to isolated labs with explicit authorization.

### **Installation**

```
sudo apt install responder -y
```

Check:

```
responder -h
```

### **Identify network interfaces**

```
ip -br addr
```

### **Analyze mode**

For passive analysis without poisoning:

```
sudo responder -I wlp0s20f3 -A
```

This helps identify LLMNR/NBT-NS activity.

### **Important concepts**

|Protocol|Purpose|
|---|---|
|LLMNR|Local network name resolution|
|NBT-NS|NetBIOS name resolution|
|NBNS|NetBIOS Name Service|
|mDNS|Multicast DNS|
|NTLM|Windows authentication protocol|

### **Defensive checks**

On Windows, check whether LLMNR is disabled through Group Policy and review network traffic for unexpected name-resolution responses.

Useful Wireshark filters:

```
llmnr
nbns
mdns
ntlmssp
```

# **13. Master tool quick-reference table**

Keep this table in your `15-quick-command-index.md`.

|Tool|Primary purpose|First command|
|---|---|---|
|Nmap|Network scanning|`nmap -sV TARGET`|
|Hydra|Authentication auditing|`hydra -h`|
|SQLmap|SQL injection assessment|`sqlmap -h`|
|John|Password auditing|`john --list=formats`|
|Hashcat|Hash auditing|`hashcat --help`|
|Metasploit|Security testing framework|`msfconsole`|
|Netcat|Network connections|`nc -h`|
|Wireshark|Packet analysis|`wireshark`|
|Tcpdump|Packet capture|`tcpdump -D`|
|Steghide|Steganography|`steghide info image.jpg`|
|OpenStego|Steganography|`openstego`|
|Snow|Text steganography|`snow -h`|
|Burp Suite|Web security|`burpsuite`|
|VeraCrypt|Volume encryption|`veracrypt --version`|
|CrypTool|Cryptography|GUI|
|HashCalc|Hash calculation|`sha256sum file`|
|WPScan|WordPress assessment|`wpscan --version`|
|Responder|Name-resolution analysis|`responder -h`|

# **14. Check which tools are ready on your Parrot/Ubuntu machine**

Run this single script:

```
#!/bin/bash

tools=(
nmap
hydra
sqlmap
john
hashcat
msfconsole
nc
wireshark
tcpdump
steghide
snow
burpsuite
veracrypt
wpscan
responder
```

```
for tool in "${tools[@]}"; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf "[OK]      %-15s %s\n" "$tool" "$(command -v "$tool")"
    else
        printf "[MISSING] %s\n" "$tool"
    fi
done
```

Save as `check-tools.sh` and run:

```
chmod +x check-tools.sh
./check-tools.sh
```

**My recommendation for your last-minute preparation**

Prioritize these five workflows:

1. Nmap → discover hosts and identify services.
    
2. Wireshark → inspect PCAP and network evidence.
    
3. Hashcat/John → identify and audit hashes.
    
4. Steghide/OpenStego → inspect hidden messages.
    
5. OpenVAS → understand vulnerability findings and CVEs.
    

Don't waste your remaining time installing every tool if the environment is not ready.

**One important exam reminder:** These notes are your preparation reference. Before using ChatGPT, local notes, external websites or any other application during the actual examination, confirm the permitted resources with your proctor.

InshaAllah! Let's get your toolkit ready. 🔐