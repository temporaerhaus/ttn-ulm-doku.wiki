# Übersicht 
  
Eine händisch gepflegte Liste von Gateways, in und um die TTN Ulm Community.

Status der Gateways: [FIXME](FIXME)



## Kerlink Gateways der Initiative

    Bezeichnung                             Gateway ID (eui-...)   Kommentar
    -----------                             --------------------   ---------
    GW1 Cortex Media - Karlstrasse          0000024b080e1013
    GW2 UNO GmbH - Hafenbad 1               0000024b0b030205
    GW3 SWP - Frauenstrasse                 0000024b0b03020e
    GW4 system zwo - Kuhberg                0000024b0b0301ea
    GW5 Studierendenwerk - Eselsberg        0000024b0b030220       kommt bald auf's Dach
    GW6 Verschwörhaus 1 - Weinhof           0000024b0b0301e0       Kerlink
    GW7 Verschwörhaus 2 - Weinhof           00800000a00003c7       Multitech

_Die MAC-Adressen der Gateways entsprechen den letzten zwölf hexadezimalen Stellen der Gateway IDs._



### Weitere Informationen
* Kerlink FAQ: [https://www.thethingsnetwork.org/forum/t/faq-kerlink-gateway/28](https://www.thethingsnetwork.org/forum/t/faq-kerlink-gateway/28)


## Fehlersuche

Zustand des The Things Network-Netzwerkes allgemein: https://status.thethings.network/



***
> **Die folgenden Methoden sind leider veraltet/aktuell nicht verfügbar:**
***

Schnelle Statusabfrage via

    curl --silent https://staging.thethingsnetwork.org/gatewaystatus/ | grep -i <ID>

Beispiel:

    curl --silent https://staging.thethingsnetwork.org/gatewaystatus/ | grep -i 0000024B080E1013

Beispielantworten:

    0000024B080E0FA1 offline  offline   2 days ago
    ...
    0000024B080E0FFB active   active    now

Im ersten Fall war der Gateway schon einmal online, ging dann aber wieder offline. Im zweiten Fall  ist der Gateway aktiv. Wenn der Grep gar nichts findet, war er nie aktiv.