# OpenTx_2_EdgeTX_VE

Lokales Browser-Tool (einzelne HTML-Datei, keine Installation nötig) zum Einlesen, Anzeigen, Bearbeiten, Drucken und Konvertieren von **OpenTX 2.2 / 2.3**-Modelldaten sowie **EdgeTX YAML**-Dateien für **EdgeTX 2.12.6**.

## Nutzung

1. `OpenTx_2_EdgeTX_VE.html` herunterladen und lokal im Browser öffnen (100 % offline, es werden keine Daten hochgeladen).
2. Sender (**FrSky X9E** oder **RadioMaster TX16S**) im Dropdown sowie **Einzelmodell / Datei** oder **Ganzer Ordner** wählen (oder Dateien/Ordner per Drag & Drop hineinziehen).
3. Modelle im **Viewer** prüfen, im **EdgeTX-Editor** bearbeiten (Setup, Flugphasen, Inputs, Mischer, Ausgaben, Logische Schalter, Spezialfunktionen, Lua-Skripte) und als PDF drucken oder über **EdgeTX YAML (.yml)** / **Alle als EdgeTX (.zip)** exportieren.

## Unterstützte Formate

- **FrSky Taranis X9E (OpenTX 2.2 / v218 & OpenTX 2.3 / v219):** 32-KB-EEPROM-Backup (`backup-*.bin`), einzelne SD-Karten-Modelldateien (`otx5`) und entpackte Modelldateien (6520 / 6614 Bytes).
- **RadioMaster TX16S (OpenTX 2.3 / ColorLCD):** SD-Karten-Modelldateien (`MODELS/modelXX.bin`, `otx8`/`otx7`, 9736 Bytes).
- **EdgeTX YAML (`.yml` / `.yaml`):** Vorhandene EdgeTX-Modelldateien direkt im Editor öffnen, bearbeiten und wieder als `.yml` oder `.zip` exportieren.
