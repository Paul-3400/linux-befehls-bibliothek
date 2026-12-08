# Fixe IP setzen mit nmcli (NetworkManager)

Autor: Paul Simmen mit Vibe (GLM-5-latest-short), 08.12.2026

Projekte: meshcore (RpPi4B-001, CoreScope)

## Wozu
Einem Raspberry Pi eine feste LAN/WLAN-IP geben, damit Dienste (z. B. CoreScope unter http://10.0.1.152) immer unter derselben Adresse erreichbar sind. Pi OS (Trixie) nutzt NetworkManager – nicht mehr dhcpcd.

## Befehle
| Befehl | Wirkung | Beispiel |
|---|---|---|
| `hostname -I` | aktuelle IP(s) anzeigen | Ausgabe z. B. `10.0.1.152 172.17.0.1` |
| `ip route | grep default` | Standard-Gateway und Interface zeigen | `default via 10.0.1.1 dev wlan0 proto dhcp ...` |
| `nmcli con show` | Verbindungen (Namen!) anzeigen | Name z. B. `netplan-wlan0-RoPa Net` |
| `sudo nmcli con mod "NAME" ipv4.method manual ipv4.addresses 10.0.1.152/24 ipv4.gateway 10.0.1.1 ipv4.dns "10.0.1.1,1.1.1.1"` | statische IP setzen | Verbindungsnamen in Anführungszeichen (Leerzeichen!) |
| `sudo nmcli con up "NAME"` | Änderung anwenden | Verbindung wird neu aufgebaut |
| `ip route | grep default` | Kontrolle: ohne `proto dhcp` = statisch | – |

## Beispiel aus der Praxis
RpPi4B-001 soll immer 10.0.1.152 heissen: Werte mit `hostname -I` und `ip route` abgefragt, dann `sudo nmcli con mod "netplan-wlan0-RoPa Net" ipv4.method manual ipv4.addresses 10.0.1.152/24 ipv4.gateway 10.0.1.1 ipv4.dns "10.0.1.1,1.1.1.1"` und `sudo nmcli con up "netplan-wlan0-RoPa Net"`. Alternative ohne Pi-Konfiguration: DHCP-Reservation im Router (empfohlen, wenn der Pi mobil bleiben soll).

## Stolpersteine
- Der Verbindungsname enthält oft Leerzeichen – immer in Anführungszeichen setzen.
- Gateway/Subnetz falsch übernommen = Pi nicht mehr im Netz erreichbar. Rettungsanker: Raspberry Pi Connect läuft über einen Relay-Server und funktioniert weiterhin.
- Vorher Werte abfragen, nicht raten: Interface (wlan0/eth0), Gateway und Subnetz aus der bestehenden Verbindung übernehmen.

## Quellen / weiterführend
- https://networkmanager.dev/ (NetworkManager-Doku)
- https://www.raspberrypi.com/news/switching-raspberry-pi-os-to-networkmanager/
