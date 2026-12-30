

```
# hping3 flood (lab-only, authorized target)
hping3 -S --flood -V target
hping3 --flood -S -p 80 target
hping3 --udp --flood target

# Slowloris-style (if tool provided in lab)
slowloris target -p 80

# LOIC — Windows GUI tool, conceptual/low likelihood in practical
```