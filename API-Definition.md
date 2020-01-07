Here you can find a collection of commands you might want to send.

## Create Lobby
## Get Lobbies
## Join Lobby
## Get Game Fields
## Save Game Field
## Set Game Field
## Start Game
## Move
## Shoot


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
    "field":[[true,false,....]],
    "players":[{"name":"Jon","points":8000,"id":[2551,487456]}]
}
```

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
* `2` Monster Lvl 1
* `3` Monster Lvl 2
* `4` Monster Lvl 3
* `5` Monster Lvl 4
`0` is `error`

## Move To
## Die
## SetPoints



