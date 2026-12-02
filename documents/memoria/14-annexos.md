# Annexos

Els annexos contenen la documentació de suport citada al llarg de la memòria.

| **Annex** | **Contingut**                                               |
|-----------|-------------------------------------------------------------|
| A         | Document de Repte validat (Fase 2)                          |
| B         | Fitxa d'activitat A8 · Servidor Ubuntu: DHCP i DNS (Fase 3) |
| C         | Fitxers de configuració del servidor                        |
| D         | Resum dels fulls de característiques dels equips            |
| E         | Plànols en format A3                                        |
| F         | Actes de les reunions de seguiment                          |
| G         | Manual bàsic d'ús i manteniment de l'aula                   |

## Annex A · Document de Repte

| **Títol del projecte**         | Transformació en AULA DIGITAL                                                                                                                                                                                         |
|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Grup i membres**             | AlumneA (coordinador/a tècnic/a) · AlumneB (tècnic/a d'instal·lació) · AlumneC (tècnic/a de configuració)                                                                                                             |
| **Centre i curs**              | IES Lluís Simarro · 2n SMX A · Curs 2026-2027                                                                                                                                                                         |
| **Context i situació inicial** | Aula de teoria amb mobiliari tradicional i pissarra de guix, sense infraestructura de xarxa ni equipament informàtic.                                                                                                 |
| **Repte proposat**             | Dissenyar i implementar la transformació de l'aula tradicional en una aula digital amb mobiliari per a ordinadors, rack amb switch i router, rosetes RJ45, eixida a internet, pissarra digital i impressora en xarxa. |
| **Objectiu general**           | Dotar l'aula d'una infraestructura de xarxa cablejada, segura i funcional per a l'ús quotidià d'ordinadors, pissarra digital i impressora en xarxa.                                                                   |
| **Objectius específics**       | O1-O6 (vegeu l'apartat 2).                                                                                                                                                                                            |
| **Mòduls i RA**                | MP01-RA3 · MP02-RA2 · MP03-04-RA1 · MP05-RA2 · MP06-RA1                                                                                                                                                               |
| **Requeriments tècnics**       | 20 + 1 ordinadors, mobiliari, rack mural, switch de 24 ports, router, rosetes i cable Cat6, pissarra digital, impressora en xarxa, Windows 11 Education i Ubuntu Server.                                              |
| **Limitacions**                | Pressupost limitat (dues ofertes), 5 setmanes, aprofitament de la instal·lació elèctrica existent i aula utilitzable durant les obres.                                                                                |
| **Validació del professorat**  | Data: 26/03/2027 · Valoració: Aprovat · Observacions: revisar el nombre de circuits elèctrics.                                                                                                                        |

## Annex B · Fitxa d'activitat A8

<table>
<colgroup>
<col style="width: 26%" />
<col style="width: 73%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Nom de la tasca (Què?)</strong></th>
<th>A8 · Instal·lació d'Ubuntu Server i configuració dels serveis DHCP i DNS</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Mòdul i RA (Per a què?)</strong></td>
<td>MP05 · Serveis de xarxa · RA2: Configura serveis de xarxa local (DHCP, DNS).</td>
</tr>
<tr class="even">
<td><strong>Modalitat (Com?)</strong></td>
<td>Individual · AlumneA. AlumneC revisa la connectivitat des d'un equip client.</td>
</tr>
<tr class="odd">
<td><strong>Producte entregable</strong></td>
<td>Fitxers de configuració al repositori (config/servidor/) i captures del servei actiu i de la resolució DNS.</td>
</tr>
<tr class="even">
<td><strong>Instruccions</strong></td>
<td><p>1. Assignar l'adreça fixa 192.168.1.254/24 amb Netplan.</p>
<p>2. Instal·lar isc-dhcp-server i bind9.</p>
<p>3. Declarar l'àmbit 192.168.1.10-192.168.1.50 amb porta d'enllaç i DNS.</p>
<p>4. Crear les zones directa i inversa i els registres dels equips.</p>
<p>5. Validar amb named-checkconf i named-checkzone.</p>
<p>6. Comprovar des d'un client amb ipconfig /all i nslookup.</p>
<p>7. Documentar els passos i les incidències al repositori.</p></td>
</tr>
<tr class="odd">
<td><strong>Recursos</strong></td>
<td>Miniservidor amb Ubuntu Server 26.04 LTS, accés SSH, apunts de Serveis de xarxa.</td>
</tr>
<tr class="even">
<td><strong>Durada i setmana</strong></td>
<td>3 hores · Setmana 4 (+ 0,5 h la setmana 5 per la incidència #15)</td>
</tr>
<tr class="odd">
<td><strong>Instrument d'avaluació</strong></td>
<td>Rúbrica MP05: DHCP actiu (25 %), zona DNS correcta (25 %), documentació (25 %), prova des d'un client (25 %).</td>
</tr>
<tr class="even">
<td><strong>Issue associada</strong></td>
<td>#9 (serveis centrals) i #8 (DHCP) · tancades amb els commits «feat(dns): crear les zones directa i inversa» i «feat(dhcp): configurar l'àmbit DHCP de l'aula»</td>
</tr>
<tr class="odd">
<td><strong>Incidències</strong></td>
<td>#14 (àmbit DHCP insuficient) i #15 (zona inversa no declarada).</td>
</tr>
</tbody>
</table>

## Annex C · Fitxers de configuració del servidor

**C.1 · /etc/netplan/50-aula.yaml**

> network:
>
> version: 2
>
> ethernets:
>
> enp1s0:
>
> addresses: \[192.168.1.254/24\]
>
> routes:
>
> \- to: default
>
> via: 192.168.1.1
>
> nameservers:
>
> addresses: \[127.0.0.1\]
>
> search: \[auladigital.local\]

**C.2 · /etc/dhcp/dhcpd.conf**

> option domain-name "auladigital.local";
>
> option domain-name-servers 192.168.1.254;
>
> default-lease-time 28800; # 8 hores (una jornada)
>
> max-lease-time 86400;
>
> authoritative;
>
> subnet 192.168.1.0 netmask 255.255.255.0 {
>
> range 192.168.1.10 192.168.1.50;
>
> option routers 192.168.1.1;
>
> }
>
> host prof { hardware ethernet 3c:7c:3f:1a:00:70; fixed-address 192.168.1.7; }
>
> host pd { hardware ethernet 00:1e:c0:5a:22:06; fixed-address 192.168.1.6; }

**C.3 · /etc/bind/named.conf.local**

> zone "auladigital.local" {
>
> type master;
>
> file "/etc/bind/db.auladigital.local";
>
> };
>
> zone "1.168.192.in-addr.arpa" { // afegida en resoldre la Issue #15
>
> type master;
>
> file "/etc/bind/db.192.168.1";
>
> };

**C.4 · /etc/bind/db.auladigital.local**

> \$TTL 86400
>
> @ IN SOA srv-aula.auladigital.local. admin.auladigital.local. (
>
> 2027050402 ; serial
>
> 3600 900 604800 86400 )
>
> @ IN NS srv-aula.auladigital.local.
>
> srv-aula IN A 192.168.1.254
>
> gw IN A 192.168.1.1
>
> imp IN A 192.168.1.5
>
> pd IN A 192.168.1.6
>
> prof IN A 192.168.1.7

Els fitxers complets, inclosa la zona inversa db.192.168.1 i les còpies de configuració del switch i del router, es troben al repositori del grup a les carpetes config/servidor/ i config/xarxa/.

## Annex D · Fulls de característiques

Resum de les dades rellevants dels fulls de característiques. Els documents complets dels fabricants es troben a documents/fulls-dades/.

| **Equip**                       | **Dada clau comprovada**                      | **Requeriment que cobreix** |
|---------------------------------|-----------------------------------------------|-----------------------------|
| **Switch 24 p. GbE + 2 uplink** | 24 × 10/100/1000, 2 SFP combo, 802.1Q, 19" 1U | RQ-02, millora VLAN         |
| **Cable Cat6 U/UTP**            | 250 MHz, LSZH, AWG 23                         | RQ-02, UNE-EN 50173-1       |
| **Keystone Cat6**               | Connexió T568A/B, sense eines                 | RQ-02                       |
| **Pissarra 75"**                | Ethernet RJ45, tàctil 20 punts, 4K            | RQ-04                       |
| **Impressora làser**            | Ethernet, dúplex, controlador Windows 11      | RQ-04                       |
| **SAI 1000 VA**                 | 600 W, autonomia 12 min al 50 %               | Continuïtat del rack        |

## Annex E · Plànols en format A3

Els plànols 01 a 04 i l'esquema 05 es lliuren en format A3 a escala 1:50 en un fitxer PDF a part (Planols_A3_AulaDigital_Grup1.pdf). Aquest PDF i les exportacions en PNG de cada plànol es troben a la carpeta documents/planols/ del repositori.

| **Núm.** | **Títol**                                  | **Escala**   | **Revisió** |
|----------|--------------------------------------------|--------------|-------------|
| 01       | Estat inicial (aula tradicional)           | 1:50 (A3)    | 0           |
| 02       | Distribució de mobiliari i equips          | 1:50 (A3)    | 1           |
| 03       | Xarxa i cablejat estructurat (Cat6)        | 1:50 (A3)    | 1           |
| 04       | Instal·lació elèctrica (circuits de força) | 1:50 (A3)    | 2           |
| 05       | Topologia lògica de la xarxa               | Sense escala | 0           |

La revisió 2 del plànol 04 incorpora el circuit C5 dedicat al rack, afegit a proposta del tutor en validar el Document de Repte.

## Annex F · Actes de les reunions de seguiment

| **Data**   | **Assistents** | **Acords principals**                                                                      |
|------------|----------------|--------------------------------------------------------------------------------------------|
| 14/04/2027 | A, B, C, tutor | Validació dels requeriments; AlumneA sol·licita dues ofertes; AlumneC comença els plànols. |
| 21/04/2027 | A, B, C        | S'aprova la distribució en U; s'accepta l'oferta B; comença l'adequació elèctrica.         |
| 28/04/2027 | A, B, C, tutor | Cablejat acabat a la bancada superior; s'avança el muntatge dels primers 8 llocs.          |
| 05/05/2027 | A, B, C        | Incidència #14 resolta; es creen la fita M3 i les Issues de la memòria (#17-#20).         |
| 12/05/2027 | A, B, C, tutor | Proves PR-01 a PR-08 completades; revisió creuada de la memòria.                           |

Les actes completes es troben al diari del grup, a la pestanya *Discussions* del repositori del projecte.

## Annex G · Manual bàsic d'ús i manteniment

### Ús diari

> 1.  Encendre el lloc del professorat i la pissarra digital; els equips de l'alumnat s'encenen individualment.
>
> 2.  Per a imprimir, triar la impressora «IMP-AulaDigital» (192.168.1.5).
>
> 3.  En acabar la classe, apagar els equips. El rack i el servidor romanen sempre encesos.

### Manteniment i resolució de problemes

| **Símptoma**            | **Comprovació**                                                                                | **Responsable**   |
|-------------------------|------------------------------------------------------------------------------------------------|-------------------|
| Un lloc no té xarxa     | Latiguillo connectat a la toma correcta; port del switch actiu (taula de rosetes, apartat 6.4) | Professorat / TIC |
| Cap equip no rep adreça | Servidor encés i servei isc-dhcp-server actiu                                                  | Coordinador TIC   |
| No es resol cap nom     | Servei bind9 actiu al servidor                                                                 | Coordinador TIC   |
| Salta un diferencial    | Desconnectar els equips del circuit i rearmar; si es repeteix, avisar manteniment              | Manteniment       |
| Avís sonor del SAI      | Comprovar l'alimentació del circuit C5                                                         | Manteniment       |
