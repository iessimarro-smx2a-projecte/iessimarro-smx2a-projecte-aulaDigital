# Configuració del switch i del router

Resum de la configuració aplicada als dispositius de xarxa de l'aula (Issue #8, apartat 8.4 de la memòria). Les còpies de seguretat exportades des de cada dispositiu es desen en aquesta carpeta amb el nom `<dispositiu>_AAAA-MM-DD.cfg`.

| Dispositiu | Adreça | Configuració aplicada |
|---|---|---|
| Router (`gw`) | 192.168.1.1/24 (interna) | Interfície externa cap a la xarxa del centre, NAT, contrasenya per defecte canviada, gestió només per HTTPS i SSH. El DHCP del router queda desactivat perquè el servei el dona `srv-aula` (decisió justificada a la Issue #8). |
| Switch 24 p. | Gestió per HTTPS/SSH | Contrasenya per defecte canviada, Telnet i HTTP desactivats, ports 01-23 cap al patch panel i port 24 d'enllaç amb el router. |

Les contrasenyes **no** es desen al repositori: les custodia el coordinador TIC del centre.
