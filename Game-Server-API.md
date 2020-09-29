The game server implements a REST API as described in the following.

### `/games`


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
      ]
    }
  ]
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
