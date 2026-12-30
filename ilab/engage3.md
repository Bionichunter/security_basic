1. CEHORG suspects of a possible session hijacking attack on a machine in its network. The organisation has retained the network traffic data for the session at C:\Users\Admin\Documents in the EH Workstation – 2 as sniffsession.pcap. You have been assigned a task to perform an analysis and find out the protocol that has been used for sniffing on its network. (Format: AAA)

Years:`ARP`

2. You have been assigned a task to perform a clickjacking test on [www.certifiedhacker.com](http://www.certifiedhacker.com/) that the CEHORG members widely use. Find out whether the site is vulnerable to clickjacking. (Format: Aaa)

Years:`Yes`

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled.png)

3. Perform an HTTP-recon on [www.certifiedhacker.com](http://www.certifiedhacker.com/) and find out the version of Nginx used by the web server. (Format: N.NN.N)

Years:`1.21.6`

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%201.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%201.png)

4. An FTP site is hosted on a machine in the CEHORG network. Crack the FTP credentials, obtain the “flag.txt” file and determine the content in the file. (Format: Aaaaaaa*AAA)

Years:`Secrets@FTP`

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%202.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%202.png)

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%203.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%203.png)

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%204.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%204.png)

5. Perform Banner grabbing on the web application [movies.cehorg.com](http://movies.cehorg.com/) and find out the ETag of the respective target machine. (Format: "NaNNNNNaaaNaaNN*N")

Years:`"8d13646dbb9bd61:0”`

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%205.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%205.png)

6. Identify the Content Management System used by [www.cehorg.com](http://www.cehorg.com/). (Format: AaaaAaaaa)

Years:`WordPress`

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%206.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%206.png)

7. Perform web application reconnaissance on [movies.cehorg.com](http://movies.cehorg.com/) and find out the HTTP server used by the web application. (Format: Aaaaaaaaa-AAA/NN.N)

Years:`Microsoft-IIS/10.0`

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%207.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%207.png)

8. Perform Web Crawling on the web application [movies.cehorg.com](http://movies.cehorg.com/) and identify the number of live png files in images folder. (Format: N)

Years:`6`

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%208.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%208.png)

9. Identify the load balancing service used by [eccouncil.org](http://eccouncil.org/). (Format: aaaaaaaaaa)

Years:`cloudflare`

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%209.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%209.png)

10. Perform a bruteforce attack on [www.cehorg.com](http://www.cehorg.com/) and find the password of user adam. (Format: aaaaaaNNNN)

Years:`orange1234`

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2010.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2010.png)

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2011.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2011.png)

11. Perform parameter tampering on [movies.cehorg.com](http://movies.cehorg.com/) and find out the user for id 1003. (Format: Aaaaa)

Years:`Linda`

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2012.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2012.png)

12. Perform a SQL Injection attack on [movies.cehorg.com](http://movies.cehorg.com/) and find out the number of users available in the database. Use Jason/welcome as login credentials.

Years:`9`

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2013.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2013.png)

13. Perform XSS vulnerability test on [www.cehorg.com](http://www.cehorg.com/) and identify whether the application is vulnerable to attack or not. (Yes/No). (Format: Aa)

Years:`No`

14. Perform command injection attack on 10.10.10.25 and find out how many user accounts are registered with the machine. Note: Exclude admin/Guest user (Format: N)

Years:`8`

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2014.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2014.png)

15. A file named Hash.txt has been uploaded through DVWA ([http://10.10.10.25:8080/DVWA](http://10.10.10.25:8080/DVWA)). The file is located in the directory mentioned below. Access the file and crack the MD5 hash to reveal the original message; enter the content after cracking the hash. You can log into the DVWA using the following credentials. Note: Username- admin; Password- password Path: C:\wamp64\www\DVWA\hackable\uploads\Hash.txt Hint: Use “type” command to view the file. Use the following link to decrypt the hash- [https://hashes.com/en/decrypt/hash](https://hashes.com/en/decrypt/hash) (Format: Aa*aaNa)

Ans: `Cr@ck3d`

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2015.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2015.png)

16. You have identified a vulnerable web application on a Linux server at port 8080. Exploit the web application vulnerability, gain access to the server and enter the content of RootFlag.txt as the answer. (Format: Aa*aaNNNN)

Ans: `Ch@mp2022`

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2016.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2016.png)

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2017.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2017.png)

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2018.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2018.png)

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2019.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2019.png)

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2020.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2020.png)

[![](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2021.png)](https://conflick0.github.io/CEH/ceh_engage/03_engage/Untitled%2021.png)