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
| Maus-MCU        | nRF52840 SuperMini (proprietäres ESB-Funkprotokoll) |
| Sensor          | PixArt PAW3395DM (SPI, 6 einstellbare DPI-Stufen, Standard 400–12000) |
| Tasten          | 5 × Omron D2FC (links, rechts, Mitte, 2 Seitentasten) |
| Mausrad         | Optischer Quadratur-Encoder (2 × Gabellichtschranke GP1A57HRJ00F) |
| Beleuchtung     | 4 × WS2812B (zwei Streifen à 2 LEDs unter der Wabenschale) |
| Akku            | 1S LiPo 602535, 450 mAh, Ladeplatine BQ24074       |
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

## RGB-Beleuchtung

Unter der Wabenschale sitzen zwei LED-Streifen mit je zwei bestückten WS2812B (vorne und
hinten, die mittlere Position jedes Streifens bleibt frei), die durch die Waben nach außen
leuchten:

- **Steuerung über AetherRGB** — sobald die Maus über den Dongle verbunden ist, erscheint
  sie unter „Effekte & Layout“ als normales RGB-Gerät mit vier LEDs, jeder Effekt läuft
  auch auf der Maus. Auf der Effekt-Fläche liegen die LEDs an ihrer echten Position.
- **Beleuchtungsprofile auf der Maus** — die Maus speichert vier eigene Profile (Statisch,
  Atmen, Farbwechsel, Regenbogen-Welle) mit Tempo, Helligkeit und einer eigenen Farbe je
  LED. Im Tab „RGB“ der Seite „Maus“ werden sie bearbeitet und aktiviert. Ein aktives
  Profil spielt die Maus selbst ab, auch ohne AetherRGB.
- **Live-Ansicht** — die Seite „Maus“ zeigt die Maus aus dem CAD-Modell mit beschrifteten
  Tasten und das Licht jeder LED live an ihrer Position.
- **Helligkeit** einstellbar, dazu eine Strombegrenzung in der Firmware, damit der Akku
  nicht leergesaugt wird.
- **Akkuschonend** — im Ruhemodus, im Tiefschlaf und bei schwachem Akku bleiben die LEDs
  aus, ihre Versorgung ist dann komplett abgeschaltet. Ohne AetherRGB und ohne aktives
  Profil bleiben sie ebenfalls dunkel.
- **Kein Einfluss auf das Polling** — die Beleuchtung bremst die 8-kHz-Abfrage nicht aus.

## DPI-Stufen und Mausprofile

Die Maus hat sechs DPI-Stufen, Standard 400/800/1600/3200/6400/12000. In AetherRGB lässt sich
jede Stufe auf einen eigenen Wert setzen und einzeln abschalten (mindestens eine bleibt immer
aktiv) — die DPI-Taste bzw. AetherRGB springt dann nur noch zwischen den aktiven Stufen.

Mit einem Schalter in AetherRGB aktiviert, wechselt eine Seitentaste gehalten + Mausrad drehen
direkt an der Maus das **Mausprofil**: Eines der vier Profile legt eine Beleuchtung, eine
DPI-Stufe und einen Modus (Eco/Game) fest; Aktivieren schaltet alle drei zusammen um. Die
Profile werden auf der Maus gespeichert und wirken auch ohne AetherRGB.

## Tastenbelegung und Makros

Auf der Seite „Maus“ in AetherRGB sind die Tasten der Maus direkt anklickbar:

- **Tastenbelegung** — jede Taste lässt sich belegen: Links-, Rechts-, Mittelklick,
  Zurück, Vor, DPI weiter/zurück, Makro oder deaktiviert. Eine Taste bleibt immer
  Linksklick, damit man sich nicht aussperrt.
- **Entprellzeit je Taste** — 1–20 ms oder der allgemeine Standardwert.
- **Auf der Maus gespeichert** — Belegung und Entprellzeit gelten auch ohne AetherRGB.

Makros werden in AetherRGB aufgenommen und bearbeitet:

- **Aufnahme per Tastenkürzel** — standardmäßig Strg+Alt+M startet und stoppt die
  Aufnahme, das Kürzel ist frei wählbar und funktioniert auch aus einem Spiel heraus.
- **Alles wird aufgenommen** — Tastatur, Maustasten, Mausrad und Mausbewegungen, jeweils
  mit den Zeiten dazwischen.
- **Anzeige und Bearbeitung** — das Makro erscheint als Liste auf der Seite „Maus“.
  Wartezeiten lassen sich ändern, einzelne Aktionen löschen.
- **Mausbewegungen ein/aus** — per Schalter werden aufgenommene Mausbewegungen beim
  Abspielen übersprungen oder mit abgespielt, die übrigen Zeiten bleiben gleich.
- **Wiedergabe über eine Maustaste** — einmal oder mehrmals pro Druck, solange die Taste
  gedrückt ist, oder per An/Aus.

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
/case                      3D-Druck-/CAD-Dateien des Gehäuses (3MF) — Open Source
/firmware/mouse             Firmware für die Maus-MCU                 — nicht Open Source
/firmware/dongle            Firmware für den USB-Dongle               — nicht Open Source
/shared/protocol             Gemeinsames Paket-/Framing-Format          — nicht Open Source
/host/aetherrgb_bridge      AetherRGB-Client-Modul (Windows)           — nicht Open Source
```

## Lizenz

Nur das **Gehäuse (3MF-Dateien unter `/case`)** ist quelloffen. Es steht unter
[**CC BY-NC-SA 4.0**](https://creativecommons.org/licenses/by-nc-sa/4.0/) © TheStealth,
den vollständigen Text enthält [`case/LICENSE`](case/LICENSE):

- **Nachbauen, verändern und weitergeben** ist erlaubt.
- **Namensnennung:** „AetherMouse-Gehäuse by TheStealth“ mit Link auf dieses Repository.
- **Nicht kommerziell:** kein Verkauf des Gehäuses, der Dateien oder gedruckter Teile.
- **Gleiche Bedingungen:** Veränderte Versionen müssen ebenfalls unter CC BY-NC-SA 4.0 stehen.

Firmware, Funkprotokoll und die AetherRGB-Bridge sind **nicht Open Source** — kein
Public-Repository-Zugriff auf Quellcode, keine Weitergabe ohne Zustimmung.

## Status

Projekt in aktiver Entwicklung. Siehe [`plan.md`](./plan.md) für den vollständigen
Zielplan und [`memory.md`](./memory.md) für den aktuellen Fortschritt.
