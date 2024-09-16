**It's important to remember that the Humble server's multiplayer API is separate from the client. This means that both can run on the same Godot instance.**

**The process of connecting to a server is simple and straightforward:**

`HRemoteEvent.join_server(<address:String>, <port:int>)`

## Humble responds to client requests through signals:

```gdscript
signal party_created(party_id : int)
signal party_connected()
signal party_disconnected(reason : HRemoteServer.NetworkReasons)
signal party_connection_error(reason : HRemoteServer.NetworkReasons)
signal party_other_connection_connected(peer : int)
signal party_other_connection_disconnected(peer : int, reason : HRemoteServer.NetworkReasons)
```

A simple example of how to deal with these signals to know how to behave in a room:

```gdscript
	HRemoteEvent.party_created.connect(func(id):
		Globals.current_party = id
		HRemoteEvent.connect_party(id, "secret123")
	)

	HRemoteEvent.party_connection_error.connect(func(reason : HRemoteServer.NetworkReasons):
		print('Error on connect party: %s' % reason))
	
	HRemoteEvent.party_connected.connect(func():
		get_tree().change_scene_to_file("game_scene.tscn")
	)
	
	HRemoteEvent.party_disconnected.connect(func(reason : HRemoteServer.NetworkReasons):
		Globals.current_party = 0
		get_tree().change_scene_to_file("menu_scene.tscn")
	)
```

If the client wants to create their own room, they can use the function: `HRemoteEvent.start_party(<is_public:bool>, <options:Dictionary={}>)`
```gdscript
HRemoteEvent.start_party(true, {
	"max_players": 10,
	"secret_password": "secret123",
	"party_name": "My Party",
	"game_mode": 0,
})
```

If the client wants to search for public rooms: `HRemoteEvent.get_available_party()` and wait for the response by signal:
```gdscript
var rooms = await HRemoteEvent.available_party_informations
```