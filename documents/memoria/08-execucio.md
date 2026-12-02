# 8. Execució i implementació

L'execució s'ha organitzat per subsistemes, en l'ordre en què s'han executat. Per a cada tasca s'indica el responsable i l'evidència que en queda (fotografia, captura, fitxer de configuració o Issue). Les fotografies del procés es troben al repositori, a la carpeta documents/fotos/, amb el nom de la tasca i la data.

## 8.1 Adequació elèctrica i retirada del mobiliari (setmana 2)

AlumneB va coordinar la retirada dels 30 pupitres i de la pissarra de guix, que la direcció va destinar a altres aules del centre. L'instal·lador autoritzat, amb el suport d'AlumneB, va instal·lar el quadre d'aula (QA), va estendre els cinc circuits nous per safata i canaleta i va col·locar 46 bases Schuko segons el plànol 04. Abans de connectar els circuits es va verificar l'absència de tensió amb el multímetre. Evidència: Issue #3 i fotografies A3_quadre_QA_2027-04-21.jpg.

## 8.2 Rack, canalització i cablejat (setmana 3)

AlumneB va muntar l'armari rack al mur frontal a 1,80 m d'altura, va fixar la canaleta perimetral de 32 m a 0,90 m del terra i va estendre 23 tirades de cable Cat6 U/UTP des del rack fins a cada toma, deixant 30 cm de coca a cada extrem. Cada cable es va etiquetar als dos extrems amb el número de port abans de tallar-lo. Els cables es van connectar al patch panel i als keystones amb l'esquema T568B. Evidència: Issues #3 (rack), #4 (cablejat) i #5 (rosetes).

## 8.3 Servidor DHCP i DNS (setmana 4)

AlumneA va instal·lar Ubuntu Server 26.04 LTS al miniservidor, li va assignar l'adreça fixa 192.168.1.254 amb Netplan i hi va instal·lar els paquets isc-dhcp-server i bind9. L'àmbit de l'aula es va declarar al fitxer /etc/dhcp/dhcpd.conf; el fragment rellevant és el següent (el fitxer complet és a l'Annex C):

**Fragment de /etc/dhcp/dhcpd.conf**

> subnet 192.168.1.0 netmask 255.255.255.0 {
>
> range 192.168.1.10 192.168.1.50; # 41 adreces per als 20 PCs d'alumnat
>
> option routers 192.168.1.1;
>
> option domain-name-servers 192.168.1.254;
>
> option domain-name "auladigital.local";
>
> }

Després de reiniciar el servei es va comprovar que estava actiu i que repartia adreces als clients (Figura 10). La Issue #8 preveia inicialment el servei DHCP al router; en la fase de disseny el grup va decidir centralitzar-lo al servidor Ubuntu, junt amb el DNS, per a tindre el registre de concessions i la resolució de noms en un mateix equip. La decisió es va justificar en un comentari de la mateixa Issue, que es va tancar amb el commit feat(dhcp): configurar l'àmbit DHCP de l'aula Closes #8.

![Estat del servei DHCP i concessió d'adreça a P07.](figures/cap_dhcp_status.png)

Figura 10. Estat del servei DHCP i concessió d'adreça a P07.

Per al DNS es van crear la zona directa auladigital.local i la zona inversa 1.168.192.in-addr.arpa, amb registres per al servidor, el router, la impressora, la pissarra i el lloc del professorat, que són els equips amb adreça fixa o reservada. La sintaxi de la configuració i de les dues zones es va validar amb named-checkconf i named-checkzone abans de reiniciar el servei (Figura 11). La Issue #9 es va tancar amb el commit feat(dns): crear les zones directa i inversa Closes #9.

![Validació de la configuració i de les zones DNS.](figures/cap_dns_check.png)

Figura 11. Validació de la configuració i de les zones DNS.

## 8.4 Switch i router (setmana 4)

AlumneA va canviar les contrasenyes per defecte del switch i del router, va desactivar els serveis de gestió no necessaris (Telnet i HTTP) i va deixar la gestió per HTTPS i SSH. Al router es va configurar la interfície interna amb l'adreça 192.168.1.1/24, la interfície externa cap a la xarxa del centre i la traducció d'adreces (NAT). Les còpies de seguretat de les dues configuracions es van desar al repositori (config/xarxa/). Evidència: Issue #8.

## 8.5 Equips, pissarra digital i impressora (setmanes 3 i 4)

AlumneC va muntar els 21 llocs de treball, va connectar cada equip a la seua toma amb un latiguillo de 2 m i va comprovar que tots arrencaven amb Windows 11 Education. Va crear un compte local d'alumnat sense privilegis d'administració, va activar l'antivirus integrat i va instal·lar el controlador de la impressora des del lloc del professorat. La pissarra digital es va fixar al mur amb el suport del fabricant, a 0,90 m del terra la vora inferior, i es va connectar a la roseta R12. Evidència: Issues #6 (llocs de treball), #10 (pissarra digital) i #11 (impressora).
