# A major change in this update was that "Remote Nodes" were replaced by "Remote Objects". This change was made due to the maintenance and synchronization of object properties, which is not limited to Nodes.

## The server now treats Remote Objects individually for each player in the room, allowing the server itself to make changes to a single player's object.

### In practice, Remote Objects can only be created by the room authority, or by the server side. After creating an object, the room authority indicates which player will have authority over the object (default is the host).

```gdscript
"""Spawining Objetcts: <Object Unique Alias>, <Object Properties and Update Modes>, <Players who will be notified to create this object.>"""
HRemoteEvent.spawn_remote_object(&"PlayerController", {"position": HRemoteServer.RemoteObject.PropertyUpdateModes.ALWAYS}, players_id_in_room)

"""Setting Authority"""
HRemoteEvent.set_remote_object_authority(&"PlayerController", any_player_id)
```
Do this to receive updates about this object:
```gdscript
HRemoteEvent.party_remote_object_spawnned.connect(func(alias : StringName) -> void:
	HRemoteEvent.update_remote_objects[alias] = instance_object_and_get(alias)
```

```gdscript
HRemoteEvent.party_remote_object_despawnned.connect(func(alias : StringName) -> void:
	HRemoteEvent.update_remote_objects[alias].queue_free()
	HRemoteEvent.update_remote_objects.erase(alias)
```
On the side of the player who has authority over the object, do this:
```gdscript
func _process(_delta : float) -> void:
	HRemoteEvent.update_remote_object_property(name, "position", position)
```

## Make sure which update mode you will use:

```gdscript
enum PropertyUpdateModes {
	ALWAYS,   #RPC_UNRELIABLE MODE (fast)
	ON_CHANGE #RPC_RELIABLE MODE   (slow)
}
```