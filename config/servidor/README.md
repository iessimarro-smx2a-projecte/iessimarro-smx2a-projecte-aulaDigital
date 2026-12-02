# Configuració del servidor `srv-aula`

Fitxers de configuració del miniservidor Ubuntu Server 26.04 LTS (192.168.1.254). Corresponen a l'Annex C de la memòria i a les Issues #8 (DHCP), #9 (serveis centrals), #14 i #15 (incidències).

| Fitxer | Ruta al servidor | Servei |
|---|---|---|
| [50-aula.yaml](50-aula.yaml) | `/etc/netplan/50-aula.yaml` | Adreça fixa (Netplan) |
| [dhcpd.conf](dhcpd.conf) | `/etc/dhcp/dhcpd.conf` | DHCP (`isc-dhcp-server`) |
| [named.conf.local](named.conf.local) | `/etc/bind/named.conf.local` | DNS (`bind9`): declaració de zones |
| [db.auladigital.local](db.auladigital.local) | `/etc/bind/db.auladigital.local` | Zona directa |
| [db.192.168.1](db.192.168.1) | `/etc/bind/db.192.168.1` | Zona inversa |

Validació abans de reiniciar els serveis: `sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf`, `named-checkconf` i `named-checkzone auladigital.local /etc/bind/db.auladigital.local`.
