Below is an example script that uses most/all of the provided modules to perform actions. It is located in ServerScriptService, as well the utility folder.

```lua
-- ./utility
local utility = require(script.Parent.utility.client)
local require, new, service = utility.require, utility.new, utility.service
-- END ./utility

-- local testModule = require({ "*" }, script.Parent.testModule)
-- local testModule = require({ "test", "test2" }, script.Parent.testModule)

local con = new.ChatServiceMessageListener(function(Player, msg)
	print(Player, msg)
end)

-- while loop test

local loop = new.whileTrueLoop(0.1, function()
	print("Hello, world!")
end)

-- activity listeners

new.PlayerServiceActivityListener("Join", function(Player, timestamp)
	print("New Connection: ", Player.Name, Player.DisplayName, timestamp)
end); new.PlayerServiceActivityListener("Leave", function(Player, timestamp)
	print("Disconnect: ", Player.Name, Player.DisplayName, timestamp); end)

-- Remove all objects

wait(1)
loop:Destroy()

wait(9)
con:Disconnect(); print("Removed chat listener!")
```