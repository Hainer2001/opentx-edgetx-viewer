# opentx-edgetx-viewer

Lokales Browser-Tool (einzelne HTML-Datei, keine Installation nötig) zum Einlesen, Anzeigen, Drucken und Konvertieren von **OpenTX 2.3**-Modelldaten in **EdgeTX 2.12.6 YAML**.

## Nutzung

1. `opentx-x9e-viewer.html` herunterladen und lokal im Browser öffnen (100 % offline, es werden keine Daten hochgeladen).
2. Sender (**FrSky X9E** oder **RadioMaster TX16S**) sowie **Einzelmodell / Datei** oder **Ganzer Ordner** wählen (oder Dateien/Ordner per Drag & Drop hineinziehen).
3. Modelle einzeln prüfen, als PDF drucken oder über **EdgeTX YAML (.yml)** / **Alle als EdgeTX (.zip)** für EdgeTX 2.12.6 exportieren.

## Unterstützte Formate

- **FrSky Taranis X9E (OpenTX 2.3 / EEPROM v219):** 32-KB-EEPROM-Backup (`backup-*.bin`), einzelne SD-Karten-Modelldateien (`otx5`) und entpackte 6614-Byte-Modelldateien.
- **RadioMaster TX16S (OpenTX 2.3 / ColorLCD):** SD-Karten-Modelldateien (`MODELS/modelXX.bin`, `otx8`/`otx7`, 9736 Bytes). *(Basiert auf den offiziellen OpenTX-2.3- und EdgeTX-2.12.6-Quellen; bisher nur gegen synthetische TX16S-Daten getestet.)*

