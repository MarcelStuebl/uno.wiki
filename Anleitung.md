# Anleitung

Diese Seite beschreibt Schritt für Schritt, wie man UNO installiert, einen
Account anlegt, eine Lobby öffnet und spielt. Der zweite Teil richtet sich an
Entwickler und erklärt, wie man das Projekt baut, den Server startet und eine
neue Version veröffentlicht.

Die Anleitung beschreibt die Version v1.2.0. Welche Funktion ab welcher Version
verfügbar ist, steht auf der Seite [Versionen](Versionen).

## Inhalt

Teil 1: Spieler

1. [Installation](#1-installation)
2. [Verbindung zum Server](#2-verbindung-zum-server)
3. [Account erstellen](#3-account-erstellen)
4. [Anmelden](#4-anmelden)
5. [Passwort vergessen](#5-passwort-vergessen)
6. [Lobby-Auswahl](#6-lobby-auswahl)
7. [Warteraum der Lobby](#7-warteraum-der-lobby)
8. [Spieltisch](#8-spieltisch)
9. [Spielregeln im Spiel](#9-spielregeln-im-spiel)
10. [Spielende und Statistik](#10-spielende-und-statistik)
11. [Häufige Probleme](#11-häufige-probleme)

Teil 2: Entwickler

12. [Voraussetzungen](#12-voraussetzungen)
13. [Projektstruktur](#13-projektstruktur)
14. [Client starten](#14-client-starten)
15. [Server starten](#15-server-starten)
16. [Neue Version veröffentlichen](#16-neue-version-veröffentlichen)

---

# Teil 1: Spieler

## 1. Installation

Das Spiel gibt es nur für Windows.

1. Die [Releases-Seite](https://github.com/MarcelStuebl/uno/releases/latest)
   öffnen.
2. Unter "Assets" die Datei `UNO-<Version>.exe` herunterladen.
3. Die `.exe` ausführen und dem Installationsassistenten folgen. Er zeigt dabei
   die Datenschutzerklärung an.
4. UNO über das Startmenü oder die Verknüpfung starten.

Eine Java-Installation ist nicht nötig, die Laufzeitumgebung ist im
Installationsprogramm enthalten.

## 2. Verbindung zum Server

Beim Start verbindet sich das Spiel automatisch mit dem Server
`server.uno.clouddb.at`. Die Verbindung ist verschlüsselt und läuft über Port `443`.
Es muss nichts eingestellt werden.

- Während die Verbindung aufgebaut wird, steht "Bitte warten..." am Bildschirm.
- Wenn der Server nicht erreichbar ist, erscheint "Keine Verbindung zum
  Server!". Das Spiel versucht es dann alle 5 Sekunden erneut.
- Sobald die Verbindung steht, wird der Anmeldebildschirm angezeigt.

## 3. Account erstellen

1. Am Anmeldebildschirm auf "Account erstellen" klicken.
2. Alle Felder ausfüllen:

| Feld | Regel |
|---|---|
| Vorname | nur Buchstaben, keine Zahlen oder Sonderzeichen |
| Nachname | nur Buchstaben, keine Zahlen oder Sonderzeichen |
| Benutzername | nur Kleinbuchstaben von a bis z |
| Passwort | darf nicht leer sein |
| E-Mail | muss ein `@` und einen Punkt enthalten, z. B. `name@mail.com` |

   Das Ausrufezeichen neben einem Feld zeigt die Regel an, wenn man mit der
   Maus darüberfährt.
3. Auf "Account erstellen" klicken.
4. Der Server prüft, ob Benutzername und E-Mail noch frei sind. Falls nicht,
   erscheint "Username already exists!" oder "Email already exists!".
5. An die angegebene E-Mail-Adresse wird ein 6-stelliger Code geschickt.
6. Den Code im Fenster "2-FA Verifizierung" eingeben und auf "Verifizieren"
   klicken.
7. Danach kommt man zurück zum Anmeldebildschirm und kann sich einloggen.

Ist der Code falsch, erscheint "Verification code is incorrect!".

## 4. Anmelden

1. Benutzername und Passwort eingeben.
2. Auf "Anmelden" klicken oder Enter drücken.
3. Bei Erfolg öffnet sich die [Lobby-Auswahl](#6-lobby-auswahl).

Sind die Daten falsch, wird eine Fehlermeldung angezeigt.

## 5. Passwort vergessen

1. Am Anmeldebildschirm auf "Passwort vergessen" klicken.
2. Die E-Mail-Adresse des Accounts eingeben und auf "Passwort zurücksetzen"
   klicken.
3. Den 6-stelligen Code aus der E-Mail eingeben und auf "Verifizieren" klicken.
4. Das neue Passwort zweimal eingeben und auf "Passwort festlegen" klicken.
5. Nach der Meldung "Passwort erfolgreich geändert!" geht es zurück zum Login.

Hinweise:

- Ist die E-Mail-Adresse nicht registriert, erscheint "Email address not
  found!".
- Wird zu oft hintereinander ein Code angefordert, erscheint "To fast! Try
  again later." In diesem Fall kurz warten.
- Mit "zurück" kann man den Vorgang jederzeit abbrechen.

## 6. Lobby-Auswahl

Nach dem Login sieht man die Lobby-Auswahl.

### Obere Leiste

- **Profilbild**: Auf das Bild klicken, um ein neues auszuwählen. Erlaubt sind
  PNG, JPG und JPEG mit maximal 10 MB. Das Bild sehen auch die anderen
  Spieler in der Lobby und am Spieltisch.
- **Logout**: Meldet den Benutzer ab und führt zurück zum Login.

### Untere Leiste

- **Spiele**: Anzahl aller gespielten Spiele.
- **Siege**: Anzahl der gewonnenen Spiele.
- **Stats**: Öffnet die Liste "Vergangene Spiele". Dort steht zu jedem Spiel
  das Datum, die eigene Platzierung und die Mitspieler. Geschlossen wird die
  Liste mit dem Kreuz oder mit einem Klick daneben.

### Party erstellen

Auf "Party erstellen" klicken. Es wird eine neue Lobby mit einem zufälligen
6-stelligen Code angelegt, und man kommt in den
[Warteraum](#7-warteraum-der-lobby). Wer die Lobby erstellt, ist der
Lobbyleiter.

### Party beitreten

1. Den 6-stelligen Code von einem Freund in das Feld unter "Party beitreten"
   eingeben.
2. Auf "Beitreten" klicken oder Enter drücken.

Mögliche Fehlermeldungen:

| Meldung | Bedeutung |
|---|---|
| Please enter a lobby ID. | Das Feld ist leer. |
| Lobby ID must be a number. | Es wurden Buchstaben eingegeben. |
| Invalid lobby ID. Please try again. | Der Code ist nicht 6-stellig. |
| Lobby is full. Please try again. | Es sind schon 4 Spieler in der Lobby. |
| Game already started. Please try again. | In dieser Lobby läuft bereits ein Spiel. |

Gibt es zu einem 6-stelligen Code keine Lobby, wird derzeit keine Meldung
angezeigt, und man bleibt in der Lobby-Auswahl.

### Lobby-Liste

Die Liste zeigt alle Lobbys mit Lobbyleiter, Spielvariante und Spieleranzahl.
Ein Klick auf eine Lobby tritt ihr bei. Das Symbol zeigt den Lobby-Typ:

| Symbol | Typ | Beitreten |
|---|---|---|
| 🌐 | Offene Lobby | Sofort per Klick. |
| ✋ | Auf Anfrage | Der Lobbyleiter muss die Anfrage innerhalb von 14 Sekunden annehmen. Das gilt auch beim Beitreten mit Code. |
| 🔒 | Nur Code | Nur mit dem 6-stelligen Code. |

Wird eine Anfrage abgelehnt oder nicht beantwortet, erscheint "Unknown error.
Please try again."

## 7. Warteraum der Lobby

Im Warteraum wartet man, bis alle Mitspieler da sind.

- **Lobby Code**: Steht oben. Ein Klick darauf kopiert den Code in die
  Zwischenablage, danach steht kurz "Code in der Zwischenablage gespeichert".
- **Spielerliste**: Zeigt alle Spieler mit Profilbild und Benutzername. Es
  passen maximal 4 Spieler in eine Lobby.
- **Account**: Zeigt, mit welchem Benutzer man angemeldet ist.
- **Chat**: Unten eine Nachricht eingeben und mit Enter senden. Eigene
  Nachrichten stehen rechts, Nachrichten der anderen links. Der Chat lässt
  sich ein- und ausklappen und öffnet sich bei einer neuen Nachricht von
  selbst.
- **Lobby verlassen**: Führt zurück zur Lobby-Auswahl. Verlässt der letzte
  Spieler die Lobby, wird sie gelöscht.

- **Bereit**: Schaltet den eigenen Status zwischen "Bereit" und "Nicht bereit"
  um. Der Button ist erst ab 2 Spielern aktiv. Sobald alle Spieler bereit sind,
  startet das Spiel nach einem Countdown von 5 Sekunden. Klickt jemand in dieser
  Zeit auf "Nicht Bereit", wird der Countdown abgebrochen.

### Nur für den Lobbyleiter

- **Spielvariante**: "UNO Classic" oder "UNO Dos". "UNO Dos" hat noch keine
  eigenen Regeln und spielt sich wie "UNO Classic".
- **Lobby-Typ**: "Offene Lobby", "Auf Anfrage" oder "Nur Code". Neue Lobbys
  stehen auf "Nur Code". Was die Typen bedeuten, steht bei der
  [Lobby-Liste](#lobby-liste).
- **Kick**: Neben jedem anderen Spieler steht ein Kick-Button. Damit wird der
  Spieler aus der Lobby entfernt. Im Chat wird angezeigt, dass er die Lobby
  verlassen hat. Der entfernte Spieler sieht die Meldung "Du wurdest vom
  Lobbyleiter geckickt" und kommt mit "Zurück zur Lobby-Auswahl" wieder zur
  Lobby-Auswahl.

## 8. Spieltisch

Wenn im Warteraum der Countdown abgelaufen ist, öffnet sich bei allen der
Spieltisch. Das Spiel beginnt, sobald er bei allen geladen ist.

### Aufbau

| Bereich | Beschreibung |
|---|---|
| Unten Mitte | Die eigenen Handkarten. Ab mehr als 25 Karten kommt eine zweite Reihe dazu. |
| Oben, links, rechts | Die Gegner mit Profilbild, Benutzername und der Anzahl ihrer Karten (als Rückseiten). Der Spieler, der gerade am Zug ist, wird hervorgehoben. |
| Mitte | Der Ablagestapel mit der obersten Karte. |
| Links von der Mitte | Der Nachziehstapel. |
| Oben Mitte | "Your Turn!", wenn man selbst am Zug ist. |
| Rechts von der Mitte | Der Button "Say UNO". |
| Unten links | Die Leiste mit Reaktionen. |
| Unten rechts | Der Chat-Button. |
| Oben rechts | Der Button "X" zum Beenden. |
| Oben links | Die Auswahl für das Design des Spieltisches. |

### Karte legen

1. Warten, bis "Your Turn!" angezeigt wird.
2. Auf eine passende Karte in der Hand klicken. Welche Karten passen, steht in
   [Spielregeln im Spiel](#9-spielregeln-im-spiel).
3. Bei einer schwarzen Karte (Farbwahl oder +4) öffnet sich "FARBE WÄHLEN".
   Dort auf ROT, GELB, GRÜN oder BLAU klicken.

Legt man eine Karte, die nicht passt, oder ist man nicht am Zug, lehnt der
Server den Zug ab. Solange eine Karte über den Tisch fliegt, kann man keine Karte
legen oder ziehen.

### Karte ziehen

Hat man keine passende Karte, klickt man auf den Nachziehstapel.

- Normalerweise zieht man 1 Karte.
- Liegen +2- oder +4-Strafen auf dem Stapel, zieht man die ganze Summe.
- Nach dem Ziehen ist automatisch der nächste Spieler dran. Die gezogene Karte
  darf in diesem Zug nicht mehr gelegt werden.
- Der Stapel hat eine Sperre von 1 Sekunde, damit man nicht aus Versehen
  doppelt zieht.
- Ist der Nachziehstapel leer, wird das angezeigt. Der Ablagestapel wird
  dann neu gemischt, die oberste Karte bleibt liegen.

### UNO sagen

Sobald man nur noch eine Karte hat, wird der Button "Say UNO" für 3 Sekunden
aktiv.

- In dieser Zeit auf "Say UNO" klicken. Alle Spieler bekommen eine Meldung.
- Wird der Button nicht rechtzeitig gedrückt, bekommt man 2 Strafkarten.
- Auch wer versucht, die letzte Karte zu legen, ohne UNO gesagt zu haben,
  bekommt zuerst 2 Strafkarten und bleibt am Zug.

### Chat im Spiel

- Auf den Chat-Button unten rechts klicken oder die Taste `T` drücken.
- Nachricht eingeben und mit Enter senden.
- Ist der Chat zu, zeigt eine rote Zahl am Button die Anzahl der ungelesenen
  Nachrichten (1 bis 9+).
- Gescrollt wird mit dem Mausrad.

### Reaktionen

In der Leiste unten links gibt es vier Reaktionen: Herz, wütend, weinend und
Mittelfinger. Ein Klick darauf zeigt die Reaktion bei allen Spielern kurz an.
Reaktionen der Gegner erscheinen direkt bei ihrem Profil.

### Design ändern

Oben links kann man zwischen Classic, Desert und Aurora wechseln. Das Design
gilt nur für den eigenen Bildschirm.

### Spiel verlassen

Mit "X" wird das Spiel beendet und der Client geschlossen. Wer das Spiel
verlässt, scheidet aus und wird im Ranking am Ende als ausgestiegen geführt.

## 9. Spielregeln im Spiel

Die vollständigen Regeln stehen im
[Regelwerk](https://github.com/MarcelStuebl/uno/blob/master/REGELWERK.md).
Hier die Regeln so, wie sie im Spiel umgesetzt sind:

| Regel | Umsetzung |
|---|---|
| Startkarten | Jeder Spieler bekommt 7 Karten. |
| Erste Karte | Die erste Karte am Ablagestapel ist immer eine Zahlenkarte. |
| Passende Karte | Gleiche Farbe oder gleiche Zahl bzw. gleiches Symbol. Schwarze Karten passen immer. |
| Nach einer Farbwahl | Es zählt die gewählte Farbe. |
| Aussetzen | Der nächste Spieler wird übersprungen. |
| Richtungswechsel | Die Spielrichtung dreht sich um. Bei 2 Spielern wirkt die Karte wie Aussetzen, man ist also gleich noch einmal dran. |
| +2 | Der nächste Spieler muss 2 Karten ziehen oder eine +2 bzw. +4 darauflegen. |
| +4 | Der nächste Spieler muss 4 Karten ziehen oder eine +4 darauflegen. Zusätzlich wird eine Farbe gewählt. |
| Stapeln | +2 auf +2, +4 auf +2 und +4 auf +4 sind erlaubt. +2 auf +4 ist nicht erlaubt. Die Strafen werden addiert. |
| Strafe ziehen | Wer nicht stapeln kann, zieht die ganze Summe und der nächste Spieler ist dran. |
| Ziehen | Wer keine passende Karte hat, zieht 1 Karte. Diese darf nicht sofort gelegt werden. |
| UNO | Bei einer Karte innerhalb von 3 Sekunden "Say UNO" drücken, sonst 2 Strafkarten. |
| Pro Zug | Es darf nur eine Karte gelegt werden. |

## 10. Spielende und Statistik

- Wer keine Karten mehr hat, ist fertig und bekommt den nächsten freien Platz.
- Das Spiel läuft weiter, bis nur noch ein Spieler übrig ist. Dieser bekommt
  den letzten Platz.
- Danach erscheint bei allen "Spiel beendet - Ranking" mit der Reihenfolge der
  Plätze. Spieler, die das Spiel verlassen haben, stehen am Ende und sind
  markiert.
- Mit "Zurück zur Lobby" geht es wieder zur Lobby-Auswahl.
- Das Ergebnis wird gespeichert. Spiele und Siege in der Lobby-Auswahl sowie
  die Liste unter "Stats" werden dadurch aktualisiert.

## 11. Häufige Probleme

| Problem | Lösung |
|---|---|
| "Keine Verbindung zum Server!" | Internetverbindung prüfen. Das Spiel versucht es alle 5 Sekunden neu. Bleibt die Meldung, ist der Server gerade nicht erreichbar. |
| Kein Code per E-Mail | Spam-Ordner prüfen. Sicherstellen, dass die E-Mail-Adresse richtig geschrieben ist. |
| "To fast! Try again later." | Es wurde zu oft ein Code angefordert. Kurz warten und neu versuchen. |
| "Bereit" ist ausgegraut | Es braucht mindestens 2 Spieler in der Lobby. |
| Das Spiel startet nicht | Alle Spieler in der Lobby müssen auf "Bereit" stehen. |
| Lobby beitreten geht nicht | Code prüfen. Die Lobby kann voll sein, das Spiel läuft schon oder die Lobby gibt es nicht mehr. |
| Karte lässt sich nicht legen | Man ist nicht am Zug oder die Karte passt nicht. Bei einer offenen +2/+4-Strafe darf nur gestapelt oder gezogen werden. |
| Alte Version verbindet nicht | Die neueste Version von der [Releases-Seite](https://github.com/MarcelStuebl/uno/releases/latest) installieren. Siehe auch [Versionen](Versionen). |

---

# Teil 2: Entwickler

## 12. Voraussetzungen

| Werkzeug | Version |
|---|---|
| JDK | 21 |
| Maven | 3.x |
| MySQL | für den Server |
| Docker | optional, für den Server-Container |
| IDE | z. B. IntelliJ IDEA |

Repository klonen:

```bash
git clone https://github.com/MarcelStuebl/uno.git
```

Branches:

| Branch | Zweck |
|---|---|
| `master` | Hauptstand der Entwicklung |
| `release` | Stand, der als Server-Image gebaut und auf dem Raspberry Pi verwendet wird |
| weitere | Feature-Branches der einzelnen Teammitglieder |

## 13. Projektstruktur

Client und Server liegen im selben Maven-Projekt unter
`src/main/java/htl/steyr/uno/`.

| Paket / Ordner | Inhalt |
|---|---|
| `client/` | `Client` und `ClientSocketConnection`, die Verbindung zum Server |
| `GameTableClasses/` | Spieltisch, Karten, Spieler, Gegner, Client-Spiellogik |
| `protocol/` | `JsonMessageCodec`, wandelt Nachrichten in JSON und zurück |
| `requests/client/` | Nachrichten vom Client an den Server |
| `requests/server/` | Nachrichten vom Server an den Client |
| `server/serverconnection/` | WebSocket-Server, Lobbys, Server-Spiellogik, Kartendeck, Mailversand |
| `server/database/` | Datenbankzugriff für Benutzer, Logs und Spielergebnisse, siehe [Datenbank](Datenbank) |
| Hauptpaket | JavaFX-Controller für Login, Lobby-Auswahl, Warteraum und Kick-Popup |
| `src/main/resources/htl/steyr/uno/` | FXML-Dateien, CSS, Kartenbilder, Reaktionsbilder, Icons |

Wie Client und Server kommunizieren, steht auf der Seite
[Connection](Connection). Das Nachrichtenformat steht in
[PROTOCOL.md](https://github.com/MarcelStuebl/uno/blob/master/PROTOCOL.md).

## 14. Client starten

Einstiegspunkt ist `htl.steyr.uno.Launcher`.

Aus der IDE: `Launcher` direkt starten.

Mit Maven:

```bash
mvn -P client javafx:run
```

Der Client verbindet sich mit dem Host, der in
`src/main/java/htl/steyr/uno/client/Client.java` steht:

```java
private final String host = "wss://server.uno.clouddb.at:443"; // lokal testen: ws://localhost
private final int port = 59362;
```

Zum Testen mit einem lokalen Server den Host auf `ws://localhost` ändern. Der
Wert von `port` gilt nur, wenn im Host kein Port steht.
Vor dem Commit wieder auf den Produktionsserver zurückstellen.

## 15. Server starten

Einstiegspunkt ist `htl.steyr.uno.server.serverconnection.Server`. Der Server
lauscht auf Port `59362`.

### Konfiguration

Der Server liest seine Zugangsdaten aus Umgebungsvariablen. Ist eine Variable
nicht gesetzt, wird sie aus einer `.env`-Datei im Projektordner gelesen. Die
`.env` ist in `.gitignore` eingetragen und darf nicht committet werden.

| Variable | Bedeutung |
|---|---|
| `DB_HOST` | Adresse des MySQL-Servers |
| `DB_DATABASE` | Name der Datenbank |
| `DB_USER` | Datenbank-Benutzer |
| `DB_PASSWORD` | Datenbank-Passwort |
| `MAIL_HOST` | SMTP-Server für die Code-E-Mails |
| `MAIL_PORT` | SMTP-Port |
| `MAIL_USERNAME` | SMTP-Benutzer |
| `MAIL_PASSWORD` | SMTP-Passwort |
| `MAIL_SUPPORTMAIL` | Absender- bzw. Support-Adresse |

### Datenbank

Der Server braucht eine MySQL-Datenbank mit den Tabellen, der View und dem
Trigger aus der Seite [Datenbank](Datenbank). Dort steht auch ein SQL-Skript,
mit dem man die Datenbank für eine lokale Testumgebung anlegen kann.

### Lokal starten

Aus der IDE: `Server` direkt starten.

Oder als JAR:

```bash
mvn -P server clean package -DskipTests
```

```bash
java -jar target/server-all.jar
```

### Mit Docker

Zuerst das JAR wie oben bauen, dann:

```bash
docker build -t uno-server .
```

```bash
docker run -d -p 59362:59362 --env-file .env --name uno-server uno-server
```

Das veröffentlichte Image für den Raspberry Pi (arm64) liegt unter
`ghcr.io/marcelstuebl/uno:release`:

```bash
docker run -d -p 59362:59362 --env-file .env --name uno-server ghcr.io/marcelstuebl/uno:release
```

### Verschlüsselung mit Caddy

Caddy nimmt verschlüsselte Verbindungen (`wss://`) an und leitet sie an den
UNO-Server weiter. Das Zertifikat von Let's Encrypt holt und erneuert es selbst.

1. Im Router den externen TCP-Port `443` an Port `59443` des Raspberry Pi
   weiterleiten. Port `80` wird nicht gebraucht. Die Weiterleitung von `59362`
   bleibt für Clients bis v1.1.1 bestehen. Port `443` muss aus allen Ländern
   erreichbar sein, sonst kann Let's Encrypt kein Zertifikat ausstellen.
2. In Portainer den UNO-Stack öffnen und unter `services:` diesen Container
   ergänzen:

```yaml
  caddy:
    image: caddy:2
    container_name: uno-caddy
    labels:
      - "com.centurylinklabs.watchtower.scope=uno-stack"
    restart: unless-stopped
    command: caddy reverse-proxy --from server.uno.clouddb.at --to uno-server:59362
    ports:
      - "59443:443"
    volumes:
      - caddy_data:/data
    networks:
      dbnet:
        ipv4_address: 172.18.0.22
```

3. Ganz unten im Stack das Volume für das Zertifikat ergänzen:

```yaml
volumes:
  caddy_data:
```

4. Auf "Update the stack" klicken.
5. `https://server.uno.clouddb.at` im Browser öffnen. Die Seite darf einen Fehler
   anzeigen, aber keine Zertifikatswarnung. Klappt das nicht, hilft in Portainer
   das Log des Containers `uno-caddy`.

### Tests

```bash
mvn test
```

## 16. Neue Version veröffentlichen

Client und Server werden getrennt veröffentlicht. Beides läuft automatisch
über GitHub Actions.

### Client (Windows-EXE)

1. Änderungen auf `master` mergen.
2. Prüfen, dass in `Client.java` der Produktionsserver eingetragen ist.
3. Einen Tag mit `v` am Anfang erstellen und pushen:

```bash
git tag v1.3.0
```

```bash
git push origin v1.3.0
```

4. Der Workflow `client-release.yml` baut mit `jpackage` die Datei
   `UNO-1.3.0.exe` und hängt sie an das GitHub-Release `v1.3.0`. Die Beschreibung
   kommt aus `.github/release-notes.md`, die Liste der Änderungen ergänzt GitHub.
5. Auf der [Releases-Seite](https://github.com/MarcelStuebl/uno/releases)
   kontrollieren, ob die EXE dabei ist.
6. Die neue Version auf der Seite [Versionen](Versionen) eintragen.

Die Versionsnummer der EXE wird aus dem Tag genommen (`v1.3.0` wird zu
`1.3.0`).

### Server (Docker-Image)

1. Den gewünschten Stand in den Branch `release` mergen und pushen.
2. Der Workflow `push-ghcr.yml` baut das Server-JAR und ein Docker-Image für
   `linux/arm64`.
3. Das Image wird als `ghcr.io/marcelstuebl/uno:release` und zusätzlich mit
   dem Commit-Hash veröffentlicht.
4. Auf dem Raspberry Pi das neue Image holen und den Container neu starten.

Wenn sich das Protokoll zwischen Client und Server ändert, müssen Client und
Server gemeinsam veröffentlicht werden. Sonst können alte Clients sich nicht
mehr verbinden.
