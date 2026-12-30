

# **2. Network scanning and version identification**

Priority 1

This is where I would start practising.

### **Step A — Discover live hosts**

```
sudo nmap -sn 192.168.1.0/24
```

### **Step B — Identify open ports**

```
sudo nmap -sS -p- -T4 <TARGET>
```

### **Step C — Identify service and version**

```
sudo nmap -sV -sC -p 21,22,80,139,443,445,3306 <TARGET>
```

### **Step D — Identify operating system**

```
sudo nmap -O <TARGET>
```

### **Step E — Save your scan results**

```
sudo nmap -sV -sC -oA scan_results <TARGET>
```

This creates:

```
scan_results.nmap
scan_results.xml
scan_results.gnmap
```

**What you need to learn from the output:**

|Output|Meaning|
|---|---|
|22/tcp|SSH|
|21/tcp|FTP|
|80/tcp|HTTP|
|443/tcp|HTTPS|
|445/tcp|SMB|
|3306/tcp|MySQL|
|Service|Detected application|
|Version|Detected software version|

Example:

```
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 9.6
80/tcp   open  http    Apache httpd 2.4.58
445/tcp  open  microsoft-ds
```

If asked to identify the Apache version, your answer would be `2.4.58`.

# **3. Credential and hash identification**

Priority 2

You need to understand three stages:

1. Identify the hash format.
    
2. Select the appropriate hash mode.
    
3. Audit the supplied hash against an authorized wordlist.
    

### **Step A — Identify hash type**

Install hash identification utilities:

```
sudo apt install hashid -y
```

Run:

```
hashid '$2y$10$examplehash'
```

Or:

```
hashid -m '<HASH>'
```

### **Step B — Prepare the hash file**

```
nano hash.txt
```

Put the supplied hash on one line.

### **Step C — Check Hashcat modes**

```
hashcat --help
```

Some common modes:

|Hash|Hashcat mode|
|---|---|
|MD5|0|
|SHA1|100|
|SHA256|1400|
|SHA512|1700|
|NTLM|1000|
|bcrypt|3200|

### **Step D — Perform a wordlist audit**

For an authorized lab hash:

```
hashcat -m 0 -a 0 hash.txt wordlist.txt
```

Here:

- `-m 0`: MD5.
- `-a 0`: Dictionary attack.
- `hash.txt`: Supplied hash.
- `wordlist.txt`: Wordlist.

Display recovered results:

```
hashcat -m 0 hash.txt --show
```

For practice, Kali/Parrot commonly includes:

```
/usr/share/wordlists/rockyou.txt.gz
```

Extract it:

```
sudo gzip -dk /usr/share/wordlists/rockyou.txt.gz
```

**Important:** The hash mode must match the actual hash. A wrong mode will produce misleading results.

# **4. Accessing files from a device**

Priority 3

You should understand SMB, FTP and SSH file transfer.

### **SMB**

Discover SMB:

```
nmap -p139,445 -sV <TARGET>
```

Inspect available shares using authorized credentials:

```
smbclient -L //<TARGET>/ -U <USERNAME>
```

Connect:

```
smbclient //<TARGET>/<SHARE> -U <USERNAME>
```

Inside the SMB session:

```
ls
pwd
cd directory
get filename
exit
```

### **FTP**

```
ftp <TARGET>
```

Inside FTP:

```
ls
pwd
cd directory
get filename
bye
```

### **SSH / SCP**

If SSH credentials are supplied:

```
ssh <USERNAME>@<TARGET>
```

Copy an authorized file:

```
scp <USERNAME>@<TARGET>:/path/to/file .
```

**Remember:** Knowing how to connect, authenticate, navigate and retrieve a file is more important than memorizing dozens of commands.

# **5. Decode hidden messages in images**

Priority 4

This is steganography.

Two tools mentioned in the candidate report are OpenStego and Snow.

## **A. Inspect the image first**

```
file image.png
```

```
exiftool image.png
```

```
strings image.png | less
```

```
binwalk image.png
```

These help identify metadata, embedded strings and unusual file structures.

## **B. Steghide**

Check whether a file contains embedded data:

```
steghide info image.jpg
```

Extract data when you have the legitimate passphrase:

```
steghide extract -sf image.jpg
```

The tool may prompt for the passphrase.

## **C. OpenStego**

Open the graphical application:

```
openstego
```

Look for its data-extraction functionality and supply the relevant image and passphrase if required.

## **D. Snow**

Check installation:

```
which snow
```

Snow is primarily used for hiding or extracting information in whitespace-based text steganography, rather than ordinary image pixel analysis.

Its general extraction syntax is:

```
snow -C stego.txt
```

If a passphrase is required, consult:

```
snow -h
```

Don't confuse Snow with Steghide.

# **6. Vulnerability scanning and CVE identification**

Priority 5

The candidate specifically mentioned OpenVAS.

OpenVAS is part of Greenbone Vulnerability Management (GVM).

### **Step A — Check GVM installation**

```
which gvm-check-setup
which gvm-start
which gvmd
```

Check status:

```
sudo gvm-check-setup
```

If already configured:

```
sudo gvm-start
```

Open the Greenbone web interface, usually:

```
https://127.0.0.1:9392
```

### **Step B — Understand the scanning workflow**

1. **Create Target**
    
    Specify the authorized target IP or hostname.
    
2. **Create Task**
    
    Select the target and appropriate scan configuration.
    
3. **Start Scan**
    
    Allow the scanner to complete.
    
4. **Review Report**
    
    Inspect detected vulnerabilities and evidence.
    
5. **Identify CVE**
    
    Find the associated CVE identifier in the vulnerability details.

### **Step C — Understand CVE versus CWE**

|Term|Meaning|Example|
|---|---|---|
|CVE|Specific publicly identified vulnerability|CVE-2021-44228|
|CWE|Category of software weakness|CWE-79|
|CVSS|Vulnerability severity scoring|9.8|

If the task asks for a CVE, don't submit a CWE number.

Useful references:

- [CVE database](https://www.cve.org/?utm_source=chatgpt.com)
    
- [NIST NVD](https://nvd.nist.gov/?utm_source=chatgpt.com)
    
- [Greenbone documentation](https://greenbone.github.io/docs/?utm_source=chatgpt.com)
    

# **7. Your practical workflow**

Here is the workflow I want you to memorize:

**Target investigation workflow**

**1. Reconnaissance**

Nmap → Identify IP, ports, services and versions

**2. Enumeration**

SMB / FTP / SSH → Identify available information and authorized access

**3. Credential analysis**

Hash identification → Hashcat / John

**4. Evidence analysis**

Steghide / OpenStego / Snow / ExifTool

**5. Vulnerability assessment**

OpenVAS → Findings → CVE identification

# **8. Quick practical test**

Let's check whether you understand the workflow.

**Five-question knowledge check**

Practice

**1****.** **Nmap reports Apache httpd 2.4.58. What information did you identify?**

Operating system
Web server product and version
User password
CVE number

**2****.** **You receive a hash and don't know its format. What should you do first?**

Immediately use MD5 mode
Identify the hash format
Run Nmap
Open Wireshark

**3****.** **You have an authorized SMB share and valid credentials. Which command connects?**

smbclient //TARGET/SHARE -U USER
hashcat -m 0
steghide info
nmap -O

**4****.** **Which tool is suitable for extracting hidden information from an image with a known Steghide passphrase?**

OpenVAS
Steghide
Nmap
Hashcat

**5****.** **A task asks for a CVE identifier. Which is correct?**

CWE-79
CVSS 9.8
CVE-2021-44228
Port 443
Check my answers

## **My final suggestion**

Since your exam is so close, don't spend time installing and configuring OpenVAS from scratch if it isn't already installed. GVM feed synchronization alone can take considerable time.

Instead, make sure your basic tools work:

```
nmap --version
hashcat --version
john --list=formats
steghide --version
tshark --version
```

And keep your notes organized.

**One last thing:** We should add a dedicated `14-mobile-cloud-security.md` and `15-quick-command-index.md` to your repository. Those two will cover the gaps you mentioned earlier.

InshaAllah, let's make every remaining minute count. 🔐