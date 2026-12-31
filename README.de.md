<p align="center"><img src="img/de/antet.svg" width="880" alt="PulsWatt: Sieh, was dein PC verbraucht, was er kostet und was ihn bremst."></p>

<p align="center"><a href="README.md">English</a> · <b>Deutsch</b> · <a href="README.ro.md">Română</a></p>

<p align="center"><a href="https://apps.microsoft.com/detail/9PFV5342G3XX"><img src="img/de/descarca.svg" height="52" alt="Im Microsoft Store holen"></a> <a href="https://pulswatt.pages.dev/donate"><img src="img/de/doneaza.svg" height="52" alt="Spenden"></a><br><sub>Kostenlos, von Microsoft signiert · Version 0.9.2 beta</sub></p>

**Sieh, was dein PC verbraucht, was er kostet und was ihn bremst.** PulsWatt ist eine kostenlose Windows-App, die Verbrauch, Stromkosten, Temperaturen, Spieleleistung, Internet und Zustand des PCs an einem Ort zeigt, in verständlicher Sprache.

<p align="center"><a href="https://pulswatt.pages.dev/video/pulswatt-de.mp4"><img src="img/clip-de.webp" width="880" alt="PulsWatt in 48 Sekunden"></a><br><sub><a href="https://pulswatt.pages.dev/video/pulswatt-de.mp4">▶ PulsWatt in 48 Sekunden</a></sub></p>

## Welche Fragen es beantwortet

| Frage | Wo PulsWatt antwortet |
|---|---|
| Was kostet mich mein PC im Monat? | Verlauf: Kosten pro Tag und Monat, eine Schätzung für den ganzen Monat und der Anteil der Spiele. |
| Warum hat das Spiel gestern geruckelt? | Berichte: Jede Sitzung wird gespeichert, mit Rucklern, FPS-Bremse und störenden Programmen. |
| Ist diese Temperatur normal? | Start: im Vergleich zur Grenze deines Prozessor- und Grafikkartenmodells. |
| Was hat sich geändert, seit alles gut lief? | Zeitachse: Temperaturen, Spiele, Windows-Fehler, Treiberwechsel und Ausfälle auf einer Achse. |
| Liegt es am Router oder am Anbieter? | Internet: jeder Ausfall mit Zeitpunkt und der Stelle, an der die Verbindung abriss. |
| Wann ist mein Laufwerk voll? | System: welche Ordner wachsen und ein geschätztes Datum. |

## Warum hat das Spiel geruckelt?

<p align="center"><img src="img/de/sacadare.svg" width="880" alt="Um 19:37 brauchte ein Bild 150 ms. Der Bericht findet das Muster. Schließ es und spiel noch einmal. Und du weißt, was es gekostet hat"></p>

## Drei Beispiele

**Ein Spieleabend.** Der PC zieht 1 h 47 min lang im Schnitt 360 W. Bei 0,35 €/kWh kostet die Sitzung 0,225 €. Der Bericht zeigt 84 FPS im Schnitt, 38 FPS im 1%-Low und dass Blender im Hintergrund 31 % des Prozessors belegte.

**Ein PC, der umsonst läuft.** 19 Stunden in einer Woche ohne jemanden davor, ohne Spiel, Film oder laufende Arbeit. PulsWatt zeigt Stunden und Kosten, und du entscheidest, ob er schlafen soll.

**Etwas ist anders.** Im Leerlauf ziehen Prozessor und Grafikkarte 54 W statt der üblichen 32 W. Die Startseite meldet es und verweist auf Programme, wo du siehst, was läuft.

## Ein Blick hinein

### Start

Verbrauch jetzt, nach Bauteilen aufgeteilt, die Kosten und eine kurze Liste mit dem, was Aufmerksamkeit braucht.

![Start](img/de/acasa.webp)

### Gaming

FPS, 1%- und 0,1%-Low, Frametimes, Ruckler und was die FPS begrenzt, ohne ins Spiel einzugreifen.

![Gaming](img/de/gaming.webp)

### Berichte

Nach jedem Spiel: was gemessen wurde, die wahrscheinliche Ursache, was zu tun ist und wie du prüfst, ob es geholfen hat.

![Berichte](img/de/raport.webp)

### Verlauf

Kosten pro Tag und Monat, Verbrauch und Temperaturen über 24 Stunden und der Verschleiß.

![Verlauf](img/de/istoric.webp)

### Zeitachse

Alles, was passiert ist, auf einer Achse. Klick auf einen Moment, um hineinzuzoomen.

![Zeitachse](img/de/cronologie.webp)

### KI-Analyse (optional)

Liest alle Messwerte und erklärt sie. Du kannst Fragen stellen oder in eigenen Worten eine Warnung einrichten.

![KI-Analyse (optional)](img/de/ai.webp)

*Die Bilder zeigen Beispieldaten.*

Ebenfalls dabei: ein Widget in drei Größen mit fertigen Presets, Warnungen, Sensoraufzeichnung, Geschwindigkeitstest, eine Seite fürs Handy im Heimnetz und ein Wochenbericht. Du entscheidest, was mit jeder Empfehlung passiert, und alles Ignorierte lässt sich aus dem Archiv zurückholen. Zehn Designs, eine kurze Tour beim ersten Öffnen sowie Deutsch, Englisch und Rumänisch.

## Eine App statt vieler

<p align="center"><img src="img/de/programe.svg" width="880" alt="Neun Arten von Programmen, ein Fenster"></p>

PulsWatt übernimmt den alltäglichen Überwachungsteil dieser Programme. Es ersetzt nicht alles, was sie können.

| Statt | Für | In PulsWatt | Nicht abgedeckt |
|---|---|---|---|
| Task-Manager | was den PC auslastet | Programme, mit Watt pro Programm (geschätzt) | Dienste, Benutzer |
| HWiNFO, HWMonitor | Sensoren | Sensoren, mit Minimum, Mittel, Maximum und Aufzeichnung | liest sie über LibreHardwareMonitor |
| MSI Afterburner mit RTSS | FPS und Temperaturen im Bild | Widget und Gaming | Übertakten, Lüfterkurven, exklusives Vollbild |
| CapFrameX | Frame-Analyse | Berichte und FPS-Test | einige Expertenwerte |
| CrystalDiskInfo | Zustand der SSD | System | rohe S.M.A.R.T.-Tabelle |
| GlassWire | Datenverkehr pro Programm | Internet | Firewall |
| WinDirStat, TreeSize | große Ordner | System | genaue Dateikarte |
| Ereignisanzeige | Abstürze und Fehler | System und Zeitachse, mit Erklärung | alle übrigen Protokolle |
| Eine Tabelle für die Stromrechnung | Stromkosten | Verlauf | ein geeichter Zähler |

## Läuft mit Intel, AMD und NVIDIA

FPS, Ruckler, Programme, Internet und Verlauf funktionieren auf jedem PC gleich. Der Rest hängt von Prozessor und Grafikkarte ab.

| Prozessor | AMD Ryzen | Intel Core |
|---|---|---|
| Auslastung, gesamt und pro Programm | ✓ direkt ausgelesen | ✓ direkt ausgelesen |
| Verbrauch, Temperatur, Takt | ✓ mit LibreHardwareMonitor | ✓ mit LibreHardwareMonitor |
| Verbrauch ohne LibreHardwareMonitor | aus Windows, wenn es ihn meldet; sonst geschätzt | aus Windows, wenn es ihn meldet; sonst geschätzt |
| Ausprobiert | auf einem echten PC | simuliert |

| Grafikkarte | NVIDIA GeForce | AMD Radeon | Intel Arc | Im Prozessor |
|---|---|---|---|---|
| FPS, 1% Low, Ruckler | ✓ direkt ausgelesen | ✓ direkt ausgelesen | ✓ direkt ausgelesen | ✓ direkt ausgelesen |
| Was die FPS begrenzt | ✓ direkt ausgelesen | ✓ direkt ausgelesen | ✓ direkt ausgelesen | ✓ direkt ausgelesen |
| Auslastung und Videospeicher | ✓ direkt ausgelesen | ✓ direkt ausgelesen | ✓ direkt ausgelesen | ✓ direkt ausgelesen |
| Temperatur | ✓ direkt ausgelesen | ✓ direkt ausgelesen | ✓ mit LibreHardwareMonitor | bei AMD direkt ausgelesen |
| Verbrauch | ✓ direkt ausgelesen | ✓ mit LibreHardwareMonitor | ✓ mit LibreHardwareMonitor | zählt zum Prozessor |
| Was ihren Takt begrenzt | ✓ direkt ausgelesen | – nicht verfügbar | – nicht verfügbar | – nicht verfügbar |
| PC-Latenz, in Spielen mit Reflex | NVIDIA App | – nicht verfügbar | – nicht verfügbar | – nicht verfügbar |
| Ausprobiert | auf einem echten PC | simuliert | simuliert | AMD auf einem echten PC, Intel simuliert |

- Ohne LibreHardwareMonitor fehlt der Verbrauch einer Grafikkarte von AMD oder Intel. Summe und Kosten sind dann niedriger als in Wirklichkeit, und die App sagt das auch.
- Eine Radeon RX 6000 oder älter meldet nur den Verbrauch ihres Chips. Die ganze Karte braucht also mehr als angezeigt.
- „Simuliert“ heißt: Die App lief mit den Sensornamen, die LibreHardwareMonitor für diese Teile verwendet, nicht auf den Teilen selbst.

## Voraussetzungen

- Windows 10 (ab Version 1809) oder Windows 11, 64 Bit.
- Etwa 170 MB Speicherplatz. Im Hintergrund belegt die App 120 bis 185 MB Arbeitsspeicher, mit offenem Fenster 170 bis 210 MB.
- [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/releases), kostenlos und separat, für die Prozessortemperatur, die Lüfter, die RAM-Temperatur und den Verbrauch von Grafikkarten von AMD oder Intel. Ohne das Programm läuft PulsWatt auch und sagt dir, was fehlt.
- Optional: die NVIDIA App für die PC-Latenz bei NVIDIA-Karten und ein eigener Schlüssel für die KI-Analyse.

> Bisher lief PulsWatt auf einem echten PC, mit einem AMD-Ryzen-Prozessor, dessen eingebauter Radeon-Grafik und einer NVIDIA-GeForce-RTX-Grafikkarte. Intel-Prozessoren, separate Grafikkarten von AMD und Intel sowie Laptops wurden nur simuliert. Deshalb ist diese Version eine Beta.

## Herunterladen

- Nur aus dem Microsoft Store, damit du immer die originale App bekommst.
- Microsoft signiert das Paket, Windows erkennt also seine Herkunft.
- Auch die Updates installiert der Store.

Im Terminal, ebenfalls aus dem Store:

```powershell
winget install 9PFV5342G3XX --source msstore
```

> Dieses Repository stellt PulsWatt nur vor. Der Quellcode ist nicht veröffentlicht, und hier gibt es keine Installationsdateien: Die App kommt nur aus dem Microsoft Store.

## Einrichtung, Schritt für Schritt

1. Installiere PulsWatt aus dem Microsoft Store. Administratorrechte sind nicht nötig.
2. Lade [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/releases) herunter und starte es als Administrator.
3. Wähle in LibreHardwareMonitor Options, Remote Web Server, Run. Der Port bleibt 8085. Schalte auch Run On Windows Startup ein.
4. Öffne PulsWatt, lies die Lizenz und setze die beiden Häkchen. Die Karte „Damit du alles siehst“ auf der Startseite zeigt, was noch fehlt.
5. Falls die Karte danach fragt, wähle Erlauben, damit Windows das Auslesen der FPS zulässt. Melde dich dann bei Windows ab und wieder an.
6. Trage in den Einstellungen deinen Strompreis von der Rechnung sowie Leistung und Zertifizierung des Netzteils ein.
7. Optional: Schalte in den Einstellungen die KI-Analyse ein und trage deinen eigenen Schlüssel ein.

## Auf welche Daten es zugreift

<p align="center"><img src="img/de/flux.svg" width="880" alt="Was auf deinem PC bleibt und was ihn verlässt"></p>

Es gibt kein Konto, keine Telemetrie und keine Werbung. Die Messwerte bleiben in einem Ordner auf deinem PC.

| Daten | Wofür | Verlassen sie den PC? |
|---|---|---|
| Sensoren, Auslastung, Frametimes | Verbrauch, Temperaturen, FPS | Nein |
| Laufende Programme und ihre Netzwerkadressen | Nutzung pro Programm | Nein |
| Wie viel jedes Programm sendet und empfängt | Datenverkehr; nie der Inhalt | Nein |
| Windows-Fehlerprotokolle | Abstürze und wahrscheinliche Ursache | Nein |
| Größe der Ordner auf deinen Laufwerken | was wächst; Dateiinhalte werden nicht geöffnet | Nein |
| Wechselkurs, nur bei € oder $ | von der Rumänischen Nationalbank | Eine einfache Anfrage ohne Daten über dich |
| Geschwindigkeitstest, nur auf Klick | Cloudflare-Server | Testdaten |
| Ping, nur wenn du eine Adresse einträgst | Ausfälle und Verzögerung | Ping-Pakete an diese Adresse |
| KI-Analyse, anfangs aus | Messwerte, Namen von Programmen, Spielen und großen Ordnern | Ja, an den gewählten Anbieter; den genauen Text siehst du vorher |
| Handy-Seite, anfangs aus | zeigt aktuelle Werte | Nur im Heimnetz, unverschlüsselt |

## Gut zu wissen

- Die Summe ist eine Schätzung. Grafikkarte und Prozessor werden gemessen; RAM, SSD, Kühlung und Mainboard werden berechnet. Mit einem Messgerät lässt sie sich kalibrieren.
- Es ist kein geeichter Zähler, also nicht für Abrechnungen geeignet.
- Über Spielen im exklusiven Vollbild ist das Widget nicht sichtbar. Randlos und im Fenster funktioniert es.
- Es übertaktet nicht und steuert keine Lüfter.
- KI kann sich irren. Zahlen, die nicht in den Messdaten stehen, werden markiert.

## PulsWatt unterstützen

PulsWatt ist kostenlos. Wenn es dir nützt, hilft eine Spende bei der Arbeitszeit und bei Tests auf anderer Hardware. Sie schaltet nichts frei: Alle bekommen dieselbe App. Bezahlt wird auf unserer Ko-fi-Seite, deine Kartendaten kommen also nie bei uns an.

<p align="center"><a href="https://pulswatt.pages.dev/donate"><img src="img/de/doneaza.svg" height="52" alt="Spenden"></a></p>

## Version · Lizenz

Die genaue Version steht unter dem Namen der App und in den Einstellungen unter „Über PulsWatt“. Gib sie bitte an, wenn du ein Problem meldest.

Kostenlos, privat und bei der Arbeit. Zum Weitergeben schick den Link zum Microsoft Store, nicht die Dateien. Alle Rechte vorbehalten. Siehe [Lizenz und Bedingungen](LICENSE), [Datenschutz](PRIVACY.txt) und [Drittanbieter-Hinweise](THIRD-PARTY-NOTICES.txt).

[pulswatt.pages.dev](https://pulswatt.pages.dev/?lang=de) · [Kontakt](https://pulswatt.pages.dev/contact.html?lang=de) · [Was ist neu](CHANGELOG.md)
