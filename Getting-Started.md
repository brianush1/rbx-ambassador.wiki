To get started with Ambassador, put it in ReplicatedStorage, and then make a client script in StarterPlayerScripts:

```lua
local Ambassador = require(game.ReplicatedStorage.Ambassador)

Ambassador:Send("my-ambassador", {
    ClientPrint = function(self, ...)
        print(...)
    end
})
```

And on the server:

```lua
local Ambassador = require(game.ReplicatedStorage.Ambassador)

game.Players.PlayerAdded:Connect(function(player)
    local myAmbassador = Ambassador:Receive("my-ambassador", player)
    
    myAmbassador:ClientPrint("Hello, World!")
end)

game.Players.PlayerRemoving:Connect(function(player)
    Ambassador:Cleanup(player)
end)
```