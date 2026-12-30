# AetherMouse — Memory

## Status (Stand 2026-12-24)
- Projekt hat jetzt einen konkreten Zielplan: vollständige, produktionsreife Firmware- und
  Protokoll-Architektur für eine 2,4-GHz-Wireless-Gaming-Maus (nRF52840, ESB, 8-kHz-Polling,
  PAW3395DM-Sensor) + USB-Dongle + AetherRGB-Integration. Siehe `plan.md` für die vollständigen
  Hardware-Vorgaben, Betriebsmodi und die 6 geforderten Deliverables (HAL, PAW3395DM-Treiber,
  ESB-Protokoll, Dongle-USB-HID-Firmware, Debounce-/Sleep-State-Machine,
  AetherRGB-Client-Modul, Aim-Korrektur-Engine).
- Umsetzung begonnen 2026-12-24: `shared/protocol` fertig (C99, 7 Testsuiten grün, Build:
  `cmake -S shared/protocol -B shared/protocol/build && ctest --test-dir shared/protocol/build`).
  Architektur-Entscheidungen + Fortschritt-Checkliste stehen in `plan.md`.
  2026-12-25: `firmware/mouse` fertig (Kern-Tests: `cmake -S firmware/mouse/tests -B /tmp/mbuild`;
  Firmware: `. firmware/ncs-env.sh` bzw. venv `~/ncs/.venv` (Python 3.12 via uv), `west build --no-sysbuild
  -b aethermouse/nrf52840 firmware/mouse`). NCS v3.4.3 liegt in `~/ncs`, Toolchain = System-
  `arm-none-eabi-gcc` (gnuarmemb).
  2026-12-25: `firmware/dongle` fertig (Tests: `cmake -S firmware/dongle/tests -B /tmp/dbuild`;
  nRF: `west build --no-sysbuild -b aetherdongle/nrf52840 firmware/dongle/radio`; CH32V307:
  `cmake -S firmware/dongle/usb -B build/dongle_usb` mit apt-Paketen `gcc-riscv64-unknown-elf` +
  `picolibc-riscv64-unknown-elf`).
  2026-12-25: `host/aetherrgb_bridge` fertig (`~/.dotnet/dotnet test host/aetherrgb_bridge/tests/AetherMouse.Bridge.Tests`,
  46 Tests; Vektoren aus C: `tests/vectors/gen_vectors.c`). In `/opt/AetherRGB/AetherRGB` geändert (NICHT committet):
  `AetherRGB.App.csproj` (feste DLL-Referenz auf `lib/AetherMouse`, seit 2026-12-25 statt bedingter ProjectReference), `MainWindow.xaml` (Nav-Button „🖱 Maus“ + Seite `PageMouse`), `MainWindow.xaml.cs`
  (Init/Navigation/Dispose). Wunsch Nutzer 2026-12-25: alles zur Maus inkl. Aim (Test, Auswertung, Speichern) als
  Seite im linken Menü, kein Extra-Fenster (nur der Aim-Test selbst läuft im Vollbild). Bridge-DLLs nach Änderungen mit `host/aetherrgb_bridge/update-aetherrgb.sh` nach
  `AetherRGB/lib/AetherMouse` bauen; der `AetherMouse`-Ordner muss nicht mehr neben AetherRGB liegen. Alle vier Plan-Teile umgesetzt, nichts auf Hardware/Windows getestet.
  2026-12-25: Geräte-Einstellungen per AetherRGB (Protokoll v2, `am_devcfg_t`: Ruhe/Tiefschlaf, Entprellung,
  Rad-Richtung, Sensor-Ausrichtung, TX-Leistung; HID 0x12, ACK 0xD, Rückmeldung in MOTION_EXT/STATUS, NVS-Datensatz v2).
  Kconfig = nur Startwerte. 48 Bridge-Tests. AetherRGB-Änderungen: Nutzer will „erstmal sammeln“ — nicht committen.
  2026-12-25: Aim-Korrektur ausgebaut (Wunsch Nutzer: „schnell und langsam kompensieren“, NICHT „mild“ nennen):
  Profilformat v2 (336 B) mit Spitzen- (langsam/schnell) und Längentabelle (kurz/lang), wirksam ab dem
  Geschwindigkeitsgipfel, `limit_pct` im Profil. 53 Bridge-Tests. Vektoren nach Engine-Änderung neu erzeugen
  (`cmake -S host/aetherrgb_bridge/tests/vectors -B /tmp/vbuild`). AetherRGB baut auf dem Pi nur mit
  `-p:EnableWindowsTargeting=true`.
  2026-12-25: Firmware-Update für alle drei Chips (Protokoll v3): MCUboot (Sysbuild, `-DBOARD_ROOT=<app>` nötig) für
  Maus/Funkchip, eigener CH32V307-Bootloader mit Slot A/B, Paket `.amfw`, alles bauen: `firmware/build-all.sh`
  (Ausgabe `/tmp/aethermouse-build`, Paket in `firmware/dist/`). Signaturschlüssel `firmware/keys/aethermouse-ecdsa-p256.pem`
  (nur lokal, sichern!). Dongle-Version für beide Chips aus `firmware/dongle/radio/VERSION`. AetherRGB: Karte „Firmware“,
  nur die zwei DLLs in `AetherRGB/lib/AetherMouse` geändert (nicht committet). 66 Bridge-Tests.
  2026-12-25: RGB-Beleuchtung + Mausansicht (Protokoll v4): Gehäuse-3MFs vom Nutzer liegen in `case/` (öffentlicher Teil, Lizenz CC BY-NC-SA 4.0 © TheStealth in `case/LICENSE`,
  noch nicht committet). 6 WS2812B (2 Streifen à 3), HID `0x13 LED`, ACK `0x7`, Maus-Kern `led.c`, HAL `hal_led.c`
  (SPIM1 P0.26, 5-V-EN P0.27), Bridge `MouseShowcase` (Render aus `tools/render_mouse.py`, Assets in der DLL),
  AetherRGB: neue Datei `AetherMouseDeviceProvider.cs` + Registrierung/LED-Form in `MainWindow.xaml.cs` + neue DLLs
  (nicht committet). Maus 1.2.0, Dongle 1.3.0, Paket `firmware/dist/aethermouse-fw-1.2.0-1.3.0.amfw`. 74 Bridge-Tests.
  2026-12-25: Board auf nRF52840 SuperMini umgestellt (Maus 1.3.0, Paket `aethermouse-fw-1.3.0-1.3.0.amfw`): Pins
  in `firmware/mouse/README.md`, 5 Tasten ohne DPI, Akku VDDH/5, P0.13 VCC, `board.c` REGOUT0 3,3 V, 5-V-Wandler
  (P0.17) für die GP1A57-Lichtschranken im Wachzustand, LED-Lastschalter P0.10. Zusatzteile: SN74LVC2G17,
  N-MOSFET für die Rad-IR-LEDs, Lastschalter LED-Zweig. Öffentliche README: Abschnitt „RGB-Beleuchtung“.
  2026-12-25: Tastenbelegung + Makros (Protokoll v5, Maus/Dongle 1.4.0, Paket `aethermouse-fw-1.4.0-1.4.0.amfw`):
  `am_btncfg_t` (Funktion + Entprellung je Taste, HID 0x14/0x32, Makro-Kanäle 0x33), Bridge `Macros/` (Recorder, Player,
  Rows) + `MacroInput.cs` (RegisterHotKey + Raw Input nur während der Aufnahme) + `MacroOutput.cs` (SendInput), UI
  `AetherMouseView.Buttons.cs`/`.Macros.cs`. Aufnahme-Kürzel Standard Strg+Alt+M. AetherRGB: `HotkeyInUse`/`MacroHotkeyKey`
  verbinden Bridge-Kürzel und Profil-Kürzel (`ProfileManagerWindow`, `MainWindow.Profiles.cs`, `MainWindow.xaml.cs`, nicht
  committet). 93 Bridge-Tests.
  2026-12-25: Beleuchtungsprofile auf der Maus + Tab „🌈 RGB“ (Protokoll v6, Maus/Dongle 1.5.0, Paket
  `aethermouse-fw-1.5.0-1.5.0.amfw`): `shared/protocol` `led_profile.h/.c` (Format + Renderer, C#-Kopie `Protocol/LedProfile.cs`,
  Vektoren `ledprof`/`ledr`/`ledsel`), Transfer-Slots `0x10–0x13` + Auswahl `0x1F`, MOTION_EXT-Seite 3, BTN_STATUS v6
  (17 B). UI `AetherMouseView.Rgb.cs`, `MouseShowcase(ledEditor: true)`. AetherRGB (nicht committet): Provider `IsConnected`
  = `MouseConnected`, `MainWindow.xaml.cs` sucht bei `MouseConnectionChanged` neu, neue DLLs. 107 Bridge-Tests.
  2026-12-30: 4 LEDs, 450-mAh-Akku (nur Doku), konfigurierbare DPI-Tabelle (6 Stufen, einzeln abschaltbar,
  `am_dpi_table_t`), Mausprofile (Seitentaste halten + Rad drehen, `am_profile_t`, bündelt LED-Slot+DPI+Modus,
  Schalter `AM_DEVCFG_F_PROFILE_SWITCH`) — Protokoll v7, Maus/Dongle 1.6.0, Paket `aethermouse-fw-1.6.0-1.6.0.amfw`.
  `render_mouse.py` liefert jetzt 4 LED-Positionen (Mitte je Streifen unbestückt). dotnet liegt unter
  `~/.dotnet` (nicht im PATH) — Bridge und sogar das WPF-Projekt (`EnableWindowsTargeting=true`) bauen damit
  auf dem Pi, `dotnet test` läuft echt (keine reine Kompilieraussage). Nachgezogen (selbes Datum): Editor in
  AetherRGB — Karten „DPI-Einstellungen“ (6 Stufen, Wert + Enable-Haken) und „Mausprofile“ (4× DPI-Stufe + Modus)
  im Tab „Maus“, plus Haken „Seitentaste+Rad wechselt Profil“ bei den Geräte-Einstellungen, alle mit
  Übernehmen/Werte der Maus/Standardwerte wie die bestehenden Karten. DLLs per `update-aetherrgb.sh` aktualisiert,
  AetherRGB baut und `dotnet test` (107) läuft grün. Details siehe `plan.md`.
- **Closed Source vs. öffentliches Repo:** `firmware/`, `shared/`, `host/` sind per
  `.git/info/exclude` ausgeschlossen (Repo ist PUBLIC, laut README ist nur `/case` Open Source).
  Nie ins öffentliche Repo committen. Entscheidung Nutzer 2026-12-24: Code bleibt nur lokal im
  Ordner, KEIN privates Repo anlegen.
- **Bridge = eigene DLL in AetherRGB** (Entscheidung Nutzer 2026-12-24): `host/aetherrgb_bridge`
  wird als eigenes .NET-Assembly gebaut und direkt in AetherRGB eingebunden, nicht als separater
  Prozess. Lizenzfrage (GPL-3.0) hat der Nutzer als „passt schon“ abgehakt — nicht erneut aufwerfen.
  AetherRGB hat keinen Plugin-Loader; die Provider sind normale Projekt-Referenzen.
- `plan.md`/`memory.md`-Änderungen NICHT committen/pushen (Entscheidung Nutzer 2026-12-24),
  bis der Nutzer es ausdrücklich verlangt.
- Siehe `CLAUDE.md` für den Verweis auf das Schwesterprojekt `/opt/AetherRGB`.
- Chat-Historie liegt unter `/var/www/chatbot` project-keyed für `/opt/AetherMouse` (Dropdown-
  Eintrag „📁 AetherMouse" in `index.php`, Pfad in `ALLOWED_PROJECTS` in
  `includes/history_lib.php` eingetragen).
