# Dateien ohne Editor schreiben: sudo tee mit Heredoc

Autor: Paul Simmen mit Vibe (GLM-5-latest-short), 08.12.2026

Projekte: meshcore (mctomqtt/CoreScope auf RpPi4B-001)

## Wozu
Konfigurationsdateien mit sudo anlegen/überschreiben, wenn kein Editor geht oder Copy & Paste schneller ist. Klassiker auf dem Pi: In der Raspberry-Pi-Connect-Remote-Shell bricht nano mit «Error opening terminal» ab.

## Befehle
| Befehl | Wirkung | Beispiel |
|---|---|---|
| `sudo tee /pfad/datei > /dev/null << 'EOF' ... EOF` | Datei komplett mit Inhalt des Blocks schreiben | siehe Praxisbeispiel |
| `export TERM=xterm-256color` | nano in der Remote-Shell retten | vor `sudo nano ...` |
| `sudo sed -i 's/ALT/NEU/' /pfad/datei` | Text in Datei ersetzen, ohne Editor | Platzhalter durch echten Wert ersetzen |
| `sudo cat /pfad/datei` | Kontrolle des Ergebnisses | – |
| `sudo mv /pfad/datei ~/datei.backup` | Datei ausser Kraft setzen, ohne zu löschen | Config-Presets deaktivieren |

## Beispiel aus der Praxis
mctomqtt-Broker-Config neu geschrieben, weil nano in der Connect-Remote-Shell nicht funktionierte:

```bash
sudo tee /etc/mctomqtt/config.d/99-user.toml > /dev/null << 'EOF'
[general]
iata = "BRN"

[[broker]]
name = "custom-5"
enabled = true
server = "localhost"
port = 1883

[broker.auth]
method = "none"
EOF
```

Das EOF in Hochkommas verhindert, dass die Shell Variablen im Block auswertet. Danach `sudo systemctl restart mctomqtt` nicht vergessen.

## Stolpersteine
- Öffnendes `<< 'EOF'` und schliessendes `EOF` müssen exakt übereinstimmen; das schliessende EOF steht allein am Zeilenanfang.
- Hochkommas um EOF schützen `$`-Ausdrücke im Inhalt – ohne sie würde die Shell expandieren.
- `> /dev/null` unterdrückt nur die Bildschirmausgabe von tee, nicht das Schreiben der Datei.
- Bestehende Dateien werden kommentarlos überschrieben – bei Unsicherheit vorher mit `sudo cat` sichern.

## Quellen / weiterführend
- https://www.gnu.org/software/bash/manual/bash.html#Here-Documents
