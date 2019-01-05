**Note:** This is only an example and should never be done in an actual game due to latency issues.

Client:

```lua
local Ambassador = require(game:GetService("ReplicatedStorage").Ambassador)
local inputRelay = Ambassador:Receive("inputRelay")
local mouse = game.Players.LocalPlayer:GetMouse()

mouse.KeyDown:Connect(function(key)
    print("Client is sending key", key)
    inputRelay:RelayInput(key)
end)
```

Server:

```lua
local Ambassador = require(game:GetService("ReplicatedStorage").Ambassador)

game.Players.PlayerAdded:Connect(function(player)
    Ambassador:Send("inputRelay", player, {
        RelayInput = function(self, key)
            print("Server received key", key)
        end
    })
end)

game.Players.PlayerRemoving:Connect(function(player)
    Ambassador:Cleanup(player)
end)
```