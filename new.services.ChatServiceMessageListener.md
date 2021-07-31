Used to listen for player messages in the chat.

```lua
...
new.ChatServiceMessageListener(function(Player, msg)
    print(Player, msg)
end)
```