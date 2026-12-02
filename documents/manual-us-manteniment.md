<!-- Document font de la memòria: Annex G. Vegeu documents/memoria/ -->

# Annex G · Manual bàsic d'ús i manteniment

## Ús diari

> 1.  Encendre el lloc del professorat i la pissarra digital; els equips de l'alumnat s'encenen individualment.
>
> 2.  Per a imprimir, triar la impressora «IMP-AulaDigital» (192.168.1.5).
>
> 3.  En acabar la classe, apagar els equips. El rack i el servidor romanen sempre encesos.

## Manteniment i resolució de problemes

| **Símptoma**            | **Comprovació**                                                                                | **Responsable**   |
|-------------------------|------------------------------------------------------------------------------------------------|-------------------|
| Un lloc no té xarxa     | Latiguillo connectat a la toma correcta; port del switch actiu (taula de rosetes, apartat 6.4) | Professorat / TIC |
| Cap equip no rep adreça | Servidor encés i servei isc-dhcp-server actiu                                                  | Coordinador TIC   |
| No es resol cap nom     | Servei bind9 actiu al servidor                                                                 | Coordinador TIC   |
| Salta un diferencial    | Desconnectar els equips del circuit i rearmar; si es repeteix, avisar manteniment              | Manteniment       |
| Avís sonor del SAI      | Comprovar l'alimentació del circuit C5                                                         | Manteniment       |
