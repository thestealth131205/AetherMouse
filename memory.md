# AetherMouse — Memory

## Status (Stand 2026-12-24)
- Projekt hat jetzt einen konkreten Zielplan: vollständige, produktionsreife Firmware- und
  Protokoll-Architektur für eine 2,4-GHz-Wireless-Gaming-Maus (nRF52840, ESB, 8-kHz-Polling,
  PAW3395DM-Sensor) + USB-Dongle + AetherRGB-Integration. Siehe `plan.md` für die vollständigen
  Hardware-Vorgaben, Betriebsmodi und die 6 geforderten Deliverables (HAL, PAW3395DM-Treiber,
  ESB-Protokoll, Dongle-USB-HID-Firmware, Debounce-/Sleep-State-Machine,
  AetherRGB-Client-Modul). Noch nicht umgesetzt — reine Planvorgabe.
- Repo-Struktur laut Plan: `/firmware/mouse`, `/firmware/dongle`, `/shared/protocol`,
  `/host/aetherrgb_bridge` — noch nicht angelegt.
- Siehe `CLAUDE.md` für den Verweis auf das Schwesterprojekt `/opt/AetherRGB`.
- Chat-Historie liegt unter `/var/www/chatbot` project-keyed für `/opt/AetherMouse` (Dropdown-
  Eintrag „📁 AetherMouse" in `index.php`, Pfad in `ALLOWED_PROJECTS` in
  `includes/history_lib.php` eingetragen).
