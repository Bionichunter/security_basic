
```
# Whois
whois target.com

# DNS
nslookup target.com
dig target.com ANY
dig target.com MX
dig target.com NS
dig axfr @ns1.target.com target.com      # zone transfer attempt

# Subdomain / email harvesting
theharvester -d target.com -b google,bing,linkedin -l 500

# Recon-ng (modular recon)
recon-ng
  workspaces create target
  marketplace install all
  modules load recon/domains-hosts/hackertarget
  options set SOURCE target.com
  run

# Google dorking (manual, memorize patterns)
site:target.com filetype:pdf
site:target.com inurl:login
intitle:"index of" target.com

# Shodan (web or CLI)
shodan search org:"Target Org"
shodan host <ip>

# Netcraft — web UI only, no CLI (site report lookup)
```


https://www.ipvoid.com/
https://www.ipvoid.com/website-location-finder/
