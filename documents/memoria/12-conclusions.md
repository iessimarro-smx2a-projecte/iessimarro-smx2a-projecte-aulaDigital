# 12. Conclusions i propostes de millora

## 12.1 Grau de compliment dels objectius

Taula 19. Grau de compliment dels objectius específics.

| **Objectiu** | **Indicador**                                       | **Resultat**                                  | **Compliment** |
|--------------|-----------------------------------------------------|-----------------------------------------------|----------------|
| O1           | 4 circuits nous amb diferencial i 2 bases per lloc  | 5 circuits (C1-C5) i 46 bases; PR-07          | ✓              |
| O2           | 23 punts de xarxa verificats                        | 23/23 després de la incidència #16; PR-01    | ✓              |
| O3           | 20 + 1 llocs, pissarra i impressora operatius       | 21 llocs, PD i IMP; PR-05 i PR-06             | ✓              |
| O4           | Dispositius accessibles i documentats               | Contrasenyes canviades i còpies al repositori | ✓              |
| O5           | IP, resolució de noms i navegació a tots els equips | PR-02, PR-03 i PR-04 correctes                | ✓              |
| O6           | Seguretat bàsica aplicada i memòria lliurada        | Mesures de l'apartat 11; memòria lliurada     | ✓              |

## 12.2 Valoració tècnica

La decisió de la distribució en U ha sigut encertada: ha simplificat el cablejat i ha permès treballar per bancades i provar els llocs a mesura que s'acabaven. La numeració única de rosetes, ports i llocs ha fet que la incidència de la roseta R07 es localitzara en pocs minuts. En canvi, el càlcul inicial de l'àmbit DHCP va ser insuficient, i caldria haver previst des del principi un marge per a dispositius addicionals. També s'ha comprovat que el switch de 24 ports queda complet, sense possibilitat de créixer.

## 12.3 Propostes de millora

- Afegir un punt d'accés WiFi al rack per als dispositius mòbils del professorat.

- Separar el lloc del professorat, la impressora i la gestió dels dispositius en una VLAN pròpia, aprofitant que el switch és gestionable.

- Substituir el switch per un de 48 ports o afegir-ne un segon: amb 24 ports i dos enllaços d'uplink la instal·lació queda sense marge de creixement.

- Instal·lar una eina de monitoratge senzilla al servidor per a detectar caigudes d'equips o de serveis.

## 12.4 Valoració de l'equip

El projecte ens ha permés aplicar en una situació real continguts de cinc mòduls que fins ara havíem treballat per separat. La part més complexa ha sigut la coordinació entre tasques que depenien unes de les altres, com el cablejat i la instal·lació dels equips, i el tauler Kanban ens ha ajudat a veure en tot moment què estava bloquejat. Si tornàrem a fer el projecte, dedicaríem més temps a revisar els càlculs del disseny abans de començar l'execució i redactaríem la memòria setmana a setmana des de l'inici, i no només a les dues últimes setmanes.
