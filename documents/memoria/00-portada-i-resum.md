![Logotip IES Lluís Simarro](figures/logo.png)

IES Lluís Simarro · Xàtiva

CFGM Sistemes Microinformàtics i Xarxes · 2n curs · Projecte Intermodular

MEMÒRIA DEL PROJECTE

**Transformació en AULA DIGITAL**

Disseny i implementació d'una aula digital amb xarxa local cablejada, pissarra digital i impressora en xarxa

![Plànol 02 · Distribució](../planols/planol02_distribucio.png)

<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 77%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Grup</strong></th>
<th>Grup 1 · 2n SMX A · Curs 2026-2027</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Membres i rols</strong></td>
<td><p>AlumneA · coordinador/a tècnic/a (pressupostos i serveis de xarxa)</p>
<p>AlumneB · tècnic/a d'instal·lació (mobiliari, rack i cablejat)</p>
<p>AlumneC · tècnic/a de configuració (equips, pissarra digital i proves)</p></td>
</tr>
<tr class="even">
<td><strong>Tutor del projecte</strong></td>
<td>Enrique Niclós Camarasa</td>
</tr>
<tr class="odd">
<td><strong>Repositori GitHub</strong></td>
<td>https://github.com/iessimarro-smx2a-projecte/iessimarro-smx2a-projecte-aulaDigital</td>
</tr>
<tr class="even">
<td><strong>Data de lliurament</strong></td>
<td>21 de maig de 2027</td>
</tr>
</tbody>
</table>

*Exemple didàctic elaborat pel professorat a partir de la «Guia de la memòria del projecte». El repositori GitHub, les fites, les etiquetes i les Issues #1 a #13 són els reals del projecte; els noms, els preus, les dates, les captures i les Issues #14 a #21 són simulats.*

**Resum**

Aquest projecte transforma una aula de teoria de l'IES Lluís Simarro, equipada amb mobiliari tradicional i pissarra de guix, en una aula digital per a 20 alumnes i un lloc de professorat. Després d'analitzar l'estat inicial i de comparar tres alternatives de distribució, s'ha triat una disposició perimetral en U que facilita el cablejat, elimina els cables del terra i permet al professorat supervisar totes les pantalles. S'han instal·lat un armari rack mural de 9U amb un switch gestionable de 24 ports i un router, 13 rosetes RJ45 de categoria 6 amb 23 punts de xarxa i quatre circuits elèctrics nous més un circuit dedicat al rack amb SAI. Un servidor Ubuntu ofereix els serveis DHCP i DNS de la xarxa 192.168.1.0/24 i del domini local auladigital.local, i s'hi han integrat una pissarra digital interactiva i una impressora en xarxa. El projecte s'ha executat en cinc setmanes amb tres rols diferenciats i s'ha gestionat al repositori GitHub del projecte amb Issues, fites, etiquetes i un tauler Kanban de GitHub Projects. Les proves de certificació bàsica del cablejat, de connectivitat, de resolució de noms, d'impressió i de les proteccions elèctriques han sigut satisfactòries en tots els llocs, després de resoldre tres incidències documentades. El pressupost final és de 31.937,95 € (IVA inclòs), després de comparar dues ofertes de proveïdors.

**Paraules clau:** aula digital, cablejat estructurat, Cat6, DHCP, DNS, pissarra digital.
