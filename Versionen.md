# Versionen

Auf dieser Seite stehen alle Versionen von UNO, wann sie erschienen sind und
welche Features dazugekommen sind.

## Wie Versionen entstehen

| Teil | Wie wird veröffentlicht | Ergebnis |
|---|---|---|
| Client | Git-Tag `v...` pushen | GitHub-Release mit `UNO-<Version>.exe` und `UNO-<Version>-linux.tar.gz` |
| Server | Push auf den Branch `release` | Docker-Image `ghcr.io/marcelstuebl/uno:release` |

Die Versionsnummer des Clients kommt aus dem Tag, zum Beispiel wird `v1.0.1`
zu `UNO-1.0.1.exe`. Alle Versionen vor `v1.0` sind als Vorabversion
(Pre-release) markiert. Wie man eine Version veröffentlicht, steht in der
[Anleitung](Anleitung#15-neue-version-veröffentlichen).

## Aktueller Stand

| | Version | Datum |
|---|---|---|
| Neueste Client-Version | [v1.2.1](https://github.com/MarcelStuebl/uno/releases/tag/v1.2.1) | 03.12.2026 |
| Server (`release`) | Stand von v1.2.1 | 03.12.2026 |

Hinweis: Client und Server verwenden seit v1.1.0 das neue WebSocket-Protokoll.
Clients bis einschließlich v1.0.1 verbinden sich noch über die alte
Socket-Verbindung und passen nicht mehr zum aktuellen Server. Zum Spielen muss
deshalb mindestens v1.1.0 installiert sein. Verschlüsselt ist die Verbindung erst
ab v1.2.0.

## Feature-Übersicht

Die Spalte "Seit" nennt die erste Version mit herunterladbarer EXE, in der das
Feature enthalten ist.

### Account

| Feature | Seit |
|---|---|
| Login mit Benutzername und Passwort | v0.1.2 |
| Account erstellen mit Bestätigungscode per E-Mail | v0.1.2 |
| Passwort vergessen mit Code per E-Mail | v0.1.2 |
| Profilbild ändern | v0.1.2 |
| Statistik in der Lobby-Auswahl (Spiele, Siege) | v0.2 |
| Liste "Vergangene Spiele" mit Platzierung und Mitspielern | v1.1.0 |

### Lobby

| Feature | Seit |
|---|---|
| Lobby erstellen und mit 6-stelligem Code beitreten | v0.1.2 |
| Maximal 4 Spieler pro Lobby | v0.1.2 |
| Chat im Warteraum | v0.1.2 |
| Nur der Lobbyleiter kann das Spiel starten (bis v1.0.1) | v0.1.2 |
| Profilbilder in der Spielerliste | v0.1.2.7 |
| Fehlermeldungen bei ungültigem Lobby-Code | v0.1.3.1 |
| Chat scrollt automatisch zur neuesten Nachricht | v0.1.3.5 |
| Lobby-Code per Klick kopieren | v0.2 |
| "Spielen" erst ab 2 Spielern aktiv (bis v1.0.1) | v0.2 |
| Fehlermeldungen in der Lobby-Auswahl (Lobby voll, Spiel läuft schon) | v0.2 |
| Spieler aus der Lobby entfernen (Kick) mit Hinweisfenster | v1.1.0 |
| Bereit-Status, das Spiel startet, sobald alle bereit sind | v1.1.0 |
| Liste aller Lobbys in der Lobby-Auswahl | v1.1.0 |
| Lobby-Typ: offen, auf Anfrage oder nur mit Code | v1.1.0 |
| Countdown von 5 Sekunden vor dem Spielstart | v1.1.1 |

### Spiel

| Feature | Seit |
|---|---|
| Spieltisch mit Gegneranzeige (Profilbild, Name, Kartenanzahl) | v0.1.2 |
| Karten legen und vom Nachziehstapel ziehen | v0.1.2.7 |
| +2 und +4 stapeln | v0.1.3.0 |
| Farbwahl bei schwarzen Karten | v0.1.3.0 |
| Neues Design der Farbwahl | v0.1.3.5 |
| "Your Turn!" Anzeige | v0.2 |
| Hervorhebung des Gegners, der am Zug ist | v0.2 |
| Zweite Kartenreihe ab mehr als 25 Handkarten | v0.2 |
| Anzeige bei leerem Nachziehstapel | v0.2 |
| Spielende mit Ranking und "Zurück zur Lobby" | v0.2 |
| "Say UNO"-Button mit 3 Sekunden Zeit und 2 Strafkarten | v1.0 |
| Richtungswechsel wirkt bei 2 Spielern wie Aussetzen | v1.0 |
| Sperre gegen doppeltes Ziehen (1 Sekunde) | v1.0 |
| Neue Kartenbilder | v1.1.0 |
| Chat im Spiel mit Taste `T` und Zähler für ungelesene Nachrichten | v1.1.0 |
| Reaktionen (Herz, wütend, weinend, Mittelfinger) | v1.1.0 |
| Designs für den Spieltisch (Classic, Desert, Aurora) | v1.1.0 |
| Animationen beim Legen und Ziehen von Karten | v1.1.1 |

### Technik

| Feature | Seit |
|---|---|
| Windows-Installer (EXE) über GitHub Actions | v0.1.2 |
| Versionsnummer der EXE aus dem Git-Tag | v0.1.2.3 |
| Server als Docker-Image für Raspberry Pi (arm64) | v0.1.2 |
| Logging beim Start des Clients | v0.1.2.4 |
| Heartbeat zur Überwachung der Verbindung | v0.1.3.5 |
| Programm-Icon und Fenstertitel | v0.1.3.5 |
| Thread-sicheres Senden von Nachrichten | v1.0.1 |
| WebSocket-Verbindung mit JSON-Nachrichten statt Java-Objektstreams | v1.1.0 |
| Statistik wird aus gespeicherten Spielergebnissen berechnet | v1.1.0 |
| Verschlüsselte Verbindung zum Server (`wss://`) | v1.2.0 |
| Datenschutzerklärung im Installationsprogramm | v1.2.0 |
| Linux-Version (`tar.gz`) über GitHub Actions | v1.2.1 |

## Alle Versionen

| Version | Datum | Art | Download |
|---|---|---|---|
| v1.2.1 | 03.12.2026 | Release | [UNO-1.2.1.exe und UNO-1.2.1-linux.tar.gz](https://github.com/MarcelStuebl/uno/releases/tag/v1.2.1) |
| v1.2.0 | 03.12.2026 | Release | [UNO-1.2.0.exe](https://github.com/MarcelStuebl/uno/releases/tag/v1.2.0) |
| v1.1.1 | 03.12.2026 | Release | [UNO-1.1.1.exe](https://github.com/MarcelStuebl/uno/releases/tag/v1.1.1) |
| v1.1.0 | 26.11.2026 | Release | [UNO-1.1.0.exe](https://github.com/MarcelStuebl/uno/releases/tag/v1.1.0) |
| v1.0.1 | 06.04.2026 | Release | [UNO-1.0.1.exe](https://github.com/MarcelStuebl/uno/releases/tag/v1.0.1) |
| v1.0 | 05.04.2026 | Release | [UNO-1.0.exe](https://github.com/MarcelStuebl/uno/releases/tag/v1.0) |
| v0.2 | 05.04.2026 | Vorabversion | [UNO-0.2.exe](https://github.com/MarcelStuebl/uno/releases/tag/v0.2) |
| v0.1.3.6 | 04.04.2026 | Vorabversion | [UNO-0.1.3.6.exe](https://github.com/MarcelStuebl/uno/releases/tag/v0.1.3.6) |
| v0.1.3.5 | 04.04.2026 | Vorabversion | [UNO-0.1.3.5.exe](https://github.com/MarcelStuebl/uno/releases/tag/v0.1.3.5) |
| v0.1.3.4 | 04.04.2026 | nur Tag | - |
| v0.1.3.3 | 03.04.2026 | Vorabversion | [UNO-0.1.3.3.exe](https://github.com/MarcelStuebl/uno/releases/tag/v0.1.3.3) |
| v0.1.3.2 | 03.04.2026 | Vorabversion (Test, Server localhost) | [UNO-0.1.3.2.exe](https://github.com/MarcelStuebl/uno/releases/tag/v0.1.3.2) |
| v0.1.3.1 | 03.04.2026 | Vorabversion | [UNO-0.1.3.1.exe](https://github.com/MarcelStuebl/uno/releases/tag/v0.1.3.1) |
| v0.1.3.0 | 02.04.2026 | Vorabversion | [UNO-0.1.3.0.exe](https://github.com/MarcelStuebl/uno/releases/tag/v0.1.3.0) |
| v0.1.2.8 | 01.04.2026 | Vorabversion | [UNO-0.1.2.8.exe](https://github.com/MarcelStuebl/uno/releases/tag/v0.1.2.8) |
| v0.1.2.7 | 29.03.2026 | Vorabversion | [UNO-0.1.2.7.exe](https://github.com/MarcelStuebl/uno/releases/tag/v0.1.2.7) |
| v0.1.2.6 | 29.03.2026 | Vorabversion | [UNO-0.1.2.6.exe](https://github.com/MarcelStuebl/uno/releases/tag/v0.1.2.6) |
| v0.1.2.5 | 29.03.2026 | Vorabversion | [UNO-0.1.2.5.exe](https://github.com/MarcelStuebl/uno/releases/tag/v0.1.2.5) |
| v0.1.2.4 | 29.03.2026 | Vorabversion | [UNO-0.1.2.4.exe](https://github.com/MarcelStuebl/uno/releases/tag/v0.1.2.4) |
| v0.1.2.3 | 29.03.2026 | Vorabversion | [UNO-0.1.2.3.exe](https://github.com/MarcelStuebl/uno/releases/tag/v0.1.2.3) |
| v0.1.2.2 | 29.03.2026 | nur Tag | - |
| v0.1.2.1 | 29.03.2026 | nur Tag | - |
| v0.1.2 | 29.03.2026 | Vorabversion (EXE heißt noch UNO-1.0.0.exe) | [UNO-1.0.0.exe](https://github.com/MarcelStuebl/uno/releases/tag/v0.1.2) |
| v0.1.1 | 29.03.2026 | nur Tag | - |
| v0.1.0 | 29.03.2026 | nur Tag | - |

"Nur Tag" bedeutet, dass zu diesem Tag keine EXE gebaut wurde. Das waren
Zwischenstände, während der Release-Workflow eingerichtet wurde.

## Änderungen pro Version

### v1.2.1 (03.12.2026)

- Das Spiel gibt es jetzt auch für Linux. Wie man es startet, steht in der
  [Anleitung](Anleitung#linux).
- Codes per E-Mail gelten nur noch für den Account oder die E-Mail-Adresse, für die
  sie angefordert wurden. Sie sind 10 Minuten gültig, und nach 5 falschen Eingaben
  braucht man einen neuen. Das prüft der Server, es gilt also auch für ältere Clients.

### v1.2.0 (03.12.2026)

- Die Verbindung zum Server ist verschlüsselt (`wss://`). Passwörter werden nicht
  mehr im Klartext übertragen. v1.1.0 und v1.1.1 funktionieren weiterhin, aber
  unverschlüsselt.
- Das Installationsprogramm zeigt die
  [Datenschutzerklärung](https://github.com/MarcelStuebl/uno/blob/master/PRIVACY.md) an.
- Der Server schreibt hinter dem Reverse Proxy die echte Adresse des Clients ins
  Log.

### v1.1.1 (03.12.2026)

- Countdown von 5 Sekunden, bevor das Spiel startet. Er wird abgebrochen, wenn
  ein Spieler nicht mehr bereit ist.
- Karten fliegen beim Legen und Ziehen sichtbar über den Spieltisch. Währenddessen
  kann man keine Karte legen oder ziehen.
- Der Button "Bereit" heißt "Nicht Bereit", solange man bereit ist.

### v1.1.0 (26.11.2026)

Ältere Clients können sich nicht mehr mit dem Server verbinden.

Neu:

- Kommunikation über WebSockets mit JSON-Nachrichten statt Java-Objektstreams.
  Damit können auch Browser- oder Android-Clients angebunden werden. Beschreibung
  im [Protokoll](Protokoll) und auf der Seite
  [Connection](Connection).
- Neue Kartenbilder.
- Chat im Spiel: öffnen mit dem Chat-Button oder der Taste `T`, Zähler für
  ungelesene Nachrichten (1 bis 9+), Scrollen mit dem Mausrad.
- Reaktionen im Spiel: Herz, wütend, weinend und Mittelfinger. Reaktionen der
  Gegner erscheinen direkt bei ihrem Profil.
- Designs für den Spieltisch: Classic, Desert (mit Steppenläufer) und Aurora
  (mit Schneeflocken).
- Bereit-Status im Warteraum: Der Button "Bereit" ersetzt "Spielen". Das Spiel
  startet automatisch, sobald alle Spieler bereit sind.
- Liste aller Lobbys in der Lobby-Auswahl, Beitreten per Klick.
- Lobby-Einstellungen für den Lobbyleiter: offene Lobby, auf Anfrage oder nur
  mit Code.
- Auswahl der Spielvariante "UNO Classic" oder "UNO Dos". "UNO Dos" hat noch
  keine eigenen Regeln und spielt sich wie "UNO Classic".
- Kick-Button im Warteraum für den Lobbyleiter. Der entfernte Spieler bekommt
  ein Hinweisfenster. Im Chat wird angezeigt, wenn jemand die Lobby verlässt.
- Liste "Vergangene Spiele" über den Button "Stats" mit Datum, Platzierung und
  Mitspielern.
- Spielergebnisse werden in der Datenbank gespeichert. Spiele und Siege werden
  daraus berechnet.

Behoben:

- Lobby-Code wird nach dem Kopieren wieder richtig angezeigt.
- Race Condition beim Start des Spieltisches zwischen Client und Oberfläche.
- Die oberste Karte am Ablagestapel bleibt erhalten, fehlende Kartenbilder
  führen nicht mehr zu einem Fehler.
- Grüner Rand um die Karten entfernt.

Abhängigkeiten:

- `jakarta.mail` 2.0.1 auf 2.0.2
- `jackson-databind` 2.18.2 auf 2.18.11
- `mysql-connector-j` 8.2.0 auf 26.10.0
- `lombok` 1.18.42 neu dazugekommen

### v1.0.1 (06.04.2026)

- Nachrichten werden auf Client und Server thread-sicher gesendet.
- Regelwerk präzisiert.

### v1.0 (05.04.2026)

Erste stabile Version.

Neu:

- "Say UNO"-Button. Nach dem vorletzten Zug hat man 3 Sekunden Zeit, sonst
  gibt es 2 Strafkarten.
- Richtungswechsel wirkt bei 2 Spielern wie Aussetzen.
- Sperre von 1 Sekunde am Nachziehstapel gegen doppeltes Ziehen.
- Überarbeitetes Design von Login und Lobby-Auswahl.

Behoben:

- Bei mehr als 2 Kartenreihen ließ sich die mittlere Reihe nicht anklicken.
- Fehler im Login-Controller.

### v0.2 (05.04.2026)

Neu:

- Spielende mit Ranking und Button "Zurück zur Lobby".
- Anzeige "Your Turn!".
- Der Gegner, der am Zug ist, wird hervorgehoben.
- Statistik in der Lobby-Auswahl: Spiele und Siege.
- Lobby-Code per Klick in die Zwischenablage kopieren.
- "Spielen" ist erst ab 2 Spielern aktiv.
- Fehlermeldungen in der Lobby-Auswahl.
- Zweite Kartenreihe ab mehr als 25 Handkarten.
- Anzeige, wenn der Nachziehstapel leer ist.
- Chat im Warteraum klappt sanft auf.

Verbessert:

- Heartbeat zwischen Client und Server zuverlässiger.

### v0.1.3.6 (04.04.2026)

- Programm-Icon als ICO-Datei.

### v0.1.3.5 (04.04.2026)

Enthält auch die Änderungen aus dem Tag v0.1.3.4.

- Programm-Icon und eigene Fenstertitel.
- Heartbeat zur Überwachung der Verbindung.
- Neues Design der Farbwahl.
- Chat im Warteraum scrollt automatisch zur neuesten Nachricht und klappt bei
  neuen Nachrichten auf.
- Jede Karte hat eine eindeutige ID, dadurch werden die richtigen Karten aus
  der Hand entfernt.
- Stabilere Verwaltung von Verbindungen und Spielern am Server.

### v0.1.3.3 (03.04.2026)

- Client verbindet sich wieder mit dem Produktionsserver.

### v0.1.3.2 (03.04.2026)

Testversion, die sich mit `localhost` verbindet.

- Überarbeitete Strafkarten-Logik.
- Spieler, die schon fertig sind, werden bei der Zugreihenfolge übersprungen.

### v0.1.3.1 (03.04.2026)

- Gewählte Farbe wird beim Legen einer schwarzen Karte mitgeschickt.
- Prüfung des Lobby-Codes beim Beitreten mit Fehlermeldungen.
- Verbesserte Zugreihenfolge und Entfernen von Karten aus der Hand.

### v0.1.3.0 (02.04.2026)

- +2 und +4 können gestapelt werden.
- Farbwahl bei schwarzen Karten.
- Gegner sehen, wie viele Karten gezogen wurden.
- Behoben: Nach einem Klick auf "X" lief der Client im Hintergrund weiter.
- Behoben: Fehler bei den Buttons zum Legen von Karten.

### v0.1.2.8 (01.04.2026)

- Überarbeitetes Layout von Spieltisch und Warteraum.

### v0.1.2.7 (29.03.2026)

- Nachziehstapel und Legen von Karten fertig umgesetzt.
- Profilbilder in der Spielerliste des Warteraums, mit Standardbild als
  Ersatz.
- Kartendeck und Kartenprüfung überarbeitet.

### v0.1.2.6 (29.03.2026)

- Einheitliche Pfade für Bilder.

### v0.1.2.5 (29.03.2026)

- Logging wird beim Start vor allem anderen eingerichtet.

### v0.1.2.4 (29.03.2026)

- Logging beim Start des Clients.
- Bessere Behandlung von Verbindungsabbrüchen am Server.

### v0.1.2.3 (29.03.2026)

- Erste EXE, deren Name die richtige Versionsnummer enthält.

### v0.1.2 (29.03.2026)

Erste Version mit herunterladbarer EXE.

Enthält den gesamten Stand der Entwicklung seit Jänner 2026:

- Login und Account erstellen mit Bestätigungscode per E-Mail.
- Passwort vergessen mit Code per E-Mail.
- Profilbild ändern.
- Lobby erstellen und beitreten, maximal 4 Spieler.
- Chat im Warteraum.
- Spieltisch mit Gegneranzeige, erste Spiellogik am Server.
- Server als Docker-Container, Build über GitHub Actions.

### v0.1.0 und v0.1.1 (29.03.2026)

Nur Tags zum Einrichten des Release-Workflows, keine EXE.
