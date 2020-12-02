This page describes the API a player web service should implement to be able to play on the server.

* [Overview](#Overview)
* [Messages](#Messages)
   * [General Objects](#General-Objects)
      * [Board](#Board)
      * [Turn](#Turn)
   * [Game Start Messages](#Game-Start-Message)
   * [Turn Message](#Turn-Message)
   * [End Message](#End-Message)

# Overview

The player is expected to be a web service. The server will communicate via HTTPS POST requests with the player services that take part in a game. The workflow of a game works as follows:

1. The user defines a game on the server including 
   * The URLs of both player services
   * The size and design of the game board
2. The server sends [start messages](#Game-Start-Message) to the players and waits for both services to answer.
3. The server sends a [turn request](#Turn-Message) to the players alternately.
4. The server checks the turn. If the turn is valid, it is executed.
5. The server checks whether the next player can make a valid move. If that is the case, jump back to 3.
6. The server sends an [end message](#End-Message) to both players.

The player has to implement the HTTP/1.1 protocol over TLS (HTTPS) and JSON messages are to be encoded in UTF-8 without BOM.

# Messages

This part contains details about the messages sent by the server. These messages comprise a request and a response. All messages are sent to the same URL. Hence, the receiving server has to differentiate them based on their content.

## General Objects

The messages share some JSON objects, explained in the following.

### Board

The game board and its state is serialized in a JSON object.

| Element | Type | Description |
|---|---|---|
| `gameSizeRows` | `int` | The number of rows. |
| `gameSizeColumns` | `int` | The number of columns. |
| `squares` | `array` | A 2-dimensional array of int values representing the status of the board. |

```json
"board" : {
  "gameSizeRows" : 10,
  "gameSizeColumns" : 10,
  "squares" : [
    [ -1, -1, -1,  1, -1, -1,  1, -1, -1, -1],
    [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
    [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
    [  1, -1, -1, -1, -1, -1, -1, -1, -1,  1],
    [ -2, -1, -1, -1, -1, -1, -1, -1, -1, -1],
    [  0, -1, -1, -1, -1, -1, -1, -1, -1, -1],
    [ -1, -1, -1, -1, -1, -1, -1, -1, -1,  0],
    [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
    [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
    [ -1, -1, -1,  0, -1, -1,  0, -1, -1, -1],
  ]
}
```

It should be noted that the two dimensional array has the row ID in its first and the column ID in its second dimension. This means that it should be accessed by something like `squares[row][column]`.

| Square value | Meaning |
|---|---|
| `0` | An Amazon of player 0. |
| `1` | An Amazon of player 1. |
| `-1` | A free square. |
| `-2` | A burned / blocked square. |

### Turn

A player's turn comprises the move of an amazon and the target of its shot. The move comprises its start and end position while the shot is represented by the target square.

| Element | Type | Description |
|---|---|---|
| `move` | `object` | The move of the amazon. |
| `move.start` | `object` | The move's start position. |
| `move.start.row` | `int` | The row coordinate of the start position. |
| `move.start.column` | `int` | The column coordinate of the start position. |
| `move.end` | `object` | The move's end position. |
| `move.end.row` | `int` | The row coordinate of the start position. |
| `move.end.column` | `int` | The column coordinate of the start position. |
| `shot` | `object` | The shot of the amazon. |
| `shot.row` | `int` | The row coordinate of the shot's target position. |
| `shot.column` | `int` | The column coordinate of the shot's target position. |

```json
{
  "move" : {
    "start" : {
      "row" : 5,
      "column" : 2
    },
    "end" : {
	  "row" : 4,
	  "column" : 1
    }
  },
  "shot" : {
    "row" : 3,
    "column" : 0
  }
}
```

## Game Start Message

The server will send an initial message to all participating players.

### Request

The response informs the player's web service about the game and its specification.

| Element       | Type     | Description |
|---------------|----------|-------------|
| `messageType` | `string` | Represents the type of the message and is always `start` for a start message. |
| `gameId`      | `int`    | ID of the game used to keep track of different games played simultaneously. |
| `playerId`    | `int`    | The ID of the player within the game. Players will start within the order of their IDs. |
| `maxTurnTime` | `long`   | Maximum amount of time the server is waiting for a response for a turn request (in ms). |
| `board`       | `object` | A representation of the board as described above. |

JSON string for an example message:
```json
{
  "messageType" : "start",
  "gameId" : 999,
  "playerId" : 0,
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

### Response

HTTP status 200.

## Turn Message

The turn message informs the player about the current state of the game and asks it for its next turn. It should be noted that this message has to be answered within the maximum amount of time defined in the start message.

### Request

| Element       | Type     | Description |
|---------------|----------|-------------|
| `messageType` | `string` | Represents the type of the message and is always `turn` for a turn message.|
| `gameId`      | `int`    | ID of the game used to keep track of different games played simultaneously. |
| `turnId`      | `int`    | ID of the turn (starting with `0`). |
| `playerId`    | `int`    | The ID of the player within the game (`0` or `1`). Players will start within the order of their IDs. |
| `board`       | `object` | A representation of the board as described above. |
| `enemyTurn`   | `object` | The last turn the other player made. This element is missing for the first turn message of a game. |

```json
{
  "messageType" : "turn",
  "gameId" : 999,
  "turnId" : 2,
  "playerId" : 1,
  "board" : {
    "gameSizeRows" : 10,
    "gameSizeColumns" : 10,
    "squares" : [
      [ -1, -1, -1,  1, -1, -1,  1, -1, -1, -1],
      [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
      [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
      [  1, -1, -1, -1, -1, -1, -1, -1, -1,  1],
      [ -2, -1, -1, -1, -1, -1, -1, -1, -1, -1],
      [  0, -1, -1, -1, -1, -1, -1, -1, -1, -1],
      [ -1, -1, -1, -1, -1, -1, -1, -1, -1,  0],
      [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
      [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1],
      [ -1, -1, -1,  0, -1, -1,  0, -1, -1, -1],
    ]
  },
  "enemyTurn" : {
    "move" : {
      "start" : {
        "row" : 6,
        "column" : 0
      },
      "end" : {
        "row" : 5,
        "column" : 0
      }
    },
    "shot" : {
      "row" : 4,
      "column" : 0
    }
  }
}
```

### Response

The player is expected to answer with a turn. Note that the turn has to be valid.

```json
{
  "turn" : {
    "move" : {
      "start" : {
        "row" : 3,
        "column" : 9
      },
      "end" : {
        "row" : 4,
        "column" : 9
      }
    },
    "shot" : {
      "row" : 5,
      "column" : 9
    }
  }
}
```

## End Message

The end message informs the player about the end of a game

### Request

| Element         | Type     | Description |
|-----------------|----------|-------------|
| `messageType`   | `string` | Represents the type of the message and is always `end` for an end message. |
| `gameId`        | `int`    | ID of the game used to keep track of different games played simultaneously. |
| `turnId`        | `int`    | ID of the turn (starting with `0`). |
| `playerId`      | `int`    | The ID of the player within the game (`0` or `1`). Players will start within the order of their IDs. |
| `winningPlayer` | `int`    | ID of the player that won the game. This element is missing if a running game is aborted.|

### Response

HTTP status 200.