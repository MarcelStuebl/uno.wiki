# Connection und Klassenkommunikation

Dieses Dokument beschreibt, wie der UNO-Client mit dem UNO-Server verbunden
ist, wie Nachrichten durch die Klassen laufen und wie Java-Objekte in JSON
umgewandelt werden. Das öffentliche Nachrichtenformat ist zusätzlich in
[`PROTOCOL.md`](https://github.com/MarcelStuebl/uno/blob/master/PROTOCOL.md) dokumentiert.

## 1. Überblick

Die Kommunikation verwendet eine dauerhafte **WebSocket-Verbindung**. Der
Client und der Server senden sich UTF-8-Textnachrichten; jede Textnachricht ist
ein JSON-Objekt. Es werden keine Java-Objekte und keine Java-Serialisierungs-
Bytes über das Netzwerk geschickt.

| Bereich | Implementierung |
|---|---|
| Transport | `org.java_websocket` |
| Protokoll | WebSocket-Textnachrichten mit JSON |
| JSON | Jackson `ObjectMapper` |
| Öffentlicher Port | `443` (Caddy, TLS) |
| Server-Port | `59362` |
| Client-Adresse | `wss://server.uno.clouddb.at:443` in `Client` |
| Nachrichten | Records/Klassen aus `requests.client` und `requests.server` |

Seit v1.2.0 ist die Verbindung mit TLS verschlüsselt (`wss://`). Der Reverse Proxy
Caddy nimmt sie auf Port `443` an und leitet sie an den UNO-Server auf Port `59362`
weiter. Die Einrichtung steht in der
[Anleitung](Anleitung#verschlüsselung-mit-caddy). Direkt auf Port `59362` ist die
Verbindung (`ws://`) unverschlüsselt. Das nutzen nur lokale Tests und Clients bis
v1.1.1.

## 2. Aufbau der Verbindung

### Beteiligte Klassen

```mermaid
classDiagram
    class Client {
        -String host
        -int port
        -ClientSocketConnection conn
        +start()
        +logIn(username, password)
        +createLobby()
        +joinLobby(lobbyId)
        +shutdown()
    }

    class ClientSocketConnection {
        -Client client
        -boolean running
        -User user
        -LobbyInfoResponse lobby
        +ClientSocketConnection(host, port, client)
        +sendMessage(Object)
        +onMessage(String)
        +startReceiving()
        +close()
    }

    class Server {
        <<WebSocketServer>>
        +PORT = 59362
        -List~ServerSocketConnection~ connections
        -List~Lobby~ lobbies
        +onOpen(WebSocket, ClientHandshake)
        +onMessage(WebSocket, String)
        +onClose(WebSocket, code, reason, remote)
        +onError(WebSocket, Exception)
    }

    class ServerSocketConnection {
        -Server server
        -WebSocket webSocket
        -boolean running
        -User user
        +onMessage(String)
        +sendMessage(Object)
        +startReceiving()
        +close()
    }

    class JsonMessageCodec {
        <<utility>>
        +encode(Object) String
        +decode(String) DecodedMessage
        +convert(DecodedMessage, Class) T
    }

    Client --> ClientSocketConnection : erzeugt und benutzt
    ClientSocketConnection --> JsonMessageCodec : encode/decode/convert
    Server --> ServerSocketConnection : verwaltet pro Socket eine Instanz
    ServerSocketConnection --> JsonMessageCodec : encode/decode/convert
    ClientSocketConnection ..|> WebSocketClient
    Server ..|> WebSocketServer
```

### Ablauf vom Start bis zur Verbindung

1. `Client.start()` startet einen Hintergrund-Thread. Dadurch wird die
   JavaFX-Oberfläche nicht blockiert.
2. Der Thread erzeugt `ClientSocketConnection`.
3. Der Konstruktor baut aus Host und Port eine URI und ruft
   `connectBlocking(10, TimeUnit.SECONDS)` auf.
4. Der WebSocket-Client führt den WebSocket-Handshake über Caddy mit `Server`
   durch.
5. Bei `Server.onOpen(...)` wird für diesen Socket eine neue
   `ServerSocketConnection` erzeugt, in `connections` gespeichert und
   `startReceiving()` aufgerufen.
6. Nach erfolgreicher Verbindung startet der Client seinen Heartbeat und
   informiert über `LoginController.readyToLogin()`, dass Login möglich ist.
7. Wenn die Verbindung fehlschlägt, meldet der Client dies über
   `cantLogin()` und versucht es nach fünf Sekunden erneut.

```mermaid
sequenceDiagram
    participant UI as JavaFX/UI
    participant C as Client
    participant CSC as ClientSocketConnection
    participant WS as WebSocket
    participant S as Server
    participant SSC as ServerSocketConnection

    UI->>C: start()
    C->>CSC: new(host, port, this)
    CSC->>WS: connectBlocking(max. 10 s)
    WS->>S: WebSocket-Handshake
    S->>SSC: new(webSocket, server, clientAddress)
    S->>S: connections.add(SSC)
    S->>SSC: startReceiving()
    CSC-->>C: Konstruktor erfolgreich
    C->>CSC: startReceiving()
    C-->>UI: readyToLogin()
```

`onOpen` und `onMessage` sind Callbacks der WebSocket-Bibliothek. Es gibt
keinen separaten Java-InputStream, der Nachrichten selbst liest. Die
WebSocket-Bibliothek ruft `Server.onMessage` bzw.
`ClientSocketConnection.onMessage` für jede Textnachricht auf.

## 3. Wie Klassen miteinander kommunizieren

### Client-Seite

Die Controller und die Spiellogik bauen ein Request-Objekt und geben es an
`ClientSocketConnection.sendMessage(...)` weiter. Beispiele:

```text
LoginController / Client
    -> new LoginRequest(username, password)
    -> ClientSocketConnection.sendMessage(request)
    -> JsonMessageCodec.encode(request)
    -> WebSocketClient.send(json)
```

`Client` ist dabei eine Fassade für die UI. Für Login, Lobby und Chat ruft die
UI Methoden auf `Client` auf. Die Spiellogik sendet Spielaktionen direkt über
`gameTable.getClient().getConn().sendMessage(...)`.

Antworten kommen asynchron in `ClientSocketConnection.onMessage(...)` an.
Dort wird anhand des JSON-Feldes `type` entschieden, in welchen Response-Typ
konvertiert und welche Callback-Methode aufgerufen wird:

```mermaid
flowchart LR
    UI[Controller oder GameLogic] --> C[Client]
    C --> CSC[ClientSocketConnection]
    CSC --> E[JsonMessageCodec.encode]
    E --> W[(WebSocket)]
    W --> D[JsonMessageCodec.decode]
    D --> R[Response-Klasse]
    R --> CB[Client-Callback]
    CB --> UI
```

Beispiele für die Callback-Ziele:

| Response | Ziel |
|---|---|
| `LoginSuccessResponse` | `LoginController.logInSuccess(...)` |
| `LobbyInfoResponse` | `LobbyWaitController` oder `LobbyController` |
| `ReceiveChatMessageResponse` | aktiver Lobby-/Game-Controller |
| `CardAddResponse`, `GameTurnResponse` | `GameTable.getGameLogic()` |
| `GameOverResponse` | `GameTable.getGameLogic()` |

### Server-Seite

`Server` besitzt keine eigene Fachlogik für Login oder Spielzüge. Seine
Aufgaben sind die Zuordnung eines WebSockets zu einer
`ServerSocketConnection`, die Verwaltung der Verbindungen und die Verwaltung
der Lobbys.

`ServerSocketConnection.onMessage(...)` ist der Dispatcher:

1. JSON mit `JsonMessageCodec.decode(...)` prüfen.
2. `type` lesen.
3. Payload mit `JsonMessageCodec.convert(...)` in den passenden Request-Typ
   umwandeln.
4. Den passenden Handler aufrufen, zum Beispiel
   `loginRequest(...)`, `joinLobbyRequest(...)` oder
   `cardPlayedRequest(...)`.
5. Der Handler greift bei Bedarf auf Datenbank, `Lobby` oder `GameLogic` zu
   und sendet eine Response mit `sendMessage(...)`.

```mermaid
classDiagram
    class Server {
        +connections
        +lobbies
    }
    class ServerSocketConnection {
        +onMessage(json)
        +loginRequest(LoginRequest)
        +createLobbyRequest(CreateLobbyRequest)
        +cardPlayedRequest(CardPlayedRequest)
        +sendMessage(Object)
    }
    class Lobby {
        -connections
        -GameLogic gameLogic
        +sendInfoToAll(Object)
        +sendChatMessage(...)
        +startGame()
    }
    class GameLogic {
        +cardPlayed(...)
        +requestCard(...)
        +sayUno(...)
    }
    class DatabaseUser
    class DatabaseMatchStates
    class Request
    class Response

    Server "1" o-- "*" ServerSocketConnection
    Server "1" o-- "*" Lobby
    ServerSocketConnection "*" --> "0..1" Lobby : Mitglied
    Lobby *-- GameLogic
    ServerSocketConnection --> Request : dispatcht
    ServerSocketConnection --> Response : sendet
    ServerSocketConnection --> DatabaseUser : Benutzer/Login
    ServerSocketConnection --> DatabaseMatchStates : Statistiken
    GameLogic --> ServerSocketConnection : sendMessage
```

Eine Lobby kann eine Response oder ein Event an mehrere Spieler senden. Dafür
iteriert `Lobby.sendInfoToAll(...)` über ihre
`ServerSocketConnection`-Objekte. Die Nachricht wird dadurch mehrfach
serialisiert und jeweils über den passenden WebSocket gesendet.

## 4. Umwandlung Java-Klasse <-> JSON

Die Umwandlung ist zentral in
`src/main/java/htl/steyr/uno/protocol/JsonMessageCodec.java` definiert.
Dort wird ein statischer Jackson-`ObjectMapper` verwendet:

```java
private static final ObjectMapper MAPPER = new ObjectMapper()
        .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
```

### Java-Objekt zu JSON

`JsonMessageCodec.encode(Object message)` führt diese Schritte aus:

1. Eine JSON-ObjectNode-Hülle wird erzeugt.
2. `version` wird auf `PROTOCOL_VERSION` (`1`) gesetzt.
3. `type` wird aus `message.getClass().getSimpleName()` gebildet.
4. `MAPPER.valueToTree(message)` wandelt die Felder des Objekts in den
   `payload`-Baum um.
5. `MAPPER.writeValueAsString(envelope)` erzeugt den WebSocket-Text.

Beispiel für `new LoginRequest("alice", "secret")`:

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

Der Typname wird nicht aus einer separaten Mapping-Datei gelesen. Er ist der
öffentliche einfache Klassenname. Deshalb muss der `type`-Name im Switch von
Client und Server exakt zum jeweiligen Request-/Response-Klassennamen passen.

Die Request- und Response-Records definieren die Payload-Struktur. Bei einem
Record wie

```java
public record LoginRequest(String username, String password)
        implements Serializable {
}
```

erzeugt Jackson die Felder `username` und `password`. `Serializable` ist hier
nur eine Java-Eigenschaft des DTOs; für die Netzwerkübertragung wird es nicht
verwendet.

### JSON zu Java-Objekt

Der Rückweg besteht aus zwei expliziten Schritten:

```text
JSON-Text
  -> JsonMessageCodec.decode(json)
  -> DecodedMessage(type, payload als JsonNode)
  -> JsonMessageCodec.convert(decoded, LoginRequest.class)
  -> LoginRequest
```

`decode(...)` akzeptiert nur eine Objekt-Hülle mit:

- `version`, die vorhanden und gleich `1` sein muss,
- einem textuellen, nicht-nullen `type`,
- einem vorhandenen `payload`.

`convert(...)` ruft intern `MAPPER.treeToValue(payload, type)` auf. Jackson
setzt die JSON-Eigenschaften über die Record-Komponenten bzw. JavaBean-
Eigenschaften in das Zielobjekt. Unbekannte Payload-Felder werden wegen
`FAIL_ON_UNKNOWN_PROPERTIES = false` ignoriert.

### Typzuordnung beim Dispatch

Die JSON-Bibliothek entscheidet nicht selbst, welche Java-Klasse zum
`type` gehört. Diese Zuordnung ist in den Switch-Ausdrücken fest codiert:

```java
case "LoginRequest" ->
        loginRequest(JsonMessageCodec.convert(message, LoginRequest.class));
```

Auf dem Client geschieht dasselbe für Responses:

```java
case "LoginSuccessResponse" ->
        logInSuccessResponse(
            JsonMessageCodec.convert(decoded, LoginSuccessResponse.class));
```

Damit ist der Ablauf bewusst zweistufig: Jackson konvertiert nur die
Payload-Daten; der Switch entscheidet über die fachliche Behandlung.

## 5. Beispiel: Login Ende-zu-Ende

```mermaid
sequenceDiagram
    participant UI as LoginController
    participant C as Client
    participant CSC as ClientSocketConnection
    participant CODEC as JsonMessageCodec
    participant S as Server
    participant SSC as ServerSocketConnection
    participant DB as DatabaseUser

    UI->>C: logIn("alice", "secret")
    C->>C: new LoginRequest(...)
    C->>CSC: sendMessage(request)
    CSC->>CODEC: encode(LoginRequest)
    CODEC-->>CSC: JSON-Envelope
    CSC->>S: WebSocket-Textnachricht
    S->>SSC: onMessage(json)
    SSC->>CODEC: decode(json)
    CODEC-->>SSC: DecodedMessage
    SSC->>CODEC: convert(..., LoginRequest.class)
    CODEC-->>SSC: LoginRequest
    SSC->>DB: Benutzer und Passwort prüfen
    DB-->>SSC: User
    SSC->>CODEC: encode(LoginSuccessResponse)
    CODEC-->>SSC: JSON-Envelope
    SSC-->>CSC: WebSocket-Textnachricht
    CSC->>CODEC: decode + convert(..., LoginSuccessResponse.class)
    CSC->>UI: logInSuccess(user)
```

## 6. Heartbeat und Verbindungsende

Nach `startReceiving()` startet der Client einen Daemon-Thread, der alle
30 Sekunden `HeartbeatPingRequest` sendet. Der Server verarbeitet diesen
Request sofort und antwortet mit einer leeren `HeartbeatPongResponse`.
Zusätzlich prüft der Server in einem eigenen Daemon-Thread alle 15 Sekunden,
ob der Socket noch geöffnet ist.

```mermaid
sequenceDiagram
    participant C as ClientSocketConnection
    participant S as ServerSocketConnection

    loop Client alle 30 s
        C->>S: HeartbeatPingRequest(timestamp)
        S-->>C: HeartbeatPongResponse({})
    end
    loop Server alle 15 s
        S->>S: webSocket.isOpen()
        S->>S: bei geschlossenem Socket handleDisconnection()
    end
```

Bei einem Fehler oder beim normalen Schließen werden `running` beendet, die
Verbindung aus `Server.connections` entfernt, die Verbindung aus ihrer Lobby
entfernt und der WebSocket geschlossen. Ist eine Lobby danach leer, entfernt
`Server` auch die Lobby.

## 7. Fehlerverhalten und wichtige Grenzen

- Eine ungültige Envelope oder eine nicht konvertierbare Payload führt auf dem
  Server zu einer Meldung und zum Schließen der Verbindung.
- Ein unbekannter Request-Typ wird auf dem Server protokolliert.
- Auf dem Client werden Fehler in `onMessage(...)` aktuell leer gefangen.
  Dadurch bekommt die UI bei einer ungültigen oder nicht unterstützten
  Response keine Fehlermeldung.
- `sendMessage(...)` sendet nur, wenn die Verbindung als laufend und geöffnet
  erkannt wird.
- Die Payload kann verschachtelte DTOs wie `User`, `Player`, `Card` oder
  `LobbyInfoResponse` enthalten. Jackson serialisiert deren sichtbare
  Eigenschaften rekursiv.
- `byte[]`-Felder werden von Jackson als Base64-Strings im JSON dargestellt,
  zum Beispiel bei Profilbildern.

## 8. Relevante Dateien

| Datei | Aufgabe |
|---|---|
| `src/main/java/htl/steyr/uno/client/Client.java` | Client-Fassade, Retry und UI-Anbindung |
| `src/main/java/htl/steyr/uno/client/ClientSocketConnection.java` | WebSocket-Client, Senden und Response-Dispatch |
| `src/main/java/htl/steyr/uno/server/serverconnection/Server.java` | WebSocket-Server, Verbindungs- und Lobbyverwaltung |
| `src/main/java/htl/steyr/uno/server/serverconnection/ServerSocketConnection.java` | Serverseitiger Nachrichten-Dispatcher und Request-Handler |
| `src/main/java/htl/steyr/uno/protocol/JsonMessageCodec.java` | JSON-Envelope, Jackson-Serialisierung und Deserialisierung |
| `src/main/java/htl/steyr/uno/server/serverconnection/Lobby.java` | Spielergruppen und Broadcasts |
| `src/main/java/htl/steyr/uno/server/serverconnection/GameLogic.java` | Verarbeitung der Spielaktionen |
| `src/main/java/htl/steyr/uno/requests/client/` | Client -> Server DTOs |
| `src/main/java/htl/steyr/uno/requests/server/` | Server -> Client DTOs |
| `pom.xml` | Java-WebSocket- und Jackson-Abhängigkeiten |
