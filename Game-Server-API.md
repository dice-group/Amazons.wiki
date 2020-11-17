The game server implements a REST API implementing the HTTP/1.1 protocol as described in the following.

### General Objects

### Player

| Element    | Type     | Description |
|------------|----------|-------------|
| `playerId` | `int`    | The player ID. |
| `name`     | `string` | The name of the player. |
| `url`      | `string` | The URL of the player's web service. |

### Game

The game and its state is serialized in a JSON object.

| Element         | Type     | Description |
|-----------------|----------|-------------|
| `gameId`        | `int`    | The game ID. |
| `players`       | `array`  | The list of players. |
| `initialBoard`  | `object` | A representation of the initial board. |
| `maxTurnTime`   | `int`    | Maximum amount of time the server is waiting for a response for a turn request (in ms). |
| `turns`         | `array`  | The history of turns. |
| `winningPlayer` | `int`    | ID of the player that won the game. |
| `status`        | `str`    | Status message which might be used to report the status/errors of a game (optional). |

## Management of Players

### POST `/player`

Creates a new player.

#### Request

| Element    | Type     | Description |
|------------|----------|-------------|
| `playerId` | `int`    | The player ID (optional). |
| `name`     | `string` | The name of the player. |
| `url`      | `string` | The url of the player. |

If a `playerId` is provided, the server checks whether it is not already in use. If no `playerId` is provided, the server assigns a player id.

```json
{
  "name" : "Example player 1",
  "url"  : "https://www.example.com/v1/player?token=034128a523e3c10e678dd88ec33bdf5c"
}
```

| Element    | Type  | Description |
|------------|-------|-------------|
| `playerId` | `int` | The player ID (optional). |

#### Response

```json
{
  "playerId" : 123
}
```

### DELETE `/player`

Deletes a player.

#### Request

| Element    | Type  | Description |
|------------|-------|-------------|
| `playerId` | `int` | The player ID. |

#### Response

HTTP status 200.

## Management of Games

### GET `/games`

Gives an overview of the games present on the game server.

#### Request

No parameters

#### Response

| Element | Type     | Description |
|---------|----------|-------------|
| `token` | `string` | Authentication token (optional). |
| `games` | `array`  | List of games (without initial board and turns, without player urls). |

The player urls are secrets and must not be provided by default. The initial board and turns are not provided for scalability reasons by default.

In order to retrieve the whole game object including confidential information, an authentification token must be provided.

```json
{
  "games" : [
    {
      "gameId" : 999,
      "players" : [
        {
          "playerId" : 0,
          "name" : "Example player 1"
        }, 
        {
          "playerId" : 1,
          "name" : "Example player 2"
        }
      ],
     "winningPlayer" : 0
    }
  ]
}
```

### POST `/game`

Creates a new game (which requires authentication via a token).

#### Request

| Element | Type     | Description |
|---------|----------|-------------|
| `token` | `string` | Authentication token. |
| `game`  | `object` | Game object. |

*Note*: Since the set of players might be updated between games (although this is discouraged), we explicity use player names and urls here (instead of player IDs only)

```json
{
  "token": "845e0a274f643de548a2202954172324",
  "game" : {
    "players" : [
      {
        "id" : 0,
        "name" : "Example player 1",
        "url"  : "https://www.example.com/v1/player?token=034128a523e3c10e678dd88ec33bdf5c"
      }, 
      {
        "id" : 1,
        "name" : "Example player 2",
        "ulrl" : "https://www.example.com/v1/player?token=1d3b19db2e913abc003b7bd7e27fd9e7"
      }
    ],
    "maxTurnTime" : 60000,
    "board" : {
      "gameSizeRows" : 10,
      "gameSizeColumns" : 10,
      "squares" : [
        [ -1, -1, -1,  1, -1, -1,  1, -1, -1, -1],
        [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
        [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
        [  1, -1, -1, -1, -1, -1, -1, -1, -1,  1],
        [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
        [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
        [  0, -1, -1, -1, -1, -1, -1, -1, -1,  0],
        [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
        [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
        [ -1, -1, -1,  0, -1, -1,  0, -1, -1, -1],
      ]
   }
}

```

#### Response

| Element | Type     | Description |
|---------|----------|-------------|
| `game`  | `object` | Game object including game IDs and player IDs. |

```json
{
  "game" : {
    "gameId" : 123,
    "players" : [
      {
        "playerId" : 0,
        "name" : "Example player 1"
      }, 
      {
        "palyerId" : 1,
        "name" : "Example player 2"
      }
    ]
  }
}
```


### GET `/game`

#### Request

| Element  | Type  | Description |
|----------|-------|-------------|
| `gameId` | `int` | The ID of the game. |

#### Response

| Element | Type     | Description |
|---------|----------|-------------|
| `token` | `string` | Authentication token (optional). |
| `game`  | `object` | The game object. |

In order to retrieve the whole game object including confidential information an authentification token must be provided.

```json
{
  "game" : {
    "gameId" : 123,
    "players" : [
      {
        "playerId" : 0,
        "name" : "Example player 1"
      }, 
      {
        "playerId" : 1,
        "name" : "Example player 2"
      }
    ],
    "maxTurnTime" : 60000,
    "board" : {
      "gameSizeRows" : 10,
      "gameSizeColumns" : 10,
      "squares" : [
        [ -1, -1, -1,  1, -1, -1,  1, -1, -1, -1],
        [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
        [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
        [  1, -1, -1, -1, -1, -1, -1, -1, -1,  1],
        [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
        [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
        [  0, -1, -1, -1, -1, -1, -1, -1, -1,  0],
        [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
        [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
        [ -1, -1, -1,  0, -1, -1,  0, -1, -1, -1],
      ]
  }
}
```

### DELETE `/game`
#### Request

| Element  | Type  | Description |
|----------|-------|-------------|
| `token`  | hex   | Authentication token. |
| `gameId` | `int` | The ID of the game.  |

#### Response
HTTP status 200.
