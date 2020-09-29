The game server implements a REST API as described in the following.

### General Objects

### Player

| Element | Type | Description |
|---|---|---|
| `playerId` | `int` | The player id (optional) |
| `name` | `string` | The name of the player |
| `url` | `string` | The url of the player's web service |

### Game

The game and its state is serialized in a JSON object.

| Element | Type | Description |
|---|---|---|
| `gameId` | `int` | the game id|
| `players` | `array` | The list of players |
| `initialBoard` | `object` | A representation of the board |
| `maxTurnTime` | `int` | Maximum amount of time the server is waiting for a response for a turn request (in ms). |
| `turns` | `array` | The history of turns |
| `winningPlayer` | `int` | The current status of the game |

TODO: define winningPlayer in more detail

### GET `/games`


#### Request

No parameters

#### Response

| Element | Type | Description |
|---|---|---|
| `games` | `array` | list of games (without initial board and turns, without player urls) |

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

#### Request

```json
{
  "token": "845e0a274f643de548a2202954172324",
  "game" : {
    "players" : [
      {
        "name" : "Example player 1",
        "url"  : "https://www.example.com/v1/player?token=034128a523e3c10e678dd88ec33bdf5c"
      }, 
      {
        "name" : "Example player 2",
        "ulrl" : "https://www.example.com/v1/player?token=1d3b19db2e913abc003b7bd7e27fd9e7"
      }
    ],
  "configuration" : {
     "maxTurnTime" : 60000,
     "board" : {
      "gameSizeRows" : 6,
      "gameSizeColumns" : 6,
      "squares" : [
        [ -1, -1, -1,  0, -1, -1],
        [ -1, -1, -1, -1, -1, -1],
        [  0, -1, -1, -1, -1, -1],
        [ -1, -1, -1, -1, -1,  1],
        [ -1, -1, -1, -1, -1, -1],
        [ -1, -1,  1, -1, -1, -1],
      ]
    }
  }
}

```

#### Response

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

| Parameter | Type | Description |
|---|---|---|
| `gameId` | `int` | The ID of the game. |

#### Response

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
    "game start message" : "<see Player API>",
    "turns" : [
      "<see Player API>"
    ]
  }
}
```

### DELETE `/game`
#### Request

| Parameter | Type | Description |
|---|---|---|
| `token`  | hex   | authentication token |
| `gameId` | `int` | The ID of the game.  |

#### Response
A simple HTTP 200 is sufficient.
