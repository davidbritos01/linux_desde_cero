# 01 · DNS con BIND9 (primario y secundario en Debian)

Carrusel para el canal de Instagram de **Linux desde cero**.

## Contenido
- `png/`: las 8 láminas (1080x1350).
- `carrusel-dns-bind9.html`: fuente de las láminas, con el guion de cada una.
- `configs/primary` y `configs/secondary`: configuraciones listas para copiar.

## Escenario
| Rol | Host | IP |
|-----|------|----|
| Servidor primario | ns1.ejemplo.lan | 192.168.1.10 |
| Servidor secundario | ns2.ejemplo.lan | 192.168.1.11 |
| Web de ejemplo | www.ejemplo.lan | 192.168.1.20 |

Probado en la sintaxis de BIND9 en su ultima versión estable (En mi caso voy a utilizar Debian 13).
Verifica en un laboratorio antes de usarlo en producción.
Descarga el repositorio para poder copiar los comandos sugeridos.
Configura una dirección IP estática en ambos servidores.
Configura los archivos /etc/hostname /etc/hosts

## Pasos rápidos
```bash
# En ambos servidores
sudo apt update && sudo apt install bind9 bind9-utils dnsutils

# Servidor primario
sudo mkdir /etc/bind/zones
sudo cp configs/primary/db.ejemplo.lan /etc/bind/zones/
sudo cp configs/primary/named.conf.options /etc/bind/
sudo cp configs/primary/named.conf.local /etc/bind/
sudo named-checkconf
sudo named-checkzone ejemplo.lan /etc/bind/zones/db.ejemplo.lan
sudo systemctl restart bind9

# Servidor secundario
sudo cp configs/secondary/named.conf.options /etc/bind/
sudo cp configs/secondary/named.conf.local /etc/bind/
sudo named-checkconf
sudo systemctl restart bind9
```

## Verificación
```bash
dig @192.168.1.10 www.ejemplo.lan +short
dig @192.168.1.11 www.ejemplo.lan +short
dig @192.168.1.11 ejemplo.lan SOA +short   # el serial debe coincidir
sudo rndc retransfer ejemplo.lan           # en el secundario, si no copia
```
Abre el puerto 53 en TCP y UDP (por ejemplo `sudo ufw allow 53`).
