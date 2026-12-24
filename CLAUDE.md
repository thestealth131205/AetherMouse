# CLAUDE.md

**Sprache: Antworte dem Nutzer immer auf Deutsch.**

## Projektüberblick

**AetherMouse** ist die Firmware- und Protokoll-Architektur für eine selbstgebaute 2,4-GHz-
Wireless-Gaming-Maus (Nordic nRF52840, ESB-Funkprotokoll, dynamisches 8-kHz-Polling,
PixArt PAW3395DM-Sensor) samt zugehörigem USB-Dongle und einem Host-seitigen Bridge-Modul für
**AetherRGB** (siehe [[AetherRGB]], `/opt/AetherRGB`), das zwischen Desktop/Eco- und
Game/High-Performance-Modus umschaltet.

**Den vollständigen Zielplan (Hardware-Vorgaben, Betriebsmodi, Deliverables,
Repository-Struktur) siehe [`plan.md`](./plan.md).** Der Plan verlangt eine vollständige,
produktionsreife Umsetzung ohne Stubs/Platzhalter/ausgelassene Funktionen, aufgeteilt in:

```
/firmware/mouse            Firmware für die Maus-MCU (nRF52840, ESB-Peer)
/firmware/dongle           Firmware für den USB-Dongle (nRF52840/CH569/CH32V307)
/shared/protocol           Gemeinsames Paket-/Framing-Format
/host/aetherrgb_bridge     Windows-seitiges AetherRGB-Client-Modul
```

**Verweis auf [[AetherRGB]]**: AetherMouse gehört zur selben Projektfamilie wie `/opt/AetherRGB`
(lokale Windows-Software zur RGB-Beleuchtungssteuerung, siehe `/opt/AetherRGB/CLAUDE.md`).
Grundprinzipien von AetherRGB gelten sinngemäß auch hier, soweit anwendbar:
- keine Cloud-Anbindung, keine Telemetrie/Analytics an Dritte — alles läuft lokal
- `host/aetherrgb_bridge` integriert sich als zusätzliche Komponente in AetherRGB, nicht als
  eigenständige App
- Lizenzfrage (z. B. GPL-3.0 wie bei AetherRGB) erst klären, falls fremder Code portiert wird

## Lokale Dateien

- `CLAUDE.md` (diese Datei), `plan.md` (Zielplan) und `memory.md` liegen in `/opt/AetherMouse/`.
