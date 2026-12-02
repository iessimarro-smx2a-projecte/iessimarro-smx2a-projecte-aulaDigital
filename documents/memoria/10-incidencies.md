# 10. Incidències i solucions

Durant el projecte s'han registrat tres incidències tècniques, totes gestionades com a Issues amb l'etiqueta bug i la fita M2 (Taula 17). Cada Issue d'incidència enllaça la Issue de la tasca on es va detectar.

Taula 17. Incidències registrades, causa i solució.

| **Issue** | **Problema**                                                  | **Causa**                                                              | **Solució**                                                            |
|-----------|---------------------------------------------------------------|------------------------------------------------------------------------|------------------------------------------------------------------------|
| #14      | Alguns equips no rebien adreça IP en arrencar l'aula sencera. | L'àmbit DHCP inicial (.10-.25) només tenia 16 adreces per a 20 equips. | Ampliar l'àmbit a .10-.50 i reiniciar el servei.                       |
| #15      | La resolució inversa no funcionava (PR-03).                   | La zona inversa no s'havia declarat a named.conf.local.                | Crear la zona 1.168.192.in-addr.arpa i validar-la amb named-checkzone. |
| #16      | La roseta R07 fallava al comprovador (PR-01).                 | Parell 3-6 mal assentat al keystone.                                   | Recrimpar el keystone i tornar a certificar el punt.                   |

Les tres incidències tenen en comú que s'han detectat gràcies a una prova planificada. La #14 va posar de manifest un error de càlcul a la fase de disseny (no es va tindre en compte que tots els equips arrencarien alhora), i per això el rang definitiu deixa un marge ampli per a dispositius addicionals.
