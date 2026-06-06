local hitbox = script.Parent
local flingPower = 10000
local flingHeight = 50 -- Altura adicional do fling
local debounce = {} -- Evita múltiplos flings no mesmo jogador

local function flingPlayer(hit)
    local humanoidHit = hit.Parent:FindFirstChild("Humanoid")
    
    if humanoidHit and hit.Parent ~= script.Parent.Parent then
        local character = hit.Parent
        local humanoidRootPart = character:FindFirstChild("HumanoidRootPart")
        
        -- Debounce: evita fling múltiplo no mesmo jogador
        if debounce[character] then return end
        debounce[character] = true
        
        if humanoidRootPart then
            local flingDirection = (humanoidRootPart.Position - hitbox.Position).Unit
            
            local bodyVelocity = Instance.new("BodyVelocity")
            bodyVelocity.Velocity = (flingDirection  flingPower) + Vector3.new(0, flingHeight, 0)
            bodyVelocity.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
            bodyVelocity.Parent = humanoidRootPart
            
            game:GetService("Debris"):AddItem(bodyVelocity, 0.15)
        end
        
        -- Remove debounce após 1 segundo
        task.wait(1)
        debounce[character] = nil
    end
end

hitbox.Touched:Connect(flingPlayer)
