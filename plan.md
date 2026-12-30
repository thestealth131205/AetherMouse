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
  2–4 MHz im Eco-Modus), 50-DPI-Schritte über 16-Bit-Register `RESOLUTION_X`/`RESOLUTION_Y`.
  Seit Protokoll v7 eine konfigurierbare Tabelle mit sechs Stufen (Standard 400/800/1600/3200/
  6400/12000 DPI), jede einzeln über AetherRGB abschaltbar (mindestens eine muss aktiv
  bleiben); nicht mehr fest in der Firmware.
- **Tasten:** Mechanische Mikroschalter (z. B. Omron D2FC-F-K 50M / D2FC-F-7N 20M) mit
  hardware- bzw. interrupt-gesteuertem **Eager-Debounce** (ca. 4–5 ms Sperrzeit nach erster
  Flanke, sofortige Auslösung).
- **Mausrad:** Optischer Quadratur-Decoder (2 Phasen A/B mit externen 10-kΩ-Pull-ups, gepulste
  IR-LED über GPIO zum Stromsparen; im Standby komplett aus).
- **Stromversorgung:** 1S LiPo 450 mAh, AP2112K-3.3 LDO, Spannungsteiler für ADC-Akkumessung
  (470 kΩ / 470 kΩ + 100 nF). Die %-Kurve der Firmware beruht auf der Ruhespannung, nicht auf
  der Kapazität — die Kapazität ist reine Dokumentation, keine Konstante im Code.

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

- **RGB-Beleuchtung und Mausansicht (2026-12-25, Protokoll v4):** Das Gehäusemodell (`case/`, vom Nutzer
  geliefert) enthält zwei WS2812B-Streifen à 50 × 10 mm = je drei LEDs (60 LED/m, Mitte jedes 16,67-mm-Segments),
  einen 5-V-Wandler, nRF52840 SuperMini, PAW3395-Breakout, BQ24074-Ladeplatine, Akkuschalter und fünf D2FC-Taster
  (links, rechts, Mitte, zwei Seitentasten). AetherRGB steuert die LEDs wie jedes RGB-Gerät (Provider
  `aethermouse`, eine Zone à 6 LEDs). Host → Dongle HID `0x13 LED`, Dongle → Maus ACK-Typ `0x7`, das neueste Bild
  gewinnt (CH32V307 ersetzt wartende Bilder, nRF52840 hält nur das letzte und wiederholt es jede Sekunde). Die Maus
  schaltet den 5-V-Wandler (P0.27) nur ein, wenn AetherRGB lebt, sie wach ist, der Akku nicht schwach und das Bild
  nicht schwarz ist. Strombegrenzung `AETHER_LED_SUM_MAX` (Standard ⅓ Vollweiß). WS2812B per SPIM1 (DIN P0.26, über
  Pegelwandler), Übertragung in eigenem Thread unter dem Funk-Thread. Während Effekte laufen, fragt die Maus alle 16 ms
  ein ACK an. Rückmeldung „LEDs an“ = Bit 6 von `aim_state`. Die Seite „Maus“ zeigt mit eingestecktem Dongle eine
  Draufsicht aus dem CAD-Modell (gerendert mit `host/aetherrgb_bridge/tools/render_mouse.py`), die Tasten beschriftet
  und das Licht jeder LED live an ihrer echten Position. Versionen: Maus 1.2.0, Dongle 1.3.0.
- **Board = nRF52840 SuperMini aus dem Gehäusemodell (2026-12-25, Maus 1.3.0):** Pinbelegung auf die Stiftleisten
  des SuperMini umgestellt (Tabelle in `firmware/mouse/README.md`). Schnelle Signale (Sensor-SPI, NCS, WS2812B-DIN)
  nur auf den acht „high frequency“-Pins des nRF52840. Fünf Tasten, keine DPI-Taste (optional als 6. Eintrag,
  P1.02). Akku über VDDH/5 intern (auf dem SuperMini ist kein Teiler bestückt; beim Laden über die BQ24074 nicht
  aussagekräftig). P0.13 schaltet die 3,3 V für die externen Teile, aus nur in System OFF. `board.c` setzt
  REGOUT0 einmalig auf 3,3 V (Werkseinstellung 1,8 V nach SWD-Löschen). Die GP1A57HRJ00F-Lichtschranken brauchen
  4,5–17 V und haben einen Ausgang mit Pull-up auf ihre Versorgung: Sie hängen am 5-V-Wandler (EN P0.17, an,
  solange die Maus wach ist), ihre Ausgänge gehen über einen 5-V-festen Puffer (SN74LVC2G17) an den nRF, die
  IR-LEDs schaltet ein N-MOSFET (P1.15). Die LED-Streifen bekommen einen eigenen Lastschalter (P0.10). Protokoll
  unverändert (v4), Dongle bleibt 1.3.0, Paket `firmware/dist/aethermouse-fw-1.3.0-1.3.0.amfw`.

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

- [x] RGB-Beleuchtung und Mausansicht (Protokoll v4, 2026-12-25): Protokoll, Maus (Kern `led.c` + `hal_led.c`, 5-V-Wandler,
      Strombegrenzung, Schlaf/Akku), Dongle (Durchreichen, neuestes Bild gewinnt), Bridge (Senden, Helligkeit), AetherRGB-Gerät
      „AetherMouse“ mit echter LED-Form, Mausansicht mit Tasten-Beschriftung und Live-Licht. Tests: Protokoll 10, Maus 8,
      Dongle 8 Suiten, Bridge 74. Builds fehler- und warnungsfrei (Maus 68 KB, Funkchip 59 KB, CH32V307 22 KB je Slot),
      AetherRGB baut. Nicht auf Hardware oder unter Windows gelaufen.
- [x] Tastenbelegung und Makros (Protokoll v5, 2026-12-25): je Taste Funktion (Links/Rechts/Mitte/Zurück/Vor, DPI weiter/
      zurück, Makro, deaktiviert) und eigene Entprellzeit (1–20 ms oder Standard), gespeichert auf der Maus (HID `0x14 BTNCFG`,
      ACK-Typ `0x6`, Rückmeldung `0x32 BTN_STATUS`; mindestens eine Taste bleibt Linksklick). Makro-Tasten melden ihren
      Zustand über 3 Makro-Kanäle (`0x33 MACRO`), AetherRGB spielt das Makro per SendInput ab (einmal/n-mal, solange
      gedrückt, an/aus). Aufnahme per globalem Kürzel (Standard Strg+Alt+M, einstellbar, Konflikt mit AetherRGB-Profil-
      Kürzeln wird gemeldet): Tastatur, Maustasten, Rad und Mausbewegungen (je ms zusammengefasst), bis 10 min. Ablauf als
      Liste mit Wartezeiten, Wartezeiten editierbar, Zeilen löschbar, Mausbewegungen per Schalter ein/aus. In der Mausansicht
      sind die Tasten anklickbar (Editor darunter), Akkustand unter der Maus. Maus 1.4.0, Dongle 1.4.0, Paket
      `firmware/dist/aethermouse-fw-1.4.0-1.4.0.amfw`. Tests: Protokoll 10, Maus 8, Dongle 8 Suiten, Bridge 93. Nicht auf
      Hardware oder unter Windows gelaufen.
- [x] Beleuchtungsprofile auf der Maus + Tab „RGB“ (Protokoll v6, 2026-12-25): vier Profile auf der Maus
      (`shared/protocol` `led_profile.h`: Effekt Aus/Statisch/Atmen/Farbwechsel/Regenbogen-Welle, Tempo 1–10, Helligkeit,
      Farbe je LED, 24 Byte mit CRC-8 = Kennbyte). Die Maus spielt das aktive Profil selbst (50 Bilder/s), auch ohne
      AetherRGB; Quelle „AetherRGB“ verhält sich wie bisher. Übertragung als Profil-Transfer in die Slots `0x10–0x13`,
      Quellenwahl in Slot `0x1F` (Dongle leitet sie wie Aim-Profile weiter), gespeichert in NVS (IDs `0x20–0x23`) bzw.
      Settings-Byte 12 (vorher „reserviert 0“ = AetherRGB, keine Migration nötig). Rückmeldung: MOTION_EXT-Seite 3
      (Quelle + 4 Kennbytes) → `0x32 BTN_STATUS` (16 B Body statt 11, Bridge wählt das Format nach Protokollversion).
      Bridge: `LedProfile` (C#-Kopie, gegen 1308 C-Vektoren exakt), Tab „🌈 RGB“ mit Quellenwahl, Editor (LED in der
      Vorschau anklicken, Strg/Umschalt = mehrere, R/G/B, Hex, Palette, links = rechts), Vorschau mit Strombegrenzung.
      Während ein Profil läuft, sendet die Bridge keine LED-Bilder (spart Funk). AetherRGB: Gerät „AetherMouse“ unter
      „Effekte & Layout“ nur noch, sobald die Maus über den Dongle verbunden ist (bleibt im Schlaf, weg mit dem Dongle),
      Geräteliste wird bei Verbinden/Trennen sofort neu aufgebaut. Maus 1.5.0, Dongle 1.5.0, Paket
      `firmware/dist/aethermouse-fw-1.5.0-1.5.0.amfw`. Tests: Protokoll 11, Maus 8, Dongle 8 Suiten, Bridge 107. Nicht auf
      Hardware oder unter Windows gelaufen.

- **4 LEDs, 450-mAh-Akku, konfigurierbare DPI-Tabelle, Mausprofil-Geste (2026-12-30, Protokoll v7):**
  - **LEDs 6 → 4:** `AM_LED_COUNT = 4`, nur vorderes und hinteres Segment jedes WS2812B-Streifens bestückt (Mitte
    frei). Protokollreihenfolge jetzt links vorne/hinten, rechts vorne/hinten. `render_mouse.py` liefert nur noch
    vier LED-Positionen (`LEDS_PER_STRIP` bleibt 3 für die Geometrie, bestückt sind Index 0 und 2). Strombegrenzung
    `AETHER_LED_SUM_MAX` auf ⅓ von Vollweiß für vier LEDs (1020 statt 1530). WAVE-Effekt läuft jetzt über zwei statt
    drei Positionen je Streifen.
  - **Akku 500 → 450 mAh:** reine Dokumentationsänderung (Plan, README); die %-Kurve der Firmware basiert auf der
    Ruhespannung, nicht auf der Kapazität.
  - **DPI-Tabelle statt dreier fester Stufen:** `am_dpi_table_t`, sechs Stufen (Standard 400/800/1600/3200/6400/
    12000 DPI, ein Byte pro Stufe = DPI/50), `enabled_mask` schaltet einzelne Stufen ab (mindestens eine muss aktiv
    bleiben). Neue Config-Seiten `AM_CFG_PAGE_DPI_A/_B`, neue ACK-/HID-Typen `DPI_TABLE` (0x15). DPI-Zyklus
    (Taste, AetherRGB) überspringt abgeschaltete Stufen (`am_dpi_table_step`). Persistiert in `am_settings_t`
    (Version 4).
  - **Mausprofile (Seitentaste halten + Mausrad drehen):** `am_profile_t`, eines je Beleuchtungs-Slot (4), bündelt
    LED-Slot + optionale DPI-Stufe + optionalen Modus (Eco/Game); Auswahl wechselt alle drei zusammen. Neuer
    Devcfg-Schalter `AM_DEVCFG_F_PROFILE_SWITCH` (von AetherRGB gesetzt, Standard aus). Neue Config-Seite
    `AM_CFG_PAGE_PROFILES`, HID-Typ `PROFILES` (0x16). Bekannte Einschränkung: Der Modus-Override eines Profils ist
    "klebrig" (gilt, bis ein anderes Profil gewählt wird oder sein Modus-Feld "beibehalten" ist) und hat Vorrang vor
    dem von AetherRGB gesendeten Modus, solange die Geste aktiv ist.
  - **Bridge/AetherRGB:** `DpiTable`- und `MouseProfile`-Modelle (C#-Port, Vektor-getestet gegen die Firmware),
    `ButtonStatus` um DPI-Tabelle/Profile erweitert (Protokoll v7, `AM_BTS_F_DPI_*`/`AM_BTS_F_PROF_*`), DPI-Schnellwahl
    und „Slot je DPI-Stufe“ im Tab „Maus“ jetzt dynamisch für die konfigurierten Stufen (`DpiStageButtons`/
    `DpiSlotCombos`, Werte/Enable-Status aus der Tabelle). Protokollversion 7, Maus/Dongle-Firmware 1.6.0, Paket
    `firmware/dist/aethermouse-fw-1.6.0-1.6.0.amfw`.
  - **Editor in AetherRGB nachgezogen (2026-12-30):** Neue Karte „DPI-Einstellungen“ im Tab „Maus“ (sechs Stufen,
    DPI-Wert per Combo in 50-DPI-Schritten, Enable-Haken je Stufe, Übernehmen/Werte der Maus/Standardwerte, wie
    bei den Geräte-Einstellungen). Neue Karte „Mausprofile“ (vier Zeilen, DPI-Stufe + Modus je Profil, gleiches
    Apply/Revert/Defaults-Schema). Geräte-Einstellungen um den Haken „Seitentaste + Mausrad wechselt Profil“
    (`AM_DEVCFG_F_PROFILE_SWITCH`) erweitert. Alle drei Karten zeigen den Übertragungsstand (geändert/wird
    übertragen/Werte der Maus) und weisen bei zu alter Dongle-Firmware (< Protokoll v7) darauf hin. Bridge-DLLs neu
    gebaut und per `update-aetherrgb.sh` nach `AetherRGB/lib/AetherMouse` kopiert; AetherRGB baut damit ohne
    Fehler/Warnungen. Tests: Protokoll 11, Maus 8, Dongle 8 Suiten (C), Bridge 107 (C#), alle grün. Nicht auf echter
    Hardware oder unter Windows gelaufen.

## Offene Punkte, die vor/während der Umsetzung zu klären sind

- **CAD-Modell vs. Firmware-Board (2026-12-25):** Das Gehäuse sieht ein **nRF52840 SuperMini**-Modul vor, die
  Firmware ein eigenes Board mit frei gewählten Pins (u. a. P0.12–P0.15, P0.19–P0.25, P0.30), die das SuperMini nicht
  alle herausführt. Das CAD-Modell hat **keine DPI-Taste** (fünf Taster), die Firmware wertet eine aus (der Pin bleibt
  dann einfach unbeschaltet). Ladeplatine BQ24074 statt des geplanten AP2112K-Aufbaus. Klären, ob das Board auf das
  SuperMini umgestellt werden soll.
- **RGB auf echter Hardware:** Pegelwandler für DIN (74AHCT1G125 o. ä.) einplanen, Verdrahtung der Streifen prüfen
  (`led-chain-order`), Stromaufnahme und Wärme des 5-V-Wandlers messen, Strombegrenzung ggf. anpassen.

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
