# systemd-Dienste: eigener Service auf dem Pi

Autor: Paul Simmen mit Vibe (GLM-5-latest-short), 07.12.2026

Projekte: fibonacci-ping-pong-clock (fibo-Uhr, Pi Zero WH, Raspberry Pi OS Trixie Lite)

## Wozu

Ein Python-Programm soll beim Boot automatisch starten, im Hintergrund laufen und
nach einem Absturz neu gestartet werden. systemd ist der Standard-Mechanismus dafür
(kein alter cron-@reboot-Trick, keine rc.local).

## Befehle

| Befehl | Wirkung | Beispiel |
|---|---|---|
| `sudo systemctl status dienst` | Zustand anzeigen (läuft? seit wann?) | `sudo systemctl status fibonacci-clock` |
| `sudo systemctl start dienst` | Dienst jetzt starten | `sudo systemctl start fibonacci-clock` |
| `sudo systemctl stop dienst` | Dienst anhalten (für Tests) | `sudo systemctl stop fibonacci-clock` |
| `sudo systemctl restart dienst` | neu starten | `sudo systemctl restart fibonacci-clock` |
| `sudo systemctl enable dienst` | Autostart beim Boot einschalten | `sudo systemctl enable fibonacci-clock` |
| `sudo systemctl disable dienst` | Autostart ausschalten | `sudo systemctl disable fibonacci-clock` |
| `sudo systemctl mask dienst` | Dienst blockieren (startet NIE, auch nicht als Abhängigkeit) | `sudo systemctl mask fibonacci-clock` |
| `sudo systemctl unmask dienst` | Blockade wieder aufheben | `sudo systemctl unmask fibonacci-clock` |
| `systemctl list-units --type=service` | alle Dienste auflisten | `systemctl list-units --type=service --state=running` |

## Beispiel aus der Praxis

Service-Datei `/etc/systemd/system/fibonacci-clock.service` (aus der
Bauanleitung Kap. 7.10):

```ini
[Unit]
Description=Fibonacci Ping-Pong Uhr
After=network-online.target

[Service]
User=root
ExecStart=/home/paul-rppi/fibonacci-clock/venv/bin/python3 main.py
WorkingDirectory=/home/paul-rppi/fibonacci-clock
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Danach: `sudo systemctl enable fibonacci-clock` und Reboot-Test. Die Uhr
startet autonom; manuelle Tests künftig nur nach `sudo systemctl stop fibonacci-clock`.

**Wichtig bei User=root:** Hardware-nahe Bibliotheken (rpi_ws281x braucht
Root für den DMA-/Mailbox-Zugriff auf /dev/vcio) verlangen den Start mit sudo
bzw. User=root, sonst crasht das Programm sofort.

## Stolpersteine

- **Nach dem Anlegen/Ändern der Service-Datei:** erst `sudo systemctl daemon-reload`,
  sonst übernimmt systemd die Änderung nicht.
- **mask als Rettungsanker:** Wenn ein Autostart-Dienst den Pi beim Booten
  blockiert, kann man über `systemd.mask=dienst.service` in der cmdline.txt
  der Boot-Partition den Dienst temporär deaktivieren und danach normal booten.
- **ExecStart mit vollem Pfad:** immer den venv-Python-Pfad verwenden, nicht
  bloß `python3` (sonst fehlen die installierten Pakete).
- **Restart=on-failure verdeckt Fehler:** wenn der Dienst alle 10 s neu startet,
  zuerst `journalctl -u dienst` lesen, bevor man am Code dreht.

## Quellen / weiterführend

- man systemd.service, man systemctl
- systemd-Unit-Doku: https://www.freedesktop.org/wiki/Software/systemd/
