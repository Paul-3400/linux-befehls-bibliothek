# Logs lesen mit journalctl

Autor: Paul Simmen mit Vibe (GLM-5-latest-short), 07.12.2026

Projekte: fibonacci-ping-pong-clock (Logs des Uhr-Dienstes, NTP-Check, Absturzanalyse)

## Wozu

Herausfinden, was ein Hintergrund-Dienst tatsächlich tut: Fehlermeldungen lesen,
Verlauf prüfen, Ausgaben live verfolgen. journalctl ist unter Raspberry Pi OS das
zentrale Log-Werkzeug (alle Meldungen landen im Journal, keine separaten Logdateien).

## Befehle

| Befehl | Wirkung | Beispiel |
|---|---|---|
| `journalctl -u dienst` | komplettes Log eines Dienstes | `journalctl -u fibonacci-clock` |
| `journalctl -u dienst -f` | Log live mitverfolgen (wie tail -f) | `journalctl -u fibonacci-clock -f` |
| `journalctl -u dienst -n 50` | letzte 50 Zeilen | `journalctl -u fibonacci-clock -n 50` |
| `journalctl -u dienst -b` | nur seit dem letzten Boot | `journalctl -u fibonacci-clock -b` |
| `journalctl -u dienst --since heute` | ab heute früh | `journalctl -u fibonacci-clock --since "2026-11-09 12:00"` |
| `journalctl -u dienst -p err` | nur Fehler und schlimmer | `journalctl -u fibonacci-clock -p err` |
| `sudo dmesg | tail -50` | Kernel-Meldungen (Brownout, USB-Strom) | `sudo dmesg | tail -50` |

## Beispiel aus der Praxis

**Absturzanalyse 09.11.2026:** Die Uhr lief kurz, dann stürzte der Pi komplett ab
(über Raspberry Pi Connect nicht mehr erreichbar). Vorgehen:

1. Pi solo booten (LED-Strom getrennt), Dienst stoppen.
2. `journalctl -u fibonacci-clock -b -1` (Log des Absturz-Boots) und
   `sudo dmesg | tail` ansehen.
3. Verdacht bestätigt: Kurz nach Minuten-Sprung 0–4 liefen sofort alle 40 LEDs
   (Volllast-Schlag), Pi und Tafel am selben Netzteil -> Brownout.
4. Fix: Soft-Start-Rampe in der Software + Trennung der Netzteile.

Nebenbei gelernt: `timedatectl` zeigt sauber, ob die Systemzeit synchronisiert ist
(NTP-Check, wichtiger Befund bei der Zeit-Fehlersuche).

## Stolpersteine

- Ohne `-u dienst` sieht man ALLE Systemmeldungen – bei Fehlersuche gezielt
  filtern, sonst ertrinkt man in Meldungen.
- `-f` nie vergessen abzubrechen (Strg+C); im SSH-Fenster läuft es sonst endlos.
- Logs des letzten (abgestürzten) Boots brauchen `-b -1`, das aktuelle Journal
  beginnt nach dem Reboot von vorn.
- Python-`print()`-Ausgaben des Dienstes landen im Journal – wer sie später
  drosselt (z. B. max. 1 Zeile/Minute), sollte das im Code, nicht im Journal tun.

## Quellen / weiterführend

- man journalctl
- https://wiki.debian.org/systemd/JournalDebian
