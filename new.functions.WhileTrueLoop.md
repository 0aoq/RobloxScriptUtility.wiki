Used to create a `while true do` loop quickly.

```lua
...
local DELAY = 1
new.WhileTrueLoop(DELAY, function()
    print("Hello, world!")
end)
```