# riseup

📺 [il video su YouTube](https://www.youtube.com/watch?v=HqkU3lXG5i0) · 📝 [l'articolo su www.thelinuxnerd.it](https://www.thelinuxnerd.it/gnu-linux-navigare-anonimi-con-riseup-vpn/)

## installazione

```
sudo apt update
sudo apt install riseup-vpn curl iproute2 gnupg
```

RiseupVPN è la VPN gratuita del collettivo Riseup: non chiede account e si regge sulle donazioni.
Qui la si accende e si controlla dal terminale che tutto il traffico passi dal tunnel. Gli stessi controlli valgono per qualsiasi altra VPN.

⚠ A dicembre 2026 il pacchetto `riseup-vpn` 0.25.8 di Debian contiene un certificato scaduto il 2 novembre e può non collegarsi: vedi il [bug #1156740](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1156740) e lo [stato del servizio](https://riseupstatus.net/issues/2026-11-04-vpn-outage/).

## esempio #1
Prima di accendere la VPN, segnarsi l'indirizzo IP pubblico, le rotte e il DNS:

```
curl -s https://ifconfig.co/json
ip route
cat /etc/resolv.conf
```

## esempio #2
Avviare il programma in background, poi accendere la VPN dalla sua finestra:

```
riseup-vpn &
```

## esempio #3
Controllare di essere in full tunnel. Le rotte `0.0.0.0/1` e `128.0.0.0/1` devono passare da `tun0`; verso internet, fuori resta solo quella per il server della VPN:

```
ip route
ip addr show tun0
```

## esempio #4
Controllare che non ci sia un DNS leak. Il primo `nameserver` deve essere quello del tunnel:

```
cat /etc/resolv.conf
```

## esempio #5
Commentare temporaneamente il DNS di prima ( qui `9.9.9.9`, mettete il vostro ):

```
sudo sed -i 's/^nameserver 9.9.9.9/# &/' /etc/resolv.conf
```

Per rimetterlo a posto:

```
sudo sed -i 's/^# nameserver/nameserver/' /etc/resolv.conf
```

## esempio #6
Controllare che non esca traffico IPv6. Se non risponde nulla va bene:

```
curl -6 -s https://ifconfig.co
```

## esempio #7
Rifare la prima domanda: l'indirizzo deve essere cambiato.

```
curl -s https://ifconfig.co/json
```

## esempio #8
Verificare il warrant canary di Riseup: si scarica il blocco firmato, si prende la chiave pubblica e si controlla la firma.

```
curl -s https://riseup.net/canary | sed -n '/BEGIN PGP SIGNED/,/END PGP SIGNATURE/p' > canary.asc
gpg --keyserver hkps://keys.openpgp.org --recv-keys 4E0791268F7C67EABE88F1B03043E2B7139A768E
gpg --verify canary.asc
cat canary.asc
```

L'avviso sulla chiave non certificata è normale: si confronta l'impronta con quella pubblicata su [riseup.net/canary](https://riseup.net/canary).
