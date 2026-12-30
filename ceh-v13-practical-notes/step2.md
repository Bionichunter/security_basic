## Stage 1 — Scanning & identifying a version

```
nmap -sV -sC -p- target                 # full port + version + default scripts
nmap -sV --version-intensity 9 target   # force deeper version probing if banner is vague
```

If the question asks for a specific service's version (e.g. "what version of vsftpd is running"), `-sV` banner grab is usually enough. If Nmap gives a range or is unsure, confirm manually:

```
nc target 21          # banner grab directly, e.g. FTP/SMTP/SSH often reply with version on connect
curl -I http://target # HTTP headers often reveal server + version
```

## Stage 2 — Finding user credentials

Depends on what's exposed. Check in this order:

```
# Files/shares that might contain creds
smbclient -L //target -N
smbclient //target/share -N
ftp target                              # anonymous login attempt
searchsploit <service name>             # check if default creds are a known issue

# If you already have any foothold/shell, hunt locally
find / -iname "*.txt" -newer /etc/hostname 2>/dev/null
grep -r "password" /var/www /home /opt 2>/dev/null
cat /etc/passwd                         # usernames, not passwords, but useful
```

If it's a brute-force scenario:

```
hydra -l <known_user> -P /usr/share/wordlists/rockyou.txt target ssh
```

## Stage 3 — Accessing the file from their device

Once you have credentials, pivot into the service that matches them:

```
ssh user@target
ftp user@target
smbclient //target/share -U user
```

Then pull the file off:

```
get filename.txt          # inside ftp/smb session
scp user@target:/path/file.txt .
```

## Stage 4 — Decoding an encrypted/hashed secret

**If it's a hash** (you already found this one):

```
hashid <hash>                          # identify hash type first
hashcat -m <mode> -a 0 hash.txt /usr/share/wordlists/rockyou.txt
hashcat -m <mode> --show hash.txt      # after cracking, pull plaintext back out
```

Common modes: `0` = MD5, `100` = SHA1, `1000` = NTLM, `1800` = sha512crypt.

**If it's steganography in an image** (you used OpenStego/Snow — add these, matches your category 17 file):

```
# OpenStego
openstego extract -sf image.png -xf output.txt -p password

# Snow (whitespace steganography, usually .txt files)
snow -C -p password secret.txt          # check/extract hidden message

# Always run these first regardless, cheap and fast:
binwalk image.jpg
binwalk -e image.jpg
exiftool image.jpg
steghide extract -sf image.jpg          # try empty passphrase first, then found creds
strings image.jpg | less
```

## Stage 5 — Finding the CVE number (not CWE)

You already nailed the tool — **OpenVAS**:

```
# Via OpenVAS web console:
# 1. Configuration -> Targets -> add target IP
# 2. Scans -> Tasks -> New Task -> select target -> Full and Fast scan
# 3. Results -> expand vulnerability -> CVE field shown explicitly, separate from CWE
```

Backup/cross-check if OpenVAS is slow or unavailable:

```
nmap --script vuln target             # some NSE scripts report CVE directly
searchsploit <service> <version>       # EDB entries often list CVE in the title/metadata
```

**Watch the CVE vs CWE trap** — CVE is the specific vulnerability instance (`CVE-2021-XXXXX`), CWE is the general weakness category (`CWE-79` = XSS as a class). The exam is testing whether you read the OpenVAS output carefully, not whether you know the difference in theory.

---

### Add to your folder structure

Create one more file, `00-exam-flow.md`, with just this chain order (scan → creds → access → decode → CVE) plus the OpenStego/Snow commands folded into `17-cryptography.md`. That gives you a sequential runbook to follow under time pressure instead of jumping between 17 category files mid-exam.

Want me to update that cryptography file to include OpenStego and Snow now, formatted the same way as the others?