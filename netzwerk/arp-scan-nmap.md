# Geräte im Heimnetz finden: arp-scan & nmap

Autor: Paul Simmen mit Vibe (GLM-5-latest-short), 07.12.2026

Projekte: meshcore (Pi-Suche im Netz), allgemein Pi-/Gerätesuche

Übernommen und ins Schema überführt aus `Paul-s-ToolBox` (vademecum_arp-scan_nmap_3ce99c23.md, erstellt 20.07.2026). Plattform: macOS (MacBook Air) und Linux (Raspberry Pi); Installation am Mac via `brew install arp-scan nmap`.

## Wozu

Den eigenen Pi im Heimnetz wiederfinden (welche IP hat er?), prüfen welche Geräte
online sind und welche Ports/Dienste offen sind.

## Befehle

**arp-scan – schneller Überblick (wer ist im Netz?):**

| Befehl | Wirkung | Beispiel |
|---|---|---|
| `sudo arp-scan --localnet` | ganzes lokales Netz scannen (Auto-Interface) | schnellste Pi-Suche |
| `sudo arp-scan -I en0 --localnet` | explizit über WLAN (Mac: en0, Pi: wlan0/eth0) | am MacBook |
| `sudo arp-scan 10.0.1.0/24` | bestimmtes Subnetz scannen | wenn --localnet unsicher ist |
| `sudo arp-scan 10.0.1.40-60` | nur einen IP-Bereich | gezielt, z. B. bekannte Pi-Ecke |
| `sudo arp-scan --localnet --retry=3` | 3 Versuche pro Host | findet «schlafende» Geräte |
| `sudo arp-scan --localnet | grep -i raspberry` | nur Pis anzeigen | Alltagsfilter |

**nmap – Details (was läuft auf dem Gerät?):**

| Befehl | Wirkung | Beispiel |
|---|---|---|
| `sudo nmap -sn 10.0.1.0/24` | Ping-Scan: nur wer online ist | Geräte-Inventur |
| `nmap 10.0.1.42` | Standard-Scan der 1000 häufigsten Ports | erster Blick |
| `nmap -sV 10.0.1.42` | Dienste + Versionen erkennen | was lauscht da? |
| `nmap -p 22 --open 10.0.1.0/24` | alle SSH-fähigen Geräte | alle Pis/Dienste mit SSH |
| `sudo nmap -A 10.0.1.42` | aggressiv: OS + Dienste + Scripts | volles Bild eines Geräts |
| `nmap -p 4403,5000,8080 --open 10.0.1.0/24` | MeshCore-relevante Ports prüfen | MeshCore-Knoten finden |
| `sudo nmap -T4 -sn 10.0.1.0/24` | Timing aggressiv = schnell im LAN | empfohlene Alltagsform |

Ausgabe speichern: `-oN datei.txt` (lesbar), `-oG` (grep-bar), `-oA` (alle Formate).

## Beispiel aus der Praxis

«Ich habe einen Pi eingesteckt, finde ihn aber nicht» – die Sequenz, die ich
tatsächlich benutze (Netz hier: **10.0.1.x mit Broadcast 10.0.1.255**, nicht das
übliche Swisscom-192.168.1.x!):

```bash
# Eigenes Subnetz ermitteln (Mac: ipconfig getifaddr en0 / Pi: hostname -I)
sudo arp-scan --localnet | grep -i raspberry
# Gefunden: nmap -A 10.0.1.x liefert Details, Ports, OS
```

**Bekannte Raspberry-Pi-MAC-Präfixe:** `DC:A6:32` (Pi 4/5), `B8:27:EB` (Pi 3 und älter),
`D8:3A:DD` (Pi 5, neuere), `2C:CF:67` (Pi Zero 2 W). Unbekannte Hersteller nachschlagen: https://macvendors.com

## Stolpersteine

- **sudo zwingend:** die meisten Scans brauchen Root (Raw Sockets / ARP).
- **Loopback ignorieren:** 127.0.0.1 ist das eigene Gerät; die echte WLAN-IP steht daneben.
- **Subnetz zuerst klären:** falscher Bereich = leeres Ergebnis. Hier: 10.0.1.0/24, nicht 192.168.1.0/24.
- **Nur im eigenen Netz scannen** – Scans in fremden Netzen sind illegal.
- **Manche Geräte antworten erst beim 2. Versuch** (Sleep-Mode, WLAN-Powersave): `--retry=3` hilft.
- **-A und -p- dauern Minuten** – nicht abbrechen, geduldig bleiben; fürs Alltagsgeschäft reicht `,-T4 -sn`.

## Quellen / weiterführend

- man arp-scan, man nmap
- https://nmap.org/book/man.html
