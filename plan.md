# AetherMouse — Firmware- & Protokoll-Architektur-Plan

Stand: 2026-12-24. Dies ist der vom Nutzer vorgegebene Zielplan für eine vollständige,
produktionsreife Firmware- und Protokoll-Architektur (keine Stubs, keine Platzhalter, keine
ausgelassenen Funktionen) für eine selbstgebaute 2,4-GHz-Wireless-Gaming-Maus mit dynamischem
8-kHz-Polling und Anbindung an die PC-Software **AetherRGB** (siehe [[AetherRGB]],
`/opt/AetherRGB`).

## Hardware-Vorgaben

- **Maus-MCU:** Nordic nRF52840, proprietäres 2,4-GHz-Protokoll / Enhanced ShockBurst (ESB),
  kein BLE für den Datenpfad.
- **USB-Dongle (PC-Seite):** MCU mit nativem USB 2.0 High-Speed (480 Mbit/s), z. B.
  nRF52840 / CH569 / CH32V307, als Composite-USB-HID-Gerät (Standard-Maus-Boot/Report-Interface
  + Vendor-Defined HID Feature/Output-Interface, Usage Page 0xFF00).
- **Optischer Sensor:** PixArt PAW3395DM über SPI (10 MHz im High-Performance-Modus,
  2–4 MHz im Eco-Modus). Native DPI-Stufen u. a. 800, 900 und 1600 DPI (50-DPI-Schritte über
  16-Bit-Register `RESOLUTION_X`/`RESOLUTION_Y`).
- **Tasten:** Mechanische Mikroschalter (z. B. Omron D2FC-F-K 50M / D2FC-F-7N 20M) mit
  hardware- bzw. interrupt-gesteuertem **Eager-Debounce** (ca. 4–5 ms Sperrzeit nach erster
  Flanke, sofortige Auslösung).
- **Mausrad:** Optischer Quadratur-Decoder (2 Phasen A/B mit externen 10-kΩ-Pull-ups, gepulste
  IR-LED über GPIO zum Stromsparen; im Standby komplett aus).
- **Stromversorgung:** 1S LiPo 500 mAh, AP2112K-3.3 LDO, Spannungsteiler für ADC-Akkumessung
  (470 kΩ / 470 kΩ + 100 nF).

## Betriebsmodi & AetherRGB-Integration

1. **Desktop / Eco Mode (`0x00`):**
   - Polling-Rate: 1000 Hz (oder 500 Hz).
   - PAW3395DM: Low-Power-/Rest-Modi aktiv.
   - Inaktivitäts-Stufen: z. B. 5 s Idle, 60 s Deep-Sleep (SPIM/SAADC deaktivieren, IR-LED aus,
     Wake-on-Motion über Motion-Interrupt oder GPIO-Sense auf Tasten).
2. **Game / High-Performance Mode (`0x01`):**
   - Polling-Rate: 8000 Hz (125 µs Intervall).
   - PAW3395DM: High-Performance / Corded Mode (Rest-Modi deaktiviert, 10 MHz SPI).
   - Deep-Sleep-Timer während aktivem Spiel deaktiviert.
3. **Kommunikationskette (AetherRGB → Dongle → Maus):**
   - AetherRGB erkennt Spielstarts/Prozesse (Event-basiert, keine Polling-Schleife) und sendet
     einen Vendor-HID-Report (Byte 0: Mode `0x00`/`0x01`, Byte 1: optionale DPI-Stufe/ID,
     Byte 2: Sequence/CRC).
   - Heartbeat alle 2–3 Sekunden bei aktivem Spiel.
   - Dongle bettet den aktuellen Status-Byte-Payload in das ESB-ACK an die Maus ein.
   - **Watchdog / Fallback:** Bleibt der Heartbeat aus (Crash, Shutdown, App geschlossen), fällt
     die Maus nach 5 Sekunden automatisch auf Desktop/Eco zurück.
4. **Aktive Aim-Korrektur (Closed-Loop-Kalibrierung gegen Over-/Undershoot):**
   - Zweck: individuelle Kompensation von Sensor-/Hand-bedingtem Over- bzw. Undershoot
     (Bewegung landet systematisch zu weit oder zu kurz vor dem Ziel), nicht nur generisches
     Sensor-Tuning.
   - **Vermessung (AetherRGB, Host-seitig):** Test-Shot-Routine mit definierten Zielreizen
     (feste Distanzen/Winkel am Bildschirm); AetherRGB zeichnet pro Durchgang Soll-Weg vs.
     tatsächlich ausgeführten Maus-Weg (aus den rohen, unkorrigierten Sensor-Deltas) auf und
     leitet daraus ein Korrekturprofil ab (Skalierungskurve je Geschwindigkeits-/
     Beschleunigungs-Bucket, getrennt für X/Y, inkl. Vorzeichen für Over- vs. Undershoot).
   - **Speicherung auf der Maus:** Das fertige Korrekturprofil wird einmalig per Vendor-HID
     über Dongle/ESB auf die Maus übertragen und dort nichtflüchtig (Flash/NVM im nRF52840)
     abgelegt — Korrektur wirkt danach autonom in der Maus-Firmware, auch ohne laufende
     AetherRGB-Verbindung.
   - **Anwendung (Maus-seitig, in Echtzeit):** Die Maus-Firmware wendet das gespeicherte
     Korrekturprofil direkt auf die rohen PAW3395DM-Deltas an (bevor sie ins ESB-Paket
     geschrieben werden) — Korrektur läuft im 8-kHz-Pfad, ohne zusätzliche Latenz durch
     Host-Rundreisen.
   - **Verwaltung über AetherRGB:** Profil aktivieren/deaktivieren, Korrekturstärke anpassen,
     Neukalibrierung anstoßen, mehrere Profile (z. B. je DPI-Stufe) verwalten.

## Deliverables (alle in einem Zug, vollständig ausgeliefert)

1. **Pinout- & Hardware-Abstraktionsschicht (HAL)** für Maus und Dongle (SPI, GPIO-Interrupts,
   Quadrature-Decoder, ADC, Timer, Power-Management).
2. **PAW3395DM-Treiber** (Burst-Read, Initialisierung, DPI-Umschaltung 800/900/1600, Eco- vs.
   High-Performance-Register-Sequenz).
3. **ESB-Funkprotokoll & 8-kHz-Paket-Framing** (inkl. ACK-Status-Injection, Sequenznummern,
   Retransmit-/Jitter-Strategie).
4. **USB-High-Speed-HID-Firmware für den Dongle** (inkl. vollständigem Report Descriptor für
   Maus + Vendor-Interface).
5. **Eager-Debounce- & Sleep-State-Machine** (inkl. sauberem Deaktivieren von SPIM/SAADC und
   IR-LED).
6. **AetherRGB-Client-Modul** (Windows-Prozess-Watcher + HID-Sender mit Heartbeat-Thread und
   sauberem Dispose).
7. **Aim-Korrektur-Engine** (Test-Shot-Vermessung & Profilberechnung in AetherRGB, Übertragung
   und nichtflüchtige Ablage des Korrekturprofils auf der Maus, Echtzeit-Anwendung auf die
   rohen Sensor-Deltas in der Maus-Firmware).

## Repository-Struktur

```
/firmware/mouse            Firmware für die Maus-MCU (nRF52840, ESB-Peer)
/firmware/dongle           Firmware für den USB-Dongle (nRF52840/CH569/CH32V307)
/shared/protocol           Gemeinsames Paket-/Framing-Format, von beiden Firmware-Seiten genutzt
/host/aetherrgb_bridge     Windows-seitiges AetherRGB-Client-Modul (Prozess-Watcher, HID-Sender)
```

## Anforderung an die Umsetzung

Keine Stubs, keine Platzhalter, keine ausgelassenen Funktionen — alle sechs Deliverables sollen
vollständig und produktionsreif ausgeliefert werden, nicht als Gerüst zum späteren Ausfüllen.

## Offene Punkte, die vor/während der Umsetzung zu klären sind

- Toolchain-Wahl: nRF Connect SDK / Zephyr vs. bare-metal nRF5 SDK für die nRF52840-Seiten;
  Wahl des Dongle-MCU (nRF52840 vs. CH569 vs. CH32V307) legt die USB-Stack-Basis fest.
- Genaue Pinbelegung (konkrete GPIO-Nummern) ist in der obigen Vorgabe nicht spezifiziert und
  muss beim Schreiben der HAL sinnvoll/konsistent gewählt und dokumentiert werden.
- Verhältnis zu AetherRGB: AetherRGB ist eine bestehende lokale Windows-Software
  (`/opt/AetherRGB`) zur RGB-Steuerung — das neue `aetherrgb_bridge`-Modul integriert sich dort
  als zusätzliche Komponente (Prozess-Watcher + HID-Sender), nicht als eigenständige App.
