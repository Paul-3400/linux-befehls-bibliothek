# mctomqtt-Dienst steuern (MeshCore to MQTT Relay)

Autor: Paul Simmen mit Vibe (GLM-5-latest-short), 07.12.2026

Projekte: meshcore (Repeater RpPiW-002, Firmware 1.16.0 mit Packet Logging)

Übernommen und ins Schema überführt aus `Paul-s-ToolBox` (mctomqtt_befehlsreferenz.md, erstellt 19.07.2026).

## Wozu

Der mctomqtt-Dienst (/opt/mctomqtt/, Config `appsettings.json`) leitet MeshCore-Pakete
vom RAK-Modul (USB-Seriell) an MQTT-Broker weiter. Diese Datei fasst die Alltags-,
Diagnose- und Notfall-Befehle zusammen.

## Befehle

| Befehl | Wirkung | Beispiel |
|---|---|---|
| `sudo systemctl status mctomqtt` | läuft der Dienst? (auch CPU/RAM) | `sudo systemctl status mctomqtt` |
| `sudo systemctl restart mctomqtt` | Neustart nach Problem | `sudo systemctl restart mctomqtt` |
| `sudo journalctl -u mctomqtt -f` | Live-Log | `sudo journalctl -u mctomqtt -f` |
| `sudo journalctl -u mctomqtt -n 20 --no-pager` | letzte 20 Zeilen ohne Pager | für Skripte/Copy-Paste |
| `sudo journalctl -u mctomqtt -p err` | nur Fehler | bei Verdacht auf Absturz |
| `lsusb` | USB-Geräte anzeigen | ist das RAK-Modul da? |
| `ls -la /dev/serial/by-id/` | serielle Ports auflisten | stabile Geräte-ID statt /dev/ttyUSB0 |
| `ps aux | grep mctomqtt` | läuft ein Prozess? | doppelt prüfen bei zickigem systemd |
| `sudo nano /opt/mctomqtt/appsettings.json` | Config editieren | danach daemon-reload + restart |
| `cp /opt/mctomqtt/appsettings.json ~/mctomqtt_config_backup.json` | Config sichern | VOR jedem Update! |

## Beispiel aus der Praxis

**USB-Reset-Sequenz**, wenn das RAK-Modul nicht mehr antwortet:

```bash
sudo systemctl stop mctomqtt
# USB-Kabel physisch trennen und wieder stecken
sleep 5 && sudo systemctl start mctomqtt
sudo journalctl -u mctomqtt -f   # auf "Serial reconnected successfully" warten
```

**Log-Zeilen interpretieren:**

| Log-Meldung | Bedeutung |
|---|---|
| `Serial reconnected successfully` | USB-Verbindung zum RAK-Modul steht |
| `RX/TX: 5/2 (5m: 1.4/min)` | Paketfluss OK (empfangen/gesendet, Rate) |
| `MQTT: 2/2` | beide MQTT-Broker verbunden |
| `Serial device unavailable` | USB unterbrochen – Kabel/Port prüfen, USB-Reset |
| `Noise: -104dB` | Rauschpegel gut (< −95 dB ist OK) |

## Stolpersteine

- **Config-Änderungen:** immer `sudo systemctl daemon-reload && sudo systemctl restart mctomqtt`, sonst greift die Änderung nicht.
- **Firmware 1.16.0 mit Packet Logging ist Voraussetzung**, damit der Repeater Pakete über Serial ausgibt.
- **Nach Firmware-Flash:** mctomqtt neu installieren (install.sh); Config-Backup vorher machen.
- **Notfall:** `sudo pkill -f mctomqtt` killt alle mctomqtt-Prozesse (falls systemd nicht mehr Herr wird); Log-Bereinigung mit `sudo journalctl --vacuum-time=1d` (Vorsicht, löscht ältere Logs).

## Quellen / weiterführend

- Install/Update: https://github.com/Cisien/meshcoretomqtt (install.sh)
- Verwandte Einträge hier: [systemd-dienste.md](systemd-dienste.md), [logs-journalctl.md](system/logs-journalctl.md)
