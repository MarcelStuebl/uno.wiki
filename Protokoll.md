# Protokoll

Dieses Dokument beschreibt das öffentliche Kommunikationsprotokoll zwischen
UNO-Servern und allen Clients. Es ist unabhängig von Java, JavaFX, Android oder
einem bestimmten Browser-Framework.

## 1. Transport

Clients verbinden sich per verschlüsseltem WebSocket mit dem Server:

```text
wss://server.example
```

Ein Reverse Proxy (Caddy) nimmt die TLS-Verbindung auf Port `443` an und leitet
sie an den UNO-Server auf Port `59362` weiter. Direkt auf Port `59362` ist die
Verbindung (`ws://`) unverschlüsselt. Sie ist nur für lokale Tests und für Clients
bis v1.1.1 gedacht.

Der Transport verwendet WebSocket-Textnachrichten mit UTF-8-kodiertem JSON.
Binäre WebSocket-Nachrichten werden nicht benötigt.

## 2. Nachrichtenformat

Jede Nachricht besitzt dieselbe Hülle:

```json
{
  "version": 1,
  "type": "LoginRequest",
  "payload": {
    "username": "alice",
    "password": "secret"
  }
}
```

| Feld | Typ | Bedeutung |
|---|---|---|
| `version` | Zahl | Version des öffentlichen Protokolls; aktuell `1` |
| `type` | String | Eindeutiger Nachrichtenname |
| `payload` | Objekt | Daten der Nachricht |

Ein Client muss eine unbekannte Protokollversion ablehnen. Unbekannte
Payload-Felder dürfen ignoriert werden. Dadurch können innerhalb derselben
Protokollversion optionale Felder ergänzt werden.

Die Java-Request-/Response-Records sind nur interne DTOs der Java-Implementierung.
Sie werden niemals als Java-Serialisierung übertragen. Ein Web- oder
Android-Client implementiert ausschließlich diese JSON-Hülle und die
Payload-Strukturen.

## 3. Verbindungsablauf

```mermaid
sequenceDiagram
    participant C as Client
    participant S as UNO Server

    C->>S: WebSocket Upgrade (wss://)
    S-->>C: Connection established

    C->>S: LoginRequest
    S-->>C: LoginSuccessResponse oder LoginFailedResponse

    loop Alle 30 Sekunden während der Verbindung
        C->>S: HeartbeatPingRequest
        S-->>C: HeartbeatPongResponse
    end

    C->>S: Spiel- oder Lobby-Request
    S-->>C: Response/Event

    C->>S: WebSocket Close
    S-->>C: Verbindung wird beendet
```

Der Client darf Requests erst nach erfolgreichem WebSocket-Handshake senden.
Nach dem Login können Lobby- und Spielnachrichten gesendet werden. Responses
werden asynchron übertragen; ein Client darf deshalb nicht davon ausgehen,
dass die Antwort unmittelbar nach dem Request eintrifft.

## 4. Client-Requests

Der Client sendet Nachrichten mit diesen `type`-Werten:

| Type | Payload |
|---|---|
| `LoginRequest` | `username`, `password` |
| `CreateAccountRequest` | `username`, `lastName`, `firstName`, `email`, `password`, optional `code` |
| `CheckIfUserAlreadyExistsRequest` | `username`, `email` |
| `ForgotPasswordRequest` | `email` |
| `ForgotPasswordSendCodeRequest` | `code` |
| `ChangePasswordRequest` | `email`, `code`, `newPassword` |
| `CreateLobbyRequest` | `user` |
| `GetAllLobbiesRequest` | leerer Payload `{}` |
| `JoinLobbyRequest` | `lobbyId`, `joinMethod` |
| `UserRequestsJoinLobbyRequest` | `response`, `isAccepted` |
| `LeaveLobbyRequest` | `user` |
| `KickPlayerFromLobbyRequest` | `username` |
| `ChangeLobbyConfigRequest` | `lobbyMode`, `LobbyType` |
| `ChangeLobbySettingsRequest` | `lobbyId`, `mode`, `type` |
| `UserReadyRequest` | `ready`, `username` |
| `SendChatMessageRequest` | `message`, `user` |
| `SendEmojiReactionRequest` | `emoji` |
| `StartGameRequest` | `user` |
| `ReadyInGameTableRequest` | `player` |
| `CardPlayedRequest` | `card`, `drawPenaltyValue`, `player`, `chosenColor` |
| `RequestCardRequest` | `player`, `amount` |
| `SayUnoRequest` | `player` |
| `SetProfileImageRequest` | `user`, `imageData` |
| `GetMatchesStatisticsRequest` | `user` |
| `HeartbeatPingRequest` | `timestamp` |

Beispiel für eine Lobby:

```json
{
  "version": 1,
  "type": "JoinLobbyRequest",
  "payload": {
    "lobbyId": 123456,
    "joinMethod": 2
  }
}
```

Hinweise zu einzelnen Requests:

- `KickPlayerFromLobbyRequest` und `ChangeLobbyConfigRequest` wirken nur, wenn sie
  der Lobbyleiter sendet. Ein Kick ist während des Spiels nicht möglich.
- Bei `ChangeLobbyConfigRequest` bleibt ein Wert unverändert, wenn er `null` ist.
  `LobbyType` beginnt mit einem Großbuchstaben.
- `ChangeLobbySettingsRequest` wird vom JavaFX-Client nicht verwendet. Neue Clients
  sollten `ChangeLobbyConfigRequest` senden.
- `UserRequestsJoinLobbyRequest` beantwortet eine Beitrittsanfrage. `response` enthält
  den Payload der empfangenen `UserRequestsJoinLobbyResponse`.
- `SendEmojiReactionRequest` wirkt nur während des Spiels. Erlaubt sind `🖕`, `❤️`,
  `😠` und `😭`.

## 5. Server-Responses und Events

Responses werden vom Server über dieselbe WebSocket-Verbindung gesendet:

| Type | Payload |
|---|---|
| `LoginSuccessResponse` | `user` |
| `LoginFailedResponse` | `errorCode` |
| `CreateAccountSuccessResponse` | `user` |
| `CreateAccountFailedResponse` | `status` |
| `CheckIfUserAlreadyExistsResponse` | `username`, `email`, `userAlreadyExists`, `emailAlreadyExists` |
| `ForgotPasswordResponse` | `status` |
| `GetAllLobbiesResponse` | `lobbies` (Liste von `LobbyInfoResponse`-Payloads) |
| `LobbyInfoResponse` | `lobbyId`, `status`, `mode`, `type`, `users` |
| `LobbyNotFoundResponse` | `user` |
| `LobbyJoinRefusedResponse` | `user`, `lobbyInfo`, `error` |
| `UserRequestsJoinLobbyResponse` | `user` |
| `KickPlayerFromLobbyResponse` | leerer Payload `{}` |
| `ReceiveChatMessageResponse` | `message`, `user` |
| `EmojiReactionResponse` | `emoji`, `senderUsername` |
| `GameStartCountdownResponse` | `active` |
| `StartGameResponse` | `enemies` |
| `CardAddResponse` | `card` |
| `PlayerGetResponse` | `player` |
| `StackInfoResponse` | `statusCode` |
| `UpdateEnemyResponse` | `enemy` |
| `GameTurnResponse` | `enemyIndex`, `card`, `drawPenaltyValue`, `nextPlayerIndex`, `directionClockwise`, `currentColor` |
| `EnemyDrawnCardsResponse` | `playerIndex`, `cardsDrawn` |
| `GameOverResponse` | `players`, `leftPlayers` |
| `UnoNotificationResponse` | `username`, `didSayUno` |
| `MatchesStatisticsResponse` | `matches`, `profileImages` |
| `HeartbeatPongResponse` | leerer Payload `{}` |

Der Server kann Responses auch als Events an mehrere Spieler einer Lobby
schicken. Deshalb muss ein Client auch Nachrichten verarbeiten, die nicht
direkt auf seinen letzten Request folgen.

Hinweise zu einzelnen Responses:

- `UserRequestsJoinLobbyResponse` bekommt der Lobbyleiter, wenn jemand einer Lobby
  auf Anfrage beitreten will. Antwortet er nicht innerhalb von 15 Sekunden, wird die
  Anfrage abgelehnt.
- `KickPlayerFromLobbyResponse` bekommt der Spieler, der aus der Lobby entfernt wurde.
- `GameStartCountdownResponse` startet den Countdown von 5 Sekunden (`active` ist
  `true`) oder bricht ihn ab (`false`).

Beispiel eines Server-Events:

```json
{
  "version": 1,
  "type": "UnoNotificationResponse",
  "payload": {
    "username": "alice",
    "didSayUno": true
  }
}
```

## 6. Gemeinsame Datenobjekte

### Lobby-Werte

| Feld | Werte |
|---|---|
| `status` | `0` wartet auf Spieler, `1` voll, `2` im Spiel |
| `mode`, `lobbyMode` | `0` UNO Classic, `1` UNO Dos |
| `type`, `LobbyType`, `joinMethod` | `0` offen, `1` auf Anfrage, `2` nur mit Code |
| `error` | `0` Lobby voll oder im Spiel, `1` abgelehnt, `2` keine Antwort, `3` nur mit Code |

Die `lobbyId` ist gleichzeitig der 6-stellige Lobby-Code.

### User

```json
{
  "id": 7,
  "username": "alice",
  "lastName": "Mustermann",
  "firstName": "Alice",
  "email": "alice@example.com",
  "gamesWon": 4,
  "gamesLost": 2,
  "createdAt": 1791388800000,
  "lastLogin": 1791396000000,
  "profileImageData": "BASE64_DATA",
  "ready": false
}
```

Zeitpunkte werden als Millisekunden seit dem 1. Jänner 1970 (UTC) übertragen.

Passwort-Hashes und Passwort-Salts gehören nicht in Client-Payloads. Clients
senden nur das Klartextpasswort innerhalb einer TLS-geschützten
`wss://`-Verbindung. Der Server speichert das Passwort nicht im Klartext.

### Card

```json
{
  "cardValue": 5,
  "cardColour": "red",
  "chosenColour": null,
  "cardId": "unique-card-id"
}
```

Kartenwerte `0` bis `9` sind Zahlenkarten. `10` steht für Aussetzen, `11` für
Richtungswechsel, `12` für Zieh Zwei, `13` für Farbwahl und `14` für Zieh Vier
mit Farbwahl.

### Enemy

```json
{
  "username": "bob",
  "currentTurn": false,
  "handSize": 6,
  "playerIndex": 1,
  "passive": false,
  "imageBytes": "BASE64_DATA"
}
```

### Player

```json
{
  "username": "alice",
  "currentTurn": true,
  "hand": [],
  "enemies": [],
  "playerIndex": 0,
  "ready": true,
  "passive": false,
  "imageBytes": "BASE64_DATA"
}
```

### Match

`MatchesStatisticsResponse.matches` enthält die Spiele des Benutzers, das neueste zuerst:

```json
{
  "matchId": 12,
  "players": [
    { "userId": 7, "username": "alice", "placement": 1 },
    { "userId": 9, "username": "bob", "placement": 2 }
  ],
  "timestamp": 1791396000000
}
```

`profileImages` ordnet jeder Benutzer-ID ein Profilbild zu. Spieler ohne Profilbild
fehlen darin.

### Binärdaten

Java-`byte[]`-Felder werden als Base64-Strings übertragen. Das betrifft
Profilbilder und Bilddaten in `User`, `Player`, `Enemy`, `MatchesStatisticsResponse`
sowie `SetProfileImageRequest.imageData`.

## 7. Fehler- und Verbindungsverhalten

Ein Client sollte folgende Fälle behandeln:

1. Ungültiges JSON oder eine ungültige Nachrichtenhülle: Nachricht verwerfen
   und die Verbindung bei Bedarf neu aufbauen.
2. Unbekannter `type`: Nachricht ignorieren und die Verbindung offen lassen.
3. Unbekannte `version`: Verbindung nicht als kompatibel verwenden.
4. WebSocket-Schließung oder Netzwerkfehler: UI über die verlorene Verbindung
   informieren und mit Backoff erneut verbinden.
5. Keine Heartbeat-Antwort: Verbindung als unterbrochen betrachten.

Der Server verarbeitet ungültige Nachrichten nicht als gültige Requests. Ein
Client darf Fehlermeldungen nicht als erfolgreiche Login-, Lobby- oder
Spielantwort interpretieren.

## 8. Minimaler Browser-Client

```javascript
const socket = new WebSocket("wss://server.example");

socket.onopen = () => {
  socket.send(JSON.stringify({
    version: 1,
    type: "LoginRequest",
    payload: {
      username: "alice",
      password: "secret"
    }
  }));
};

socket.onmessage = (event) => {
  const message = JSON.parse(event.data);
  if (message.version !== 1) return;
  console.log(message.type, message.payload);
};
```

Eine über HTTPS ausgelieferte Web-App darf sich nur per `wss://` verbinden.
Android-Clients können dieselbe Nachrichtenstruktur mit jeder WebSocket-Bibliothek verwenden.

## 9. Kompatibilität

Die Protokollversion ist derzeit `1`. Neue Nachrichten können hinzugefügt
werden, ohne bestehende Clients zu brechen. Eine Änderung bestehender
Pflichtfelder oder der Bedeutung eines bestehenden `type` erfordert eine neue
Protokollversion.
