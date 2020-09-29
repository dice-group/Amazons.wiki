The game server implements a REST API as described in the following.

### GET `/games`


#### Request

No parameters

#### Response

```json
{
  "games" : [
    {
      "id" : 999,
      "players" : [
        {
          "id" : 0,
          "name" : "Example player 1"
        }, 
        {
          "id" : 1,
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
    "id" : 123,
    "players" : [
      {
        "id" : 0,
        "name" : "Example player 1"
      }, 
      {
        "id" : 1,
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
    "id" : 123,
    "players" : [
      {
        "id" : 0,
        "name" : "Example player 1"
      }, 
      {
        "id" : 1,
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
