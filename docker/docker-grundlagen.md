# Docker-Grundlagen auf dem Raspberry Pi

Autor: Paul Simmen mit Vibe (GLM-5-latest-short), 08.12.2026

Projekte: meshcore (CoreScope auf RpPi4B-001)

## Wozu
Anwendung (z. B. CoreScope) als Container betreiben: startet automatisch beim Boot, inklusive eigener MQTT-Broker, sauberes Update ohne Neuinstallation.

## Befehle
| Befehl | Wirkung | Beispiel |
|---|---|---|
| `curl -fsSL https://get.docker.com | sudo sh` | Docker installieren | einmalig pro Pi |
| `sudo docker run -d --name corescope --restart=unless-stopped -p 80:80 -p 1883:1883 -e GOMEMLIMIT=1536MiB -v /pfad/zum/data:/app/data ghcr.io/kpa-clawbot/corescope:latest` | Container starten mit Autostart, Ports, Env-Variable und Datenvolume | siehe Praxisbeispiel |
| `sudo docker ps` | laufende Container zeigen (ID, Image, Status, Ports) | `sudo docker ps` |
| `sudo docker logs corescope --tail 30` | Logausgaben des Containers | `--tail 30` = letzte 30 Zeilen |
| `sudo docker restart corescope` | Container neu starten (z. B. nach Config-Änderung) | – |
| `sudo docker inspect corescope --format '{{json .Mounts}}'` | zeigen, welche Volumes/Pfade gemountet sind | verrät, wo die Daten wirklich liegen |
| `sudo docker inspect corescope --format '{{.Config.Env}}'` | Umgebungsvariablen des Containers zeigen | Kontrolle von GOMEMLIMIT |
| `sudo docker exec corescope mosquitto_sub -h localhost -t '#' -v -C 3` | Befehl im Container ausführen: MQTT-Verkehr ansehen | End-to-End-Test |
| `sudo docker stop corescope && sudo docker rm corescope` | Container anhalten und löschen (Daten im Volume bleiben) | vor Neu-Start mit geänderten Optionen |

## Beispiel aus der Praxis
CoreScope (MeshCore-Analyzer) auf RpPi4B-001 (Pi 4B, 2 GB RAM): Image `ghcr.io/kpa-clawbot/corescope:latest`, Ports 80 (Web) und 1883 (Mosquitto), Datenvolume unter `/home/pi/corescope-data`, `GOMEMLIMIT=1536MiB` gegen den Speicher-Teufelskreis bei kleinen Pis. Nach `sudo reboot` startet der Container dank `--restart=unless-stopped` automatisch; der mctomqtt-Dienst verbindet sich solange retry-weise, bis der Broker im Container oben ist.

## Stolpersteine
- `docker run` mit einem Namen, den es schon gibt: «Conflict. The container name /corescope is already in use» – heisst nur, dass der Container bereits läuft (`docker ps` zeigt ihn). Nicht blind nochmals starten.
- Das Datenvolume zeigt auf den Pfad aus dem damaligen `docker run` – wer im falschen Home nachsieht, findet ein leeres Verzeichnis. Immer mit `docker inspect --format '{{json .Mounts}}'` nachsehen, wo die Daten wirklich liegen.
- ENV-Variablen (`-e`) lassen sich nur beim `docker run` setzen; nachträglich heisst es Container neu erstellen (Daten im Volume überleben das).
- Auf 2-GB-Pis: ohne `GOMEMLIMIT` kann der Go-Server in eine GC-Spirale geraten (CoreScope-Doku, Issue #1010).

## Quellen / weiterführend
- https://docs.docker.com/engine/reference/commandline/cli/
- CoreScope-Doku: docs/deployment.md im Repo Kpa-clawbot/CoreScope
