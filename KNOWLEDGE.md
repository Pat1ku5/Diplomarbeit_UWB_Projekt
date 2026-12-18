# Gemeinsamer Wissensstand

Stand der Notizen: 18.12.2026. Bitte laufend aktualisieren.

## Projekt
HTL-Diplomarbeit im Dreierteam: Indoor-Positionierung mit UWB, Trilateration, Navigation auf dem Handy.

## Ziele
- **DIC-Projekt (bis ca. Februar/März):** Erstes Ranging mit dem ESP32 als Tag (DWM3000EVB), Position wird an den PC weitergegeben. Proprietär, ohne Handy-App, ohne Extras.
- **Diplomarbeit:** Ranging mit Android als Tag (iPhone optional), ESP32 als Ersatztag mit eigener Firmware, Navigationssystem als Android-App (iOS optional).
- Das Dic Projekt hat oberste Priorität gegenüber der Diplomarbeit, da es ja aufeinander aufbaut 

## Begriffe
- EVB = DWM3000EVB zusammen mit ESP32, dient als Tag
- CDK = DWM3001CDK, dient als Anker

## Hardware
- 5x Qorvo DWM3001CDK
- 1x Qorvo DWM3000EVB
- 1x ESP32 (laut Liste), dazu 3 ESP32 und 3 Arduino Uno als Reserve
  - Getestet am 17.12.2026 (ein Board): Chip ESP32-D0WD-V3 Rev. 3.1, 2 Kerne, 240 MHz, 4 MB Flash, USB-Adapter CH340.
    RAM, Flash, WLAN und BLE in Ordnung, GPIO nicht getestet. Boardbezeichnung noch offen.
- Samsung Galaxy S21 Ultra 5G, iPhone 13

## Architektur
- Plan A: CDK als Anker, Handy als Tag (Android zuerst, iOS optional). ESP32 nur zum Vermessen und Kalibrieren.
- Plan B: CDK als Anker, ESP32 als Tag.
- Berechnung in beiden Plänen auf dem Tag.
- Trennung: Funk (Ranging) / Positionsberechnung / Anzeige und Navigation.

## Vorgehen ESP32 (pragmatisch)
1. Arduino-Framework in PlatformIO mit fertiger DW3000-Library: schnell erstes Ranging, Hardware prüfen.
2. Wenn Kalibrierung und Datenverarbeitung ernst werden: ESP-IDF mit Qorvos Treiber und eigener Plattformschicht, oder die Library gezielt gegen den Originaltreiber tauschen.

## Entscheidungen
(Datum, Entscheidung, Grund)
- 18.12.2026: iPhone/iOS ist optional, Android hat Vorrang. Grund: begrenzte Zeit, Widerspruch zwischen Zielen und Plan A aufgelöst.

## Fehler, die wir nicht wiederholen
(Problem, Ursache, Lösung)

## Offen
- Verfahren: DS-TWR als Ausgangspunkt, noch nicht bestätigt.
