# 9. Proves i validació

Les proves s'han fet la setmana 5 seguint el pla de la Taula 16 i s'han registrat a la Issue #13. Cada prova està lligada a un requeriment o a un objectiu. Les proves fallides s'han registrat amb la incidència corresponent i s'han repetit després de la correcció.

Taula 16. Pla de proves i resultats.

| **ID** | **Prova (RQ/O)**  | **Procediment**                                                       | **Esperat**         | **Obtingut**                           |
|--------|-------------------|-----------------------------------------------------------------------|---------------------|----------------------------------------|
| PR-01  | Cablejat (RQ-02)  | Comprovador de cable als 23 punts, des del patch panel fins a la toma | 23/23 correctes     | 22/23 → R07 recrimpada (#16) → 23/23 ✓ |
| PR-02  | DHCP (RQ-05)      | Arrencar P01-P20 i executar ipconfig /all                             | IP en .10-.50       | 20/20 ✓                                |
| PR-03  | DNS (RQ-05)       | nslookup prof.auladigital.local i resolució inversa                   | 192.168.1.7 i nom   | ✓ després de #15                      |
| PR-04  | Internet (RQ-03)  | ping al router i accés a una web externa des de 5 llocs               | Resposta            | ✓                                      |
| PR-05  | Impressió (RQ-04) | Imprimir una pàgina des de P01, P13 i PROF                            | 3 pàgines           | ✓                                      |
| PR-06  | Pissarra (RQ-04)  | Projectar i usar el tàctil des del lloc PROF                          | Imatge i tàctil     | ✓                                      |
| PR-07  | Elèctric (O1)     | Polsador de prova dels 5 diferencials                                 | Dispara             | 5/5 ✓                                  |
| PR-08  | SAI (O6)          | Tallar l'alimentació del circuit C5                                   | Rack actiu ≥ 10 min | 14 min ✓                               |

La Figura 12 mostra el resultat de la prova PR-02 al lloc P07: l'equip ha rebut l'adreça 192.168.1.17, la porta d'enllaç i el servidor DNS correctes. La Figura 13 mostra la prova PR-03 des del mateix lloc, amb la resolució directa i inversa.

![Prova PR-02: configuració rebuda per DHCP al lloc P07.](figures/cap_ipconfig_p07.png)

Figura 12. Prova PR-02: configuració rebuda per DHCP al lloc P07.

![Prova PR-03: resolució de noms directa i inversa des de P07.](figures/cap_nslookup_p07.png)

Figura 13. Prova PR-03: resolució de noms directa i inversa des de P07.
