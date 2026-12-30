**Tool:** VeraCrypt.

Check installation:

```
veracrypt --version
```

List available volumes:

```
veracrypt -t -l
```

Inspect a supplied container's file type:

```
file container.hc
```

Mounting an authorized volume:

```
veracrypt -t --mount container.hc /mnt/veracrypt
```

Unmount:

```
veracrypt -t -d /mnt/veracrypt
```

You need the legitimate volume password/keyfile to decrypt it.