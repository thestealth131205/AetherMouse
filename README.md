# AetherMouse

Selbstgebaute 2,4-GHz-Wireless-Gaming-Maus mit dynamischem 8-kHz-Polling, eigenem
Funkprotokoll (nRF52840 / Enhanced ShockBurst) und Anbindung an **AetherRGB** zur
automatischen Umschaltung zwischen Desktop/Eco- und Game/High-Performance-Modus.

![AetherMouse CAD-Modell](docs/images/case-preview.png)

## Überblick

AetherMouse besteht aus drei Teilen:

- **Maus** — nRF52840 als Funk-Peer, PixArt PAW3395DM-Sensor, mechanische Mikroschalter
  mit Eager-Debounce, optischer Quadratur-Encoder fürs Mausrad, 1S-LiPo-Stromversorgung.
- **USB-Dongle** — nimmt das proprietäre 2,4-GHz-Signal entgegen und meldet sich am PC
  als Composite-USB-HID-Gerät (Standard-Maus-Interface + Vendor-HID-Interface).
- **AetherRGB-Bridge** — Windows-seitiges Modul, das in [AetherRGB](https://github.com)
  integriert ist, Spielstarts erkennt und der Maus über den Dongle mitteilt, ob sie in den
  Eco- oder High-Performance-Modus wechseln soll.

Details zu Hardware-Vorgaben, Betriebsmodi und Architektur siehe [`plan.md`](./plan.md).

## Hardware (Kurzfassung)

| Komponente      | Bauteil                                           |
|-----------------|----------------------------------------------------|
| Maus-MCU        | Nordic nRF52840 (proprietäres ESB-Funkprotokoll)   |
| Sensor          | PixArt PAW3395DM (SPI, 800/900/1600 DPI u. a.)     |
| Tasten          | Omron D2FC-F-K 50M / D2FC-F-7N 20M                 |
| Mausrad         | Optischer Quadratur-Encoder (A/B-Phasen)           |
| Akku            | 1S LiPo 500 mAh, AP2112K-3.3 LDO                   |
| Dongle-MCU      | nRF52840 / CH569 / CH32V307 (USB 2.0 High-Speed)   |

## Betriebsmodi

1. **Desktop / Eco (`0x00`)** — 1000 Hz Polling, Sensor im Low-Power-Modus, Deep-Sleep
   nach Inaktivität.
2. **Game / High-Performance (`0x01`)** — 8000 Hz Polling (125 µs), Sensor im Corded Mode,
   Deep-Sleep deaktiviert.

Die Umschaltung erfolgt automatisch über AetherRGB (Prozesserkennung → Vendor-HID-Report
→ Dongle → ESB-ACK an die Maus), inklusive Heartbeat und automatischem Fallback auf
Eco-Mode bei Verbindungsverlust.

## Aktive Aim-Korrektur

AetherMouse kann individuelles Over-/Undershoot ausgleichen — also die systematische
Tendenz, mit der eigenen Hand/dem eigenen Sensor-Setup regelmäßig zu weit oder zu kurz
vor einem Ziel zu landen:

1. **Vermessen** — über AetherRGB läuft eine Test-Shot-Routine mit definierten Zielreizen;
   dabei wird der tatsächlich ausgeführte Maus-Weg mit dem Soll-Weg verglichen.
2. **Profil berechnen** — daraus entsteht ein individuelles Korrekturprofil (je Achse, nach
   Tempo und Länge der Bewegung), das Over- bzw. Undershoot kompensiert — getrennt für
   langsame und schnelle, kurze und lange Bewegungen. Wer z. B. bei langsamen Bewegungen zu
   kurz und bei schnellen Flicks zu weit zielt, bekommt beides ausgeglichen.
3. **Auf der Maus speichern** — das Profil wird einmalig auf die Maus übertragen und dort
   dauerhaft abgelegt.
4. **Echtzeit-Korrektur** — die Maus-Firmware wendet das Profil direkt auf die rohen
   Sensor-Daten an, noch bevor sie gesendet werden — läuft autonom im 8-kHz-Pfad, auch ohne
   aktive AetherRGB-Verbindung.

Verwaltet, kalibriert und aktiviert wird die Aim-Korrektur komplett über AetherRGB.

## Firmware-Updates

Maus und Dongle (Funkchip und USB-Chip) lassen sich direkt aus AetherRGB aktualisieren,
ohne Programmer:

- **Ein Update-Paket für alles** — eine `.amfw`-Datei enthält die Firmware aller drei
  Chips. AetherRGB zeigt die installierten Versionen an und spielt nur abweichende auf,
  der Reihe nach Maus → Dongle-Funkchip → Dongle-USB-Chip.
- **Signiert** — jeder Chip nimmt nur Firmware an, die mit dem Projektschlüssel signiert
  und für genau diesen Chip gebaut ist.
- **Ausfallsicher** — die bisherige Firmware bleibt bis zum Schluss erhalten. Bricht das
  Update ab (Stromausfall, Funkabbruch) oder startet die neue Firmware nicht sauber, läuft
  automatisch wieder die alte Version.
- **Vorab geprüft** — das Update startet nur bei verbundener Maus und ausreichend
  geladenem Akku.

Nur der Bootloader muss einmalig per Programmer (SWD bzw. WCH-Link) aufgespielt werden.

## Repository-Struktur

```
/case                      3D-Druck-/CAD-Dateien des Gehäuses (STL) — Open Source
/firmware/mouse             Firmware für die Maus-MCU                 — nicht Open Source
/firmware/dongle            Firmware für den USB-Dongle               — nicht Open Source
/shared/protocol             Gemeinsames Paket-/Framing-Format          — nicht Open Source
/host/aetherrgb_bridge      AetherRGB-Client-Modul (Windows)           — nicht Open Source
```

## Lizenz

Nur das **Gehäuse (CAD/STL-Dateien unter `/case`)** ist quelloffen und darf frei
nachgebaut, verändert und weitergegeben werden. Eine Lizenzdatei für `/case` folgt,
sobald die STL-Dateien eingepflegt sind.

Firmware, Funkprotokoll und die AetherRGB-Bridge sind **nicht Open Source** — kein
Public-Repository-Zugriff auf Quellcode, keine Weitergabe ohne Zustimmung.

## Status

Projekt in aktiver Entwicklung. Siehe [`plan.md`](./plan.md) für den vollständigen
Zielplan und [`memory.md`](./memory.md) für den aktuellen Fortschritt.
