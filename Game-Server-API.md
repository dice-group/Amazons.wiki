The game server implements a REST API as described in the following.

### `/overview`


#### Request

No parameters
_TODO: Add query parameters to filter the list of games_

#### Response

```json
{
  "overview" : {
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
        ]
      }
    ]
  }
}
```

### `/new`

#### Request

_TODO: add parameters for creating a new game_

#### Response

### `/game`

#### Request

| Parameter | Type | Description |
|---|---|---|
| `gameId` | `int` | The ID of the game. |

#### Response

_TODO: add JSON description of a game including its history_
