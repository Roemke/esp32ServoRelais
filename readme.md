Readme.md eher für mich, alles noch ein ziemlicher Bastelstatus ...

Umstellung auf platformIO und nochmal recherche bezüglich dessen, was ich
über den rasberry pi am solaredge inverter abrufen kann. Siehe 
/Data/Infos/raspberry/raspiFHEM/solaredge_modbus - mache daraus ein Repo auf
github, piSolarEdgeModbus


aeltere Notizen 
Projekt aus meinem RFID-Relais Projekt kopiert - da ich es immer vergesse bzw. Arduino Ide immer die Einstellungen
des aktuellen Projektes behält, statt sie pro Projekt zu speichern:
verwende D1 Mini ESP32 und Partion Minimal SPIFFS (Large Apps with OTA) 
außerdem hier jetzt esp32v3 - einige Aenderungen in ESPAsyncWebserver und
Servo noetig - nein hat nicht geklappt :-) siehe eigene readme

Hinweis: seit Ende 2024 sind solarzellen auf dem Dach, daher das Verzeichnis 
kopiert, ich kann die Steuerung jetzt nicht mehr am Hausverbrauch
festmachen, da die Photovoltaik immer versucht das System auf 0 verbrauch zu
bringen. Daher den branch masterModbus gewählt (modbus ist eine Möglichkeit 
den Wechselrichter lokal abzufragen, der zugehörige server läuft auf einem 
Raspberry pi und wird über einen Port angesprochen, dort liefert er json 
daten  kleines python Programm) 
Habe das leider nicht mehr weiter verfolgt. 

Ziel: 
 - Servo steuern (poti fuer den Inverter am Bluetti drehen)
 - bluetti auslesen und darstellen
 - Wert aus Tasmota IR-Kopf auslesen und darstellen 
 - Wert aus Tasmota Steckdose Bluetti-Inverter 
 - Wert aus Tasmota Steckdose Solar-Inverter (deye) 
 - bisschen Automatik einbauen 

Die Tasmota-Devices senden per mqtt an fhem, verwende die Werte hier nicht mehr, frage direkt ab. 

Bisher läuft 
 - Der Webserver mit websockets (da ich ihn vorher hatte)
 - Power wird dargestellt, habe pubsub mqtt client genommen
 - Servo lässt sich testweise drehen, auch einstellen
 - Werte aus mqtt werden dargestellt
 - Relais lassen sich testweise schalten, kann inzwischen umschalten in der 
   Einspeisung, Haus oder Bluetti, teils oder ganz
 - bluetti wird ausgelesen und schalten geht 
 - Bluetti von mqtt abgekapselt, eigene "Bibliothek" geschrieben
   ist nicht perfekt aber geht
 - alles auf github geschoben     
 - dieses gerät kann als mqtt in fhem eingebunden werden, es bekommt von fhem 
   die daten gesendet, dies nur im mqtt branch, der seit ein paar Wochen nicht mehr weiter entwickelt wird.
 - aber sende per mqtt um die Daten in fhem darstellen zu können und dort einen link auf das Webinterface zu ermöglichen
   hmm, ist das noch aktuell ist schon einiges an Zeit her 
 - umgestellt auf webapi der verschiedenen tasmota-devices, eine Steckdose am Deye-Inverter, eine Steckdose am Inverter, der über 12 Volt von der Bluetti versorgt wird, ein IR-Lesekopf mit 
   spezieller Tasmota-Version um den Stromzähler auszulesen
 
littlefs macht aerger - seltsam - brauche ich das? - erstmal raus

Rahmenbedingungen hier: 
 Grundverbrauch ca. 80 W wenn nichts läuft (ohne Heizung, die nimmt sich noch etwas9
 Speicherwürfel Bluetti kann einspeisen, zwischen 0 und 150 Watt ist es sinnvoll
 geht nur bis 150-200 Watt, dann heizt der Inverter zu viel - von wegen 500 W
 die Leistung, die der Inverter liefert und die die Bluetti liefert weichen 
 immer stärker voneinander ab. 

Erste Überlegungen:
 sinnvolle automatisierung wäre (Bluetti bei 10% ausschalten, auch wenn sie selbst abschaltet, 
 und Lithium tiefentladung eigentlich egal ist, wer weiß wie gut das geht) 
 Wenn Solar <= Hausverbrauch oder Hausverbrauch groesser als 400 Watt 
    Verbrauchen, beide Panels am Deye-Inverter
    regle Bluetti Inverter (wenn mehr als 10% )
 sonst 
    wenn Bluetti <=95%
       wenn Hausverbrauch groesser als  200 Watt 
            ein Panel an Deye, eines an Bluetti (mehr als 400 s. oben)
            evtl. regle Bluetti dazu 
       sonst  
         Lade Bluetti mit 2 Panels und regle Bluetti Inverter
    sonst 
       beide Panels an Deye Inverter
Irgendetwas in der obigen Richtung umgesetzt :-)
Manuelles schalten sollte möglich sein, Automatik dann aus (nicht getan) 
Regelung des Inverters mittels Servos sollte eine Art hysterese berücksichtigen, damit das Teil nicht dauernd dreht, nein, ist nicht zwingend funktioniert auch so, checke nur alle paar Minuten die Anpassung. 


Schaltung mit 4er Relais, für Voll laden von Bluetti müssen die Panels in Reihe geschaltet sein
der Deye-Inverter hat 2x2 Eingänge für je ein Panel 

quer richtung normally open, also ein, wenn Relais "an geschaltet"

      Panel1-   Panel1+           Panel2-  Panel2+ 
       |           |in              |in        |
       |           R2---------------R3         |in
       |in         |nc              |nc        R4------- Blue + 
       R1---------------------------x----------|-------- Blue - 
       |nc         |                |          |nc     
       |           |                |          |        
       |           |-------         |          |
       |                  |         |          |
       Deye1-   Deye2- ---|---------|          |
                          |                    |
       Deye1+   Deye2+ ---|--------------------|
         |----------------|
       
       
       R1-R4 geschaltet:           Bluetti wird voll geladen 

       R1-R4 nicht geschaltet:     Deye1 wird versorgt und Deye2 wird versorgt
  
       R1,R2,R3 nicht geschaltet      Deye 1 wird versorgt und Blue über Panel 2geladen 
       R4 geschaltet  
       
       R1 geschaltet, R2 nicht, evtl. doof Deye1 hat + aber keinen Bezug , also R2 vor R1 schalten (sollte aber egal sein)
       R2 geschaltet, R3 nicht, evtl. doof + P1 liegt auf - Deye2 - nicht machen R3 vorher schalten  
       R1 geschaltet, R3 nicht, evtl. auch doof Panel1 und Panel 2 bekommen gemeinsames - mögen sie das? (auch egal?) 
       
       also beim Wechsel Bluetti -> Deye Reihenfolge R1,2,3, ggf. 4 aus
       beim Wechsel von Bluetti + deye auf Bluetti -> Reihenfolge R3, R1, R2 ein
       Wechsel Blue + Deye auf Deye -> R1,R2,R3, R4 aus  
       Wechsel Deye auf Blue -> R3, R2, R4, R1 einschalten (hier wichtig R3 vor R2)
       das müsste es doch sein 
       

schade, nachdem sehr viel lief habe ich updates laufen lassen, da die arduino ide herum zickte (fehlermeldungen)
und bin auf arduino 2.1 gewechselt. jetzt bekomme ich den Servo nicht mehr zum laufen 
Bluetooth funktioniert auch nicht mehr, scheint sich aufzuhängen, warning beim compilieren

warning beim compilieren lässt sich eliminieren, durch verwendung anderer methode, aber das ganze
funktioniert nicht mehr, ich bekomme keine Verbindung mehr zu dem Teil.
Problem ist natürlich auch, dass ich die Bluetooth funktionalität kopiert habe um dann eine eigene klasse zu bauen, ohne die Thematik wirklich zu verstehen.

Nein, das stimmt so nicht, der connect funktioniert, den Write Request kann ich senden, offenbar liefert Bluetti Bluetooth dann eine Antwort - jedenfalls wenn man die 1.4.0 der Bibliothek verwendet, in der 1.4.1 wird mein Callback nicht aufgerufen. Nochmal das NimBLE analysiert, erkenne keinen Fehler in meinem (kopierten) Code. Verwende halt 1.4.0 dann geht es. 
Servo das gleiche Problem, siehe readmeServo, auch hier geht eine ältere Version, die neuere will einen neuen gcc und damit läuft das compilieren des Boards nicht. 

Leider dauert es eine Zeit bis der Deye Inverter realisiert, dass er wieder Solar-Spannung hat
so 5 - 10 Minuten scheinen normal zu sein eigentlich müsste das aber doch normal sein, wenn er morgens aufwacht.

Todo: Warning AsynchTCP nicht verwenden o.ä. anscheinend unterstützen auch die normalen Libraries jetzt asynd, nicht weiter geschaut. 

readmeEsp32V3.txt - versehentliches upgrade auf es32v3 - Fazit: das ist 2024 zu frueh

Lizenz / Herkunft Bluetti-Bibliothek
lib/Bluetti basiert auf https://github.com/mariolukas/Bluetti_ESP32_Bridge (GPL-3.0),
dort aufgeteilt in Bluetooth- und MQTT-Teil und von mir angepasst. Die Lizenz (GPLv3, 
lib/Bluetti/LICENSE) und der Herkunftshinweis in lib/Bluetti/README.md bleiben erhalten.
Das Projekt steht ebenfalls unter GPLv3 (LICENSE im Hauptverzeichnis).
lib/Bluetti ist ein normaler Ordner im Repo, kein Submodul mehr (vorher Gitlink ohne .git,
Änderungen wurden nicht verfolgt).

Änderungen Dezember 2026 (Bluetti-Bibliothek, Hänger/Verbindungsverlust)
 - Retry-Scan alle 30 s, wenn weder verbunden noch Scan aktiv (Bluetti schläft nachts)
 - Scan nicht mehr blockierend: start(10, nullptr, false) statt start(0), mit isScanning()-Prüfung
 - Queues: xQueueSend mit Timeout 0 statt portMAX_DELAY, Queues beim Connect zurücksetzen
 - BLE-Client wird einmal angelegt und wiederverwendet (vorher Speicherleck pro Reconnect),
   Rückgabewert von connect() wird geprüft
 - neu: bluettiACIn (AC-Ladeleistung) im Webinterface
 - Diagnose: DIAG-Zeile (Uptime, Heap, BLE-Status) alle 5 Minuten, Reset-Grund in den Startmeldungen

Notladen und Wecken der Bluetti (Winter, Dezember 2026)
Problem: Im Winter fehlt der Überschuss, die Bluetti wird nie von den Panels geladen, entlädt
sich langsam weiter. Sie startet laut Handbuch nur über Solar am PV-Eingang von selbst, nicht über den
AC-Lader (dann nur Hauptschalter von Hand). Bei "nur Deye" hängt kein Panel an der
Bluetti, sie liefert keine Status über bluetooth.
 - eBluetti wird wieder true, wenn 60 s keine Daten von der Bluetti kommen (lastBluettiData,
   bluettiDataTimeout). Das Webinterface zeigt dann "?".
 - Notladen (Flag notladen, in den Preferences gespeichert): Ladestand <= 10 % (notladenOn) -> an,
   >= 30 % (notladenOff) -> aus. Ein Panel an die Bluetti (Modus "beide"), DC-Ausgang aus,
   Servo stop, Automatik und manuelle Schalter (DC, Umschalten) gesperrt (automatikGesperrt()).
   Der Ladestand wird nur ausgewertet, wenn er nach einem Datenverlust neu gelesen wurde
   (bluettiPercentValid). Es gibt keinen Schalter im Webinterface. Ausweg: Bluetti von Hand
   einschalten und per AC-Lader auf >= 30 % bringen.
 - Wecken: keine Bluetti-Daten und Solar (totalSolar) >= 100 W seit 10 min (weckenWartezeit)
   -> 30 min (weckenDauer) ein Panel an die Bluetti. Meldet sie sich nicht: "Wecken erfolglos -
   Bluetti bitte einschalten", Panel zurück zum Deye. Nachts (Solar < 10 W) wird das
   zurückgesetzt, am nächsten Morgen gibt es einen neuen Versuch. Bei gesetztem Notladen-Flag
   beginnt der Versuch ohne Wartezeit, sobald Solar da ist.
 - Webinterface: Status unter "Blue State", roter Hinweis unter "manuelle Schalter und Information".
   notLadenStatus und gesperrt kommen in der status-Meldung (informClients).
 - Nach einem OTA-Upload den ESP von Hand neu starten (Reboot-Knopf), ElegantOTA startet nicht neu.
 - Schwellen und Zeiten sind Konstanten in main.cpp, nicht im Webinterface einstellbar.
