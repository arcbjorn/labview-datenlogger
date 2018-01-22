# LabVIEW Datenlogger

Einfaches VI zum Aufzeichnen und Speichern von Messdaten in Echtzeit.

## Version
- LabVIEW 2017 (17.0)

## Funktionen

- Kontinuierliche Datenerfassung
- Zeitstempel für jeden Messwert
- Speicherung in CSV-Format
- Anzeige von Echtzeitgraphen
- Einstellbare Abtastrate
- Start/Stop Kontrolle

## Features

### Datenerfassung
- Simulierte Sensordaten (Temperatur, Spannung, etc.)
- Abtastrate: 1 Hz bis 1000 Hz
- Puffergröße: 1000 Datenpunkte

### Speicherung
- CSV-Dateiformat
- Automatische Dateinamen mit Zeitstempel
- Speicherpfad auswählbar
- Header mit Spaltennamen

### Visualisierung
- Waveform Chart für Echtzeitdaten
- Numerische Anzeige aktueller Wert
- Statistiken (Min, Max, Mittelwert)

## Verwendung

1. Projekt in LabVIEW 2017 öffnen
2. `Datenlogger.vi` ausführen
3. Speicherpfad auswählen
4. Abtastrate einstellen
5. "Start" drücken zum Beginnen der Aufzeichnung
6. "Stop" drücken zum Beenden

## Dateiformat

Die gespeicherten CSV-Dateien haben folgendes Format:

```
Zeitstempel,Messwert,Einheit
2018-01-15 10:30:00,23.5,°C
2018-01-15 10:30:01,23.6,°C
```

## Erweiterungsmöglichkeiten

- Anbindung echter DAQ-Hardware
- Mehrere Kanäle gleichzeitig
- Triggerfunktionen
- Alarme bei Grenzwertüberschreitung
- Datenbankanbindung

## Systemanforderungen

- LabVIEW 2017 oder höher
- Windows 7/8/10
- Min. 4 GB RAM
- 100 MB freier Festplattenspeicher

## Hinweise

- Große Dateien können bei hoher Abtastrate entstehen
- Regelmäßig Festplattenspeicher prüfen
- Bei Problemen VI neu starten
