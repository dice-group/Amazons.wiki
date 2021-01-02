The game server implements a REST API based on the HTTP/1.1 protocol over TLS (HTTPS). In order to secure the game server and allow only certain clients to manipulate its state, an authentication token needs to be passed to the game server, e.g., via command line when started. If an invalid token is passed to a function, an HTTP status code 401 (Unauthorized) is to be returned.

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
| `players`       | `array`  | The list of players (the players start in the order of this list). |
| `initialBoard`  | `object` | A representation of the initial board. |
| `maxTurnTime`   | `long`    | Maximum amount of time the server is waiting for a response for a turn request (in ms). |
| `turns`         | `array`  | The history of turns. |
| `winningPlayer` | `int`    | ID of the player that won the game. This element is missing for games in progress. |
| `status`        | `str`    | Status message which might be used to report the status/errors of a game (optional). |

## Management of Players

### POST `/players/<playerId>?token=<token>`

Creates a new player.

#### Parameters

| Element    | Type     | Description |
|------------|----------|-------------|
| `playerId` | `int`    | The player ID. |
| `token`    | `string` | The authentication token. |

#### Request

| Element    | Type     | Description |
|------------|----------|-------------|
| `name`     | `string` | The name of the player. |
| `url`      | `string` | The URL of the player. |

```json
{
  "name" : "Example player 1",
  "url"  : "https://www.example.com/v1/player?token=034128a523e3c10e678dd88ec33bdf5c"
}
```

#### Response

HTTP status code 200 on success. If the `playerId` is already in use, status code 400.


### DELETE `/players/<playerId>?token=<token>`

Deletes a player.

#### Parameters

| Element    | Type     | Description |
|------------|----------|-------------|
| `playerId` | `int`    | The player ID. |
| `token`    | `string` | The authentication token. |

#### Response

HTTP status code 200 on success. If the `playerId` does not exist or the player still plays a game, status code 400.

## Management of Games

### GET `/games/?token=<token>`

Gives an overview of the games present on the game server.

#### Parameters

| Element | Type     | Description |
|---------|----------|-------------|
| `token` | `string` | The authentication token (optional). |

#### Response

| Element | Type     | Description |
|---------|----------|-------------|
| `games` | `array`  | List of games (without initial board and turns, without player URLs). |

The player URLs are secrets and must not be provided by default. The initial board and turns are not provided for scalability reasons by default. In order to retrieve the whole game object including confidential information, an authentication token must be provided.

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
     "maxTurnTime" : 60000,
     "winningPlayer" : 0
    }
  ]
}
```

### POST `/games/<gameId>?token=<token>`

Creates a new game.

#### Parameters

| Element  | Type     | Description |
|----------|----------|-------------|
| `gameId` | `int`    | The ID of the game. |
| `token`  | `string` | The authentication token. |


#### Request

| Element | Type     | Description |
|---------|----------|-------------|
| `game`  | `object` | Game object. |

```json
{
  "game" : {
    "players" : [
      {
        "playerId" : 0,
        "name" : "Example player 1",
        "url"  : "https://www.example.com/v1/player?token=034128a523e3c10e678dd88ec33bdf5c"
      }, 
      {
        "playerId" : 1,
        "name" : "Example player 2",
        "url" : "https://www.example.com/v1/player?token=1d3b19db2e913abc003b7bd7e27fd9e7"
      }
    ],
    "maxTurnTime" : 60000,
    "initialBoard" : {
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
        [ -1, -1, -1,  0, -1, -1,  0, -1, -1, -1]
      ]
    }
  }
}

```

#### Response

HTTP status code 200 on success; status code 400, if the game already exists.


### GET `/games/<gameId>?token=<token>`

#### Parameters

| Element  | Type  | Description |
|----------|-------|-------------|
| `gameId` | `int` | The ID of the game. |
| `token`  | `string` | The authentication token (optional). |

#### Response

| Element | Type     | Description |
|---------|----------|-------------|
| `game`  | `object` | The game object. |

In order to retrieve the whole game object including confidential information an authentication token must be provided.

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
    "initialBoard" : {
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
        [ -1, -1, -1,  0, -1, -1,  0, -1, -1, -1]
      ]
    }
  }
}
```

### DELETE `/games/<gameId>?token=<token>`

#### Parameters

| Element  | Type     | Description |
|----------|----------|-------------|
| `gameId` | `int`    | The ID of the game.  |
| `token`  | `string` | The authentication token. |

#### Response

HTTP status code 200 if game exists; otherwise, code 400.
