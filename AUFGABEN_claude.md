# Aufgaben: Vorschlag von Claude (temporär)

Entwurf vom 18.12.2026, nicht mit dem Team abgestimmt. Gültig ist AUFGABEN.md.
Jede Person übernimmt passende Punkte in ihren Abschnitt dort. Danach diese Datei löschen.
Termine sind Vorschläge und gehen von einem DIC-Ende Ende Februar 2027 aus.

## Meilensteine DIC-Projekt

| Nr. | Ergebnis | Vorschlag |
|---|---|---|
| M1 | Eine Distanz zwischen ESP32+EVB und einem CDK | 15.01.2027 |
| M2 | Distanz kalibriert, Fehler dokumentiert | 29.01.2027 |
| M3 | Distanzen zu mindestens 3 Ankern (2D), besser 4 | 12.02.2027 |
| M4 | Position erscheint am PC | 19.02.2027 |
| M5 | Puffer, Messreihen, Doku | 28.02.2027 |

## Daniel: Anker
- [ ] CDK-Entwicklungsumgebung einrichten. Fertig wenn: ein Qorvo-Beispiel läuft auf einem CDK. (M1)
- [ ] Anker-Firmware für das Ranging mit dem ESP32. Fertig wenn: 100 Distanzen in Folge kommen an. Braucht: Funkparameter gemeinsam mit Patrick. (M1)
- [ ] Antennenverzögerung kalibrieren. Fertig wenn: Messreihe bei mehreren bekannten Distanzen liegt als CSV vor. (M2)
- [ ] Firmware auf alle Anker mit eindeutiger ID bringen. (M3)
- [ ] Gehäuse/Halterung drucken. Fertig wenn: Anker stehen reproduzierbar auf bekannter Höhe. (M3)

## Andres: Berechnung
- [ ] Trilateration mit simulierten Distanzen am PC. Fertig wenn: bekannte Testpunkte werden richtig berechnet. Braucht keine Hardware, kann sofort starten. (M1)
- [ ] Verhalten mit simuliertem Rauschen und einem Ausreißer testen. (M2)
- [ ] Berechnung auf den ESP32 bringen. Braucht: Sprache und Schnittstelle (siehe ToDo.md). (M3)
- [ ] Mit echten Messdaten prüfen. Fertig wenn: Positionsfehler an mehreren Referenzpunkten dokumentiert. (M4)

## Patrick: App, ESP32, Navigation
- [ ] ESP32 mit EVB verdrahten. Fertig wenn: Pinbelegung steht in der eigenen KNOWLEDGE.md. (M1)
- [ ] Geräte-ID des DW3000 per SPI auslesen. Fertig wenn: der Wert stimmt mit dem User Manual überein. (M1)
- [ ] Erste Distanz zu einem CDK messen. Braucht: Anker-Firmware von Daniel. (M1)
- [ ] Mehrere Anker nacheinander abfragen. (M3)
- [ ] Distanzen und Position über USB-Seriell an den PC schicken und als CSV speichern. (M4)
- [ ] Vorarbeit Diplomarbeit: prüfen, ob das S21 Ultra mit einem CDK mit passender Firmware eine Distanz misst. Erst nach M4.

## Gemeinsam
- [ ] Funkparameter und Schnittstellen festlegen (ToDo.md). Vor M1.
- [ ] Fixen wöchentlichen Integrationstermin festlegen.
- [ ] ESP32-Verbindungsplatine: zuständige Person festlegen. Erst nach M1, bis dahin Steckbrett.
- [ ] Raumvermessung: Testraum, Nullpunkt und Achsen festlegen. Vor M3.
