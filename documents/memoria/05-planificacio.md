# 5. Planificació i organització

## 5.1 Tasques del projecte

El projecte s'ha descompost en les tasques de la Taula 5. Cada tasca té una fitxa d'activitat completa (vegeu-ne un exemple a l'Annex B) i una Issue associada al repositori GitHub del projecte (apartat 5.5), assignada a una fita (*milestone*) i classificada amb una etiqueta que indica el mòdul professional al qual pertany.

Taula 5. Tasques del projecte, responsables i Issues associades.

| **Tasca** | **Descripció**                                                        | **Resp.** | **Issue** | **Fita** |
|-----------|-----------------------------------------------------------------------|-----------|-----------|----------|
| A1        | Anàlisi de requeriments, Document de Repte i plànols de l'aula        | A + C     | #1       | M0       |
| A2        | Sol·licitud i comparació de pressupostos                              | A         | #2       | M1       |
| A3        | Adaptació elèctrica, retirada del mobiliari antic i muntatge del rack | B         | #3       | M1       |
| A4        | Passada del cablejat estructurat Cat6                                 | B         | #4       | M1       |
| A5        | Instal·lació de les rosetes RJ45 i certificació bàsica                | B         | #5       | M1       |
| A6        | Instal·lació del mobiliari específic i dels llocs de treball          | B + C     | #6       | M1       |
| A7        | Configuració de la xarxa (switch i router) i del servei DHCP          | A         | #8       | M2       |
| A8        | Instal·lació d'Ubuntu Server i serveis centrals (DNS)                 | A         | #9       | M2       |
| A9        | Instal·lació i configuració de la pissarra digital                    | C         | #10      | M2       |
| A10       | Configuració de la impressora en xarxa                                | C         | #11      | M2       |
| A11       | Polítiques de seguretat i còpies de seguretat                         | A         | #12      | M2       |
| A12       | Proves de connectivitat i validació final                             | A + C     | #13      | M2       |
| A13       | Redacció de la memòria (una Issue per bloc d'apartats)                | Tots      | #17-#20  | M3       |
| A14       | Preparació de la defensa oral                                         | Tots      | #21      | M3       |

## 5.2 Cronograma

La Figura 2 compara el cronograma previst a la Fase 4 amb l'execució real. Cada fila porta el número de la Issue corresponent, de manera que el cronograma es pot contrastar directament amb el repositori.

![Diagrama de Gantt: planificació prevista i execució real.](figures/fig_gantt.png)

Figura 2. Diagrama de Gantt: planificació prevista i execució real.

S'han produït dues desviacions respecte del previst:

- La instal·lació dels ordinadors (Issue #6) es va avançar a la setmana 3 perquè el proveïdor els va lliurar abans del previst. Com que el cablejat de la bancada superior ja estava acabat, es van poder muntar i provar els primers 8 llocs mentre es finalitzaven les altres bancades.

- La configuració del DNS es va allargar mig dia de la setmana 5 a causa de la incidència de la zona inversa (Issue #15, apartat 10). La desviació es va absorbir sense afectar la data de les proves finals.

## 5.3 Equip, rols i normes de funcionament

Taula 6. Rols de l'equip i responsabilitats.

| **Membre**  | **Rol**                  | **Responsabilitats principals**                                                          |
|-------------|--------------------------|------------------------------------------------------------------------------------------|
| **AlumneA** | Coordinador/a tècnic/a   | Decisions tècniques, pressupost, serveis de xarxa (DHCP, DNS), comunicació amb el tutor. |
| **AlumneB** | Tècnic/a d'instal·lació  | Adequació elèctrica, mobiliari, rack, canalitzacions, cablejat i rosetes.                |
| **AlumneC** | Tècnic/a de configuració | Plànols, instal·lació dels equips, pissarra digital, impressora i proves.                |

El grup va acordar a la Fase 5 aquestes normes internes: una reunió de seguiment setmanal de 15 minuts (dimecres al taller), registrada al diari del grup a la pestanya *Discussions* del repositori (Annex F); decisions per consens i, en cas de desacord, decisió del coordinador amb registre; obertura d'una Issue amb l'etiqueta bug en menys de 24 h per a qualsevol problema tècnic; i mínim un commit per membre i setmana amb el format *Conventional Commits*.

## 5.4 Metodologia i seguiment

S'ha aplicat l'Aprenentatge Basat en Projectes (ABP). Cada tasca de la Taula 5 s'ha convertit en una Issue i el seu avanç s'ha seguit en un tauler Kanban de GitHub Projects amb quatre columnes: Per fer, En progrés, En revisió i Fet. El responsable movia la seua targeta a «En progrés» en començar i a «En revisió» en acabar; aleshores un altre membre i el tutor validaven el resultat, i la Issue es tancava amb el commit que hi feia referència. La Figura 3 mostra l'estat del tauler a l'inici de la setmana 4.

![Tauler Kanban del projecte a GitHub Projects a l'inici de la setmana 4.](figures/fig_kanban.png)

Figura 3. Tauler Kanban del projecte a GitHub Projects a l'inici de la setmana 4.

## 5.5 Repositori i gestió del projecte a GitHub

Tota la documentació, les configuracions i el seguiment del projecte s'han gestionat al repositori públic del projecte a GitHub, que forma part de l'organització del grup classe:

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>🐙 Repositori del projecte</strong></p>
<p><strong>URL:</strong> https://github.com/iessimarro-smx2a-projecte/iessimarro-smx2a-projecte-aulaDigital</p>
<p><strong>Tauler del projecte:</strong> GitHub Projects (vista <em>Board</em>), accessible des de la pestanya <em>Projects</em> del repositori.</p>
<p><strong>Branca principal:</strong> main · <strong>Visibilitat:</strong> pública, perquè el tutor i el tribunal puguen consultar-lo.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

El treball al repositori s'ha organitzat amb els elements següents:

- **Issues:** una per tasca de la Taula 5, amb descripció, responsable assignat i referència a la fita. Les incidències tècniques s'han obert com a Issues noves amb l'etiqueta bug (#14, #15 i #16, apartat 10).

- **Fites** (*milestones*)**:** agrupen les Issues per etapes del projecte i mostren el percentatge d'avanç de cadascuna (Taula 7).

- **Etiquetes** (*labels*)**:** indiquen el mòdul professional de cada tasca (mp01-maquinari, mp02-xarxes, mp05-serveis, mp06-seguretat) o el seu tipus (gestió, documentacio, proves, bug).

- **Commits:** amb el format *Conventional Commits* i la referència a la Issue, per exemple feat(dhcp): configurar l'àmbit DHCP de l'aula Closes #8 o docs(memoria): redactar l'apartat de proves Refs #19. La paraula clau Closes tanca la Issue automàticament quan el commit arriba a la branca main.

Taula 7. Fites del repositori i Issues que agrupen.

| **Fita**                                    | **Contingut**                                                          | **Issues**        |
|---------------------------------------------|------------------------------------------------------------------------|-------------------|
| **M0 · Especificació del projecte**         | Definició i especificació completa del repte                           | #1               |
| **M1 · Planificació i instal·lació física** | Pressupostos, adaptació elèctrica, rack, cablejat, rosetes i mobiliari | #2-#6            |
| **M2 · Configuració i seguretat**           | Xarxa, serveis, sistemes, pissarra, impressora, seguretat i proves     | #8-#13, #14-#16 |
| **M3 · Memòria i defensa**                  | Redacció de la memòria i preparació de la defensa oral                 | #17-#21          |

L'estructura de carpetes del repositori és la de la Taula 8. Al llarg de la memòria es cita la carpeta on es troba cada evidència.

Taula 8. Estructura de carpetes del repositori.

| **Carpeta o fitxer**                   | **Contingut**                                                                                    |
|----------------------------------------|--------------------------------------------------------------------------------------------------|
| **README.md**                          | Presentació del projecte, membres de l'equip i rols                                              |
| **documents/document-repte.md**        | Document de Repte validat (Annex A)                                                              |
| **documents/memoria/**                 | Apartats de la memòria en Markdown (un fitxer per apartat), figures i versió final en DOCX i PDF |
| **documents/fitxes/**                  | Fitxes d'activitat de les tasques (Annex B)                                                      |
| **documents/actes/**                   | Actes de les reunions de seguiment (Annex F)                                                     |
| **documents/manual-us-manteniment.md** | Manual bàsic d'ús i manteniment de l'aula (Annex G)                                              |
| **documents/planols/**                 | Plànols en PNG i recull en PDF A3                                                                |
| **documents/pressupost/**              | Pressupost detallat i comparativa de les ofertes                                                 |
| **documents/fulls-dades/**             | Fulls de característiques dels equips                                                            |
| **documents/fotos/**                   | Fotografies del procés, amb el nom de la tasca i la data                                         |
| **config/servidor/**                   | Fitxers de configuració del servidor (Netplan, DHCP i DNS)                                       |
| **config/xarxa/**                      | Còpies de seguretat de la configuració del switch i del router                                   |

## 5.6 Recursos

- **Eines:** comprovador de cable RJ45, crimpadora i insertadora de keystones, trepant, nivell làser, mesurador làser, multímetre i escala de tisora homologada.

- **Programari:** Ubuntu Server 26.04 LTS, Windows 11 Education, diagrams.net per als plànols, LibreOffice per a la memòria i GitHub per a la gestió del projecte.

- **Espais:** l'aula objecte del projecte i el taller de xarxes per a les proves prèvies del servidor.
