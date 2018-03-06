## In bin verwirrt… wie waren nochmal die wichtigsten Begriffe?
 * _Node_ oder auch _Device_: Das sind die Geräte im Feld. In der Regel klein, mit Akku oder Batterie betrieben, oft mobil. Sie können _hauptsächlich senden_, dass sie auch Daten empfangen ist (momentan) eher der Ausnahmefall.
 * _Gateway_ oder auch _Basisstation_: Empfängt die LoRa-Funk-Datentelegramme der Nodes und transportiert sie via Internet zu den TTN-Servern, von wo sie dann z.B. in deine App finden. Die Gateways sind quasi die Brücke zwischen dem (ans Internet angebundene) Backend und den (per LoRa-Funk kommunizierenden) Nodes. Gateways _empfangen hauptsächlich_ LoRa-Nachrichten; dass sie auch Daten _senden_ ist eher der Ausnahmefall.


## Was bedeuten eigentlich die ganzen Abkürzungen _TTN_, _LoRa_, _LoRaWAN_, _MQTT_ und Co.?

* _TTN_ = [The Things Network](https://www.thethingsnetwork.org/), eine weltweite Gemeinschaft, die ein Funknetzwerk für das Internet der Dinge aufbauen möchte.
* _LoRa™_ ist die Bezeichnung für eine langstrecken niedrigenerige Funkmodulation, eine proprietäre Entwicklung von [Semtech](http://www.semtech.com/). D.h. es ist eine Funktechnik oder -spezifikation (auch _PHY layer_) wie Bluetooth oder WLAN, nur mit eben anderen Eigenschaften, spezialisiert auf Anwendungen für das sogenannte „Internet der Dinge“; siehe **_TODO_**. (Quelle: LoRaWAN Specification V1.0.2, S. 8)
* _LoRaWAN™_ ist ein Netzwerkprotokoll, das auf _LoRa_ basiert und die von „den Dingen“ (siehe Node) verschickten Daten im Internet abrufbar macht. (Quelle: LoRaWAN Specification V1.0.2, S. 6)
* _MQTT_ = Message Queue Telemetry Transport, ein Netzwerkprotokoll speziell für Datenaustausch in diesem „Internet der Dinge“; mehr im [Wikipedia-Artikel](https://de.wikipedia.org/wiki/MQTT), außerdem gibt es von heise einen guten [Einstiegsartikel](https://www.heise.de/developer/artikel/MQTT-Protokoll-fuer-das-Internet-der-Dinge-2168152.html)


## Wie funktioniert das ganze eigentlich „funktechnisch“, also auf dem PHY layer?

Der sogenannte “PHY layer” heißt LoRa™ und ist proprietär (siehe oben). Damit sollte man sich bei Interesse naütlrich nicht zufriedengeben und die Funkspezifikation wurde auch schon untersucht; es gibt dazu z.B. einen sehr guten englischen Vortrag [Decoding the LoRa PHY – Dissecting a Modern Wireless Network for the Internet of Things](https://media.ccc.de/v/33c3-7945-decoding_the_lora_phy).