# Scope Web-GUI for Batronix Magnova (beta)

English · [Deutsch weiter unten](#deutsch)

Browser interface for the Batronix Magnova oscilloscope over Ethernet: live waveform, measurements, protocol decoders,
history analysis and logger. No VISA, no drivers, no extra packages. More pictures: <https://ub74.github.io>

**Unofficial private project.** Not a product of Batronix, not supported or endorsed by Batronix.

## ⚠ Please read first

- **Beta, use at your own risk.** Developed and tested with one BMO350, firmware **1.10.2**. Other models and
  firmware versions are untested.
- **The scope can switch itself off.** Some remote commands make the scope power down or require a restart (a firmware
  problem, reported to Batronix). The GUI avoids the known cases, but a residual risk remains. Save your settings on
  the scope first, and do not use the GUI for unattended or critical measurements.
- **If the scope switches off after a change of time/div,** set "Pause after time/div change" (page "Settings") to 500 ms and please report it.
- **Be careful with your own commands on the page "SCPI".** Never send `:CHANnel<n>:DIVisor 0`, very large time bases
  or a large `:TIMebase:OFFSet` at a small time/div. `:SEQuence:WAIT?` blocks the remote interface when the scope is
  stopped, until RUN is pressed on the scope.

## Download

1. Open [Releases](https://github.com/ub74/ub74.github.io/releases) and download `scope_web_gui_<version>_beta.zip` under
   "Assets". **Not "Source code (zip)":** GitHub adds that file automatically, it does not contain the GUI.
2. Unzip it completely, do not start it from inside the ZIP.

**Windows warning:** the files are not signed, so "Windows protected your PC" can appear at the first start. If you downloaded
the ZIP from the page above, choose "More info" → "Run anyway".

## Try it without a scope

| Windows | Linux/macOS (needs `python3`) |
|---|---|
| `simulator_start.bat` | `./simulator_start.sh` |

This starts a simulator and opens the GUI; the address is already entered, press "Connect" at the top right. Closing the window ends both. Signals: CH1 sine, CH2 square, CH3 triangle, CH4 UART (new data in every capture, `--uart-fixed` = always the same). The edge trigger works (source, level, slope), the other trigger types do not.

Other protocols: start it from a command line with an option, for example I²C:

```
.\simulator_start.bat --i2c "1,2"
```

| Protocol | Option | Channels |
|---|---|---|
| I²C | `--i2c "1,2"` | CH1 SDA, CH2 SCL |
| SPI | `--spi "1,2,3,4"` | CH1 CS, CH2 SCK, CH3 MOSI, CH4 MISO |
| CAN | `--can 4` | CH4 |
| LIN | `--lin 4` | CH4 |
| I²S | `--i2s "2,1,3"` | CH2 BCLK, CH1 WS, CH3 SD |
| 1-Wire | `--onewire 4` | CH4 |
| SENT | `--sent 4` | CH4 |
| DMX512 | `--dmx 4` | CH4 |
| SMBus | `--smbus "1,2"` | CH1 SDA, CH2 SCL |
| MDIO | `--mdio "1,2"` | CH1 MDC, CH2 MDIO |

Then switch on the channels, set them to 1 V/div and time/div to about 100 µs (LIN, DMX512 and 1-Wire about 2 ms), and choose the protocol and its channels in the decoder card. Many protocols can also send faulty
frames, for example `--can 4 --can-err crc`. The Linux/macOS script takes the same options.

## Use it with your scope

1. Enable the network on the scope and note its IP address.
2. Start `web_gui_start.bat` (Linux/macOS: `./web_gui_start.sh`). The GUI opens at <http://127.0.0.1:8000>.
3. Enter the IP address at the top right and press "Connect".
4. Switch on "Live" or press "Get waveform".

**No AWG option?** Switch off "AWG (function generator)" on the page "Settings" before connecting. Otherwise the first connection
takes about 5 s longer; the GUI then stops asking by itself.

The start script opens a small program ("bridge") in a window; closing the window ends it. It is needed because a
browser cannot open the connection to the scope (TCP port 5025) itself. It accepts connections from your own PC only.

**Python:** the ZIP under "Releases" brings its own Python for Windows. Otherwise Python 3 must be installed
(tested with 3.14). **Browser:** current Firefox, Chrome or Edge; made for screens of 1920 × 1080 or larger.
Language: English or German, page "Settings".

## Check your scope

`hardware_check` tests whether your scope understands everything the GUI asks for. It changes no settings and takes less than a
minute. Please press "Disconnect" in the GUI first.

| Windows | Linux/macOS |
|---|---|
| `hardware_check.bat <IP>` | `./hardware_check.sh <IP>` |

The result is shown in the window and saved as `hardware_report.json` in the same folder, without
serial number and IP address. The report is very welcome in an issue, especially from a BMO100 or BMO200, with another
firmware version or without the AWG option.

## What it can do

- **Live waveform** with zoom, cursors, annotations, reference and math traces, mask test
- **Measurements** with statistics, histogram and trend, also phase and delay between channels
- **Decoders** on up to four buses: UART, I²C, SPI, parallel, DMX512, LIN, SMBus, MDIO, I²S, CAN, 1-Wire, SENT;
  tables, search, CSV, eye diagram. Protocol detection: Alt + drag a frame around the traces
- **Analyse**: copies the history of the scope to the PC and searches or measures all records
- **Long-term logger** for measurements and UART messages, stores waveforms on limit violations
- **Remote control** of channels, time base, trigger (all types except "Decode") and function generator
- Save and reopen captures (`.mgc`), export CSV and PNG, color themes

The pages "Help" and "Keybindings" explain everything that is not obvious, for example the mouse functions.

## Known limits

- About 7 waveforms per second with one channel, about 3 with four. The scope answers slowly and needs pauses between
  two fetches.
- While the GUI fetches waveforms, the scope captures fewer waveforms. For undisturbed capturing use the phase
  "Acquisition" at the top, then "Analyse".
- Digital channels D0–D15 are not supported: the scope does not provide their data over SCPI.
- The GUI works around several firmware problems of the scope. What they are and which settings belong to them is described on
  the page "Help", topic "Workarounds".
- Comments in the code refer to `docs/…`: these are internal notes that are not included.

## Feedback

Please open an **issue** here on GitHub. Helpful details:

- version of the GUI (top left), model and firmware of the scope, operating system and browser
- what you did, what you expected and what happened; a picture (button "PNG") if possible
- the report of `hardware_check`, if the connection or single settings do not work
- if the scope switched off or stopped answering: the last action, and the newest file in `data/debug`

**Privacy:** nothing is sent anywhere, everything stays on your PC. Pictures of the GUI and the files in `data/debug` show
"dummy" instead of the serial number and IP address of your scope. Only saved captures (`.mgc`) contain the real **serial
number**.

## Licence

Free for private, non-commercial testing. No redistribution, no commercial use, see [LICENSE.txt](LICENSE.txt).
Please share the link instead of the files.

---

<a id="deutsch"></a>
# Scope Web-GUI für Batronix Magnova (Beta)

Browser-Oberfläche für das Oszilloskop Batronix Magnova über Ethernet: Live-Kurven, Messungen, Protokoll-Dekoder,
Auswertung der History und Logger. Kein VISA, kein Treiber, keine Zusatzpakete. Mehr Bilder: <https://ub74.github.io>

**Inoffizielles, privates Projekt.** Kein Produkt von Batronix, von Batronix weder unterstützt noch empfohlen.

## ⚠ Bitte zuerst lesen

- **Beta, Nutzung auf eigene Gefahr.** Entwickelt und getestet mit einem BMO350, Firmware **1.10.2**. Andere Modelle
  und Firmware-Versionen sind ungetestet.
- **Das Scope kann sich selbst abschalten.** Einzelne Fernsteuer-Befehle schalten das Scope ab oder machen einen
  Neustart nötig (ein Problem der Firmware, Batronix ist informiert). Die GUI vermeidet die bekannten Fälle, ein
  Restrisiko bleibt. Sichere vorher deine Einstellungen am Scope und nutze die GUI nicht für unbeaufsichtigte oder
  kritische Messungen.
- **Schaltet sich das Scope nach einem Zeit/Div-Wechsel ab,** „Pause nach Zeit/Div-Wechsel“ (Seite „Einstellungen“) auf 500 ms stellen und bitte melden.
- **Vorsicht mit eigenen Befehlen auf der Seite „SCPI“.** Nie `:CHANnel<n>:DIVisor 0`, sehr große Zeitbasen oder ein
  großes `:TIMebase:OFFSet` bei kleiner Zeit/Div senden. `:SEQuence:WAIT?` blockiert bei gestopptem Scope die
  Fernsteuerung, bis am Scope RUN gedrückt wird.

## Herunterladen

1. [Releases](https://github.com/ub74/ub74.github.io/releases) öffnen und unter „Assets“ die Datei
   `scope_web_gui_<Version>_beta.zip` herunterladen. **Nicht „Source code (zip)“:** Diese Datei fügt GitHub automatisch
   hinzu, sie enthält die GUI nicht.
2. Vollständig entpacken, nicht direkt aus dem ZIP starten.

**Windows-Warnung:** Die Dateien sind nicht signiert, deshalb kann beim ersten Start „Der Computer wurde durch Windows
geschützt“ erscheinen. Stammt das ZIP von der Seite oben, „Weitere Informationen“ → „Trotzdem ausführen“ wählen.

## Ohne Scope ausprobieren

| Windows | Linux/macOS (braucht `python3`) |
|---|---|
| `simulator_start.bat` | `./simulator_start.sh` |

Startet einen Simulator und öffnet die GUI; die Adresse ist schon eingetragen, oben rechts „Verbinden“ drücken. Das Schließen des Fensters beendet beides. Signale: CH1 Sinus, CH2 Rechteck, CH3 Dreieck, CH4 UART (in jeder Aufnahme andere Daten, `--uart-fixed` = immer dieselben). Der Flankentrigger funktioniert (Quelle, Pegel, Flanke), die anderen Triggerarten nicht.

Weitere Protokolle: in der Eingabeaufforderung mit einer Option starten, zum Beispiel I²C:

```
.\simulator_start.bat --i2c "1,2"
```

| Protokoll | Option | Kanäle |
|---|---|---|
| I²C | `--i2c "1,2"` | CH1 SDA, CH2 SCL |
| SPI | `--spi "1,2,3,4"` | CH1 CS, CH2 SCK, CH3 MOSI, CH4 MISO |
| CAN | `--can 4` | CH4 |
| LIN | `--lin 4` | CH4 |
| I²S | `--i2s "2,1,3"` | CH2 BCLK, CH1 WS, CH3 SD |
| 1-Wire | `--onewire 4` | CH4 |
| SENT | `--sent 4` | CH4 |
| DMX512 | `--dmx 4` | CH4 |
| SMBus | `--smbus "1,2"` | CH1 SDA, CH2 SCL |
| MDIO | `--mdio "1,2"` | CH1 MDC, CH2 MDIO |

Danach die Kanäle einschalten, auf 1 V/Div und Zeit/Div auf etwa 100 µs stellen (LIN, DMX512 und 1-Wire etwa 2 ms) und in der Karte des Dekoders Protokoll und Kanäle wählen. Viele Protokolle können auch
fehlerhafte Frames senden, zum Beispiel `--can 4 --can-err crc`. Das Skript für Linux/macOS nimmt dieselben Optionen.

## Mit dem eigenen Scope

1. Am Scope das Netzwerk einschalten und die IP-Adresse notieren.
2. `web_gui_start.bat` starten (Linux/macOS: `./web_gui_start.sh`). Die GUI öffnet sich unter <http://127.0.0.1:8000>.
3. Oben rechts die IP-Adresse eintragen und „Verbinden“ drücken.
4. „Live“ einschalten oder „Kurve holen“ drücken.

**Kein AWG-Modul?** Auf der Seite „Einstellungen“ vor dem Verbinden „AWG (Funktionsgenerator)“ ausschalten. Sonst dauert das
Verbinden etwa 5 s länger; danach fragt die GUI von selbst nicht weiter.

Das Startskript öffnet ein kleines Programm („Bridge“) in einem Fenster; wird das Fenster geschlossen, ist es beendet.
Es ist nötig, weil ein Browser die Verbindung zum Scope (TCP-Port 5025) nicht selbst öffnen kann. Es nimmt nur
Verbindungen vom eigenen PC an.

**Python:** Das ZIP unter „Releases“ bringt für Windows ein eigenes Python mit. Sonst muss Python 3 installiert sein
(getestet mit 3.14). **Browser:** aktueller Firefox, Chrome oder Edge; ausgelegt für Bildschirme ab 1920 × 1080.
Sprache: beim ersten Start Englisch, Deutsch auf der Seite „Settings“ wählen.

## Scope prüfen

`hardware_check` prüft, ob dein Scope alles versteht, was die GUI abfragt. Es ändert keine Einstellungen und dauert weniger als
eine Minute. Bitte vorher in der GUI „Trennen“ drücken.

| Windows | Linux/macOS |
|---|---|
| `hardware_check.bat <IP>` | `./hardware_check.sh <IP>` |

Das Ergebnis steht im Fenster (auf Englisch) und als `hardware_report.json` im selben Ordner, ohne Seriennummer und IP-Adresse. Der Bericht ist
in einem Issue sehr willkommen, besonders von einem BMO100 oder BMO200, mit anderer Firmware oder ohne AWG-Modul.

## Was sie kann

- **Live-Kurven** mit Zoom, Cursorn, Markierungen, Referenz- und Math-Kurven, Maskentest
- **Messungen** mit Statistik, Histogramm und Verlauf, auch Phase und Delay zwischen Kanälen
- **Dekoder** auf bis zu vier Bussen: UART, I²C, SPI, Parallel, DMX512, LIN, SMBus, MDIO, I²S, CAN, 1-Wire, SENT;
  Tabellen, Suche, CSV, Augendiagramm. Protokoll erkennen: mit Alt einen Rahmen um die Kurven ziehen
- **Analyse**: kopiert die History des Scopes auf den PC und durchsucht oder misst alle Aufnahmen
- **Langzeit-Logger** für Messwerte und UART-Telegramme, speichert Kurven bei Grenzwertverletzungen
- **Fernbedienung** von Kanälen, Zeitbasis, Trigger (alle Arten außer „Decode“) und Funktionsgenerator
- Aufnahmen speichern und wieder öffnen (`.mgc`), Export als CSV und PNG, Farbthemen

Die Seiten „Hilfe“ und „Tastenkürzel“ erklären alles, was man nicht sofort sieht, zum Beispiel die Mausfunktionen.

## Bekannte Grenzen

- Rund 7 Kurven pro Sekunde mit einem Kanal, rund 3 mit vier. Das Scope antwortet langsam und braucht Pausen zwischen
  zwei Abrufen.
- Während die GUI Kurven abruft, nimmt das Scope weniger auf. Für ungestörtes Aufnehmen oben die Phase „Aufnahme“
  wählen, danach „Analyse“.
- Die Digitalkanäle D0–D15 werden nicht unterstützt: Das Scope liefert ihre Daten nicht über SCPI.
- Die GUI umgeht mehrere Firmware-Probleme des Scopes. Welche das sind und welche Einstellungen dazugehören, steht auf der
  Seite „Hilfe“ unter „Workarounds“.
- Kommentare im Code verweisen auf `docs/…`: Das sind interne Notizen, die nicht enthalten sind.

## Rückmeldung

Bitte hier auf GitHub ein **Issue** anlegen, gern auf Deutsch. Hilfreich sind:

- Version der GUI (oben links), Modell und Firmware des Scopes, Betriebssystem und Browser
- was du getan hast, was du erwartet hast und was passiert ist; möglichst ein Bild (Knopf „PNG“)
- der Bericht von `hardware_check`, falls die Verbindung oder einzelne Einstellungen nicht funktionieren
- falls das Scope ausging oder nicht mehr antwortete: die letzte Aktion und die neueste Datei aus `data/debug`

**Datenschutz:** Es wird nichts irgendwohin gesendet, alles bleibt auf deinem PC. Bilder der GUI und die Dateien in
`data/debug` zeigen „dummy“ statt Seriennummer und IP-Adresse deines Scopes. Nur gespeicherte Aufnahmen (`.mgc`) enthalten
die echte **Seriennummer**.

## Lizenz

Kostenlos für privates, nicht kommerzielles Testen. Keine Weitergabe, keine kommerzielle Nutzung, siehe
[LICENSE.txt](LICENSE.txt). Bitte gib den Link weiter statt der Dateien.
