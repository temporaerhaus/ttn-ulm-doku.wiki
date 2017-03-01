## 


## Was bedeuten eigentlich die Abkürzungen _TTN_, _LoRa_, _LoRaWAN_, _MQTT_ und Co.?

* _TTN_ = [The Things Network](https://www.thethingsnetwork.org/), eine weltweite Gemeinschaft, die ein Funknetzwerk für das Internet der Dinge aufbauen möchte.
* _LoRa™_ ist die Bezeichnung für eine langstrecken niedrigenerige Funkmodulation, eine proprietäre Entwicklung von [Semtech](http://www.semtech.com/). D.h. es ist eine Funktechnik oder -spezifikation (auch _PHY layer_) wie Bluetooth oder WLAN, nur mit eben anderen Eigenschaften, spezialisiert auf Anwendungen für das sogenannte „Internet der Dinge“; siehe TODO. (Quelle: LoRaWAN Specification V1.0.2, S. 8)
* _LoRaWAN™_ ist ein Netzwerkprotokoll, das auf _LoRa_ basiert und die von „den Dingen“ (siehe Node) verschickten Daten im Internet abrufbar macht. (Quelle: LoRaWAN Specification V1.0.2, S. 6)
* _MQTT_ = Message Queue Telemetry Transport


## Wie funktioniert das ganze eigentlich „funktechnisch“, also auf dem PHY layer?

Der sogenannte “PHY layer” heißt LoRa™ und ist proprietär (siehe oben). Damit sollte man sich bei Interesse naütlrich nicht zufriedengeben und die Funkspezifikation wurde auch schon untersucht; es gibt dazu z.B. einen sehr guten englischen Vortrag [Decoding the LoRa PHY – Dissecting a Modern Wireless Network for the Internet of Things](https://media.ccc.de/v/33c3-7945-decoding_the_lora_phy).