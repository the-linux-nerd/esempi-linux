# qemu

📺 [il video su YouTube](https://www.youtube.com/watch?v=su0yByMZbAY) · 📝 [l'articolo su www.thelinuxnerd.it](https://www.thelinuxnerd.it/gnu-linux-macchine-virtuali-con-qemu/)

## installazione

```
sudo apt install qemu-system-x86 qemu-utils
```
l'ISO del sistema da installare (qui Arch Linux) si scarica a parte dal sito della distribuzione.

## creazione del disco virtuale

```
qemu-img create -f qcow2 disk.qcow 10G
```

## installazione del sistema

```
qemu-system-x86_64 -m 1024 -drive file=disk.qcow,format=qcow2 -cdrom ~/Scaricati/archlinux-x86_64.iso
```

## liberare il mouse

```
CTRL + ALT + g
```
## lanciare la macchina con il networking

```
qemu-system-x86_64 -m 1024 -netdev user,id=eth0 -device virtio-net,netdev=eth0 -drive file=disk.qcow,format=qcow2 -cdrom ~/Scaricati/debian-12.10.0-amd64-netinst.iso
```

# link-o-grafia
- https://gist.github.com/extremecoders-re/e8fd8a67a515fee0c873dcafc81d811c
- https://wiki.qemu.org/Documentation/Networking
