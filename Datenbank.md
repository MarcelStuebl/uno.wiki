# Datenbank

Der Server speichert Benutzer, Login-Versuche und Spielergebnisse in einer
MySQL-Datenbank mit dem Namen `uno`. Der Client greift nie direkt auf die
Datenbank zu, sondern immer nur über den Server.

| Eigenschaft | Wert |
|---|---|
| Datenbanksystem | MySQL 8.0 |
| Datenbank | `uno` |
| Engine | InnoDB |
| Zeichensatz | `utf8mb4`, Sortierung `utf8mb4_0900_ai_ci` |
| Zugriff | JDBC über `mysql-connector-j`, Port `3306` |
| Zugangsdaten | Umgebungsvariablen `DB_HOST`, `DB_DATABASE`, `DB_USER`, `DB_PASSWORD` (siehe [Anleitung](Anleitung#15-server-starten)) |

## Inhalt

1. [Übersicht](#1-übersicht)
2. [ER-Diagramm](#2-er-diagramm)
3. [Tabellen](#3-tabellen)
4. [View user_games_stats](#4-view-user_games_stats)
5. [Trigger user_before_delete](#5-trigger-user_before_delete)
6. [Beziehungen und Löschverhalten](#6-beziehungen-und-löschverhalten)
7. [Zugriff aus dem Java-Code](#7-zugriff-aus-dem-java-code)
8. [Datenbank neu anlegen](#8-datenbank-neu-anlegen)

## 1. Übersicht

| Objekt | Art | Inhalt |
|---|---|---|
| `user` | Tabelle | Benutzerkonten mit Passwort-Hash und Profilbild |
| `log_login` | Tabelle | Jeder Login-Versuch, erfolgreich oder nicht |
| `matches` | Tabelle | Ein Eintrag pro gespieltem Spiel mit Datum |
| `match_results` | Tabelle | Die Platzierungen eines Spiels |
| `user_games_stats` | View | Siege und Niederlagen pro Benutzer, wird berechnet |
| `user_before_delete` | Trigger | Räumt die Spielergebnisse auf, bevor ein Benutzer gelöscht wird |

## 2. ER-Diagramm

```mermaid
erDiagram
    user {
        int id PK
        varchar username
        varchar last_name
        varchar first_name
        varchar email
        timestamp created_at
        timestamp last_login
        varchar password_hash
        varchar password_salt
        longblob profile_image
    }

    log_login {
        int id PK
        int user_id FK
        varchar username
        varchar ip_address
        timestamp time
        tinyint correct_password
    }

   matches {
      int id PK
      datetime match_date
   }

    match_results {
        int match_id PK, FK
        tinyint player_count
        int first_place_user_id FK
        int second_place_user_id FK
        int third_place_user_id FK
        int fourth_place_user_id FK
    }

    user_games_stats {
        int user_id
        bigint games_won
        bigint games_lost
    }

    user |o--o{ log_login : "user_id"
    matches ||--|| match_results : "match_id"
    user |o--o{ match_results : "first_place_user_id"
    user |o--o{ match_results : "second_place_user_id"
    user |o--o{ match_results : "third_place_user_id"
    user |o--o{ match_results : "fourth_place_user_id"
    user ||..|| user_games_stats : "View"
```

Durchgezogene Linien sind Fremdschlüssel. Die gestrichelte Linie zur View
`user_games_stats` ist kein Fremdschlüssel. Die View hat keine eigenen Daten,
sondern wird bei jeder Abfrage aus `user` und `match_results` berechnet.

## 3. Tabellen

### user

Ein Eintrag pro Benutzerkonto. Der Eintrag wird erst angelegt, wenn der
Bestätigungscode aus der E-Mail richtig eingegeben wurde.

| Spalte | Typ | Null | Beschreibung |
|---|---|---|---|
| `id` | int | nein | Primärschlüssel, AUTO_INCREMENT |
| `username` | varchar(256) | nein | Benutzername, nur Kleinbuchstaben |
| `last_name` | varchar(256) | nein | Nachname |
| `first_name` | varchar(256) | nein | Vorname |
| `email` | varchar(256) | nein | E-Mail-Adresse für Bestätigungs- und Reset-Codes |
| `created_at` | timestamp | nein | Zeitpunkt der Registrierung, wird vom Server gesetzt |
| `last_login` | timestamp | nein | Zeitpunkt des letzten erfolgreichen Logins |
| `password_hash` | varchar(64) | nein | SHA-256 von Passwort plus Salt, Base64-codiert |
| `password_salt` | varchar(32) | nein | Zufälliger Salt mit 16 Byte, Base64-codiert |
| `profile_image` | longblob | ja | Profilbild als Bilddaten, `NULL` bedeutet Standardbild |

Hinweis: Benutzername und E-Mail haben keinen `UNIQUE`-Index. Dass beide
eindeutig sind, prüft nur der Server vor dem Anlegen
(`DatabaseUser.userExists` und `DatabaseUser.getUserPerEmail`).

### log_login

Jeder Login-Versuch wird gespeichert.

| Spalte | Typ | Null | Beschreibung |
|---|---|---|---|
| `id` | int | nein | Primärschlüssel, AUTO_INCREMENT |
| `user_id` | int | ja | Fremdschlüssel auf `user.id`. Bei falschem Passwort `NULL` |
| `username` | varchar(256) | nein | Eingegebener Benutzername, auch wenn es ihn nicht gibt |
| `ip_address` | varchar(256) | nein | IP-Adresse des Clients |
| `time` | timestamp | nein | Zeitpunkt, Standardwert `CURRENT_TIMESTAMP` |
| `correct_password` | tinyint(1) | nein | `1` bei erfolgreichem Login, `0` bei falschem Passwort |

### matches

Ein Eintrag pro beendetem Spiel. Die Tabelle enthält nur die ID und das
Datum. Die Platzierungen stehen in `match_results`.

| Spalte | Typ | Null | Beschreibung |
|---|---|---|---|
| `id` | int unsigned | nein | Primärschlüssel, AUTO_INCREMENT |
| `match_date` | datetime | nein | Zeitpunkt des Spielendes, Standardwert `CURRENT_TIMESTAMP` |

### match_results

Die Platzierungen eines Spiels. Zu jedem Eintrag in `matches` gibt es genau
einen Eintrag in `match_results` (Beziehung 1 zu 1).

| Spalte | Typ | Null | Beschreibung |
|---|---|---|---|
| `match_id` | int unsigned | nein | Primärschlüssel und Fremdschlüssel auf `matches.id` |
| `player_count` | tinyint unsigned | nein | Anzahl der Spieler, 2 bis 4 |
| `first_place_user_id` | int | ja | Gewinner, Fremdschlüssel auf `user.id` |
| `second_place_user_id` | int | ja | Platz 2, Fremdschlüssel auf `user.id` |
| `third_place_user_id` | int | ja | Platz 3, `NULL` bei 2 Spielern |
| `fourth_place_user_id` | int | ja | Platz 4, `NULL` bei 2 oder 3 Spielern |

Die Platzierung ergibt sich aus der Reihenfolge, in der die Spieler fertig
werden. Spieler, die das Spiel verlassen haben, kommen auf die letzten Plätze.

Beispiel für ein Spiel mit 3 Spielern:

| match_id | player_count | first_place_user_id | second_place_user_id | third_place_user_id | fourth_place_user_id |
|---|---|---|---|---|---|
| 12 | 3 | 5 | 2 | 9 | NULL |

## 4. View user_games_stats

Die View liefert für jeden Benutzer die Anzahl seiner Siege und Niederlagen.
Sie speichert keine Daten, sondern rechnet bei jeder Abfrage neu.

| Spalte | Typ | Beschreibung |
|---|---|---|
| `user_id` | int | ID des Benutzers |
| `games_won` | bigint | Spiele, in denen der Benutzer auf Platz 1 ist |
| `games_lost` | bigint | Spiele, in denen ein anderer Benutzer auf Platz 1 ist |

Definition:

```sql
CREATE VIEW user_games_stats AS
SELECT u.id AS user_id,
       COUNT(CASE WHEN mr.first_place_user_id = u.id THEN 1 END) AS games_won,
       COUNT(CASE WHEN mr.first_place_user_id <> u.id THEN 1 END) AS games_lost
FROM user u
LEFT JOIN match_results mr
       ON u.id IN (mr.first_place_user_id, mr.second_place_user_id,
                   mr.third_place_user_id, mr.fourth_place_user_id)
GROUP BY u.id;
```

So funktioniert sie:

1. Jeder Benutzer wird mit allen Spielergebnissen verbunden, in denen er auf
   irgendeinem Platz steht.
2. Durch den `LEFT JOIN` hat auch ein Benutzer ohne Spiele eine Zeile, mit
   `0` Siegen und `0` Niederlagen. Das ist wichtig, weil der Server beim Login
   `user` und `user_games_stats` mit einem normalen `JOIN` verbindet. Ohne
   diese Zeile könnte sich ein neuer Benutzer nicht anmelden.
3. `games_won` zählt die Spiele mit dem Benutzer auf Platz 1.
4. `games_lost` zählt die Spiele, in denen jemand anderer auf Platz 1 ist.

In der Lobby-Auswahl wird "Spiele" als `games_won + games_lost` angezeigt und
"Siege" als `games_won`.

Eine View kann keine Fremdschlüssel haben. Das ist auch nicht nötig: Wird ein
Benutzer gelöscht, fehlt er in `user` und taucht deshalb auch in der View nicht
mehr auf.

Hinweis: Wurde der Gewinner eines Spiels gelöscht, ist `first_place_user_id`
`NULL`. Der Vergleich `NULL <> u.id` ergibt `NULL`, deshalb zählt dieses Spiel
für die anderen Spieler weder als Sieg noch als Niederlage.

## 5. Trigger user_before_delete

Der Trigger läuft, bevor ein Benutzer aus `user` gelöscht wird. Er sorgt
dafür, dass der Benutzer gelöscht werden kann und die Spielergebnisse der
anderen Spieler erhalten bleiben.

```sql
CREATE TRIGGER user_before_delete BEFORE DELETE ON user FOR EACH ROW
BEGIN
    UPDATE match_results
    SET first_place_user_id  = NULLIF(first_place_user_id,  OLD.id),
        second_place_user_id = NULLIF(second_place_user_id, OLD.id),
        third_place_user_id  = NULLIF(third_place_user_id,  OLD.id),
        fourth_place_user_id = NULLIF(fourth_place_user_id, OLD.id)
    WHERE OLD.id IN (first_place_user_id, second_place_user_id,
                     third_place_user_id, fourth_place_user_id);

    DELETE FROM matches
    WHERE id IN (
        SELECT match_id FROM match_results
        WHERE COALESCE(first_place_user_id, second_place_user_id,
                       third_place_user_id, fourth_place_user_id) IS NULL
    );
END
```

Ablauf beim Löschen eines Benutzers:

```mermaid
flowchart TD
    A["DELETE FROM user WHERE id = X"] --> B["Trigger user_before_delete startet"]
    B --> C["In match_results wird X auf allen Plätzen durch NULL ersetzt"]
    C --> D{"Hat ein Spiel jetzt auf keinem Platz mehr einen Benutzer?"}
    D -- ja --> E["Eintrag in matches löschen"]
    E --> F["match_results wird per ON DELETE CASCADE mitgelöscht"]
    D -- nein --> G["Spiel bleibt für die anderen Spieler erhalten"]
    F --> H["Benutzer X wird gelöscht"]
    G --> H
    H --> I["log_login-Einträge von X werden per ON DELETE CASCADE gelöscht"]
    H --> J["X verschwindet automatisch aus user_games_stats"]
```

Warum ein Trigger nötig ist: Die Fremdschlüssel von `match_results` auf
`user` haben kein `ON DELETE`. Ohne Trigger würde MySQL das Löschen eines
Benutzers verweigern, solange er in einem Spielergebnis steht. Der Trigger
setzt die Verweise vorher auf `NULL`, dadurch ist das Löschen erlaubt.

Hinweis: Nach dem Löschen bleibt `player_count` unverändert. In der Liste
"Vergangene Spiele" erscheint der gelöschte Spieler deshalb als Eintrag ohne
Benutzernamen.

## 6. Beziehungen und Löschverhalten

| Fremdschlüssel | Von | Nach | Beziehung | ON DELETE | ON UPDATE |
|---|---|---|---|---|---|
| `fk_log_user` | `log_login.user_id` | `user.id` | ein Benutzer, viele Logins | CASCADE | CASCADE |
| `match_results_ibfk_1` | `match_results.match_id` | `matches.id` | 1 zu 1 | CASCADE | RESTRICT |
| `match_results_ibfk_2` | `match_results.first_place_user_id` | `user.id` | ein Benutzer, viele Ergebnisse | RESTRICT (Trigger setzt NULL) | RESTRICT |
| `match_results_ibfk_3` | `match_results.second_place_user_id` | `user.id` | ein Benutzer, viele Ergebnisse | RESTRICT (Trigger setzt NULL) | RESTRICT |
| `match_results_ibfk_4` | `match_results.third_place_user_id` | `user.id` | ein Benutzer, viele Ergebnisse | RESTRICT (Trigger setzt NULL) | RESTRICT |
| `match_results_ibfk_5` | `match_results.fourth_place_user_id` | `user.id` | ein Benutzer, viele Ergebnisse | RESTRICT (Trigger setzt NULL) | RESTRICT |

Wo im Schema kein `ON DELETE` oder `ON UPDATE` angegeben ist, gilt in MySQL
das Standardverhalten `RESTRICT`. Die Änderung wird dann abgelehnt, solange es
noch Verweise gibt.

Was beim Löschen passiert:

| Gelöscht wird | Folge |
|---|---|
| ein Benutzer | Logins werden gelöscht, in Spielergebnissen wird er durch `NULL` ersetzt, leere Spiele werden gelöscht |
| ein Spiel in `matches` | Das zugehörige Ergebnis in `match_results` wird mitgelöscht |
| ein Ergebnis in `match_results` | Der Eintrag in `matches` bleibt ohne Ergebnis stehen |

## 7. Zugriff aus dem Java-Code

Alle Datenbankzugriffe liegen im Paket `htl.steyr.uno.server.database`.
`DatabaseConnection` baut eine gemeinsame Verbindung auf und öffnet sie neu,
wenn sie geschlossen wurde. Alle Abfragen verwenden `PreparedStatement`.

| Methode | Tabellen | Aktion | Wann |
|---|---|---|---|
| `DatabaseUser.getUserByUserName(username)` | `user`, `user_games_stats` | SELECT | Prüfen, ob ein Benutzername vergeben ist, Benutzer-ID beim Spielende |
| `DatabaseUser.getUserByUserName(username, password)` | `user`, `user_games_stats` | SELECT, UPDATE `last_login` | Login und direkt nach der Registrierung |
| `DatabaseUser.getUserPerEmail` | `user`, `user_games_stats` | SELECT | Passwort vergessen, Prüfen ob eine E-Mail vergeben ist |
| `DatabaseUser.userExists` | `user` | SELECT COUNT | Vor dem Anlegen eines Benutzers |
| `DatabaseUser.addUser` | `user` | INSERT | Nach richtig eingegebenem Bestätigungscode |
| `DatabaseUser.updatePassword` | `user` | UPDATE `password_hash`, `password_salt` | Passwort zurücksetzen |
| `DatabaseUser.updateProfileImage` | `user` | UPDATE `profile_image` | Profilbild ändern |
| `DatabaseUser.getProfileImagesByUserIds` | `user` | SELECT | Profilbilder der Mitspieler in "Vergangene Spiele" |
| `DatabaseLog.logUserLogin` | `log_login` | INSERT | Bei jedem Login-Versuch |
| `DatabaseMatchStates.addMatchState` | `matches`, `match_results` | INSERT in einer Transaktion | Beim Spielende |
| `DatabaseMatchStates.getMatchResultByUserId` | `match_results`, `matches`, `user` | SELECT | Button "Stats" in der Lobby-Auswahl |

### Ablauf beim Spielende

```mermaid
sequenceDiagram
    participant GL as GameLogic
    participant DU as DatabaseUser
    participant DM as DatabaseMatchStates
    participant DB as MySQL

    GL->>DU: getUserByUserName(name) für jeden Spieler im Ranking
    DU-->>GL: Benutzer-IDs in Reihenfolge der Plätze
    GL->>DM: addMatchState(playerIds)
    DM->>DM: prüfen: 2 bis 4 Spieler, keiner doppelt
    DM->>DB: START TRANSACTION
    DM->>DB: INSERT INTO matches () VALUES ()
    DB-->>DM: neue match_id
    DM->>DB: INSERT INTO match_results (...)
    DM->>DB: COMMIT
    Note over DB: user_games_stats zeigt die neuen Zahlen sofort an
```

Schlägt einer der beiden INSERTs fehl, wird die Transaktion zurückgerollt.
Dadurch gibt es nie ein Spiel in `matches` ohne Ergebnis.

### Ablauf beim Login

1. `getUserByUserName(username)` liest den Benutzer samt Siegen und
   Niederlagen aus der View.
2. Aus dem eingegebenen Passwort und `password_salt` wird ein SHA-256-Hash
   berechnet und mit `password_hash` verglichen.
3. Stimmt er, wird `last_login` aktualisiert und ein Eintrag mit
   `correct_password = 1` in `log_login` geschrieben.
4. Stimmt er nicht, wird ein Eintrag mit `user_id = NULL` und
   `correct_password = 0` geschrieben.

## 8. Datenbank neu anlegen

Mit diesem Skript lässt sich die Datenbank für eine lokale Testumgebung neu
aufbauen. Es enthält nur die Struktur, keine Daten.

<details>
<summary>SQL-Skript anzeigen</summary>

```sql
CREATE DATABASE IF NOT EXISTS uno
  DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
USE uno;

CREATE TABLE user (
  id            INT NOT NULL AUTO_INCREMENT,
  username      VARCHAR(256) NOT NULL,
  last_name     VARCHAR(256) NOT NULL,
  first_name    VARCHAR(256) NOT NULL,
  email         VARCHAR(256) NOT NULL,
  created_at    TIMESTAMP NOT NULL,
  last_login    TIMESTAMP NOT NULL,
  password_hash VARCHAR(64) NOT NULL,
  password_salt VARCHAR(32) NOT NULL,
  profile_image LONGBLOB,
  PRIMARY KEY (id)
) ENGINE=InnoDB;

CREATE TABLE log_login (
  id               INT NOT NULL AUTO_INCREMENT,
  user_id          INT DEFAULT NULL,
  username         VARCHAR(256) NOT NULL,
  ip_address       VARCHAR(256) NOT NULL,
  time             TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  correct_password TINYINT(1) NOT NULL,
  PRIMARY KEY (id),
  KEY fk_log_user (user_id),
  CONSTRAINT fk_log_user FOREIGN KEY (user_id) REFERENCES user (id)
    ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB;

CREATE TABLE matches (
  id         INT UNSIGNED NOT NULL AUTO_INCREMENT,
  match_date DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id)
) ENGINE=InnoDB;

CREATE TABLE match_results (
  match_id             INT UNSIGNED NOT NULL,
  player_count         TINYINT UNSIGNED NOT NULL,
  first_place_user_id  INT DEFAULT NULL,
  second_place_user_id INT DEFAULT NULL,
  third_place_user_id  INT DEFAULT NULL,
  fourth_place_user_id INT DEFAULT NULL,
  PRIMARY KEY (match_id),
  KEY first_place_user_id (first_place_user_id),
  KEY second_place_user_id (second_place_user_id),
  KEY third_place_user_id (third_place_user_id),
  KEY fourth_place_user_id (fourth_place_user_id),
  CONSTRAINT match_results_ibfk_1 FOREIGN KEY (match_id) REFERENCES matches (id) ON DELETE CASCADE,
  CONSTRAINT match_results_ibfk_2 FOREIGN KEY (first_place_user_id) REFERENCES user (id),
  CONSTRAINT match_results_ibfk_3 FOREIGN KEY (second_place_user_id) REFERENCES user (id),
  CONSTRAINT match_results_ibfk_4 FOREIGN KEY (third_place_user_id) REFERENCES user (id),
  CONSTRAINT match_results_ibfk_5 FOREIGN KEY (fourth_place_user_id) REFERENCES user (id)
) ENGINE=InnoDB;

CREATE VIEW user_games_stats AS
SELECT u.id AS user_id,
       COUNT(CASE WHEN mr.first_place_user_id = u.id THEN 1 END) AS games_won,
       COUNT(CASE WHEN mr.first_place_user_id <> u.id THEN 1 END) AS games_lost
FROM user u
LEFT JOIN match_results mr
       ON u.id IN (mr.first_place_user_id, mr.second_place_user_id,
                   mr.third_place_user_id, mr.fourth_place_user_id)
GROUP BY u.id;

DELIMITER $$
CREATE TRIGGER user_before_delete BEFORE DELETE ON user FOR EACH ROW
BEGIN
    UPDATE match_results
    SET first_place_user_id  = NULLIF(first_place_user_id,  OLD.id),
        second_place_user_id = NULLIF(second_place_user_id, OLD.id),
        third_place_user_id  = NULLIF(third_place_user_id,  OLD.id),
        fourth_place_user_id = NULLIF(fourth_place_user_id, OLD.id)
    WHERE OLD.id IN (first_place_user_id, second_place_user_id,
                     third_place_user_id, fourth_place_user_id);

    DELETE FROM matches
    WHERE id IN (
        SELECT match_id FROM match_results
        WHERE COALESCE(first_place_user_id, second_place_user_id,
                       third_place_user_id, fourth_place_user_id) IS NULL
    );
END$$
DELIMITER ;
```

</details>

Das Skript lässt sich in phpMyAdmin unter "SQL" oder mit dem MySQL-Client
ausführen:

```bash
mysql -h <DB_HOST> -u <DB_USER> -p < uno_schema.sql
```
