## Version 2.0 was made from scratch so that the developer could have control over the server itself, in addition to bringing more robust and secure room customization.

_Note: Version 2.0 is still in its development phase and there may be future changes._

# Setup Your Server

The workflow in Humble is done using its main Singletons which are:
`HRemoteServer`_[Server Side]_ or `HRemoteEvent`_[Client Side]_

**Start a server using the function:**
`HRemoteServer.open_server(<port:int>, <max_connections:int=4095>)`

### The next step will be to configure the rooms and authentications through the server callbacks.

```gdscript
"""
_preconfig_party_callback -> Callback for when a client wants to create a room. 
_connection_auth_callback -> Callback for when a client wants to connect to a room.

Note: These callbacks need to return a "true/false" value to validate the client's request.

"""
HRemoteServer._preconfig_party_callback = func(party : HRemoteServer.PartyStream, options : Dictionary) -> bool:
	party.max_connections = 5 #	0 to unlimited connections
	party.set_meta("blacklist", PackedInt32Array([]))
		
	if options.has("party_name") and options.party_name is String:
		party.filters["search_name"] = options.party_name
		
	if options.has("max_players") and options.max_players is int and options.max_players > 0 and options.max_players < 6:
		party.max_connections = options.max_players
		
	if options.has("secret_password") and options.secret_password is String:
		party.set_meta("password", options.secret_password)
		
	if options.has("game_mode") and options.game_mode is int:
		party.set_meta("mode", options.game_mode)
		party.filters["search_mode"] = options.game_mode
		
	return true
	
HRemoteServer._connection_auth_callback = func(party : HRemoteServer.PartyStream, peer : int, data_auth : Variant) -> bool:
	if party.has_meta("blacklist") and party.get_meta("blacklist").has(peer):
		return false
		
	if party.has_meta("password") and party.get_meta("password") == data_auth:
		return true
		
	return false
```

