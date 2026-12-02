# ip, ping e traceroute

📺 [il video su YouTube](https://www.youtube.com/watch?v=kh51_akF0VA) · 📝 [l'articolo su www.thelinuxnerd.it](https://www.thelinuxnerd.it/gnu-linux-esplorare-la-rete-con-ip-ping-e-traceroute/)

Indirizzi, interfacce, tabella di routing e vicini si leggono con `ip` ( pacchetto `iproute2` ),
il viaggio dei pacchetti con `ping` e `traceroute`. Al posto di `eth0` mettete il nome della
vostra interfaccia ( per esempio `wlp2s0` o `enp3s0` ).

## esempio #1
Gli indirizzi di tutte le interfacce ( `lo` è il loopback, 127.0.0.1 ):

```
ip addr
```

## esempio #2
Una sola interfaccia:

```
ip addr show eth0
```

## esempio #3
La versione compatta, una riga per interfaccia, e le sole interfacce con lo stato UP/DOWN:

```
ip -br addr
ip -br link
```

## esempio #4
La tabella di routing: `default via` è il router, il gateway; vince sempre la regola più specifica:

```
ip route
```

## esempio #5
Che strada fa un pacchetto verso un indirizzo esterno ( passa dal router ) e verso uno della rete locale ( diretto ):

```
ip route get 1.1.1.1
ip route get 10.0.2.2
```

## esempio #6
I vicini della rete locale, la tabella ARP con i MAC address:

```
ip neigh
```

## esempio #7
Tre pacchetti e le statistiche: `ttl` sono i salti rimasti, `time` la latenza:

```
ping -c 3 1.1.1.1
```

## esempio #8
La strada salto per salto; `-n` niente nomi, `-q 1` un pacchetto solo per salto:

```
sudo apt install traceroute
traceroute 1.1.1.1
traceroute -n -q 1 1.1.1.1
```

## esempio #9
Se traceroute non c'è, tracepath fa la stessa cosa:

```
tracepath -n 1.1.1.1
```

## esempio #10
I comandi vecchi del pacchetto net-tools, ancora nelle guide datate:

```
man ifconfig
man route
```
