# Startseite und Aufkleber – Demoanlage ADD

Einstieg am Gerät: **QR-Code und NFC-Tag** führen auf eine Startseite mit vier Einträgen
(Projektinfo, KI-Helfer, Web-UI und Kamera). Ein **WLAN-QR-Code** verbindet mit dem Router der
Anlage, ein **Web-UI-QR-Code** öffnet direkt die Bedienoberfläche.

| Datei | Inhalt |
|---|---|
| `index.html` | Startseite (deutsch, eine Datei, keine externen Abhängigkeiten, Stil nach `docs/reference/ADD_Style_Guide_IMS_V1_0.md`) |
| `ims_kamera.html` | Kamera-Webseite, verlinkt von Punkt 4 der Startseite |
| `fonts/` | Ubuntu 400/700 mit Lizenz (Kopie aus `data/www/`) |
| `qr-codes/qr-startseite.svg` | Aufkleber: QR auf die öffentliche Startseite, Hinweis auf NFC |
| `qr-codes/qr-webui.svg` | Aufkleber: QR auf `http://192.168.1.127/` (nur im WLAN der Anlage) |
| `qr-codes/make_qr.py` | erzeugt die beiden SVG-Aufkleber und – lokal – den WLAN-QR |
| `../.github/workflows/pages.yml` | veröffentlicht diesen Ordner mit GitHub Pages |

Adresse der Startseite: **https://norbert-walter.github.io/add-demo-slim/**

## 1. GitHub Pages einschalten (einmalig)

1. Auf GitHub: *Settings → Pages → Build and deployment → Source* auf **GitHub Actions** stellen.
2. Nach dem nächsten Push mit Änderungen in `startup/` (oder *Actions → Startseite veröffentlichen →
   Run workflow*) ist die Seite unter der Adresse oben erreichbar. Veröffentlicht werden nur
   `index.html`, `ims_kamera.html` und `fonts/`. Die QR-Codes liegen als Druckvorlagen in
   `startup/qr-codes/` und werden nicht auf GitHub Pages veröffentlicht. Die Kamera-Seite ist unter
   `https://norbert-walter.github.io/add-demo-slim/ims_kamera.html` erreichbar.

Texte und Links ändern: direkt in `index.html`. Der Prompt des KI-Helfers steht im
`<textarea id="prompt">`; die Links auf Claude werden daraus beim Laden gebaut.

## 2. KI-Helfer

- **Prompt kopieren und Claude öffnen**: kopiert den Prompt und öffnet `https://claude.ai/new?q=…`
  in einem neuen Tab. Das Vorausfüllen über `?q=` ist für claude.ai im Browser nicht offiziell
  dokumentiert, funktioniert aber (geprüft am Handy, 24.11.2026). Die Kopie in der Zwischenablage
  bleibt als Rückfall, falls sich das ändert.
- Der Helfer liest zuerst `http://192.168.1.127/add`. Zusätzlich kann er lesend
  `http://192.168.1.127/proc` abfragen. Im aktuellen Prompt steuert er nichts und erfindet keine
  Messwerte. Der Name des Helfers ist Vanessa.
- Die Startseite liegt öffentlich auf GitHub Pages; die lokalen Anlagendaten werden nur im WLAN der
  Anlage erreicht. Die Startseite selbst ist ohne Anmeldung erreichbar.

## 3. Router DIR-300 (DD-WRT)

**Feste Adresse der Anlage** – *Services → Services → DHCP Server → Static Leases → Add*:
MAC-Adresse des ESP32 (steht im DD-WRT unter *Status → LAN → DHCP Clients*), Hostname `add-demo`,
IP **192.168.1.127**. Danach die Anlage neu starten.

**Name `add.demo`** (optional, z. B. für die eigene Bedienung; die Startseite und der QR-Code nutzen
die IP-Adresse) – *Services → Services → DNSMasq*:
DNSMasq einschalten, unter *Additional DNSMasq Options*:
```
address=/add.demo/192.168.1.127
```

**WLAN:** WPA2-PSK, 2,4 GHz (der ESP32 kann nur 2,4 GHz). Ein Captive Portal gibt es auf diesem
Build nicht; der Web-UI-QR-Code ersetzt es.

## 4. QR-Codes erzeugen

```
python3 -m pip install segno
```
```
python3 startup/qr-codes/make_qr.py
```
schreibt `startup/qr-codes/qr-startseite.svg` und `startup/qr-codes/qr-webui.svg` neu (nur nötig,
wenn sich eine Adresse ändert). Aktuell enthält der Web-UI-Aufkleber `http://192.168.1.127/`.

WLAN-QR (fragt SSID und Passwort, das Passwort verdeckt):
```
python3 startup/qr-codes/make_qr.py --wifi
```
schreibt `tmp/qr-wlan.svg`. **Er enthält das WLAN-Passwort im Klartext:** nicht committen (`tmp/`
steht in `.gitignore`), drucken, dann löschen.

Drucken: SVG in 100 % Größe (40 mm breit) auf Etikettenfolie, möglichst matt. Unter 25 mm Breite
lesen ältere Handys den Code schlecht. Fehlerkorrektur Stufe Q (25 %) – kleine Kratzer schaden nicht.

## 5. IP-Kamera

- Die Kamera ist im aktuellen Aufbau unter **`http://192.168.1.144/`** erreichbar.
- Anmeldung: Benutzer **`gast`**, Passwort **`gast`**.
- Die Startseite verlinkt die Kamera über `ims_kamera.html`.

## 6. NFC-Tag

- Tag: **NTAG213** (144 Byte reichen für die Adresse), auf Metall eine **On-Metal**-Ausführung.
- Beschreiben mit einer App, z. B. *NFC Tools* (Android, iOS): *Schreiben → Datensatz hinzufügen →
  URL* → `https://norbert-walter.github.io/add-demo-slim/` → *Schreiben*.
- Danach **sperren** (*Weitere Optionen → Tag sperren*), sonst kann ihn jeder Besucher mit einer
  App überschreiben. Das Sperren ist endgültig – vorher mit dem eigenen Handy testen.
- iPhones ab XS und aktuelle Android-Handys öffnen den Link ohne App, wenn man den Tag mit der
  Oberkante des Handys berührt.
