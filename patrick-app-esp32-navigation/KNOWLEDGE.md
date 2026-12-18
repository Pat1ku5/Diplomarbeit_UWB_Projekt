# Wissensstand App, ESP32, Navigation (Patrick)

## DWM3000EVB (Quelle: Quick Start Guide Rev. A, Schaltplan DWS3000)
- CON1: SPI CLK, MISO, MOSI, CSn, WAKEUP, IRQ, GND. CON4: RSTn. CON2: 3V3, 5V, GND.
- Jumper J1 wählt die Versorgung: Pin 2-3 = 3V3 vom Arduino-Stecker, Pin 1-2 = DC/DC am EVB (braucht 5V an CON2).
- SPI bis 38 MHz laut Quick Start Guide. Mit kurzen Leitungen und niedrigem Takt beginnen.
- In den SPI-Leitungen sitzen nur 49,9-Ohm-Widerstände, kein Pegelwandler.
