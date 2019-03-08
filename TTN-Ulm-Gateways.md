# Übersicht 
  
Eine händisch gepflegte Liste von Gateways, in und um die TTN Ulm Community.

[Traffic der Gateways](https://slack-redir.net/link?url=https%3A%2F%2Fttndata.cortex-media.de%2Fgrafana%2Fd%2FK1B7WF9ik%2Fttn-ulm-gateways%3ForgId%3D1) (Login: `ttn` / `ttnttn`)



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

Zustand der The Things Network-Infrastruktur: https://status.thethings.network/

Schnelle Statusabfrage via, die `Gateway ID` muss eingefügt werden:

    curl --silent http://noc.thethingsnetwork.org:8085/api/v2/gateways/<Gateway ID>

Beispiel:

    curl --silent http://noc.thethingsnetwork.org:8085/api/v2/gateways/eui-0000024b080e1013

Man bekommt einen JSON-formatierten Datensatz zurück, aus dem man die Informationen zum Gateway rauslesen kann. Mit dem Linux-Kommandozeilen-Tool `jq` kann man den Datensatz etwas besser lesbar darstellen lassen:

    curl --silent http://noc.thethingsnetwork.org:8085/api/v2/gateways/eui-0000024b080e1013 | jq


### Beispielantworten:

```
{
  "timestamp": "2019-03-08T14:59:19.362291276Z",
  "uplink": "3089748",
  "downlink": "100414",
  "location": {
    "latitude": 48.40402,
    "longitude": 9.98518,
    "altitude": 501
  },
  "frequency_plan": "EU_863_870",
  "platform": "Kerlink IoT Station",
  "gps": {
    "latitude": 48.40402,
    "longitude": 9.98518,
    "altitude": 501
  },
  "time": "1552057159362291276",
  "rx_ok": 3089748,
  "tx_in": 100414
}
```

Übliche Antwort eines funktionierenden Gateways.

```
{
  "error": "status not found",
  "code": 5
}
```

Das Gatway wurde evtl. schon in der TTN-Console eingerichtet, war aber noch nie online (= hat sich beim TTN gemeldet).