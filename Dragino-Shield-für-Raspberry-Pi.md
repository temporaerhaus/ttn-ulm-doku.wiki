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
    git clone git@github.com:verschwoerhaus/ttn-ulm-node-dragino.git geosender

Wenn noch kein git installiert ist: `apt-get install git-core`. Für die folgenden Beispiele wird davon ausgegangen, dass das Repository in den Ordner `/home/pi/geosender` gecloned wurde.

Es werden noch ein paar Libraries benötigt:

    sudo apt-get install python-gps gcc-6 g++-6

## 2. Demo anpassen

### Service Files kopieren

Die beiden Dateien `geotagger.service` und `gpslogger.service` im Order `servicefiles` nach `/lib/systemd/system` kopieren und aktivieren:

    cp servicefiles/geotagger.service /lib/systemd/system/
    cp servicefiles/gpslogger.service /lib/systemd/system/
    sudo systemctl enable geotagger.service
    sudo systemctl enable gpslogger.service
    
Wir gehen davon aus, dass die Demo in `/home/pi/geosender` liegen. Wenn nicht entpsrechend anpassen.

### TTN Credentials einfügen und compilen

Nun müssen die Daten deiner TTN App und Device angepasst werden. Wir nehmen die Daten aus der TTN Console und fügen diese ein:

    cd geosender/ttnsender/main
    nano geotagger.cpp            #(oder ein anderer texteditor deiner wahl)

Dort passen wir im oberen Bereich die folgenden Variablen an, die einfach aus der TTN Console kopiert werden. Darauf achten, dass das OTTA als Activation Mode ausgewählt ist:

    APPEUI[8]  = { <hier deine app eui> }; // lsb 
    DEVEUI[8]  = { <hier deine dev eui> }; // lsb
    APPKEY[16] = { <hier dein app key>  }; // msb

Beim Kopieren darauf achten, dass die richtige Byte Order (lsb, msb) ausgewählt ist.

Danach einfach compilen mit
   
    make

Danach sollte eine `geotagger` binary im selben Ordner liegen.

### Services aktivieren

Danach können beide Services aktiviert werden. Wenn alles geklappt hat, ein GPS Fix gefunden wurde und ein TTN Gateway in Reichweite ist, sollten die ersten Koordinaten in der TTN Console erscheinen.

    sudo systemctl start geotagger.service
    sudo systemctl start gpslogger.service


### TTN Payload function

Damit die Daten auf TTN-Seite besser lesbar sind, können diese mit folgender Payload Functio decodiert werden:

    function Decoder(bytes, port) {

      var lat = (bytes[0] + (bytes[1] << 8) + (bytes[2] << 16)) / 10000;
      var lng = (bytes[3] + (bytes[4] << 8) + (bytes[5] << 16)) / 10000;

      var decoded = {};
      decoded.lat = lat;
      decoded.lng = lng;

      return decoded;
    }    