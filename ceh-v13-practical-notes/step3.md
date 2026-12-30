
# **1. Part 3 — Challenge overview**

| No. | Practical challenge                             | Tools                |
| --- | ----------------------------------------------- | -------------------- |
| 01  | Clickjacking assessment                         | GhostEye             |
| 02  | Nginx version identification                    | Nikto                |
| 03  | FTP credential auditing and flag retrieval      | Nmap, Hydra          |
| 04  | Identify HTTP server                            | WhatWeb              |
| 05  | Identify load-balancing service                 | ldb                  |
| 06  | Identify CMS                                    | WIG                  |
| 07  | WordPress password auditing                     | WPScan               |
| 08  | Parameter tampering                             | Browser / Burp Suite |
| 09  | Linux web application exploitation on port 8080 | Nmap, Java, Python   |
| 10  | Command injection and user enumeration          | Windows CMD          |
| 11  | MD5 hash recovery                               | MD5 / Hashes.com     |
| 12  | HTTP ETag identification                        | curl                 |
| 13  | Web crawling and PNG discovery                  | Web crawler          |
| 14  | XSS assessment                                  | PwnXSS, OWASP ZAP    |
| 15  | SQL injection and database enumeration          | SQLmap               |
| 16  | Session hijacking protocol identification       | Wireshark            |

The author lists 15 main challenge paragraphs, but the first two reconnaissance exercises are separate tasks, making 16 practical activities in total.

# **2. Detailed solutions and commands**

## **Q01 — Clickjacking assessment**

Tool: GhostEye

**Scenario:** Determine whether `www.certifiedhacker.com` is vulnerable to clickjacking.

Clickjacking occurs when a user is tricked into interacting with an embedded or visually disguised webpage.

### **Step 1 — Inspect HTTP security headers**

For a permitted lab target:

```
curl -I https://TARGET/
```

Look for:

```
X-Frame-Options
Content-Security-Policy
```

Relevant protections include:

```
X-Frame-Options: DENY
```

or:

```
X-Frame-Options: SAMEORIGIN
```

A Content Security Policy can also provide protection:

```
Content-Security-Policy: frame-ancestors 'none'
```

### **Step 2 — Examine the application response**

Check whether the response contains effective frame restrictions.

### **Step 3 — Use GhostEye**

The walkthrough names GhostEye but does not give its installation instructions or exact command.

Use its documented interface in your authorized training environment to check frame protections.

**Expected answer:** Yes or No, based on the actual target response.

**Important:** The absence of `X-Frame-Options` alone does not prove vulnerability; inspect `frame-ancestors` as well.

## **Q02 — Identify Nginx version using Nikto**

Tool: Nikto

**Scenario:** Identify the Nginx version used by the web server.

### **Step 1 — Install Nikto**

```
sudo apt update
sudo apt install nikto -y
```

### **Step 2 — Run the HTTP assessment**

```
nikto -h https://TARGET/
```

### **Step 3 — Alternative: curl**

```
curl -sI https://TARGET/
```

Possible response:

```
HTTP/1.1 200 OK
Server: nginx/1.24.0
```

### **Step 4 — Save evidence**

```
nikto -h https://TARGET/ -output nikto-report.txt
```

**Expected answer:** The Nginx version reported by the authorized lab server.

Remember: server headers can be hidden, removed or altered. If the version is not disclosed, don't invent it.

## **Q03 — FTP credential auditing and flag retrieval**

Tools: Nmap, Hydra, FTP

**Scenario:** Find an FTP server in the CEHORG lab network, audit its authentication and retrieve `flag.txt`.

The author provides three possible network ranges:

```
nmap -p 21 172.16.0.0/24

nmap -p 21 10.10.10.0/24

nmap -p 21 192.168.0.0/24
```

These are private address ranges. Only scan the range assigned to your Engage lab.

### **Step 1 — Identify FTP service**

```
nmap -sV -p 21 TARGET_IP
```

### **Step 2 — Inspect FTP configuration**

```
nmap -p 21 --script ftp-anon TARGET_IP
```

Check whether anonymous access is permitted.

### **Step 3 — Credential auditing**

The source provides this Hydra syntax:

```
hydra -L username.txt \
  -P password.txt \
  ftp://TARGET_IP
```

Use it only against the designated Engage FTP server with the provided lab wordlists and authorization. Avoid using the command against public FTP services.

### **Step 4 — Connect to FTP**

```
ftp TARGET_IP
```

After successful authentication:

```
pwd
ls -la
cd <directory>
get flag.txt
bye
```

### **Step 5 — Read the flag**

```
cat flag.txt
```

**Expected answer:** The exact contents of `flag.txt`.

## **Q04 — Identify HTTP server using WhatWeb**

Tool: WhatWeb

**Scenario:** Determine which HTTP server is running on `movies.cehorg.com`.

### **Step 1 — Install**

```
sudo apt install whatweb -y
```

### **Step 2 — Run the scan against the authorized Engage target**

```
whatweb http://TARGET/
```

For HTTPS:

```
whatweb https://TARGET/
```

### **Step 3 — Interpret results**

Example:

```
HTTPServer[nginx]
```

Other possible results include Apache, IIS and LiteSpeed.

**Expected answer:** The HTTP server identified by WhatWeb.

## **Q05 — Identify load-balancing service**

Tool: ldb

**Scenario:** Identify the load-balancing or traffic-proxy service associated with the target.

The source explicitly provides:

```
ldb eccouncil.org
```

And its answer:

Source-provided answer: Cloudflare

However, this is a result reported by the author, not something we have independently verified.

### **Understand the concept**

A reverse proxy or CDN can sit between the client and the origin server.

Useful passive commands for a domain you are assessing:

```
dig NS example.com

dig A example.com

dig AAAA example.com

curl -sI https://example.com
```

Look for DNS and HTTP indicators associated with the provider.

**Expected answer from the walkthrough:** Cloudflare.

## **Q06 — Identify the CMS using WIG**

Tool: WIG

**Scenario:** Identify the Content Management System running on the CEHORG website.

### **Step 1 — Install or clone WIG**

WIG is a web application technology fingerprinting tool.

Repository:

[WIG GitHub repository](https://github.com/jekyc/wig?utm_source=chatgpt.com)

### **Step 2 — Check its help**

```
python3 wig.py -h
```

### **Step 3 — Run against your authorized lab website**

```
python3 wig.py http://TARGET/
```

Use the syntax supported by the installed version.

### **Step 4 — Interpret**

Common CMS technologies:

- WordPress
    
- Joomla
    
- Drupal
    
- Magento
    

**Expected answer:** The CMS fingerprint identified by WIG.

## **Q07 — WordPress password auditing**

Tool: WPScan

**Scenario:** Identify the password of the user Adam in the designated WordPress lab.

The source provides:

```
wpscan --url http://cehorg.com/wp-login.php \
  -U username.txt \
  -P password.txt
```

There is a syntax improvement worth noting.

WPScan expects the WordPress site URL rather than the login endpoint as the base URL.

For an authorized isolated WordPress lab, the general form is:

```
wpscan --url http://LAB_IP/wordpress/ \
  -U username.txt \
  -P password.txt
```

### **Step 1 — Identify WordPress**

```
wpscan --url http://LAB_IP/wordpress/ \
  --detection-mode passive
```

### **Step 2 — Verify the test account**

Confirm that Adam is the supplied lab account.

### **Step 3 — Understand the result**

The lab's credential-auditing result should identify whether the supplied password list contains a valid password.

I won't provide a password-guessing command against the public `cehorg.com` website. Keep authentication testing within your isolated lab or specifically authorized Engage environment.

**Expected answer:** Adam's recovered lab password. The GitHub page does not provide the actual password.

## **Q08 — Parameter tampering: identify user ID 1003**

Tools: Browser Developer Tools / Burp Suite

**Scenario:** The application `movies.cehorg.com` accepts a user ID as a parameter. Find the username associated with ID 1003.

The source provides these credentials from Part 2:

```
Username: Jason
Password: welcome
```

### **Step 1 — Log in to the lab application**

Use the supplied lab credentials.

### **Step 2 — Inspect the application request**

Open browser Developer Tools:

```
F12 → Network → Fetch/XHR
```

Look for a profile request.

An example of a parameterized URL might be:

```
http://LAB_IP/profile?id=1001
```

### **Step 3 — Change the parameter**

In your lab session, change:

```
id=1001
```

to:

```
id=1003
```

### **Step 4 — Inspect the response**

Look for the username in the response body.

You can also use Burp Suite Community:

1. Configure browser proxy.
    
2. Intercept the profile request.
    
3. Send it to Repeater.
    
4. Change the ID parameter.
    
5. Inspect the response.
    

**Expected answer:** The username associated with ID 1003.

**Security lesson:** Server-side authorization must verify that the authenticated user is permitted to access the requested record. Hiding or changing an ID is not access control.

## **Q09 — Exploit vulnerable web application on port 8080**

Tools: Nmap, Java JDK, Python, Netcat

**Scenario:** Discover a vulnerable web application on a Linux server, validate the vulnerability in the Engage lab, and retrieve `RootFlag.txt`.

The author provides three possible network ranges:

```
nmap -p 8080 172.16.0.0/24

nmap -p 8080 10.10.10.0/24

nmap -p 8080 192.168.0.0/24
```

### **Step 1 — Identify the actual lab target**

Once the assigned lab range is known:

```
nmap -sV -p 8080 TARGET_IP
```

### **Step 2 — Inspect the web application**

```
curl -I http://TARGET_IP:8080/

whatweb http://TARGET_IP:8080/
```

Record the application framework and version, if disclosed.

### **Step 3 — Prepare Java**

The walkthrough specifies JDK 8u202.

The author extracts it using:

```
tar -xf jdk-8u202-linux-x64.tar.gz
```

I recommend keeping the JDK in a dedicated lab directory rather than placing it under `/usr/bin`.

Check:

```
java -version

javac -version
```

### **Step 4 — Understand the PoC requirements**

The source instructs you to update three Java executable paths inside `poc.py`.

The original path is:

```
jdk1.8.0_20/bin/java
```

The author's replacement is:

```
/usr/bin/jdk1.8.0_202/bin/java
```

Note that the original directory name and the replacement version differ.

### **Step 5 — Understand the reverse connection**

The source uses a Netcat listener on port 9001.

```
nc -lvnp 9001
```

It then describes generating an application-specific payload.

I can help you validate the Java environment, understand the vulnerability, inspect the PoC and troubleshoot your Engage lab, but I won't reproduce a reverse-shell exploitation payload for an unspecified remote service.

### **Step 6 — Verify successful lab access**

If the authorized exercise provides a shell, establish your identity:

```
whoami

id

hostname

pwd
```

Locate the requested flag:

```
find / -name RootFlag.txt 2>/dev/null
```

Read it:

```
cat /path/to/RootFlag.txt
```

**Expected answer:** The exact contents of `RootFlag.txt`.

## **Q10 — Command injection and Windows user enumeration**

Tool: Windows CMD

**Scenario:** Examine the authorized Windows machine at `10.10.10.25` and determine the number of user accounts, excluding Administrator and Guest.

The author gives:

```
| net user
```

### **Step 1 — Run the command**

```
net user
```

This displays local user accounts.

### **Step 2 — Count accounts**

Example output:

```
Administrator
Guest
Adam
Jason
John
```

In this example:

- Total accounts: 5
    
- Exclude Administrator: 1
    
- Exclude Guest: 1
    
- Remaining accounts: 3
    

### **Step 3 — PowerShell alternative**

```
Get-LocalUser |
Where-Object {
    $_.Name -notin @("Administrator","Guest")
} |
Measure-Object
```

To list the remaining users:

```
Get-LocalUser |
Where-Object {
    $_.Name -notin @("Administrator","Guest")
} |
Select-Object Name,Enabled
```

**Expected answer:** Number of accounts excluding Administrator and Guest.

The `| net user` syntax in the source is intended for the command-injection input context; `net user` is the actual Windows command.

## **Q11 — Recover an MD5 hash**

Tools: CMD, Hashes.com, John the Ripper

**Scenario:** The file `Hash.txt` has been uploaded through DVWA.

The author supplies:

```
Username: admin
Password: password
```

File location:

```
C:\wamp64\www\DVWA\hackable\uploads\Hash.txt
```

### **Step 1 — Access the authorized lab server**

Use the supplied DVWA credentials.

### **Step 2 — Read the hash file**

The source explicitly suggests:

```
type C:\wamp64\www\DVWA\hackable\uploads\Hash.txt
```

### **Step 3 — Identify the hash**

A typical MD5 hash contains 32 hexadecimal characters.

For example:

```
5f4dcc3b5aa765d61d8327deb882cf99
```

### **Step 4 — Recover it locally**

Save the hash:

```
echo 'HASH_VALUE' > hash.txt
```

Use John:

```
john --format=Raw-MD5 \
  --wordlist=/usr/share/wordlists/rockyou.txt \
  hash.txt
```

Display the recovered result:

```
john --show --format=Raw-MD5 hash.txt
```

Alternatively, the author suggests:

[Hashes.com hash lookup](https://hashes.com/en/decrypt/hash?utm_source=chatgpt.com)

### **Step 5 — Understand the result**

The answer must be the original plaintext message, not the hash itself.

**Security lesson:** MD5 is unsuitable for password storage. Use a dedicated password hashing algorithm such as Argon2id, bcrypt or scrypt with appropriate parameters and salts.

## **Q12 — HTTP Banner Grabbing and ETag**

**Scenario:** Find the HTTP ETag of the Movies application.

ETag is an HTTP response header used for resource validation and caching.

### **Step 1 — Request the HTTP headers**

For an authorized lab application:

```
curl -sI http://LAB_HOST/
```

Or:

```
curl -sI https://LAB_HOST/
```

### **Step 2 — Extract ETag**

```
curl -sI https://LAB_HOST/ |
grep -i '^etag:'
```

Example:

```
ETag: "abc123-4567"
```

### **Step 3 — Save evidence**

```
curl -sI https://LAB_HOST/ \
  -o response-headers.txt
```

**Expected answer:** The actual ETag value returned by the lab application.

Note: ETags can differ by resource and response representation. Use the exact resource requested in the challenge.

## **Q13 — Web crawling and count live PNG files**

**Scenario:** Find the number of live PNG files in the Movies application's `images` folder.

### **Step 1 — Identify the images directory**

Inspect the application HTML and links using browser Developer Tools.

### **Step 2 — Crawl the authorized lab application**

You can use a crawler such as Katana.

Installation:

[Katana documentation and installation](https://github.com/projectdiscovery/katana?utm_source=chatgpt.com)

Example:

```
katana -u https://LAB_HOST/ -d 3 -silent
```

### **Step 3 — Filter PNG files**

```
katana -u https://LAB_HOST/ -d 3 -silent |
grep -Ei '/images/.*\.png([?#].*)?$'
```

### **Step 4 — Count unique URLs**

```
katana -u https://LAB_HOST/ -d 3 -silent |
grep -Ei '/images/.*\.png([?#].*)?$' |
sort -u |
wc -l
```

### **Step 5 — Verify that the files are live**

A discovered link does not necessarily mean the resource exists.

For each candidate URL, check its HTTP response:

```
curl -s -o /dev/null -w '%{http_code}\n' \
  "https://LAB_HOST/images/example.png"
```

**Expected answer:** The number of unique, reachable PNG files in the specified images directory.

The GitHub page does not provide the numerical answer.

## **Q14 — XSS vulnerability assessment**

Tools: PwnXSS, OWASP ZAP

**Scenario:** Determine whether the web application is vulnerable to Cross-Site Scripting.

The author provides the answer:

Source-provided answer: NO

### **Step 1 — Understand XSS**

There are three common categories:

- Reflected XSS
    
- Stored XSS
    
- DOM-based XSS
    

### **Step 2 — Inspect response headers and application behavior**

For an authorized lab target:

```
curl -sI https://LAB_HOST/
```

Look for Content Security Policy.

### **Step 3 — Use OWASP ZAP**

[OWASP ZAP official website](https://www.zaproxy.org/?utm_source=chatgpt.com)

1. Launch ZAP.
    
2. Configure the browser proxy.
    
3. Open your lab application.
    
4. Browse the application's pages.
    
5. Inspect reflected parameters and form inputs.
    
6. Review ZAP's passive findings.
    
7. Perform active tests only against your authorized lab.
    

### **Step 4 — PwnXSS**

The walkthrough mentions:

```
python3 pwnxss.py -u http://www.cehorg.com
```

This is a scanner invocation, not proof of a vulnerability. I recommend using the tool only against your own test application or designated training target.

**Expected answer according to the source:** `No`.

Remember: a scanner reporting no finding does not establish that an application is completely free of XSS vulnerabilities.

## **Q15 — SQL Injection and database user enumeration**

Tool: SQLmap

**Scenario:** Determine the number of users in the Movies application's database using the supplied Jason/welcome lab credentials.

The author identifies the database as:

```
moviescope
```

And the table as:

```
UserProfile
```

### **Step 1 — Install SQLmap**

```
sudo apt update
sudo apt install sqlmap -y
```

Verify:

```
sqlmap --version
```

### **Step 2 — Understand the injection point**

The walkthrough's example uses a URL parameter:

```
/view?id=123
```

The actual Engage application may use a different URL and session cookie. You must capture the real request from your authorized lab browser session.

### **Step 3 — Understand database enumeration**

The author provides these SQLmap options:

|Option|Purpose|
|---|---|
|`--dbs`|Enumerate databases|
|`-D DATABASE`|Select database|
|`--tables`|Enumerate tables|
|`-T TABLE`|Select table|
|`--count`|Count records|
|`--dump`|Retrieve table records|

For a deliberately vulnerable local DVWA lab, you can practice enumeration with:

```
sqlmap -u "http://127.0.0.1/DVWA/vulnerabilities/sqli/?id=1&Submit=Submit" \
  --cookie="PHPSESSID=YOUR_LAB_SESSION; security=low" \
  --dbs
```

Then, using the discovered database:

```
sqlmap -u "http://127.0.0.1/DVWA/vulnerabilities/sqli/?id=1&Submit=Submit" \
  --cookie="PHPSESSID=YOUR_LAB_SESSION; security=low" \
  -D DATABASE_NAME \
  --tables
```

For the Engage challenge, the intended operation is to count records in `moviescope.UserProfile`, not necessarily dump every user's information.

I would avoid using the GitHub page's hardcoded cookie or its `sometestdb.to` example directly: these are illustrative values, not verified current Engage session information. Use only the actual authorized lab request.

### **Step 4 — Understand the result**

If SQLmap reports:

```
COUNT: 25
```

Then the answer would be 25 users.

**Expected answer:** The actual record count in `moviescope.UserProfile`.

The source does not provide that count.

## **Q16 — Session hijacking protocol identification**

This is repeated from Part 2.

**Scenario:** Analyze:

```
C:\Users\Admin\Documents\sniffsession.pcap
```

On EH Workstation – 2.

### **Step 1 — Open Wireshark**

```
wireshark sniffsession.pcap
```

### **Step 2 — Examine protocol hierarchy**

Navigate:

```
Statistics → Protocol Hierarchy
```

### **Step 3 — Inspect ARP**

```
arp
```

Look for suspicious ARP replies and IP-to-MAC mappings.

### **Step 4 — Inspect relevant packets**

```
tshark -r sniffsession.pcap \
  -Y arp \
  -T fields \
  -e frame.number \
  -e arp.src.proto_ipv4 \
  -e arp.src.hw_mac \
  -e arp.dst.proto_ipv4
```

**Expected answer:** Identify the actual protocol used in the captured sniffing activity. Do not assume ARP without examining the capture.

# **3. Part 3 — Answers we can currently establish**

Here is the answer sheet for your knowledge base.

|Challenge|Answer|Status|
|---|---|---|
|Q01 Clickjacking|Requires lab assessment|Pending|
|Q02 Nginx version|Requires HTTP evidence|Pending|
|Q03 FTP flag|Requires lab access|Pending|
|Q04 HTTP server|Requires fingerprint|Pending|
|Q05 Load balancing|Cloudflare|Source answer|
|Q06 CMS|Requires fingerprint|Pending|
|Q07 Adam password|Requires lab authentication audit|Pending|
|Q08 User ID 1003|Requires application response|Pending|
|Q09 RootFlag.txt|Requires lab execution|Pending|
|Q10 User count|Requires Windows output|Pending|
|Q11 MD5 message|Requires Hash.txt|Pending|
|Q12 ETag|Requires HTTP response|Pending|
|Q13 PNG count|Requires crawling|Pending|
|Q14 XSS|No|Source answer|
|Q15 Database user count|Requires database evidence|Pending|
|Q16 Session protocol|Requires PCAP analysis|Pending|

# **4. Important commands to add to your Obsidian notes**

I would add a dedicated `Web-Application-Recon.md` file.

|Tool|Command / purpose|
|---|---|
|Nikto|`nikto -h http://LAB_HOST/`|
|WhatWeb|`whatweb http://LAB_HOST/`|
|Nmap|`nmap -sV -p 21,80,443,8080 LAB_IP`|
|WPScan|`wpscan --url http://LAB_HOST/`|
|WIG|`python3 wig.py http://LAB_HOST/`|
|curl|`curl -sI http://LAB_HOST/`|
|Hydra|Authorized FTP credential auditing|
|SQLmap|Local DVWA database enumeration|
|Katana|`katana -u http://LAB_HOST/ -d 3`|
|ZAP|Web application security assessment|

# **5. My assessment of Part 3**

**What Part 3 teaches you**

Web reconnaissance

Strong

Authentication testing

Strong

Web application vulnerabilities

Strong

Command injection

Useful

SQL injection

Strong

Forensics

Some overlap

One weakness in the walkthrough is that it sometimes provides commands without explaining the expected output, and some examples contain placeholder or mismatched target URLs. We should correct those in your personal notes rather than copy them blindly.

# **6. Next step: build your Part 3 answer workbook**

I recommend combining Parts 2 and 3 into one searchable knowledge base, with separate sections for:

- Reconnaissance and fingerprinting
    
- FTP and password auditing
    
- Web application vulnerabilities
    
- SQL injection
    
- Windows and Linux exploitation
    
- PCAP and network forensics
    
- Answer and evidence sheets
    

**I would particularly like you to upload the actual Engage lab files** when available: `Hash.txt`, `movies.pcapng`, the FTP evidence, and the application screenshots or responses. Then we can determine the real answers rather than guessing.

We can also turn each exercise into a reusable Obsidian Markdown note, with tested commands, expected output, troubleshooting and a final answer field.

That will make your CEH preparation much more valuable than simply collecting commands. 🔐