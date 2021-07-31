Used to listen for player activity.

```lua
...
-- log players joining and leaving

new.PlayerServiceActivityListener("Join", function(Player, timestamp)
	print("New Connection: ", Player.Name, Player.DisplayName, timestamp)
end)

new.PlayerServiceActivityListener("Leave", function(Player, timestamp)
	print("Disconnect: ", Player.Name, Player.DisplayName, timestamp)
end)
```