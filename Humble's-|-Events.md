# Rooms support event calling that can be used to control the session.

## Events are called by the room authority and can be broadcast to all or some players.

## Sending events:

```gdscript
HRemoteEvent.send_event("Hello, Players!")
```

## Sending to a specific player:

```gdscript
HRemoteEvent.send_event({
    "type": HRemoteServer.NetworkEventTypes.SEND_MESSAGE,
    "target": <peer_id>,
    "message": "Hello, Player!"
})
```
### Here are some examples of standard events that can be broadcast to control the session:
```gdscript
MANAGE_CONNECTIONS //Dictionary Params: "type": NetworkEventTypes, "refuse": bool (refuse new connections)
KICK_CONNECTION //Dictionary Params: "type": NetworkEventTypes, "target": int (kick a player from room)
SEND_MESSAGE //Dictionary Params: "type": NetworkEventTypes, "target": int, "message": Variant (send a message to a player)
```
### For players in the room to receive an event:
```gdscript

func _on_room_event(peer : int, event : Variant) -> void:
    return

HRemoteEvent.party_received_event.connect(_on_room_event)
```