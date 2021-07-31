Used to create a new instance object. Similar to `Instance.new`, but it supports a callback to add properties to the object without creating a variable.

```lua
...
new.Instance("Part", service.Workspace, function(self)
	self.BrickColor = BrickColor.new("Really red")
	self.Position = Vector3.new(0, 10, 0)
	self.Material = new.Material("SmoothPlastic")
end)
```