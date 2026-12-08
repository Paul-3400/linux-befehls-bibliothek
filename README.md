# Linux-Befehls-Bibliothek

Autor: Paul Simmen mit Vibe (GLM-5-latest-short), 07.12.2026

Meine persönliche, wachsende Bibliothek von Linux-Befehlen für Raspberry Pi und Co.
Neue Befehle entstehen aus dem Fortschritt in meinen Projekten: Jedes Mal, wenn ich
etwas Neues lerne, kommt es mit Beschreibung und Praxisbeispiel hier hinein.

## Aufbau

- **Themen-Ordner** (`system/`, `dateien/`, `netzwerk/`, `hardware/`, `python-umgebung/` …) – neue Ordner entstehen nach Bedarf, nicht leer vorab.
- **Format:** Markdown (`.md`), eine Datei pro Thema, nach der Vorlage `VORLAGE.md`.
- **Projekt-Tag:** Jede Datei nennt im Kopf, aus welchem Projekt die Befehle stammen.

## Index

| Ordner | Datei | Inhalt | Projekte |
|---|---|---|---|
| system | [systemd-dienste.md](system/systemd-dienste.md) | Dienste erstellen, steuern, Autostart, Rettungsanker | fibonacci-ping-pong-clock |
| system | [logs-journalctl.md](system/logs-journalctl.md) | Logs lesen, filtern, live verfolgen | fibonacci-ping-pong-clock |
| system | [mctomqtt-service.md](system/mctomqtt-service.md) | mctomqtt-Dienst steuern, Logs lesen, USB-Reset | meshcore (RpPiW-002) |
| netzwerk | [arp-scan-nmap.md](netzwerk/arp-scan-nmap.md) | Geräte im Heimnetz finden, Ports scannen | meshcore, Pi-Suche |
| netzwerk | [fixe-ip-nmcli.md](netzwerk/fixe-ip-nmcli.md) | Fixe IP mit NetworkManager (nmcli), Gateway/DNS setzen | meshcore (RpPi4B-001, CoreScope) |
| python-umgebung | [venv-piwheels.md](python-umgebung/venv-piwheels.md) | venv auf dem Pi, PEP 668, piwheels | fibonacci-ping-pong-clock |
| docker | [docker-grundlagen.md](docker/docker-grundlagen.md) | Container installieren, starten, inspizieren (Mounts, Env), Logs, Autostart | meshcore (CoreScope, RpPi4B-001) |
| dateien | [tee-heredoc.md](dateien/tee-heredoc.md) | Dateien ohne Editor schreiben (sudo tee mit Heredoc), nano-TERM-Fix | meshcore (mctomqtt-Config) |

## Vorlage für neue Einträge

Siehe [VORLAGE.md](VORLAGE.md).

## Konventionen

1. Eine Datei pro Thema, mehrere verwandte Befehle dürfen in einer Datei stehen.
2. Immer mindestens ein konkretes Beispiel aus der Praxis (nicht nur abstrakt).
3. Stolpersteine dokumentieren – sie sind der wertvollste Teil.
4. Neue Datei hier im Index nachtragen.

*Lizenz: keine (persönliche Sammlung). Wer etwas davon nutzen möchte, darf das gerne.*
