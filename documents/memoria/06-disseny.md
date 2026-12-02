# 6. Disseny de la solució

## 6.1 Alternatives estudiades

La decisió de disseny que condiciona la resta del projecte és la distribució dels llocs de treball, perquè determina el recorregut del cablejat, la ubicació de les bases elèctriques i la circulació dins de l'aula. S'han comparat tres alternatives (Taula 9).

Taula 9. Comparativa de les alternatives de distribució.

| **Criteri**                   | **A · Files cap a la pissarra**      | **B · U perimetral**       | **C · Illes de 4**       |
|-------------------------------|--------------------------------------|----------------------------|--------------------------|
| **Recorregut del cablejat**   | Llarg: canaleta de terra entre files | Curt: canaleta a la paret  | Mitjà: torretes al terra |
| **Supervisió de pantalles**   | Difícil (es veuen esquenes)          | Molt bona (totes visibles) | Regular                  |
| **Seguretat (cables al pas)** | Risc d'ensopegades                   | Sense cables al terra      | Risc moderat             |
| **Espai per a teoria**        | Bo                                   | Bo (taules centrals)       | Limitat                  |
| **Cost d'instal·lació**       | Alt                                  | Baix                       | Mitjà                    |

## 6.2 Solució triada i justificació

S'ha triat l'**alternativa B (U perimetral)** perquè compleix el requisit de rosetes a la paret, minimitza la longitud de cable i elimina els cables del terra. A més, el professorat veu totes les pantalles des del centre de l'aula, i les taules centrals sense ordinador permeten fer classes de teoria girant les cadires. L'alternativa A obligava a obrir una canaleta al terra entre files, amb més cost i risc d'ensopegades, i l'alternativa C reduïa massa l'espai lliure.

## 6.3 Distribució de mobiliari i equips

La Figura 4 concreta la distribució: 20 llocs d'alumnat (P01-P20) de 1,00 × 0,70 m repartits en tres bancades (superior, posterior i inferior), el lloc del professorat al costat de la pissarra digital (PD), la impressora (IMP) i l'armari rack (RK) al mur frontal, prop de l'entrada de la xarxa del centre, i sis taules centrals sense ordinador.

![Plànol 02 · Distribució de mobiliari i equips en U perimetral.](../planols/planol02_distribucio.png)

Figura 4. Plànol 02 · Distribució de mobiliari i equips en U perimetral.

- Els passos entre les cadires i les taules centrals són d'1,50 m o més, de manera que s'hi pot circular amb les cadires ocupades.

- El recorregut d'evacuació arriba a la porta sense travessar cap zona de treball.

- Les finestres queden a l'esquena de la bancada superior; s'han previst estors per a evitar reflexos a les pantalles (RD 488/1997).

## 6.4 Xarxa i cablejat estructurat

Tot el cablejat parteix del rack i recorre una canaleta perimetral a 0,90 m d'altura (Figura 5). Cada parella de llocs comparteix una roseta doble i, on el nombre de llocs és senar, s'utilitza una roseta simple. En total hi ha 13 rosetes i 23 ports d'usuari, que acaben en un patch panel de 24 ports. La correspondència entre rosetes, ports i llocs es recull a la Taula 10; la mateixa numeració s'ha etiquetat a les tomes, al patch panel i al switch.

![Plànol 03 · Xarxa i cablejat estructurat Cat6.](../planols/planol03_xarxa.png)

Figura 5. Plànol 03 · Xarxa i cablejat estructurat Cat6.

Taula 10. Correspondència entre rosetes, ports del patch panel i llocs de treball.

| **Roseta** | **Tipus** | **Ports del patch panel** | **Llocs que dona servei**     |
|------------|-----------|---------------------------|-------------------------------|
| R01 – R04  | Dobles    | 01 – 08                   | P01 – P08 (bancada superior)  |
| R05 – R06  | Dobles    | 09 – 12                   | P09 – P12 (bancada posterior) |
| R07        | Simple    | 13                        | P13                           |
| R08 – R10  | Dobles    | 14 – 19                   | P15 – P20 (bancada inferior)  |
| R11        | Simple    | 20                        | P14                           |
| R12        | Doble     | 21 – 22                   | PROF i pissarra digital (PD)  |
| R13        | Simple    | 23                        | Impressora (IMP)              |

La tirada més llarga (del rack a la roseta R07, passant per tres murs) fa uns 26 m, molt per davall del límit de 90 m del canal permanent establit per la norma UNE-EN 50173-1. El rack és un armari mural de 9U amb la distribució de la Figura 6. El switch té 24 ports d'usuari i dos d'uplink: 23 ports per a les rosetes, un per al servidor i un uplink per al router. La instal·lació queda, per tant, sense marge de creixement, aspecte que es reprén a les propostes de millora.

![Alçat frontal de l'armari rack 9U.](figures/fig_rack.png)

Figura 6. Alçat frontal de l'armari rack 9U.

## 6.5 Instal·lació elèctrica

Es crea un quadre elèctric d'aula (QA) al costat de la porta, alimentat des del quadre de planta, amb un circuit per bancada (C1-C3), un per al professorat, la pissarra i la impressora (C4) i un circuit dedicat per al rack amb SAI (C5). Cada lloc de treball disposa de dues bases Schuko (Figura 7 i Taula 11).

![Plànol 04 · Instal·lació elèctrica (circuits de força).](../planols/planol04_electric.png)

Figura 7. Plànol 04 · Instal·lació elèctrica (circuits de força).

Taula 11. Circuits de l'aula i proteccions.

| **Circuit** | **Receptors**                           | **Protecció**              | **Secció** |
|-------------|-----------------------------------------|----------------------------|------------|
| C1          | Bancada superior · P01-P08 (16 bases)   | MT 16 A + DIF 30 mA (A-SI) | 2,5 mm²    |
| C2          | Bancada posterior · P09-P13 (10 bases)  | MT 16 A + DIF 30 mA (A-SI) | 2,5 mm²    |
| C3          | Bancada inferior · P14-P20 (14 bases)   | MT 16 A + DIF 30 mA (A-SI) | 2,5 mm²    |
| C4          | PROF, pissarra digital i impressora     | MT 16 A + DIF 30 mA        | 2,5 mm²    |
| C5          | Rack (switch, router, servidor) amb SAI | MT 10 A + DIF 30 mA (A-SI) | 2,5 mm²    |

*El grup ha dissenyat la distribució de les bases i ha justificat el nombre de circuits. El dimensionament definitiu, l'execució del quadre i el certificat de la instal·lació els ha fet l'instal·lador electricista autoritzat contractat, d'acord amb el REBT.*

## 6.6 Topologia lògica i pla d'adreçament

La xarxa de l'aula és una única xarxa 192.168.1.0/24 amb el domini local auladigital.local. La Figura 8 mostra la topologia lògica i la Taula 12, el pla d'adreçament. Els equips d'infraestructura tenen adreça fixa; el professorat i la pissarra, una reserva DHCP; i els 20 equips de l'alumnat reben l'adreça de l'àmbit DHCP.

![Esquema 05 · Topologia lògica de la xarxa.](../planols/esquema05_topologia.png)

Figura 8. Esquema 05 · Topologia lògica de la xarxa.

Taula 12. Pla d'adreçament IP.

| **Element**                  | **Nom DNS**                | **Adreça / rang**              | **Assignació** |
|------------------------------|----------------------------|--------------------------------|----------------|
| Xarxa de l'aula              | —                          | 192.168.1.0/24 (255.255.255.0) | —              |
| Router (porta d'enllaç)      | gw.auladigital.local       | 192.168.1.1                    | Estàtica       |
| Impressora en xarxa          | imp.auladigital.local      | 192.168.1.5                    | Estàtica       |
| Pissarra digital             | pd.auladigital.local       | 192.168.1.6                    | Reserva DHCP   |
| PC del professorat           | prof.auladigital.local     | 192.168.1.7                    | Reserva DHCP   |
| PCs de l'alumnat (20)        | — (adreça dinàmica)        | 192.168.1.10 – 192.168.1.50    | Àmbit DHCP     |
| Servidor Ubuntu (DHCP + DNS) | srv-aula.auladigital.local | 192.168.1.254                  | Estàtica       |

## 6.7 Especificacions dels equips

La Taula 13 resumeix les especificacions mínimes exigides als proveïdors. Els fulls de característiques dels models triats es troben a l'Annex D.

Taula 13. Especificacions mínimes dels equips triats.

| **Equip**            | **Especificacions mínimes**                                                                                          |
|----------------------|----------------------------------------------------------------------------------------------------------------------|
| **PC alumnat (20)**  | Intel Core i5 o AMD Ryzen 5, 16 GB RAM, SSD 512 GB, Gigabit Ethernet, monitor 24" IPS Full HD, Windows 11 Education. |
| **PC professorat**   | Igual que l'alumnat amb 32 GB RAM i doble eixida de vídeo (monitor i pissarra).                                      |
| **Pissarra digital** | Panell interactiu 75" 4K, tàctil 20 punts, Ethernet, mòdul OPS opcional.                                             |
| **Impressora**       | Làser monocrom A4, dúplex automàtic, Ethernet, 40 ppm.                                                               |
| **Switch**           | Gestionable de nivell 2, 24 ports GbE + 2 SFP/combo, VLAN 802.1Q, muntatge en rack.                                  |
| **Router**           | Doble WAN/LAN Gigabit, NAT, regles de tallafoc, gestió web i SSH.                                                    |
| **Miniservidor**     | 4 nuclis, 16 GB RAM, SSD 512 GB, doble Gigabit Ethernet, Ubuntu Server 26.04 LTS.                                    |
| **SAI**              | 1000 VA línia interactiva, autonomia mínima de 10 minuts amb la càrrega del rack.                                    |
