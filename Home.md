Roblox Script Utility is a basic set of module scripts for Roblox that aims at making certain tasks that are just normally annoying to set up, very easy and simple to create and maintain.

The utility module can be called easily by just requiring the main client, and loading the resources needed from it.

```lua
-- ./utility
local utility = require(game:GetService("ServerScriptService").modules.utility.client)
local require, new = utility.require, utility.new
-- END ./utility
```

Or you can require each module you plan to use individually.

```lua
-- ./utility
local PATH_TO_UTILITY = game:GetService("ServerScriptService").modules.utility
local require = require(PATH_TO_UTILITY.loader)
local new = require(PATH_TO_UTILITY.new.main)
-- END ./utility
```

### Note
This is a WIP test of Roblox Script Utility, and full documentation is coming soon!