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

The test script below shows how to create a randomly colored part that changes colors.

```lua
-- ./utility
local utility = require(script.Parent.utility.client)
local require, new, service = utility.require, utility.new, utility.service
-- END ./utility

new.Instance("Part", service.Workspace, function(self)
	self.BrickColor = BrickColor.new("Really red")
	self.Position = Vector3.new(0, 10, 0)
	self.Material = new.Material("SmoothPlastic")
	self.Name = "Part" .. new.Seed()
	
	local lastTransparency = 0
	new.WhileTrueLoop(0.5, function()
		new.TweenServiceTween(self, TweenInfo.new(0.4), {
			Color = BrickColor.Random().Color,
			Transparency = lastTransparency
		})
		
		if (lastTransparency == 0) then 
			lastTransparency = 0.2;
		else 
			lastTransparency = 0; end
	end)
end)
```