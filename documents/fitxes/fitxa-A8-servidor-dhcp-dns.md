<!-- Document font de la memòria: Annex B. Vegeu documents/memoria/ -->

# Annex B · Fitxa d'activitat A8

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
