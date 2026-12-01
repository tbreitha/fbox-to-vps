# fbox-to-vps – FRITZ!Box-Tunnel zum VPS

Ein schlanker Docker-Container, mit dem ein **VPS den WireGuard-Tunnel einer FRITZ!Box annimmt**.
Die FRITZ!Box wählt sich selbst beim VPS ein – das funktioniert auch **hinter CGNAT** (ohne eigene öffentliche
IPv4). Über den VPS ist das Heimnetz dann von außen erreichbar, z. B. für einen Reverse-Proxy auf dem VPS.

*A lightweight Docker container that lets a VPS accept the WireGuard site-to-site tunnel of an AVM FRITZ!Box
(works behind carrier-grade NAT). Documentation in German.*

```
Heimnetz ── FRITZ!Box (hinter CGNAT) ══ WireGuard „Netzwerke koppeln“ ══►  VPS (öffentliche IP)  ◄── Internet
                                                                            fbox-to-vps
```

## Eigenschaften

- **Nur ein Container auf dem VPS** – auf der FRITZ!Box genügt die eingebaute WireGuard-Funktion „Netzwerke koppeln“.
- **Einrichtungshilfe:** Der Container schreibt beim Start den **öffentlichen Schlüssel des VPS** ins Log. Fehlt der
  Schlüssel der FRITZ!Box noch, wartet er im Einrichtungsmodus und zeigt die nächsten Schritte an.
- **Kein Schlüsselmanagement auf dem VPS:** Der private Schlüssel des VPS wird aus einem Geheimnis (`TUNNEL_SECRET`)
  abgeleitet und nirgends gespeichert.
- **Routing ins Heimnetz** (`LAN_SUBNET`), optional **Portweiterleitung** VPS → Heimnetz.
- **MSS-Clamping** an die Pfad-MTU – keine hängenden TCP-Verbindungen.
- **Nur `alpine` + Shell-Skript:** Pakete werden beim ersten Start installiert und zwischengespeichert.
- **Healthcheck:** gesund, solange der letzte Handshake jünger als 3 Minuten ist. Räumt beim Beenden Regeln und
  Interface auf.

## Einrichtung

**Voraussetzungen:** VPS mit öffentlicher IPv4, Docker, Linux-Kernel mit WireGuard (Standard seit 5.6),
UDP-Port `FBOX_PORT` (Standard 55820) in der Firewall des VPS freigegeben. FRITZ!Box mit FRITZ!OS 7.50 oder neuer.

1. **Geheimnis erzeugen** und in die beiliegende `.env` eintragen:
   ```bash
   sed -i "s|^TUNNEL_SECRET=.*|TUNNEL_SECRET=$(openssl rand -hex 32)|" .env
   chmod 600 .env
   ```
   `LAN_SUBNET` an das Heimnetz der FRITZ!Box anpassen (Standard `192.168.178.0/24`).

2. **Container starten** – ohne FRITZ!Box-Schlüssel startet er im Einrichtungsmodus:
   ```bash
   docker compose up -d && docker logs fbox-to-vps
   ```
   Im Log steht: `Öffentlicher Schlüssel dieses VPS (in der FRITZ!Box eintragen): …`

3. **In der FRITZ!Box** die Verbindung anlegen:
   *Internet → Freigaben → VPN (WireGuard) → Verbindung hinzufügen → **Netzwerke koppeln***
   - Gegenstelle bzw. Endpunkt: **öffentliche IP des VPS** und Port, z. B. `203.0.113.10:55820`
   - Öffentlicher Schlüssel der Gegenstelle: der Schlüssel aus dem Log (Schritt 2)
   - Netz der Gegenstelle: das Tunnelnetz, Standard **`10.13.37.0/24`**

   Schritt für Schritt mit Bildern: siehe [Der FRITZ!Box-Assistent in Bildern](#der-fritzbox-assistent-in-bildern).

   Die FRITZ!Box erzeugt dabei ihren eigenen Schlüssel und einen Preshared-Key und zeigt eine
   Einstellungsdatei für die Gegenstelle an (zum Herunterladen). Daraus brauchst du nur zwei Werte aus dem
   Abschnitt `[Peer]`:
   - `PublicKey` → in der `.env` bei **`FBOX_PUBKEY`**
   - `PresharedKey` → in der `.env` bei **`FBOX_PSK`**

   Die übrigen Angaben der Datei (Address, Endpoint, Keepalive …) braucht der Container nicht.

4. **Container neu starten:**
   ```bash
   docker compose up -d --force-recreate && docker logs -f fbox-to-vps
   ```
   Nach kurzer Zeit erscheint „Verbindung zur FRITZ!Box steht (Handshake ok)“. In der FRITZ!Box wird die
   Verbindung als aktiv angezeigt.

Der VPS erreicht das Heimnetz jetzt direkt (z. B. `192.168.178.10`), Anfragen erscheinen dort mit der
Tunneladresse des VPS (`10.13.37.1`).

## Der FRITZ!Box-Assistent in Bildern

*Internet → Freigaben → VPN (WireGuard) → WireGuard-Verbindung hinzufügen* (FRITZ!OS 8.x):

1. **Netzwerke koppeln** wählen.

   ![Art der Verbindung: Netzwerke koppeln](bilder/fritzbox/01.png)

2. Ist die Verbindung auf der Gegenstelle bereits eingerichtet? **Nein** – der VPS hat noch keine Einstellungsdatei.

   ![Gegenstelle bereits eingerichtet: Nein](bilder/fritzbox/02.png)

3. Gleichzeitig zu einer bestehenden WireGuard-Verbindung nutzen? **Ja** – so bleiben andere Verbindungen der
   FRITZ!Box parallel aktiv.

   ![Gleichzeitig nutzen: Ja](bilder/fritzbox/03.png)

4. Einstellungen der Gegenstelle: **Manuelle Einstellungen**.

   ![Manuelle Einstellungen](bilder/fritzbox/04.png)

5. Einen Namen vergeben, z. B. **VPS**.

   ![Name der Verbindung](bilder/fritzbox/05.png)

6. DNS-Domains: Vorgabe `fritz.box` übernehmen.

   ![DNS-Domains der Gegenstelle](bilder/fritzbox/06.png)

7. **Öffentlicher Schlüssel:** der Schlüssel aus dem Log des Containers (Einrichtungsmodus, Schritt 2 oben).
   **Internetadresse:** öffentliche IP oder DNS-Name des VPS mit Port, z. B. `203.0.113.10:55820`.

   ![Öffentlicher Schlüssel und Internetadresse](bilder/fritzbox/07.png)

8. Entferntes IPv4-Netzwerk: das Tunnelnetz **`10.13.37.0`**, Subnetzmaske **`255.255.255.0`**. IPv6 leer lassen.

   ![IP-Einstellungen der Verbindung](bilder/fritzbox/08.png)

9. Erweiterte Einstellungen nach Bedarf (NetBIOS z. B. für Windows-Freigaben) und **Fertigstellen**.
   Danach die angebotene Einstellungsdatei herunterladen und `PublicKey` / `PresharedKey` wie oben beschrieben
   in die `.env` übernehmen.

   ![Erweiterte Einstellungen](bilder/fritzbox/09.png)

10. Nach dem Neustart des Containers erscheint die Verbindung unter *WireGuard-Netzwerkverbindung* mit grünem Punkt.

    ![Aktive Verbindung in der Übersicht](bilder/fritzbox/10.png)

## Geheimnis (TUNNEL_SECRET) erzeugen

Aus `TUNNEL_SECRET` wird der Schlüssel des VPS abgeleitet. Mindestens 20 Zeichen, zufällig – empfohlen sind
64 Hex-Zeichen. Einen der Befehle ausführen:

| System | Befehl |
|---|---|
| Linux / macOS (OpenSSL) | `openssl rand -hex 32` |
| Linux ohne OpenSSL | `head -c 32 /dev/urandom \| od -An -tx1 \| tr -d ' \n'; echo` |
| mit Docker | `docker run --rm alpine sh -c "head -c 32 /dev/urandom \| od -An -tx1 \| tr -d ' \n'; echo"` |
| Python 3 | `python3 -c "import secrets; print(secrets.token_hex(32))"` |

Wird `TUNNEL_SECRET` geändert, ändert sich der Schlüssel des VPS – dann in der FRITZ!Box den neuen öffentlichen
Schlüssel (steht im Log) eintragen.

## Einstellungen

Alle Einstellungen stehen in der `.env` – die `compose.yaml` muss nicht angepasst werden. Die Datei
[`.env`](.env) liegt bei und enthält jede Einstellung mit Erklärung.

| Variable | Bedeutung |
|---|---|
| `TUNNEL_SECRET` | Geheimnis für den Schlüssel des VPS (≥ 20 Zeichen) – **Pflicht** |
| `FBOX_PUBKEY` | öffentlicher Schlüssel der FRITZ!Box (leer = Einrichtungsmodus) |
| `FBOX_PSK` | Preshared-Key der FRITZ!Box-Verbindung |
| `FBOX_PORT` | UDP-Port des VPS (Standard 55820) |
| `TUNNEL_NET` | Tunnelnetz, die ersten drei Zahlen (Standard 10.13.37, VPS = .1) |
| `LAN_SUBNET` | Heimnetz hinter der FRITZ!Box (Standard 192.168.178.0/24) |
| `FORWARD_TCP_PORTS` / `FORWARD_UDP_PORTS` | Ports, die der VPS direkt durch den Tunnel weiterleitet, z. B. `80,443` (`-` = aus) |
| `FORCE_PORTS` | `true` = Ports auch weiterleiten, wenn sie auf dem VPS belegt sind |
| `HEAL_AFTER` | Sekunden ohne Handshake bis zum Neustart, `0` = aus |
| `WAN_IF` | Internet-Interface des VPS, leer = automatisch |
| `FBOX_INTERFACE` | Name des Tunnel-Interfaces (Standard `fbox0`) |
| `FBOX_DATA` | Ordner für Paket-Cache und Status (Standard `/docker/fbox-to-vps`) |
| `FBOX_KEY_SALT` | Kennung der Schlüsselableitung (Standard `fbox-to-vps`) – nur für den Umstieg, siehe unten |

TCP-Port 22 und der Tunnel-Port selbst werden nie weitergeleitet. Den aktuellen Zustand zeigt
`FBOX_DATA/data/status.txt` (ohne Schlüssel).

## Umstieg von einer bestehenden Installation

Läuft schon ein Tunnel, dessen VPS-Schlüssel nach demselben Verfahren aus einem Geheimnis abgeleitet wurde, kann
die FRITZ!Box-Verbindung unverändert bleiben: dasselbe `TUNNEL_SECRET` verwenden und in `FBOX_KEY_SALT` die
Kennung der früheren Installation eintragen. Der Container zeigt beim Start den öffentlichen Schlüssel – er muss mit
dem in der FRITZ!Box eingetragenen übereinstimmen. Interface-Name (`FBOX_INTERFACE`) und Datenordner (`FBOX_DATA`)
lassen sich ebenfalls auf die alten Werte setzen, falls andere Dienste davon abhängen.

## Fehlersuche

- **„Warte auf Handshake der FRITZ!Box …“** bleibt stehen: Ist der UDP-Port in der Firewall des VPS (auch beim
  Cloud-Anbieter, z. B. Security List/Security Group) offen? Stimmen IP/Port und der öffentliche Schlüssel des VPS
  in der FRITZ!Box? Stimmen `FBOX_PUBKEY` und `FBOX_PSK`?
- **Heimnetz nicht erreichbar, Tunnel steht:** `LAN_SUBNET` prüfen; in der FRITZ!Box muss das Tunnelnetz als Netz
  der Gegenstelle eingetragen sein.
- **Container startet ständig neu mit „syntax error: unexpected end of file“:** Der Container wurde über
  **Portainer** (o. ä.) mit „Recreate“ bzw. „Duplicate/Edit“ neu erstellt. Dabei zerlegt Portainer den mehrzeiligen
  Startbefehl und entfernt die Anführungszeichen. Abhilfe: nur mit `docker compose up -d --force-recreate`
  neu erstellen (bzw. den Stack in Portainer/Komodo als Ganzes neu deployen).
- **„net.ipv4.ip_forward ist 0“:** auf dem VPS `sysctl -w net.ipv4.ip_forward=1` (dauerhaft in `/etc/sysctl.conf`).

## Sicherheit

- Die `.env` liegt dem Repository bei und wird direkt ausgefüllt. Mit eingetragenen Werten enthält sie das Geheimnis und den Preshared-Key –
  **nie committen oder pushen**. Tipp: `git update-index --skip-worktree .env` – dann zeigt Git Änderungen an der
  Datei nicht mehr an und nimmt sie nicht in Commits auf.
- Der private Schlüssel des VPS wird bei jedem Start aus `TUNNEL_SECRET` abgeleitet und nicht gespeichert.

## Lizenz

MIT – siehe [LICENSE](LICENSE).
