
1. You are performing reconnaissance for CEHORG and has been assigned a task to find out the physical location of one of their webservers hosting [www.certifiedhacker.com](http://www.certifiedhacker.com/). What are the GEO Coordinates of the webserver? Note: Provide answer as Latitude, Longitude. (Format: NN.NNN, *NN.NNN)

Years:`37.751, -97.822`

```bash
https://www.ipvoid.com/ip-geolocation/
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled.png)

2. Identify if the website [www.certifiedhacker.com](http://www.certifiedhacker.com/) allows DNS zone transfer. (Yes/No) (Format: Aa)

Years:`No`

### you

```bash
dig NS www.certifiedhackr.com
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%201.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%201.png)

```bash
dig axfr www.certifiedhacker.com @ns1.bluehost.com
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%202.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%202.png)

### nslookup

```bash
nslookup -type=ns www.certifiedhacker.com
nslookup
server ns1.bluehost.com
ls -d www.certifiedhacker.com
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%203.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%203.png)

3. Identify the number of live machines in 172.16.0.0/24 subnet. (Format: N)

Years:`3`

```bash
nmap -sn 172.16.0.0/24 --min-rate=5000
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%204.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%204.png)

4. Find the IP address of the machine which has port 21 open. Note: Target network 172.16.0.0/24 (Format: NNN.NN.N.NN)

Years:`172.16.0.12`

```bash
nmap -p 21 172.16.0.11,12,21 --min-rate=5000
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%205.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%205.png)

5. Find the IP address of the Domain Controller machine in 10.10.10.0/24. (Format: NN.NN.NN.NN)

Years:`10.10.10.25`

```bash
nmap -F 10.10.10.0/24 --min-rate=5000
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%206.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%206.png)

6. Perform a host discovery scanning and identify the NetBIOS name of the host at 10.10.10.25. (Format: AAAAAAAAA)

Years:`ADMINDEPT`

```bash
nmap -p 445 -sC -sV 10.10.10.25 --min-rate=5000
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%207.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%207.png)

7. Perform an intense scan on 10.10.10.25 and find out the FQDN of the machine in the network. (Format: AaaaaAaaa.AAAAAA.aaa)

Years:`AdminDept.CEHORG.com`

```bash
nmap -p 445 -sC -sV 10.10.10.25 --min-rate=5000
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%207.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%207.png)

8. What is the DNS Computer Name of the Domain Controller? (Format: AaaaaAaaa.AAAAAA.aaa)

Years:`AdminDept.CEHORG.com`

```bash
nmap -p 3389 -sC -sV 10.10.10.25 --min-rate=5000
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%208.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%208.png)

9. While performing a security assessment against the CEHORG network, you came to know that one machine in the network is running OpenSSH and is vulnerable. Identify the version of the OpenSSH running on the machine. Note: Target network 192.168.0.0/24. (Format: N.NaN)

Years:`8.9p1`

```bash
nmap -p 22 192.168.0.0/24 -sV --min-rate=5000
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%209.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%209.png)

10. During a security assessment, it was found that a server was hosting a website that was susceptible to blind SQL injection attacks. Further investigation revealed that the underlying database management system of the site was MySQL. Determine the machine OS that hosted the database. (Format: Aaaaaa)

Years:`Ubuntu`

```bash
nmap -F 192.168.0.51,55 --min-rate=5000 -sV
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2010.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2010.png)

11. Perform LDAP enumeration on the target network and find out how many user accounts are associated with the domain. (Format: N)

Years:`8`

### enum4linux

```bash
enum4linux -U 10.10.10.25
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2011.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2011.png)

### nmap

```bash
nmap -p 389 --script ldap-search --script-args 'ldap.username="dc=CEHORG,dc=com",ldap.password=,
ldap.qfilter=users,ldap.attrib=sAMAccountName' 10.10.10.25
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2012.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2012.png)

12. Perform an LDAP Search on the Domain Controller machine and find out the version of the LDAP protocol. (Format: AAAAaN)

Years:`LDAPv3`

```bash
nmap -p389 -sV 10.10.10.25 --min-rate=5000 --script=ldap-rootdse
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2013.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2013.png)

13. What is the IP address of the machine that has NFS service enabled? Note: Target network 192.168.0.0/24. (Format: NNN.NNN.N.NN)

Years:`192.168.0.51`

```bash
nmap -p111 192.168.0.51,55 --min-rate=5000
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2014.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2014.png)

14. Perform a DNS enumeration on [www.certifiedhacker.com](http://www.certifiedhacker.com/) and find out the name servers used by the domain. (Format: aaN.aaaaaaaa.aaa, aaN.aaaaaaaa.aaa)

Years:`ns1.bluehost.com, ns2.bluehost.com`

```bash
dig ns www.certifiedjacker.com
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2015.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2015.png)

15. Find the IP address of the machine running SMTP service on the 192.168.0.0/24 network. (Format: NNN.NNN.N.NN)

Years :`192.168.0.51`

```bash
nmap -p25 192.168.0.0/24 --min-rate=5000
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2016.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2016.png)

16. Perform an SMB Enumeration on 192.168.0.51 and check whether the Message signing feature is enabled or disabled. Give your response as Yes/No. (Format: Aaa)

Years:`Yes`

```bash
nmap -p 445 -sC -sV 10.10.10.25 --min-rate=5000
```

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%207.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%207.png)

17. Perform a vulnerability research on CVE-2022-30171 and find out the base score and impact of the vulnerability. (Format: N.N Aaaaaa)

Years:`5.5 Medium`

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2017.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2017.png)

18. Perform vulnerability scanning for the domain controller using OpenVAS and identify the number of vulnerabilities with severity level as "medium". (Format: N)

Years:`3`

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2018.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2018.png)

19. Perform vulnerability scanning for the webserver hosting [movies.cehorg.com](http://movies.cehorg.com/) using OpenVAS and identify the severity level of RPC vulnerability. (Format: N)

Years:`5`

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2019.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2019.png)

20. Perform vulnerability scanning for the Linux host in the 172.16.0.0/24 network using OpenVAS and find the number of vulnerabilities with severity level as medium. (Format: N)

Years:`7`

[![](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2020.png)](https://conflick0.github.io/CEH/ceh_engage/01_engage/Untitled%2020.png)