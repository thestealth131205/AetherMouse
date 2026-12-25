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
/host/aetherrgb_bridge     Windows-seitiges AetherRGB-Modul als eigene DLL (Prozess-Watcher, HID-Sender)
```

## Anforderung an die Umsetzung

Keine Stubs, keine Platzhalter, keine ausgelassenen Funktionen — alle sechs Deliverables sollen
vollständig und produktionsreif ausgeliefert werden, nicht als Gerüst zum späteren Ausfüllen.

## Architektur-Entscheidungen (Stand 2026-12-24)

- **Dongle = nRF52840 + CH32V307.** Der nRF52840 hat nur USB Full-Speed (12 Mbit/s,
  Interrupt-Endpoint minimal 1 ms → max. 1000 Hz). 8 kHz braucht High-Speed (125-µs-Microframes).
  Der nRF52840 übernimmt deshalb den ESB-Empfang (PRX), der CH32V307 (USBHS, 480 Mbit/s) das
  USB-HID. Beide sind über SPI verbunden (nRF = Master, 8 MHz, ein Frame pro 125 µs).
- **Toolchain:** nRF Connect SDK (Zephyr) für beide nRF52840 (ESB-Subsystem, NVS für
  Profilspeicher), WCH-SDK bare-metal für den CH32V307.
- **8-kHz-Funk ohne ACK pro Paket:** Paket + ACK passen nicht in 125 µs. Bewegungspakete gehen
  ohne ACK raus. Alle 8 ms läuft ein Status-Austausch mit ACK, der 3 Slots belegt. Bewegung wird
  als kumulativer Zählerstand übertragen, verlorene Pakete verlieren also keine Counts. Details
  siehe `shared/protocol/README.md`.
- **Zwei Watchdogs:** Dongle → Eco, wenn 5 s kein Heartbeat von AetherRGB kommt. Maus → Eco, wenn
  5 s kein Status vom Dongle kommt (Dongle abgezogen, außer Reichweite).
- **Aim-Korrektur:** Gain-Tabelle über die Handgeschwindigkeit (16 Stützstellen, in IPS und
  damit DPI-unabhängig), getrennt für X/Y und für Beschleunigungs- bzw. Bremsphase, mit stufenlosem
  Übergang. Gains sind hart auf 0,5×–1,5× begrenzt.
- **Aim-Korrektur schnell/langsam, kurz/lang (2026-12-25, Profilformat v2, 336 Byte):** Zwei zusätzliche Tabellen
  je Achse wirken ab dem Geschwindigkeitsgipfel einer Bewegung (stufenlos ab 15/16 → 7/8 der Spitze): eine nach
  der Spitzengeschwindigkeit (langsam/schnell), eine nach der geschätzten Bewegungslänge (2 × Weg bis zur Spitze,
  Stützstellen in 0,1 mm, 1 mm–25 cm). Nur nach Geschwindigkeit ließ sich z. B. „7 cm zu weit, 11 cm zu kurz“ nicht
  trennen, weil die Spitzengeschwindigkeit mit der Distanz kaum wächst. Neue Bewegung = Wiederanstieg aus einem Tal
  unter ¼ der Spitze (> 1,5 × Tal + 1 Count/ms) oder 50 ms Stillstand. Das Profil trägt seine Grenze `limit_pct`
  (= maximale Korrektur der Kalibrierung), die Maus kappt die Summe der Tabellen darauf. v1-Profile werden nicht mehr
  angenommen (es gab noch keine auf echter Hardware). Main-Stack der Maus 2 → 3 KB wegen der größeren Profilpuffer. Die Aim-Einstellungen sind auf der Maus
  persistent. Der Dongle überschreibt sie nur, wenn AetherRGB sie seit dem Dongle-Start
  explizit gesetzt hat.
- **Closed Source:** `firmware/`, `shared/`, `host/` sind lokal per `.git/info/exclude` vom
  öffentlichen Repo ausgeschlossen und bleiben nur lokal (kein zweites Repo).
- **Maus-Firmware (2026-12-25):** NCS v3.4.3, eigenes HWMv2-Board `aethermouse/nrf52840`, seit dem
  Firmware-Update Build mit Sysbuild + MCUboot (vorher `--no-sysbuild`). Sensor an **SPIM2 mit 8 MHz** statt 10 MHz: SPIM3 hat Anomalie 198, und SPIM
  kennt keine 10-MHz-Stufe. ECO = PixArt-High-Performance-Modus mit Rest-Modi, GAME =
  Corded-Gaming. Die Registersequenzen stammen aus MIT- bzw. Apache-2.0-Treibern, siehe
  `firmware/mouse/THIRD_PARTY_NOTICES.md`. Funk-Adresse pro Maus/Dongle-Paar per Kconfig, kein
  Pairing über Funk. 5 feste Kanäle, die Maus wechselt nach 3 fehlgeschlagenen ACKs.
- **Dongle-Firmware (2026-12-25):** Zwei Chips über SPI (nRF = Master, 8 MHz, 52-Byte-Rahmen mit
  CRC-16, RDY-Leitung vom CH32V307). Bewegung auch über SPI als kumulative 32-Bit-Zähler, Befehle
  mit Zähler bis zur Bestätigung wiederholt. nRF52840 hält 2 ACK-Payloads bereit (Status bzw.
  Übertragungspaket). CH32V307 bare-metal mit eigenem USBHS-Treiber, Composite-HID (Maus mit
  Boot-Protokoll, 125 µs; Vendor 0xFF00 mit Feature- und Input-STATUS), Remote Wakeup, Full-Speed-
  Rückfall. Toolchain CH32V307: Debian `gcc-riscv64-unknown-elf` + picolibc, WCH-SDK-Auszug unter
  `firmware/dongle/usb/third_party/wch` (WCH-Lizenz: nur für WCH-Chips). USB-ID vorerst
  pid.codes-Test-ID `0x1209:0x0001`.
- **Bridge (2026-12-25):** Kern `net8.0` (auf dem Pi testbar) + Windows-Teil `net8.0-windows`. Spielerkennung über
  WMI-Ereignisse (Kernel-Trace mit Admin, sonst Instanzereignisse). MODE = Heartbeat alle 2,5 s, DPI nur einmalig
  (dann KEEP), AIM_CTRL erst nach Nutzeränderung in AetherRGB. Kalibrierung: Endpunkt der ersten ballistischen
  Teilbewegung, Fit der Gains über eine bit-genaue C#-Nachbildung von `aim_engine.c`, Korrektur standardmäßig ±20 %.
  Fester Bestandteil von AetherRGB: fertig gebaute DLLs in `AetherRGB/lib/AetherMouse`, ohne Bedingung referenziert
  (auch im GitHub-Release), aktualisiert per `host/aetherrgb_bridge/update-aetherrgb.sh`. Quellcode bleibt lokal.
- **Bridge als eigene DLL:** `host/aetherrgb_bridge` ist ein eigenes .NET-Assembly, das direkt in
  AetherRGB eingebunden wird (im selben Prozess, kein separater Prozess mit IPC).
- **Geräte-Einstellungen per AetherRGB (2026-12-25, Protokoll v2):** Ruhemodus (1–255 s), Tiefschlaf
  (10–3600 s, > Ruhemodus), Entprellsperre (1–20 ms in 0,1-ms-Schritten), Rad-Richtung, Sensor-Ausrichtung
  (X/Y tauschen, X/Y umkehren) und Sendeleistung (nRF52840-Stufen +8 … −20 dBm) als `am_devcfg_t`
  (6 Byte). Host → Dongle: HID `0x12 CONFIG`; Dongle → Maus: ACK-Typ `0xD`, abwechselnd mit STATUS, solange
  die Maus andere Werte meldet; Rückmeldung in MOTION_EXT (jetzt 24 B) und STATUS (Körper 32 B). Die Maus
  speichert sie im NVS (Einstellungs-Datensatz v2). Kconfig-Werte sind nur noch Startwerte einer frischen Maus.
  Bestätigung über die gemeldeten Werte statt Sequenznummer; AetherRGB speichert selbst nichts davon.

- **Firmware-Update (2026-12-25, Protokoll v3):** Alle drei Chips per AetherRGB aktualisierbar, Images im MCUboot-Format
  (imgtool), alle mit einem eigenen ECDSA-P256-Schlüssel signiert (`firmware/keys/`, nur lokal, siehe dortige README).
  Geschützte TLV `0xa0` = Ziel-Chip (1 Maus, 2 Funkchip, 3 USB-Chip), beim CH32V307 `0xa1` = Slot-Adresse.
  - Maus und Dongle-Funkchip: MCUboot (Sysbuild, swap using move, DTS-Partitionen ohne Partition Manager, CC310), Image
    in Slot 1 per `flash_img`, Prüfung CRC-32 (Rücklesen), Kopf und Ziel-TLV, dann `boot_request_upgrade(TEST)`. Neue
    Firmware bestätigt sich selbst (Maus nach 3 s, Funkchip nach 2 s funktionierender SPI-Brücke), sonst Rücktausch.
  - Dongle-USB-Chip: eigener Bootloader (8 KiB) + zwei Slots à 64 KiB, App je Slot gelinkt; Update immer in den freien
    Slot, Bootloader wählt nur (kein Kopieren). Prüfung im Datenstrom (SHA-256 + ECDSA mit TinyCrypt, weil der Chip aus
    einer SRAM-Kopie liest), Boot-Protokoll CONFIRMED/TEST/TRYING in zwei Flash-Seiten, Selbstbestätigung nach 2 s
    USB-Konfiguration. Gelöschter Flash = `0xE339`; HCLK/2 während Flash-Zugriffen (WCH-Vorgabe über 120 MHz).
  - Protokoll: HID `0x40–0x43 DFU_*`, ACK `0xE/0xF`, `MOTION_EXT` 32 B, Feature `0x31 FW_STATUS`; Empfänger
    `shared/protocol/dfu.c` (nur nächstes Paket, Sitzungsnummer). AetherRGB: Schiebefenster 16 × 24 B, Rücksprung bei
    Stillstand; der Dongle wiederholt verlorene Maus-Pakete selbst (Relay mit 32 Paketen).
  - Reihenfolge Maus → Funkchip → USB-Chip; dieser Update-Pfad muss in künftigen Versionen kompatibel bleiben.
  - Paket `.amfw` (`firmware/tools/make_fw_package.py`), alles bauen mit `firmware/build-all.sh`. Erstes Flashen der
    Bootloader einmalig per SWD/WCH-Link.
  - Versionen: Maus `firmware/mouse/VERSION` (1.1.0), Dongle `firmware/dongle/radio/VERSION` (1.2.0, für beide Chips).

## Fortschritt

- [x] `shared/protocol` — Paketformate, kumulative Zähler, CRC, Aim-Profil + Echtzeit-Engine,
      Profil-Transfer, Watchdogs; Host-Unit-Tests (ASan/UBSan) grün
- [x] `shared/protocol/rf_link` — Kanalplan + Kanalwechsel (Maus) / Kanalsuche (Dongle), Tests grün
- [x] `firmware/mouse` — eigenes Board (Pinbelegung), PAW3395DM-Treiber, ESB-PTX-Slot-Scheduler,
      Eager-Debounce, optisches Rad, Akku, Sleep-State-Machine, NVS-Profilspeicher; Kern mit
      7 Host-Testsuiten (ASan/UBSan) grün, Zephyr-Build NCS v3.4.3 fehler- und warnungsfrei
      (60 KB Flash, 12 KB RAM). Noch nicht auf echter Hardware getestet.
- [x] `firmware/dongle` — nRF52840: ESB-PRX, Kanalsuche, ACK-Status/Übertragung, SPI-Master,
      CH32V307-Reset-Überwachung (NCS-Build 51 KB Flash / 11 KB RAM). CH32V307: USBHS-Treiber,
      Composite-HID inkl. Report Descriptors, SPI-Slave mit DMA (Build 9 KB Flash). 6 Host-
      Testsuiten inkl. kompletter Datenstrecke mit Paketverlust grün. Noch nicht auf Hardware.
- [x] Geräte-Einstellungen Host → Dongle → Maus (Protokoll v2, 2026-12-25): Protokoll, Maus (Anwenden zur
      Laufzeit + NVS), Dongle (Zustellung + STATUS), Bridge (Wiederholung bis Bestätigung) und Karte
      „Geräte-Einstellungen“ auf der Seite „Maus“; alle Host-Tests grün, alle drei Firmware-Builds
      fehler- und warnungsfrei (Maus 61 KB, nRF-Dongle 52 KB, CH32V307 10 KB Flash).
- [x] `host/aetherrgb_bridge` — `AetherMouse.Bridge.Core` (net8.0): Protokoll-Port, HID-/Heartbeat-Thread,
      Profil-Übertragung, Spiel→Modus, bit-genaue Aim-Engine-Nachbildung, Test-Shot-Ablauf + Profilberechnung,
      Einstellungen. `AetherMouse.Bridge` (net8.0-windows): HidSharp, WMI-Prozess-Ereignisse, Raw Input,
      Seite „Maus“ im linken AetherRGB-Menü (Tabs Maus/Aim: Einstellungen, Aim-Test, Profile,
      Auswertung je Distanz, Geräte-Einstellungen) + Vollbild-Aim-Test. 53 xUnit-Tests grün (inkl. Byte-/Bit-Vergleich mit C). In AetherRGB fest
      als DLL-Referenz auf `lib/AetherMouse` eingebunden. Nie unter Windows gelaufen.

- [x] Aim-Korrektur schnell/langsam und kurz/lang (Profilformat v2, 2026-12-25): Engine, Profilformat,
      C#-Nachbildung (Sample für Sample gegen C geprüft), Profilberechnung mit vier Tabellen. Alle Host-Tests
      grün (Protokoll 8, Maus 7, Dongle 6, Bridge 53), alle drei Firmwares fehler- und warnungsfrei
      (Maus 62 KB Flash / 13 KB RAM, nRF-Dongle 52 KB, CH32V307 10 KB). Nicht an echter Hand gemessen.

- [x] Firmware-Update (Protokoll v3, 2026-12-25): Protokoll + Empfänger + Image-Parser, Maus und Funkchip mit MCUboot,
      CH32V307-Bootloader mit zwei Slots und Signaturprüfung, Dongle-Relay für die Maus, Paket-Tool und Gesamt-Build,
      AetherRGB-Karte „Firmware“. Tests: Protokoll 10, Maus 7, Dongle 8 Suiten (u. a. komplette Update-Strecke mit
      20 % Funkverlust, echte imgtool-signierte Images inkl. Fälschungen, Boot-Protokoll mit Stromausfall), Bridge 66.
      Builds fehler- und warnungsfrei: Maus 66 KB + MCUboot 30 KB, Funkchip 58 KB + MCUboot 30 KB, CH32V307 Bootloader
      2,4 KB + App 21 KB je Slot. Nicht auf Hardware oder unter Windows gelaufen.

## Offene Punkte, die vor/während der Umsetzung zu klären sind

- **Firmware-Update auf echter Hardware (2026-12-25):** Ob ein Software-Reset beim CH32V307 die SRAM-Kopie des Flashs
  neu lädt (sonst scheitert das USB-Chip-Update sicher an der CRC und der alte Slot läuft weiter), ob USB das Halbieren
  von HCLK während Flash-Zugriffen verträgt, Dauer der MCUboot-Installation. Alte Geräte ohne Bootloader brauchen
  einmal SWD. Den Signaturschlüssel sichern: ohne ihn keine Updates mehr per AetherRGB.

- **Grenze der Aim-Korrektur (Simulation 2026-12-25):** Schwerster simulierter Fall: bis 7 cm zu weit, 11 cm zu kurz.
  7 und 11 cm erreichen fast dieselbe Spitzengeschwindigkeit, nur die Länge trennt sie. Mit ±20 % wird 7 cm von 109,6 %
  auf 104,7 % und 11 cm von 91,9 % auf 94,8 % besser, aber nicht ganz ausgeglichen (die Grenze bremst). Wie gut die
  Trennung an einer echten Hand greift, zeigt erst ein Test an der Hardware; die Auswertung je Distanz zeigt es an.
- Weiterhin nur beim Bauen festgelegt: Funkadresse des Paars, Rastung des Mausrads (Übergänge pro Raste,
  Ruhezustand, LED-Einschwingzeit), Akku-Messintervall. Hängen von Platine bzw. Paar ab, nicht vom Nutzer.
- **Sammeln statt committen (Nutzer 2026-12-25):** Die AetherRGB-Änderungen (Seite „Maus“, bedingte
  Referenz) bleiben vorerst lokal und werden gesammelt; committet wird erst auf ausdrückliche Ansage.

- Toolchain-Wahl: nRF Connect SDK / Zephyr vs. bare-metal nRF5 SDK für die nRF52840-Seiten;
  Wahl des Dongle-MCU (nRF52840 vs. CH569 vs. CH32V307) legt die USB-Stack-Basis fest.
- Genaue Pinbelegung (konkrete GPIO-Nummern) ist in der obigen Vorgabe nicht spezifiziert und
  muss beim Schreiben der HAL sinnvoll/konsistent gewählt und dokumentiert werden.
- Verhältnis zu AetherRGB: AetherRGB ist eine bestehende lokale Windows-Software
  (`/opt/AetherRGB`) zur RGB-Steuerung — das neue `aetherrgb_bridge`-Modul integriert sich dort
  als zusätzliche Komponente (Prozess-Watcher + HID-Sender), nicht als eigenständige App.
