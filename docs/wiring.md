# Verkabelungskonzept

## Pin-Belegung (ESP32-WROOM-32U DevKitC V4)

| Funktion | Modulfunktion | GPIO | Typ | Hinweis |
|---|---|---|---|---|
| BME280 SDA | Thermo-/Hygro-/Barosensor (Temp/Feuchte/Druck) | 21 | I2C | gemeinsamer Bus mit AS3935 |
| BME280 SCL | Thermo-/Hygro-/Barosensor (Temp/Feuchte/Druck) | 22 | I2C | gemeinsamer Bus mit AS3935 |
| AS3935 SDA | Blitzsensor (Franklin) | 21 | I2C | gemeinsamer Bus mit BME280 |
| AS3935 SCL | Blitzsensor (Franklin) | 22 | I2C | gemeinsamer Bus mit BME280 |
| AS3935 IRQ | Blitzsensor (Franklin) | 25 | Interrupt | Blitzereignis-Trigger |
| DS18B20 | Thermosensor (wasserdicht, Zusatzmessstelle) | 4 | 1-Wire | 4,7 kΩ Pull-up gegen 3,3V |
| Regenmesser (SEN-15901) | Niederschlagsmenge | 27 | Interrupt (Counter1) | Reed-Kontakt, Kippwaage |
| Anemometer (SEN-15901) | Windgeschwindigkeit | 14 | Interrupt (Counter2) | Reed-Kontakt |
| Windfahne (SEN-15901) | Windrichtung | 34 | ADC1 | Spannungsteiler/Potentiometer |
| dBA-Sensor (SEN0232) | Schallpegel (Lautstärke, A-bewertet) | 35 | ADC1 | analoger Ausgang, 0,6–2,6V |

**Warum genau diese Pins:**
- I2C-Bus (BME280 + AS3935) bewusst auf 21/22 — Tasmota-Standardbelegung, spart Konfigurationsaufwand
- Alle ADC-Pins bewusst auf **ADC1** (GPIO32–39) — ADC2 ist bei aktivem WLAN auf dem ESP32 nicht zuverlässig nutzbar
- Rain/Wind auf getrennte Interrupt-fähige GPIOs, da beide unabhängig voneinander und potenziell gleichzeitig Pulse liefern

## Pin-Position am ESP32-WROOM-32U DevKitC V4 (Board-Beschriftung)

Der 38-Pin-DevKitC-V4-Formfaktor (Espressif-Referenzdesign, auch von den meisten Klonen inkl. 32U/32UE-Antennenvariante 1:1 übernommen) hat zwei Header-Reihen. Die aufgedruckte Zahl neben "IO"/"GPIO" **ist** die GPIO-Nummer — falls auf deinem Board nur die nackte Zahl ohne "IO"-Präfix steht, bezeichnet sie trotzdem denselben GPIO. Position wird von der 3V3-/5V-Ecke aus gezählt (siehe Pin 1/19 je Reihe):

**Linke Reihe (J2), von oben nach unten:**

| Pos. | Aufdruck | GPIO | Im Projekt verwendet |
|---|---|---|---|
| 1 | 3V3 | – | 3,3V-Versorgung (mehrfach genutzt) |
| 2 | EN | – | |
| 3 | VP | GPIO36 | |
| 4 | VN | GPIO39 | |
| 5 | IO34 | GPIO34 | |
| 6 | IO35 | **GPIO35** | ✅ dBA-Sensor SEN0232 (ADC) |
| 7 | IO32 | **GPIO32** | ✅ „Option A3" — virtueller uDisplay-Marker fürs OLED, keine physische Funktion (siehe [tasmota-config.md](tasmota-config.md) Abschnitt 6) |
| 8 | IO33 | **GPIO33** | ✅ Windfahne (ADC) |
| 9 | IO25 | **GPIO25** | ✅ AS3935 IRQ |
| 10 | IO26 | GPIO26 | |
| 11 | IO27 | **GPIO27** | ✅ Regenmesser (Counter1) |
| 12 | IO14 | **GPIO14** | ✅ Anemometer (Counter2) |
| 13 | IO12 | GPIO12 | ⚠️ Strapping-Pin, beim Booten nicht belasten |
| 14 | GND | – | |
| 15 | IO13 | GPIO13 | |
| 16 | D2 | GPIO9 | ⚠️ intern für Flash-SPI, nicht verwenden |
| 17 | D3 | GPIO10 | ⚠️ intern für Flash-SPI, nicht verwenden |
| 18 | CMD | GPIO11 | ⚠️ intern für Flash-SPI, nicht verwenden |
| 19 | 5V | – | |

**Rechte Reihe (J3), von oben nach unten:**

| Pos. | Aufdruck | GPIO | Im Projekt verwendet |
|---|---|---|---|
| 1 | GND | – | |
| 2 | IO23 | GPIO23 | |
| 3 | IO22 | **GPIO22** | ✅ I2C SCL (BME280 + AS3935) |
| 4 | TX | GPIO1 | ⚠️ Serial-Konsole, beim Flashen/Debuggen belegt |
| 5 | RX | GPIO3 | ⚠️ Serial-Konsole, beim Flashen/Debuggen belegt |
| 6 | IO21 | **GPIO21** | ✅ I2C SDA (BME280 + AS3935) |
| 7 | GND | – | |
| 8 | IO19 | GPIO19 | |
| 9 | IO18 | GPIO18 | |
| 10 | IO5 | GPIO5 | ⚠️ Strapping-Pin |
| 11 | IO17 | GPIO17 | |
| 12 | IO16 | GPIO16 | |
| 13 | IO4 | **GPIO4** | ✅ DS18B20 (1-Wire) |
| 14 | IO0 | GPIO0 | ⚠️ Boot-Strapping-Pin, nicht belegen |
| 15 | IO2 | **GPIO2** | ✅ „LedLink" — Status-LED (WLAN/MQTT-Aktivität), optional. ⚠️ zusätzlich Strapping-Pin, aber unproblematisch (siehe [tasmota-config.md](tasmota-config.md) Abschnitt 7) |
| 16 | IO15 | GPIO15 | ⚠️ Strapping-Pin |
| 17 | D1 | GPIO8 | ⚠️ intern für Flash-SPI, nicht verwenden |
| 18 | D0 | GPIO7 | ⚠️ intern für Flash-SPI, nicht verwenden |
| 19 | CLK | GPIO6 | ⚠️ intern für Flash-SPI, nicht verwenden |

**Alle 9 im Projekt genutzten GPIOs (21, 22, 25, 4, 27, 14, 34, 35, 32) liegen auf normalen, unkritischen I/O-Pins — keine Kollision mit Boot-Strapping- oder internem Flash-SPI-Pin.** Quelle: [Espressif ESP32-DevKitC V4 User Guide](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32/esp32-devkitc/user_guide.html).

## Physische Pin-Zuordnung fürs Prep-Board

Diese Tabelle listet **jeden physischen Pin/Draht** der Bauteile und wohin er auf dem Prep-Board bzw. ESP32 gehört — als direkte Bau-Anleitung, unabhängig davon ob per RJ11-Stecker oder direkt verlötet.

| Bauteil | Modulfunktion | Bauteil-Pin/Ader | Ziel | Hinweis |
|---|---|---|---|---|
| BME280-Breakout | Thermo-/Hygro-/Barosensor | VCC | 3,3V | |
| BME280-Breakout | Thermo-/Hygro-/Barosensor | GND | GND | |
| BME280-Breakout | Thermo-/Hygro-/Barosensor | SDA | GPIO21 | gemeinsamer I2C-Bus mit AS3935 |
| BME280-Breakout | Thermo-/Hygro-/Barosensor | SCL | GPIO22 | gemeinsamer I2C-Bus mit AS3935 |
| AS3935-Modul | Blitzsensor (Franklin) | VCC | 3,3V | |
| AS3935-Modul | Blitzsensor (Franklin) | GND | GND | |
| AS3935-Modul | Blitzsensor (Franklin) | SDA (**auf CJMCU-3935 als „MOSI" beschriftet**, kein SDA-Aufdruck) | GPIO21 | gemeinsamer I2C-Bus mit BME280 |
| AS3935-Modul | Blitzsensor (Franklin) | SCL | GPIO22 | gemeinsamer I2C-Bus mit BME280 |
| AS3935-Modul | Blitzsensor (Franklin) | IRQ | GPIO25 | |
| AS3935-Modul | Blitzsensor (Franklin) | CS | GND | nur falls Platine SPI-Pins herausführt (bei I2C-Betrieb ungenutzt, aber nicht offen lassen) |
| AS3935-Modul | Blitzsensor (Franklin) | MISO | GND | s.o. |
| AS3935-Modul | Blitzsensor (Franklin) | SI | 3,3V | s.o. |
| AS3935-Modul | Blitzsensor (Franklin) | A0 / A1 (falls auf der Platine vorhanden) | 3,3V | setzt I2C-Adresse auf `0x03` (von Tasmota/Doku so erwartet) |
| DS18B20-Sonde | Thermosensor (wasserdicht, Zusatzmessstelle) | VCC (meist rot) | 3,3V | |
| DS18B20-Sonde | Thermosensor (wasserdicht, Zusatzmessstelle) | GND (meist schwarz) | GND | |
| DS18B20-Sonde | Thermosensor (wasserdicht, Zusatzmessstelle) | DATA (meist gelb) | GPIO4 | + 4,7 kΩ Pull-up zwischen DATA und 3,3V |
| SEN0232 (dBA) | Schallpegel (Lautstärke, A-bewertet) | VCC | 3,3V/5V (Modulaufdruck prüfen) | |
| SEN0232 (dBA) | Schallpegel (Lautstärke, A-bewertet) | GND | GND | |
| SEN0232 (dBA) | Schallpegel (Lautstärke, A-bewertet) | AOUT | GPIO35 | |
| SSD1306-OLED (optional) | Anzeige (Live-Werte am Gehäuse) | VCC | 3,3V | |
| SSD1306-OLED (optional) | Anzeige (Live-Werte am Gehäuse) | GND | GND | |
| SSD1306-OLED (optional) | Anzeige (Live-Werte am Gehäuse) | SDA | GPIO21 | dritter Teilnehmer am selben I2C-Bus (BME280+AS3935) |
| SSD1306-OLED (optional) | Anzeige (Live-Werte am Gehäuse) | SCL | GPIO22 | dritter Teilnehmer am selben I2C-Bus (BME280+AS3935) |
| SEN-15901 Regenmesser | Niederschlagsmenge | Ader A (Reed-Kontakt, polaritätsfrei) | GND | RJ11-Pin: siehe Tabelle unten |
| SEN-15901 Regenmesser | Niederschlagsmenge | Ader B (Reed-Kontakt, polaritätsfrei) | GPIO27 | ESP32-interner Pull-up i.d.R. ausreichend |
| SEN-15901 Anemometer | Windgeschwindigkeit | Ader A (Reed-Kontakt, polaritätsfrei) | GND | RJ11-Pin: siehe Tabelle unten |
| SEN-15901 Anemometer | Windgeschwindigkeit | Ader B (Reed-Kontakt, polaritätsfrei) | GPIO14 | ESP32-interner Pull-up i.d.R. ausreichend |
| SEN-15901 Windfahne | Windrichtung | Ader A (variabler R, polaritätsfrei) | GND | RJ11-Pin: siehe Tabelle unten |
| SEN-15901 Windfahne | Windrichtung | Ader B (variabler R, polaritätsfrei) | Spannungsteiler-Knoten → GPIO33 | zusätzlich fester Widerstand (empfohlen 10 kΩ, 1%) zwischen 3,3V und diesem Knoten nötig |

### RJ11-Pinbelegung SEN-15901 (verifiziert gegen Fine-Offset-Original-Datenblatt)

Der SEN-15901 basiert, wie in [misol-compatibility.md](misol-compatibility.md) bereits hergeleitet, auf Fine-Offset-Sensorik. Das Original-Datenblatt des Herstellers (Shenzhen Fine Offset Electronics, `DS-15901-Weather_Meter.pdf`) gibt die Pinbelegung explizit an:

| Sensor | RJ11-Kabel | Belegte Pins | Funktion |
|---|---|---|---|
| Regenmesser | eigenes, separates RJ11-Kabel | die **beiden mittleren** Kontakte | Reed-Kontakt (Schalter, kein Polaritätsbezug) |
| Anemometer | **gemeinsames** RJ11-Kabel mit Windfahne (kurzes Verbindungskabel am Sensorarm) | Pins **2 + 3** (innere Adern) | Reed-Kontakt (Schalter) |
| Windfahne | **gemeinsames** RJ11-Kabel mit Anemometer | Pins **1 + 4** (äußere Adern) | 8-Schalter/Widerstands-Netzwerk, 891 Ω–120 kΩ je nach Richtung |

> Das Datenblatt nennt keine Aderfarben (die sind laut Community-Berichten nicht über alle Fine-Offset-Klone hinweg einheitlich) — deshalb im Zweifel per Multimeter-Durchgangsprüfung gegen die Pin-Nummern verifizieren, bevor final verlötet wird.

### RJ11 entfernen und direkt aufs Prep-Board verbinden

Da alle drei SEN-15901-Sensoren reine Schalter bzw. ein reines Widerstandsnetzwerk sind (**keine Polarität**, keine aktive Elektronik), ist das Entfernen der RJ11-Stecker unkritisch:

1. RJ11-Stecker abschneiden, Kabel ca. 1–2 cm abisolieren
2. Mit Multimeter im Durchgangs-/Widerstandsmodus **die beiden Adern von Regenmesser und Anemometer/Windfahne-Gemeinschaftskabel eindeutig paaren** — wichtig ist nur, dass die beiden Adern der Windfahne nicht mit denen des Anemometers vertauscht werden (beide stecken im selben Kabel)
3. Windfahne: Probe drehen und Widerstand zwischen ihren beiden Adern messen (sollte je nach Richtung zwischen ~688 Ω und ~120 kΩ liegen, siehe Widerstandstabelle in [tasmota-config.md](tasmota-config.md)) — damit ist die Zuordnung zweifelsfrei bestätigt
4. Anemometer/Regenmesser: Adern einfach durchklingeln (Kontakt schließt beim Drehen der Becher bzw. beim Kippen der Wippe) — Polarität egal, eine Ader auf GND, andere auf den jeweiligen GPIO
5. Alle Verbindungen auf dem Prep-Board mit Schraub-/Verbindungsklemmen (siehe [bom.md](bom.md) Punkt 13) statt direkt verlöten — erleichtert spätere Fehlersuche/Austausch

Alternative ohne Auftrennen: RJ11-Buchsen (6P4C) aufs Prep-Board löten/kleben und die Original-Stecker einfach einstecken — spart das Auftrennen, braucht aber zusätzliche Buchsenteile (nicht in der BOM enthalten).

## Blockschaltbild

```mermaid
graph LR
    ESP32["ESP32-WROOM-32U<br/>DevKitC V4"]

    subgraph I2C-Bus [I2C-Bus – GPIO21/22]
        BME280["BME280<br/>Temp / Feuchte / Druck"]
        AS3935["AS3935<br/>Blitzsensor"]
    end

    DS18B20["DS18B20<br/>wasserdichte Temp-Sonde"]
    RAIN["Regenmesser<br/>SEN-15901"]
    ANEMO["Anemometer<br/>SEN-15901"]
    VANE["Windfahne<br/>SEN-15901"]
    DBA["SEN0232<br/>dBA-Sensor"]
    ANT["Externe WLAN-Antenne<br/>via U.FL"]

    ESP32 -->|SDA/SCL GPIO21/22| BME280
    ESP32 -->|SDA/SCL GPIO21/22| AS3935
    ESP32 -->|IRQ GPIO25| AS3935
    ESP32 -->|1-Wire GPIO4| DS18B20
    ESP32 -->|Interrupt GPIO27| RAIN
    ESP32 -->|Interrupt GPIO14| ANEMO
    ESP32 -->|ADC1 GPIO33| VANE
    ESP32 -->|ADC1 GPIO35| DBA
    ESP32 -.->|U.FL/IPEX| ANT
```

## Stromversorgung

```mermaid
graph TD
    MAINS["5V-Zuleitung<br/>(wetterfestes Kabel)"]
    USB["USB-Netzteil / USB-Buchse<br/>im Gehäuse"]
    ESP32V["ESP32 5V-Pin"]
    LDO["Onboard-LDO<br/>(auf DevKitC-Board)"]
    V33["3,3V-Schiene"]

    MAINS --> USB --> ESP32V --> LDO --> V33
    V33 --> BME280V["BME280"]
    V33 --> AS3935V["AS3935"]
    V33 --> DS18B20V["DS18B20"]
    V33 --> DBAV["SEN0232"]
```

**Hinweis Stromversorgung:** AS3935 und SEN0232 ziehen kontinuierlich Strom (kein reines Low-Power-Projekt). Bei der Solar-Alternative (siehe [bom.md](bom.md)) den Akku entsprechend großzügig dimensionieren.

⚠️ **Kein Spannungsteiler zur Stromversorgung verwenden!** Ein Widerstandsteiler funktioniert nur für Signale mit vernachlässigbarem Strom (wie bei der Windfahne), nicht zum Versorgen des ESP32 selbst — der zieht stark schwankenden Strom (WLAN-Sendespitzen bis 300–500 mA), ein Spannungsteiler würde dabei einbrechen (Reset-Schleifen). Der 5V-Pin des DevKitC-Boards hat bereits einen eingebauten LDO-Regler auf 3,3V — 5V-Zuleitung einfach direkt an den 5V-Pin (oder über USB).

⚠️ **Fallstrick, live gefunden (2026-07-18):** Manche moderne USB-C-Schnelllade-Netzteile (PD/QC) liefern **ganz ohne Spannung**, solange keine Aushandlung mit einer "intelligenten" Gegenstelle stattfindet — ein einfaches ESP32-Board handelt das oft nicht aus, das Board bleibt dann komplett dunkel (LED, OLED, alle Sensor-LEDs aus). Fix: einfaches "dummes" 5V/1–2A-USB-Netzteil ohne Fast-Charge/PD-Funktion verwenden (z.B. altes Handy-Ladegerät, Powerbank).

## Verkabelungs-Reihenfolge (empfohlen)

1. Erst auf dem Breadboard alle Sensoren einzeln gegen den ESP32 testen (I2C-Scan für BME280/AS3935, `OneWire`-Scan für DS18B20, ADC-Rohwerte für Windfahne/dBA), **bevor** final ins Gehäuse verlötet/verklemmt wird
2. I2C-Bus zuerst (BME280 + AS3935) — beide Adressen per `I2CScan`-Kommando in Tasmota gegenprüfen (AS3935-Klone laufen oft auf Adresse `0x03`)
3. Danach 1-Wire (DS18B20), dann die beiden Interrupt-Leitungen (Regen/Wind), zuletzt die ADC-Leitungen (Windfahne/dBA)
4. Erst nach erfolgreichem Einzeltest final ins IP65-Gehäuse verkabeln (Zugentlastung an jeder Kabelverschraubung nicht vergessen)

## Fritzing-Projektdatei

[`fritzing/IceWeatherstation.fzz`](fritzing/IceWeatherstation.fzz) — Breadboard-Verdrahtungsplan für die komplette Station (ESP32 + BME280 + AS3935 + DS18B20 + Regenmesser/Anemometer/Windfahne + dBA-Sensor + OLED + Status-LED), programmatisch aus dieser Pin-Tabelle generiert (2026-07-19).

⚠️ **Bekannte Einschränkungen (Hand-Erzeugung ohne Fritzing-GUI zur visuellen Prüfung):**
- **ESP32-WROOM-32U DevKitC V4:** echtes, community-gepflegtes Fritzing-Part ([Fritzing-Forum](https://forum.fritzing.org/t/esp32-devkitc-v4-ready/17213)), Pin-für-Pin gegen die Tabelle oben verifiziert (alle 9 im Projekt genutzten GPIOs stimmen exakt überein) — in der `.fzz` eingebettet, kein separater Download nötig.
- **BME280, DS18B20:** echte, passende Fritzing-Core-Parts (SparkFun-Breakout bzw. DS18B20-Sonde).
- **AS3935, SEN0232 (dBA), SSD1306-OLED:** Für diese drei existiert **kein** exaktes Fritzing-Part — im Bild durch elektrisch/pin-technisch passende Platzhalter-Footprints ersetzt (MPU6050/GY-521 fürs AS3935 wegen INT+I2C-Pins, TEMT6000-Breakout fürs dBA-Modul wegen VCC/GND/Signal, Grove-OLED fürs SSD1306 wegen GND/VCC/SDA/SCL) — Beschriftung im Bauteil-Titel macht das jeweils kenntlich. Optik weicht daher vom realen Bauteil ab, die Pin-Zuordnung/Verdrahtung selbst ist korrekt.
- **Regenmesser/Anemometer:** als Reed-Kontakt-Bauteil dargestellt, **Windfahne** als variabler Widerstand (2 der 3 Pins genutzt) — beides funktional exakt, wie im SEN-15901 auch tatsächlich verbaut.
- Die Netzliste (welcher Pin mit welchem verbunden ist) wurde direkt aus der obigen Tabelle erzeugt. **Update 2026-07-19 (1):** Pin-Positionen direkt aus den SVG-Koordinaten jedes Bauteils berechnet (Transformationskette pro Connector aufgelöst, korrekt für Rotation/Skalierung/mm-vs-Zoll) — Wires liegen exakt auf den Anschluss-Pins.
- **Update 2026-07-19 (2), kreuzungsfreies Routing:** Statt jedes Bauteil direkt sternförmig mit dem ESP32 zu verbinden (was zwangsläufig zu einem Wire-Gewirr an einem Punkt führt, siehe Screenshot-Beispiel BME280), sind gemeinsame Signale jetzt als **Bus-Ketten** verlegt: 3,3V/GND/SDA/SCL laufen als eine Leitung nacheinander durch alle Bauteile, die sie brauchen (ESP32 → BME280 → AS3935 → OLED usw.), statt N-mal einzeln zum ESP32 zurück. Die vier Sammelleitungen (3,3V, SDA, SCL, AS3935-INT) sind zusätzlich als eigene, klar getrennte "Lanes" **oberhalb** der gesamten Schaltung verlegt (jede auf eigener Höhe mit kleinem X-Versatz), beide GND-Ketten (links/rechts) laufen unterhalb — dadurch kreuzt keine Leitung eine andere. Bauteile sind passend zur Pin-Reihenfolge am ESP32 (links: GPIO34/35/27/14+GND, rechts: SDA/SCL/GPIO4/GPIO2+GND) in zwei Spalten links/rechts vom ESP32 angeordnet. Einzige technisch unvermeidbare Ausnahme: `AS3935 INT` muss auf `GPIO25` (linke Pinreihe), obwohl AS3935 selbst wegen des I2C-Busses rechts sitzt — dafür bekommt genau diese eine Leitung ihre eigene, höchste Lane, damit sie nichts anderes kreuzt.
- **Update 2026-07-19 (3), echte Fritzing-Verifikation + Schematic/Code:** Ab hier nicht mehr blind gebaut — Fritzing 1.0.1 + Parts-Datenbank lokal installiert und die Datei per Xvfb (virtueller X-Server) tatsächlich in der echten App geöffnet und screenshot-geprüft, statt nur die XML-Struktur zu validieren. Dabei zwei echte Fehler gefunden und live gefixt: (a) eine verbliebene Kreuzung zwischen Windfahne, ihrem Spannungsteiler-Widerstand und dem SEN0232 (Widerstand saß versetzt statt in der Signalspalte); (b) bestätigt, dass Fritzing die eigentliche Verkabelung **pro Ansicht getrennt** speichert — Verbindungen aus der Breadboard-Ansicht erscheinen NICHT automatisch als Ratsnest in Schematic/PCB (mehrfach getestet, auch mit gespiegelten `connects`-Einträgen — hat nicht funktioniert). **Schematic-Ansicht** zeigt daher alle 13 Bauteile mit korrekten Schaltzeichen in sauberem Raster, aber **ohne** Verbindungslinien — die müssten in Fritzing selbst nachgezogen werden (Status "No connections to route" beim Öffnen ist erwartet, kein Fehler). Gleiches gilt für die PCB-Ansicht (nur Footprint-Platzierung, keine Traces).
- **Code-Tab befüllt:** Fritzings eingebauter "Code"-Tab (normalerweise für Arduino-Sketches) enthält jetzt zwei Dateien als Referenz: `IceWeatherstation_TasmotaBacklog.ino` (= `firmware/config/backlog.txt`, die Tasmota-Konsolen-Befehle) und `IceWeatherstation_autoexec.ino` (= `firmware/berry/autoexec.be`, das Dashboard-Skript) — beide sind **kein** kompilierbarer Arduino-Code, nur mit `.ino`-Endung gespeichert, weil Fritzings Code-Tab keine andere Dateiendung zulässt. Einbettung live verifiziert: beim Öffnen in einer frischen Fritzing-Instanz (andere Prozess-ID, simuliert einen fremden Rechner) zeigt die Statuszeile korrekt „File … was restored from the .fzz file" — die Dateien sind also wirklich im `.fzz` eingebettet, nicht nur über einen lokalen Pfad verlinkt.
- ⚠️ **Fallstrick, live gefunden:** Öffnet man die `.fzz` in Fritzing und speichert dort einmal ab, entfernt Fritzing das eingebettete ESP32-Bauteil automatisch aus der Zip-Datei (es wird beim ersten Laden in Fritzings eigene lokale Parts-Datenbank importiert und gilt danach als "lokal vorhanden", nicht mehr bundle-pflichtig) — das **zerstört die Portabilität** auf einem dritten Rechner. Für Bearbeitungen daher: entweder das ESP32-Bauteil einmal dauerhaft in die eigene Fritzing-Installation importieren (dann ist es kein Problem mehr), oder nach jeder Bearbeitung prüfen, ob `part.ESP32_DevKitc_V4_1.fzp` + die 3 zugehörigen SVGs noch in der `.fzz` (als ZIP) enthalten sind.

Weiter mit: [tasmota-config.md](tasmota-config.md) für die Firmware-Seite dieser Verkabelung.

## Fehlersuche Windfahne (Stand 2026-12-27)

Am ersten Gerät liegt die Windfahne auf **IO33**: schwarze Ader an den Knoten (IO33 + 10 kΩ nach 3V3), grüne Ader an GND. Aderfarben können je Exemplar abweichen.

| Beobachtung bei `ANALOG.A1` | Bedeutung |
|---|---|
| fest ca. 176 | 0 V am Eingang (niedrigster angezeigter Wert): vom 3V3 kommt nichts am Knoten an |
| springt bei stillstehender Fahne stark | Knoten offen, Wackelkontakt |
| stabile Stufen zwischen ca. 290 und 3800 beim Drehen | in Ordnung |

**Bootschleifen-Schutz:** Nach mehreren Neustarts kurz hintereinander (An-/Abstecken, Wackler) setzt Tasmota GPIO-Zuordnung, Regeln und Display zurück. Dann die GPIO-Befehle aus [tasmota-config.md](tasmota-config.md) erneut setzen, `DisplayModel 17`, `CounterDebounce 10`, `AdcParam1 6,0,0,0,0`, `AdcParam2 6,745,3226,30,130`. **Rule1 bleibt aus**, wenn `autoexec.be` das OLED beschreibt, sonst überschreiben sich beide.
