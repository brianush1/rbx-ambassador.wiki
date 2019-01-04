Client:

```lua
local Ambassador = require(game:GetService("ReplicatedStorage").Ambassador)

Ambassador:Send("setLocalTime", function(time) -- any object can be passed, not just tables
    game.Lighting.TimeOfDay = time
end)
```

Server:

```lua
local Ambassador = require(game:GetService("ReplicatedStorage").Ambassador)

game.Players.PlayerAdded:Connect(function(player)
    local success, result = Ambassador:Await("setLocalTime", player) -- Await should be used to fail gracefully if the request times out
    if success then
        result(math.random(0, 24))
    else
        player:Kick(result) -- result stores the ambassador (a function in this case) and the error
    end
end)

game.Players.PlayerRemoving:Connect(function(player)
    Ambassador:Cleanup(player)
end)
```

Result:
* Client:

![Client](http://puu.sh/CiA8G/7a7e468e6e.jpg)

* Server:

![Server](http://puu.sh/CiA9O/af4b7b1173.jpg)