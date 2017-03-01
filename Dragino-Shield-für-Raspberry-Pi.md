# Warum diese Node

* Vorteile:
 * Für alle, die schon einen  Raspberry Pi haben
 * Für alle, die sich mit Linux leichter tun als mit Arduino und Co.
 * Wenn der Stromverbrauch nicht wichtig ist
* Nachteil
 * Größe
 * Stromverbrauch

# Kaufen

* Dragino Lora/GPS HAT 868 for Raspberry Pi:
 * exp-tech.de: http://www.exp-tech.de/dragino-lora-gps-hat (ca. 34 Euro)
* Raspberry Pi 2 oder 3: 
 * exp-tech.de: http://www.exp-tech.de/raspberry-pi-3-modell-b-1gb-ram (ca. 39 Euro)

# GPS aktivieren

Die Anleitung im Dragino Wiki befolgen: 

http://wiki.dragino.com/index.php?title=Getting_GPS_to_work_on_Raspberry_Pi_3_Model_B

**TODO**: Diese Anleitung hier selbst beschreiben.

# GPS Daten senden

Wir haben dazu eine kleine Demo-Applikation zusammengestellt, der alle Komponenten mitbringt:

* GPS Logger, der die GPS Daten in eine Datei schreibt
* TTN Sender, der die GPS Datei ausliest und via LoRa an TTN sendet
* systemd Services, der diese beiden Dienste beim booten direkt startet

## 1. Demo clonen

Am einfachsten, wenn man direkt auf dem Pi (via SSH) das Beispielrepository cloned:

    cd ~
    git clone 

(Wenn noch kein git installiert ist: `apt-get install git-core`)


## 2. Demo anpassen

### Service Files kopieren

Die beiden Dateien `geotagger.service` und `gpslogger.service` im Order `servicefiles` nach `/lib/systemd/system` kopieren und aktivieren:

    cp servicefiles/geotagger.service /lib/systemd/system
    cp servicefiles/gpslogger.service /lib/systemd/system

Wir gehen davon aus, dass die Demo in `/home/pi/geosender` liegen. Wenn nicht entpsrechend anpassen.


    