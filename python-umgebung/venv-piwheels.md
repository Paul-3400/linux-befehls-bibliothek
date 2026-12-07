# Python-Umgebung auf dem Pi: venv, PEP 668, piwheels

Autor: Paul Simmen mit Vibe (GLM-5-latest-short), 07.12.2026

Projekte: fibonacci-ping-pong-clock (Setup auf Pi Zero WH, Raspberry Pi OS Trixie Lite 32-bit)

## Wozu

Projekt-Abhängigkeiten sauber installieren, ohne das System-Python anzufassen.
Unter Raspberry Pi OS Bookworm/Trixie verweigert pip die direkte Installation ins
System (PEP 668: "externally-managed-environment") – ein venv ist der vorgesehene Weg.

## Befehle

| Befehl | Wirkung | Beispiel |
|---|---|---|
| `python3 -m venv --system-site-packages venv` | venv anlegen (mit Systempaketen, z. B. RPi.GPIO) | im Projektordner: `python3 -m venv --system-site-packages venv` |
| `source venv/bin/activate` | venv aktivieren (Prompt zeigt (venv)) | `source venv/bin/activate` |
| `venv/bin/pip install paket` | Paket ins venv installieren (ohne activate) | `venv/bin/pip install ntplib` |
| `venv/bin/pip list` | installierte Pakete zeigen | `venv/bin/pip list` |
| `venv/bin/pip freeze > requirements.txt` | Abhängigkeiten exportieren | `venv/bin/pip freeze > requirements.txt` |
| `venv/bin/pip install -r requirements.txt` | alle Abhängigkeiten installieren | `venv/bin/pip install -r requirements.txt` |
| `deactivate` | venv verlassen | `deactivate` |

## Beispiel aus der Praxis

Setup der fibo-Uhr auf dem Pi Zero WH (Trixie Lite):

```bash
sudo apt install -y git          # Lite hat KEIN git vorinstalliert!
git clone https://github.com/Paul-3400/fibonacci-ping-pong-clock.git ~/fibonacci-clock
cd ~/fibonacci-clock
python3 -m venv --system-site-packages venv   # dauert 1–2 Min (ensurepip)
venv/bin/pip install rpi_ws281x raspberrypi-tm1637 ntplib
```

Alle Pakete kamen als fertige armv6l-Wheels von **piwheels** (Spiegel-Server der
Raspberry Pi Foundation) – kein Kompilieren nötig. Das macht das Setup auf dem
langsamen Zero überhaupt erst erträglich.

## Stolpersteine

- **PEP 668:** `pip install` im System-Python scheitert mit
  "externally-managed-environment". Lösung: venv benutzen (oder --break-system-packages,
  was man vermeiden sollte).
- **`--system-site-packages` wählen, wenn Hardware-Bibliotheken (RPi.GPIO, gpiozero)
  schon im System liegen** – sonst fehlen sie im venv.
- **Raspberry Pi OS Lite enthält kein git** – zuerst `sudo apt install -y git`.
- **venv-Erstellung dauert auf dem Zero 1–2 Minuten** (ensurepip): nicht abbrechen.
- **Fehlendes Wheel:** gibt piwheels kein passendes Wheel, kompiliert pip den Quellcode
  auf dem Pi – je nach Paket sehr langsam oder fehlgeschlagen. Dann das exakte Wheel
  von piwheels direkt herunterladen und prüfen, statt blind weiterzuinstallieren.
- Der venv-Ordner gehört nicht ins Repo (`.gitignore`: venv/).

## Quellen / weiterführend

- PEP 668: https://peps.python.org/pep-0668/
- piwheels: https://www.piwheels.org/
