# ToDo: Lücken im Projekt

Stand: 18.12.2026, zusammengestellt von Claude. Arbeitsaufgaben je Person stehen in AUFGABEN.md.
Getroffene Entscheidungen mit Datum und Grund in KNOWLEDGE.md eintragen und hier abhaken.

## Datenblätter
Vorhanden (Ordner auf Patricks Gerät):
- DWM3000EVB Quick Start Guide
- DWS1000 & DWS3000 Schematics

Es fehlen (nur lokal ablegen, nicht ins Repo):
- [ ] DW3000 User Manual (Register, TWR, Antennenverzögerung)
- [ ] DW3000 Datenblatt
- [ ] DWM3000 Datenblatt (Modul auf dem EVB, Spannungsgrenzen)
- [ ] DWM3001C Datenblatt (Modul auf dem CDK)
- [ ] DWM3001CDK Quick Start Guide und Schaltplan
- [ ] Qorvo-SDK und Doku zum CDK
- [ ] Datenblatt und Pinout des genauen ESP32-Boards (zuerst Boardtyp feststellen)
- [ ] Alle drei Personen haben denselben Stand der Datenblätter

## Inhaltliche Lücken

### 1. Funkprotokoll (zuerst klären)
Handys verwenden standardisiertes UWB (FiRa bzw. Apples Protokoll). Arduino-DW3000-Libraries verwenden
meist ein einfaches eigenes TWR. Die Anker brauchen dafür voraussichtlich verschiedene Firmware.
- [ ] Library für den ESP32 auswählen
- [ ] Klären, welche CDK-Firmware dazu passt oder selbst geschrieben werden muss
- [ ] Verfahren bestätigen (DS-TWR ist bisher nur Ausgangspunkt)
- [ ] Funkparameter festlegen: Kanal, Preamble, Datenrate, SFD, STS ein/aus
- [ ] Klären, welche CDK-Firmware Android und iPhone brauchen

### 2. Schnittstellen zwischen den drei Teilen
- [ ] Datenformat Ranging zu Berechnung: Anker-ID, Distanz, Zeitstempel, Qualität
- [ ] Datenformat Berechnung zu PC bzw. App
- [ ] Einheiten (Vorschlag: Meter, Millisekunden)
- [ ] Koordinatensystem: Nullpunkt, Achsen, 2D oder 3D
- [ ] Messrate
- [ ] Programmiersprache der Berechnung, damit sie auf ESP32 und Android nutzbar ist
- [ ] Verhalten, wenn ein Anker ausfällt

### 3. Messbare Ziele
- [ ] Genauigkeit, Messrate, Raumgröße und Ankerzahl festlegen (Beispiel: 4 Anker, Fehler unter 30 cm, 5 Hz)
- [ ] Festlegen, was bei der Abgabe des DIC-Projekts vorgeführt wird

### 4. Plan A oder Plan B
- [ ] Stichtag und Kriterium festlegen, ab wann von Plan A (Handy) auf Plan B (ESP32) gewechselt wird

### 5. Aufgabenverteilung (Vorschlag von Claude, im Team besprechen)
Einschätzung anhand der Aufgabenlisten, nicht gemessen: Patrick hat in der Diplomarbeit am meisten, Andres im DIC-Projekt am wenigsten.
- [ ] Zuerst: Jede Person schätzt die Stunden pro Aufgabe, dann Summen vergleichen. Ab ca. 20 % Unterschied umverteilen.
- [ ] Mit dem Betreuer klären, ob die Themen noch geändert werden dürfen, falls sie schon eingereicht sind
- [ ] Andres übernimmt Kartenmodell und Dijkstra, Patrick behält die Anzeige in der App (Schnittstelle dazwischen festlegen)
- [ ] Andres übernimmt im DIC-Projekt die PC-Seite: Daten empfangen, als CSV speichern, Position anzeigen. Patrick liefert die Daten über USB.
- [ ] Andres übernimmt die Raumvermessung und die Auswertung der Messreihen, auch für Daniels Kalibrierung
- [ ] Verbindungsplatine: an die Person mit der meisten Platinenerfahrung, erst nach dem ersten Ranging
- [ ] iOS ganz streichen statt optional (entlastet Daniel und Patrick)

## Immer am Ende jeder Session (nicht abhaken)
- Vor dem letzten Push prüfen, dass keine SDK-Dateien, Toolchains oder Datenblatt-PDFs im Repo sind (git status und git ls-files ansehen).
  Grund: Das Repo ist öffentlich, Qorvo-Unterlagen dürfen nicht ohne Zustimmung weitergegeben werden.

## Organisation und Repo
- [ ] Daniel und Andres als Collaborators einladen (GitHub: Settings, Collaborators, Add people). Klonen geht ohne Einladung, Pushen nicht.
- [ ] Vorschlag aus AUFGABEN_claude.md im Team besprechen, in AUFGABEN.md übernehmen, danach AUFGABEN_claude.md löschen
- [ ] Genaue Boardbezeichnung des ESP32 (Aufdruck auf Modul und Platine) in KNOWLEDGE.md unter Hardware ergänzen. Der Chip ist schon eingetragen.

## Termine und schriftliche Arbeit
- [ ] Genaue Abgabetermine für DIC-Projekt und Diplomarbeit eintragen
- [ ] Vorgaben der Schule klären: Zeitaufzeichnung, Betreuerprotokolle, Zitierweise, Angabe der KI-Nutzung
- [ ] Format für Messprotokolle festlegen: Rohdaten als CSV, Aufbau, Firmwarestand, Referenzdistanz

## Hardware-Warnung
- [ ] Arduino Uno nicht direkt mit dem EVB verbinden, bevor die Spannungsgrenzen im DWM3000-Datenblatt geprüft sind.
      Der Uno arbeitet mit 5-V-Logik. Laut Schaltplan liegen in den SPI-Leitungen nur 49,9-Ohm-Widerstände, kein Pegelwandler.
