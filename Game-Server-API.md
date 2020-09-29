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

### POST `/game`

#### Request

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
  ]
}

#### Response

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



### `/game`

#### Request

| Parameter | Type | Description |
|---|---|---|
| `gameId` | `int` | The ID of the game. |

#### Response

_TODO: add JSON description of a game including its history_
