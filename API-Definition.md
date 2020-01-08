Here you can find a collection of commands you might want to send.

# You can send:
## Create Lobby
```
{
    "type":"createLobby",
    "receiverId":"_serverId_",
    "data":{[["_localId_"],"_gameName_"]}
}
```
Creates a new Lobby with the name
* `_serverId_` The id of the server on which to create the game. (usually `[1,0]`)
* `_gameName_` The name of the game.
* `_localId_` Local Id in the form of `[0,x]` that is used as placeholder until an online id (`[1+,x]`) arrives.

## Get Lobbies
## Join Lobby
## Get Game Fields
## Save Game Field
## Set Map
```
{
    "type":"setMap",
    "receiverId":"_gameId_",
    "senderId":"_playerId_",
    "data":{"mapId":"_mapId_"}
}
```
* `_playerId_` The id of the player taking the action. Will set the field if it is the one who created it.
* `_gameId_` The id of the game for which to set the map.
* `_mapId_` The id of the map that was selected.

## Start Game
```
{
    "type":"startGame",
    "receiverId":"_gameId_",
    "senderId":"_playerId_",
    "data":{}
}
```
* `_playerId_` The id of the player taking the action. Will only start the game if it is the one who created it.
* `_gameId_` The id of the game that should be started.

## Move
```
{
    "type":"move",
    "receiverId":"_gameId_",
    "senderId":"_playerId_",
    "data":{
        "direction":"_direction_ (up,left,rigth,down)"
    }
}
```
Sent if a player wants to move
* `_playerId_` The id of the player moved. Usefull if two players play over one keyboard.
* `_gameId_` The id of the game that is currently played.
* `_direction_` The direction in which to move

## Shoot
```
{
    "type":"shoot",
    "receiverId":"_gameId_",
    "senderId":"_playerId_",
    "data":{}
}
```
* `_playerId_` The id of the player that wants to shot. Usefull if two players play over one keyboard.
* `_gameId_` The id of the game that is currently played.

## Receive Lobbies
## Receive Fields
```
{
    "name":"abc"
}
```
## GameSync
```
{
    "type":"gameSync",
    "data":{
        "field":[[true,false,....]],
        "players":[{"name":"Jon","points":8000,"id":[2551,487456]}]
    }
}
```
Tells the frontend to render a new game field.

## Spawn
```
{
    "coords":[5,9],
    "type":2,
    "id":[2551,487457]
}
```
Valid Types:
* `1` Player
* `2` Shot
* `32` Monster Lvl 1
* `33` Monster Lvl 2
* `34` Monster Lvl 3
* `35` Monster Lvl 4
`0` is `error`

## Move To
## Die
## SetPoints



