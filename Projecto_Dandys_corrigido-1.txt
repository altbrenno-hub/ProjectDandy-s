-- Projecto Dandy's | Dandy's World v12.2 - ajustes solicitados
-- WindUI | Keyless
-- Observação: valores e nomes de objetos do jogo continuam dependendo da build/runtime.

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local VirtualUser = game:GetService("VirtualUser")
local Lighting = game:GetService("Lighting")
local VirtualInputManager = game:GetService("VirtualInputManager")

local okWindUI, WindUI = pcall(function()
    local source = game:HttpGet("https://raw.githubusercontent.com/Footagesus/WindUI/main/dist/main.lua")
    local factory = loadstring(source)
    if type(factory) ~= "function" then
        error("loadstring retornou nil")
    end
    return factory()
end)
if not okWindUI then
    error("WindUI nao carregou: " .. tostring(WindUI))
end

local G = {}
_G.PD_NoclipEnabled = false

-- Conclusao de maquinas por progresso numerico.
-- nil = nao medido nesta build; nesse caso o progresso numerico nao e usado.
-- Para definir: observe uma maquina concluida e uma incompleta no runtime e
-- leia o NumberValue Progress/Completion da maquina concluida.
local MACHINE_PROGRESS_COMPLETE_AT = nil

-- Esta execucao invalida os loops da execucao anterior.
_G.PD_Generation = (_G.PD_Generation or 0) + 1
local PD_GENERATION = _G.PD_Generation

if _G.PD_Connections then
    for _, connection in ipairs(_G.PD_Connections) do
        pcall(function()
            connection:Disconnect()
        end)
    end
end
_G.PD_Connections = {}
local PD_CONNECTIONS = _G.PD_Connections

local function trackConnection(connection)
    table.insert(PD_CONNECTIONS, connection)
    return connection
end

local function isOwnUI(object)
    local current = object
    for _ = 1, 12 do
        if not current or current == PlayerGui then
            return false
        end

        local name = (current.Name or ""):lower()
        if name:find("windui", 1, true)
            or name:find("projectodandys", 1, true)
            or name:find("pd_flydown", 1, true) then
            return true
        end
        current = current.Parent
    end
    return false
end

local Window = WindUI:CreateWindow({
    Title = "Projecto Dandy's | Dandy's World",
    Icon = "sparkles",
    Author = "Project",
    Folder = "ProjectoDandys",
    Size = UDim2.fromOffset(560, 420),
    Theme = "Dark",
    Background = "rbxassetid://111591862223",
    BackgroundImageTransparency = 0.45,
    Transparent = true,
})

-- Movimento.
local speed = { value = 16, enabled = false }

local function getCharacterParts()
    local character = LocalPlayer.Character
    if not character then
        return nil, nil
    end

    local root = character:FindFirstChild("HumanoidRootPart") or character.PrimaryPart
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    return root, humanoid
end

local function getRootPart(object)
    if not object then
        return nil
    end

    if object:IsA("Model") then
        return object:FindFirstChild("HumanoidRootPart")
            or object.PrimaryPart
            or object:FindFirstChildWhichIsA("BasePart")
    elseif object:IsA("BasePart") then
        return object
    end

    return nil
end

local MainTab = Window:Tab({ Title = "Main", Icon = "home" })
MainTab:Section({ Title = "Movimento e Automacao" })
MainTab:Slider({
    Title = "Walk speed",
    Desc = "Velocidade",
    Step = 1,
    Value = { Min = 0, Max = 100, Default = 16 },
    Callback = function(value)
        speed.value = value
        local _, humanoid = getCharacterParts()
        if humanoid then
            humanoid.WalkSpeed = value
        end
    end,
})
MainTab:Toggle({
    Title = "Aplicar WalkSpeed sempre",
    Value = false,
    Callback = function(value)
        speed.enabled = value
    end,
})

for _, name in ipairs({ "Start Farm", "Auto Capsule", "Auto Skill Check", "Fly", "Anti Void", "Anti-AFK" }) do
    MainTab:Toggle({
        Title = name,
        Value = false,
        Callback = function(value)
            G[name] = value
        end,
    })
end

local ESPTab = Window:Tab({ Title = "ESP", Icon = "eye" })
ESPTab:Section({ Title = "ESP" })
for _, name in ipairs({ "Twisteds", "Generators", "Items", "Players" }) do
    ESPTab:Toggle({
        Title = name,
        Value = false,
        Callback = function(value)
            G["ESP_" .. name] = value
        end,
    })
end

local SettingsTab = Window:Tab({ Title = "Settings", Icon = "settings" })
SettingsTab:Section({ Title = "Visual" })
SettingsTab:Toggle({
    Title = "Fullbright",
    Value = false,
    Callback = function(value)
        G.Fullbright = value
    end,
})
for _, name in ipairs({ "Noclip", "Desativar Texturas", "Aumentar FPS" }) do
    SettingsTab:Toggle({
        Title = name,
        Value = false,
        Callback = function(value)
            G[name] = value
            if name == "Noclip" then
                _G.PD_NoclipEnabled = value
            end
        end,
    })
end
MainTab:Select()

-- ESP.
local highlights = {}
local ESPObjects = {
    { "ESP_Twisteds", { "twisted", "monster" }, Color3.fromRGB(255, 60, 60) },
    { "ESP_Generators", { "generator", "machine", "extractor" }, Color3.fromRGB(60, 180, 255) },
    { "ESP_Items", { "item", "capsule", "pillow", "ichoring" }, Color3.fromRGB(255, 220, 60) },
}

local function setHighlight(object, color)
    local highlight = highlights[object]
    if not highlight or not highlight.Parent then
        highlight = Instance.new("Highlight")
        highlight.Name = "PD_HL"
        highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        highlight.FillTransparency = 0.4
        highlight.OutlineTransparency = 1
        highlight.Parent = object
        highlights[object] = highlight
    end

    highlight.FillColor = color
    highlight.OutlineColor = color
end

task.spawn(function()
    while PD_GENERATION == _G.PD_Generation do
        task.wait(1)
        pcall(function()
            local seen = {}

            if G.ESP_Players then
                for _, player in ipairs(Players:GetPlayers()) do
                    if player ~= LocalPlayer and player.Character then
                        setHighlight(player.Character, Color3.fromRGB(60, 255, 120))
                        seen[player.Character] = true
                    end
                end
            end

            for _, object in ipairs(Workspace:GetDescendants()) do
                if (object:IsA("Model") or object:IsA("BasePart"))
                    and not Players:GetPlayerFromCharacter(object) then
                    local objectName = object.Name:lower()
                    for _, entry in ipairs(ESPObjects) do
                        if G[entry[1]] then
                            for _, keyword in ipairs(entry[2]) do
                                if objectName:find(keyword, 1, true) then
                                    setHighlight(object, entry[3])
                                    seen[object] = true
                                    break
                                end
                            end
                        end
                    end
                end
            end

            for object, highlight in pairs(highlights) do
                if not seen[object] then
                    if highlight then
                        pcall(function()
                            highlight:Destroy()
                        end)
                    end
                    highlights[object] = nil
                end
            end
        end)
    end
end)

-- Helpers de entrada e interface.
local heldE = false

local function setInteractKey(down)
    if heldE == down then
        return
    end

    heldE = down
    pcall(function()
        VirtualInputManager:SendKeyEvent(down, Enum.KeyCode.E, false, game)
    end)
end

local function tapKey(keyCode)
    pcall(function()
        VirtualInputManager:SendKeyEvent(true, keyCode, false, game)
        VirtualInputManager:SendKeyEvent(false, keyCode, false, game)
    end)
end

local function clickAt(position)
    local ok = pcall(function()
        VirtualUser:CaptureController()
        VirtualUser:ClickButton1(position)
    end)
    return ok
end

local function isHUDName(fullName)
    local name = fullName:lower()
    for _, keyword in ipairs({
        "touchgui", "buff", "selection", "catalog",
        "cartoonchannel", "labsintro", "chat",
        "windui", "projectodandys", "pd_flydown",
    }) do
        if name:find(keyword, 1, true) then
            return true
        end
    end
    return false
end

-- Auto Skill Check.
local skillCheckLast = 0

task.spawn(function()
    while PD_GENERATION == _G.PD_Generation do
        task.wait(0.06)
        pcall(function()
            if not G["Auto Skill Check"] then
                return
            end

            local redMarker
            local greenZone

            for _, descendant in ipairs(PlayerGui:GetDescendants()) do
                if descendant:IsA("GuiObject") and descendant.Visible and not isOwnUI(descendant) then
                    local fullName = descendant:GetFullName()
                    if not isHUDName(fullName) then
                        local size = descendant.AbsoluteSize
                        if size.X > 0 and size.Y > 0 then
                            local color
                            if descendant:IsA("Frame") then
                                color = descendant.BackgroundColor3
                            elseif descendant:IsA("ImageLabel") or descendant:IsA("ImageButton") then
                                color = descendant.ImageColor3
                            end

                            if color then
                                local red = color.R * 255
                                local green = color.G * 255
                                local blue = color.B * 255

                                if red > 170 and green < 115 and blue < 115
                                    and size.X <= 28 and size.Y >= 12 then
                                    if not redMarker or size.Y > redMarker.AbsoluteSize.Y then
                                        redMarker = descendant
                                    end
                                elseif (red > 175 and green > 135 and blue < 130)
                                    or (green > 145 and red > 70 and blue < 150) then
                                    if size.X >= 10 and size.Y >= 8 then
                                        if not greenZone or size.X > greenZone.AbsoluteSize.X then
                                            greenZone = descendant
                                        end
                                    end
                                end
                            end
                        end
                    end
                end
            end

            if redMarker and greenZone and tick() - skillCheckLast > 0.2 then
                local markerX = redMarker.AbsolutePosition.X + redMarker.AbsoluteSize.X / 2
                local zoneLeft = greenZone.AbsolutePosition.X
                local zoneRight = zoneLeft + greenZone.AbsoluteSize.X

                if markerX >= zoneLeft - 4 and markerX <= zoneRight + 4 then
                    skillCheckLast = tick()
                    clickAt(Vector2.new(
                        zoneLeft + greenZone.AbsoluteSize.X / 2,
                        greenZone.AbsolutePosition.Y + greenZone.AbsoluteSize.Y / 2
                    ))
                    tapKey(Enum.KeyCode.Space)
                    tapKey(Enum.KeyCode.E)
                end
            end

            if tick() - skillCheckLast > 0.25 then
                local skillKeywords = {
                    "skill", "check", "qte", "press", "timing",
                    "ring", "zone", "window", "aperte", "toque", "pressione",
                }
                local matchedLabel = false

                for _, descendant in ipairs(PlayerGui:GetDescendants()) do
                    if descendant:IsA("GuiObject") and descendant.Visible and not isOwnUI(descendant) then
                        local fullName = descendant:GetFullName()
                        if not isHUDName(fullName) then
                            local text = ""
                            if descendant:IsA("TextLabel") or descendant:IsA("TextButton")
                                or descendant:IsA("TextBox") then
                                text = (descendant.Text or ""):lower()
                            end
                            local objectName = (descendant.Name or ""):lower()
                            local combined = text .. " " .. objectName
                            local matched = false
                            for _, keyword in ipairs(skillKeywords) do
                                if combined:find(keyword, 1, true) then
                                    matched = true
                                    break
                                end
                            end

                            if matched then
                                skillCheckLast = tick()
                                matchedLabel = true
                                if descendant:IsA("TextLabel") then
                                    local camera = Workspace.CurrentCamera
                                    if camera then
                                        local viewport = camera.ViewportSize
                                        clickAt(Vector2.new(viewport.X * 0.5, viewport.Y * 0.82))
                                    end
                                else
                                    if descendant:IsA("GuiButton") then
                                        pcall(function() descendant:Activate() end)
                                    end
                                    local position = descendant.AbsolutePosition
                                    local size = descendant.AbsoluteSize
                                    if size.X > 0 and size.Y > 0 then
                                        clickAt(Vector2.new(position.X + size.X / 2,
                                            position.Y + size.Y / 2))
                                    end
                                end
                                tapKey(Enum.KeyCode.Space)
                                tapKey(Enum.KeyCode.E)
                                break
                            end
                        end
                    end
                end

                if not matchedLabel then
                    for _, descendant in ipairs(PlayerGui:GetDescendants()) do
                        if descendant:IsA("TextLabel") and descendant.Visible then
                            local labelText = (descendant.Text or ""):upper()
                            if labelText:find("PRESS", 1, true)
                                or labelText:find("SKILL", 1, true)
                                or labelText:find("APERTE", 1, true)
                                or labelText:find("PRESSIONE", 1, true) then
                                local camera = Workspace.CurrentCamera
                                if camera then
                                    local viewport = camera.ViewportSize
                                    clickAt(Vector2.new(viewport.X * 0.5, viewport.Y * 0.82))
                                end
                                tapKey(Enum.KeyCode.Space)
                                tapKey(Enum.KeyCode.E)
                                skillCheckLast = tick()
                                break
                            end
                        end
                    end
                end
            end
        end)
    end
end)

-- Farm, cápsulas e fuga para o elevador.
local currentTarget = nil
local currentUntil = 0
local currentSince = 0
local currentFired = 0
local everFired = false
local hidePosition = nil
local hiding = false
local failedUntil = {}
local panicCache = { time = 0, value = false }

local function isPanicActive()
    local now = tick()
    if now - panicCache.time < 0.6 then
        return panicCache.value
    end

    panicCache.time = now
    local found = false

    local function scan(container)
        if found or not container then
            return
        end

        for _, object in ipairs(container:GetDescendants()) do
            local name = object.Name:lower()
            if name:find("panic", 1, true) then
                if object:IsA("BoolValue") and object.Value then
                    found = true
                    return
                elseif object:IsA("StringValue") then
                    local value = object.Value:lower()
                    if value == "true" or value == "active" or value == "panic" then
                        found = true
                        return
                    end
                elseif object:GetAttribute("Active") == true
                    or object:GetAttribute("IsActive") == true then
                    found = true
                    return
                elseif object:IsA("GuiObject") and object.Visible then
                    found = true
                    return
                end
            end
        end
    end

    scan(Workspace)
    if not found then
        scan(game:GetService("ReplicatedStorage"))
    end
    if not found then
        scan(PlayerGui)
    end

    panicCache.value = found
    return found
end

local function fireInteractions(instance)
    if not instance then
        return false
    end

    local fired = false
    local visited = {}

    local function scan(container)
        if not container then
            return
        end

        for _, descendant in ipairs(container:GetDescendants()) do
            if not visited[descendant] then
                visited[descendant] = true

                if descendant:IsA("ProximityPrompt") and descendant.Enabled
                    and type(fireproximityprompt) == "function" then
                    local originalHoldDuration = descendant.HoldDuration
                    local ok = pcall(function()
                        descendant.HoldDuration = 0
                        fireproximityprompt(descendant)
                    end)
                    pcall(function()
                        descendant.HoldDuration = originalHoldDuration
                    end)
                    if ok then
                        fired = true
                    end
                elseif descendant:IsA("ClickDetector")
                    and type(fireclickdetector) == "function" then
                    local ok = pcall(function()
                        fireclickdetector(descendant)
                    end)
                    if ok then
                        fired = true
                    end
                end
            end
        end
    end

    scan(instance)
    if instance.Parent and instance.Parent:IsA("Model") then
        scan(instance.Parent)
    end
    return fired
end

local function findInteractButton()
    for _, descendant in ipairs(PlayerGui:GetDescendants()) do
        if (descendant:IsA("TextButton") or descendant:IsA("ImageButton"))
            and descendant.Visible and not isOwnUI(descendant) then
            local objectName = (descendant.Name or ""):lower()
            local buttonText = descendant:IsA("TextButton")
                and (descendant.Text or ""):lower() or ""
            local combined = objectName .. " " .. buttonText

            local matches = false
            for _, keyword in ipairs({
                "interact", "extract", "use", "fix", "repair", "action",
                "pick", "collect", "research", "capsule",
            }) do
                if combined:find(keyword, 1, true) then
                    matches = true
                    break
                end
            end

            if matches and not combined:find("ability", 1, true)
                and not combined:find("jump", 1, true)
                and not combined:find("sprint", 1, true)
                and not combined:find("emote", 1, true)
                and not combined:find("thumbstick", 1, true) then
                local size = descendant.AbsoluteSize
                if size.X > 20 and size.Y > 20 then
                    return descendant
                end
            end
        end
    end
    return nil
end

local function holdInteract()
    local button = findInteractButton()
    if not button then
        return false
    end

    local position = button.AbsolutePosition
    local size = button.AbsoluteSize
    return clickAt(Vector2.new(position.X + size.X / 2, position.Y + size.Y / 2))
end

local function clickWorldPosition(position)
    local camera = Workspace.CurrentCamera
    if not camera then
        return false
    end

    local screenPosition, onScreen = camera:WorldToViewportPoint(position)
    if onScreen and screenPosition.Z > 0 then
        return clickAt(Vector2.new(screenPosition.X, screenPosition.Y))
    end
    return false
end

local function isMachineCompleted(object)
    local current = object
    for _ = 1, 5 do
        if not current then break end
        for _, attributeName in ipairs({ "Completed", "IsCompleted", "Complete", "IsComplete" }) do
            if current:GetAttribute(attributeName) == true then return true end
        end
        for _, descendant in ipairs(current:GetDescendants()) do
            local name = descendant.Name:lower()
            if name == "completed" or name == "iscompleted" or name == "complete" or name == "iscomplete" then
                if descendant:IsA("BoolValue") and descendant.Value == true then return true end
                if descendant:IsA("NumberValue")
                    and MACHINE_PROGRESS_COMPLETE_AT ~= nil
                    and descendant.Value >= MACHINE_PROGRESS_COMPLETE_AT then
                    return true
                end
            elseif (name == "progress" or name == "completion")
                and descendant:IsA("NumberValue")
                and MACHINE_PROGRESS_COMPLETE_AT ~= nil
                and descendant.Value >= MACHINE_PROGRESS_COMPLETE_AT then
                return true
            end
        end
        current = current.Parent
    end
    return false
end

local function findNearest(patterns, maxDistance, skip, onlyIncompleteMachines)
    local root = getCharacterParts()
    if not root then
        return nil
    end

    local bestPart
    local bestDistance = maxDistance or 600
    local now = tick()

    for _, object in ipairs(Workspace:GetDescendants()) do
        if not Players:GetPlayerFromCharacter(object) then
            local objectName = object.Name:lower()
            local matchesPattern = false
            for _, pattern in ipairs(patterns) do
                if objectName:find(pattern, 1, true) then
                    matchesPattern = true
                    break
                end
            end

            if matchesPattern then
                local part = getRootPart(object)
                if part and part.Parent and not (skip and skip[part] and now < skip[part])
                    and not (onlyIncompleteMachines and isMachineCompleted(object)) then
                    local distance = (part.Position - root.Position).Magnitude
                    if distance < bestDistance then
                        bestPart = part
                        bestDistance = distance
                    end
                end
            end
        end
    end

    return bestPart
end

local function getTwisteds()
    local twisteds = {}

    for _, object in ipairs(Workspace:GetDescendants()) do
        if object:IsA("Model") and not Players:GetPlayerFromCharacter(object) then
            local objectName = object.Name:lower()
            local parentName = object.Parent and object.Parent.Name:lower() or ""
            if objectName:find("twisted", 1, true)
                or objectName:find("monster", 1, true)
                or parentName:find("twisted", 1, true) then
                local part = getRootPart(object)
                if part then
                    twisteds[#twisteds + 1] = part
                end
            end
        end
    end

    return twisteds
end

local function isNearList(list, position, radius)
    for _, part in ipairs(list) do
        if part and part.Parent and (part.Position - position).Magnitude <= radius then
            return true
        end
    end
    return false
end

local function findElevator()
    local root = getCharacterParts()
    if not root then
        return nil
    end

    local bestPart
    local bestDistance = 999

    for _, object in ipairs(Workspace:GetDescendants()) do
        if not Players:GetPlayerFromCharacter(object) then
            local objectName = object.Name:lower()
            if objectName:find("elevator", 1, true)
                and not objectName:find("fake", 1, true) then
                local part

                if object:IsA("Model") then
                    for _, descendant in ipairs(object:GetDescendants()) do
                        if descendant:IsA("BasePart") then
                            local name = descendant.Name:lower()
                            if name:find("platform", 1, true)
                                or name:find("floor", 1, true)
                                or name:find("seat", 1, true)
                                or name:find("base", 1, true) then
                                part = descendant
                                break
                            end
                        end
                    end
                    if not part then
                        part = getRootPart(object)
                    end
                elseif object:IsA("BasePart") then
                    part = object
                end

                if part then
                    local distance = (part.Position - root.Position).Magnitude
                    if distance < bestDistance then
                        bestPart = part
                        bestDistance = distance
                    end
                end
            end
        end
    end

    return bestPart
end

task.spawn(function()
    while PD_GENERATION == _G.PD_Generation do
        task.wait(0.2)
        pcall(function()
            local root, humanoid = getCharacterParts()
            if not root or not humanoid then
                return
            end

            if speed.enabled then
                humanoid.WalkSpeed = speed.value
            end

            local twisteds = getTwisteds()
            local danger = isNearList(twisteds, root.Position, 35) or isPanicActive()

            if danger then
                if not hiding then
                    hidePosition = root.CFrame
                    local elevator = findElevator()
                    if elevator then
                        root.CFrame = CFrame.new(elevator.Position + Vector3.new(0, 2, 0))
                        hiding = true
                    end
                else
                    local elevator = findElevator()
                    if elevator and (elevator.Position - root.Position).Magnitude > 10 then
                        root.CFrame = CFrame.new(elevator.Position + Vector3.new(0, 2, 0))
                    end
                end
                setInteractKey(false)
                return
            elseif hiding then
                if hidePosition then
                    root.CFrame = hidePosition
                end
                hiding = false
                hidePosition = nil
                return
            end

            local target
            local isCapsule = false

            if G["Auto Capsule"] then
                target = findNearest({ "capsule", "research" }, 600, failedUntil)
                if target then
                    isCapsule = true
                end
            end

            if not target and G["Start Farm"] then
                target = findNearest({
                    "machine", "generator", "powerbox", "fusebox",
                    "fixer", "extractor", "repair",
                }, 600, failedUntil, true)
            end

            if target and target.Parent then
                local distance = (target.Position - root.Position).Magnitude

                if currentTarget ~= target or not currentTarget or not currentTarget.Parent then
                    currentTarget = target
                    currentSince = tick()
                    currentFired = tick()
                    everFired = false
                    currentUntil = tick() + 4

                    if isCapsule then
                        root.CFrame = CFrame.new(target.Position)
                    else
                        root.CFrame = CFrame.new(target.Position + Vector3.new(0, 2, 0))
                        local camera = Workspace.CurrentCamera
                        if camera then
                            camera.CFrame = CFrame.new(camera.CFrame.Position, target.Position)
                        end
                    end
                elseif tick() > currentUntil or distance > 20 then
                    currentUntil = tick() + 4
                    if isCapsule then
                        root.CFrame = CFrame.new(target.Position)
                    else
                        root.CFrame = CFrame.new(target.Position + Vector3.new(0, 2, 0))
                    end
                end

                if isCapsule then
                    setInteractKey(true)
                    root.CFrame = CFrame.new(target.Position)
                    local camera = Workspace.CurrentCamera
                    if camera then
                        camera.CFrame = CFrame.new(camera.CFrame.Position, target.Position)
                    end

                    local fired = false
                    if clickWorldPosition(target.Position) then
                        fired = true
                    end
                    if fireInteractions(target) then
                        fired = true
                    end
                    if holdInteract() then
                        fired = true
                    end
                    if fired then
                        currentFired = tick()
                    end

                    if tick() - currentFired > 4 then
                        failedUntil[target] = tick() + 15
                        currentTarget = nil
                        currentSince = 0
                        currentFired = 0
                        everFired = false
                    end
                else
                    if (target.Position - root.Position).Magnitude > 8 then
                        root.CFrame = CFrame.new(target.Position + Vector3.new(0, 2, 0))
                    end

                    setInteractKey(true)
                    local fired = false
                    if clickWorldPosition(target.Position) then fired = true end
                    if fireInteractions(target) then fired = true end
                    if holdInteract() then fired = true end
                    if fired then
                        everFired = true
                        currentFired = tick()
                    end

                    if not everFired and tick() - currentSince > 5 then
                        failedUntil[target] = tick() + 15
                        currentTarget = nil
                        currentSince = 0
                        currentFired = 0
                    end
                end
            else
                currentTarget = nil
                setInteractKey(false)
            end
        end)
    end
end)

-- Fly (LinearVelocity + suporte aos controles mobile).
local flyEnabled = false
local flyAttachment
local flyVelocity
local flyRoot
local flyHumanoid
local oldPlatformStand = false
local flyKeys = {}

local function stopFly()
    if flyHumanoid and flyHumanoid.Parent then
        flyHumanoid.PlatformStand = oldPlatformStand
    end

    if flyVelocity then
        pcall(function()
            flyVelocity:Destroy()
        end)
    end
    if flyAttachment then
        pcall(function()
            flyAttachment:Destroy()
        end)
    end

    flyEnabled = false
    flyVelocity = nil
    flyAttachment = nil
    flyRoot = nil
    flyHumanoid = nil
end

local flyInput = _G.PD_FlyInput or {}
_G.PD_FlyInput = flyInput
flyInput.jumpHeld = false
flyInput.descendHeld = false
flyInput.mouseJumpHeld = false
flyInput.mouseDescHeld = false
flyInput.jumpLastTouch = 0
flyInput.descLastTouch = 0

local downGui = PlayerGui:FindFirstChild("PD_FlyDown") or Instance.new("ScreenGui")
downGui.Name = "PD_FlyDown"
downGui.ResetOnSpawn = false
downGui.DisplayOrder = 999
downGui.Parent = PlayerGui

local downButton = downGui:FindFirstChild("Btn") or Instance.new("TextButton")
downButton.Name = "Btn"
downButton.Size = UDim2.new(0, 56, 0, 56)
downButton.Position = UDim2.new(0.5, -28, 1, -180)
downButton.Text = "▼"
downButton.TextSize = 26
downButton.Font = Enum.Font.GothamBold
downButton.TextColor3 = Color3.fromRGB(255, 255, 255)
downButton.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
downButton.BackgroundTransparency = 0.3
downButton.BorderSizePixel = 0
downButton.Active = true
downButton.ZIndex = 10
downButton.Visible = false
downButton.Parent = downGui

if not downButton:FindFirstChildOfClass("UICorner") then
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 12)
    corner.Parent = downButton
end

local function getJumpButton()
    local touchGui = PlayerGui:FindFirstChild("TouchGui")
    local touchControlFrame = touchGui and touchGui:FindFirstChild("TouchControlFrame")
    if not touchControlFrame then
        return nil
    end

    local jumpButton = touchControlFrame:FindFirstChild("JumpButton")
    if jumpButton and jumpButton:IsA("GuiButton") then
        return jumpButton
    end

    for _, child in ipairs(touchControlFrame:GetChildren()) do
        if child:IsA("GuiButton") and child.Name:lower():find("jump", 1, true) then
            return child
        end
    end

    return nil
end

local function isInsideGui(object, position)
    if not object or not object.Visible then
        return false
    end

    local absolutePosition = object.AbsolutePosition
    local absoluteSize = object.AbsoluteSize
    if absoluteSize.X <= 0 or absoluteSize.Y <= 0 then
        return false
    end

    local padding = 8
    return position.X >= absolutePosition.X - padding
        and position.X <= absolutePosition.X + absoluteSize.X + padding
        and position.Y >= absolutePosition.Y - padding
        and position.Y <= absolutePosition.Y + absoluteSize.Y + padding
end

-- Recria somente os listeners de entrada registrados por esta versão.
if _G.PD_FlyInputConnections then
    for _, connection in ipairs(_G.PD_FlyInputConnections) do
        pcall(function()
            connection:Disconnect()
        end)
    end
end
local flyInputConnections = {}
_G.PD_FlyInputConnections = flyInputConnections

local touchKinds = {}
local touchPositions = {}

local function recomputeFlyTouch()
    local jumpButton = getJumpButton()
    local anyJump = false
    local anyDescend = false

    for inputObject, kind in pairs(touchKinds) do
        local position = touchPositions[inputObject]
        if position then
            if kind == "jump" and jumpButton and isInsideGui(jumpButton, position) then
                anyJump = true
            elseif kind == "descend" and isInsideGui(downButton, position) then
                anyDescend = true
            end
        end
    end

    flyInput.jumpHeld = anyJump or flyInput.mouseJumpHeld
    flyInput.descendHeld = anyDescend or flyInput.mouseDescHeld

    local now = tick()
    if anyJump then
        flyInput.jumpLastTouch = now
    end
    if anyDescend then
        flyInput.descLastTouch = now
    end
end

table.insert(flyInputConnections, UserInputService.TouchStarted:Connect(function(inputObject)
    -- Não descartar gameProcessedEvent: botões GUI normalmente já consomem o toque.
    local jumpButton = getJumpButton()
    if jumpButton and isInsideGui(jumpButton, inputObject.Position) then
        touchKinds[inputObject] = "jump"
        touchPositions[inputObject] = inputObject.Position
    elseif isInsideGui(downButton, inputObject.Position) then
        touchKinds[inputObject] = "descend"
        touchPositions[inputObject] = inputObject.Position
    end
    recomputeFlyTouch()
end))

table.insert(flyInputConnections, UserInputService.TouchMoved:Connect(function(inputObject)
    if touchKinds[inputObject] then
        touchPositions[inputObject] = inputObject.Position
        recomputeFlyTouch()
    end
end))

table.insert(flyInputConnections, UserInputService.TouchEnded:Connect(function(inputObject)
    touchKinds[inputObject] = nil
    touchPositions[inputObject] = nil
    recomputeFlyTouch()
end))

table.insert(flyInputConnections, UserInputService.InputBegan:Connect(function(inputObject, gameProcessed)
    if inputObject.UserInputType == Enum.UserInputType.MouseButton1 then
        local jumpButton = getJumpButton()
        if jumpButton and isInsideGui(jumpButton, inputObject.Position) then
            flyInput.mouseJumpHeld = true
        end
        if isInsideGui(downButton, inputObject.Position) then
            flyInput.mouseDescHeld = true
        end
        recomputeFlyTouch()
    elseif not gameProcessed and inputObject.KeyCode then
        flyKeys[inputObject.KeyCode] = true
    end
end))

table.insert(flyInputConnections, UserInputService.InputEnded:Connect(function(inputObject)
    if inputObject.UserInputType == Enum.UserInputType.MouseButton1 then
        flyInput.mouseJumpHeld = false
        flyInput.mouseDescHeld = false
        recomputeFlyTouch()
    end
    if inputObject.KeyCode then
        flyKeys[inputObject.KeyCode] = nil
    end
end))

table.insert(flyInputConnections, UserInputService.WindowFocusReleased:Connect(function()
    table.clear(flyKeys)
    flyInput.mouseJumpHeld = false
    flyInput.mouseDescHeld = false
    flyInput.jumpHeld = false
    flyInput.descendHeld = false
    table.clear(touchKinds)
    table.clear(touchPositions)
end))

task.spawn(function()
    while PD_GENERATION == _G.PD_Generation do
        task.wait(0.1)
        pcall(function()
            local jumpButton = getJumpButton()
            local anyJump = false
            local anyDescend = false

            for _, touch in ipairs(UserInputService:GetTouches()) do
                if jumpButton and isInsideGui(jumpButton, touch.Position) then
                    anyJump = true
                end
                if isInsideGui(downButton, touch.Position) then
                    anyDescend = true
                end
            end

            local now = tick()
            if flyInput.jumpHeld and not flyInput.mouseJumpHeld
                and ((not anyJump and now - flyInput.jumpLastTouch > 0.4)
                    or now - flyInput.jumpLastTouch > 1.2) then
                flyInput.jumpHeld = false
            end
            if flyInput.descendHeld and not flyInput.mouseDescHeld
                and ((not anyDescend and now - flyInput.descLastTouch > 0.4)
                    or now - flyInput.descLastTouch > 1.2) then
                flyInput.descendHeld = false
            end

            downButton.Visible = G.Fly == true
        end)
    end
end)

trackConnection(LocalPlayer.CharacterAdded:Connect(function()
    stopFly()
    flyInput.jumpHeld = false
    flyInput.descendHeld = false
    flyInput.mouseJumpHeld = false
    flyInput.mouseDescHeld = false
    table.clear(flyKeys)
end))

trackConnection(RunService.Heartbeat:Connect(function()
    pcall(function()
        local character = LocalPlayer.Character
        if not character then
            if not G.Fly and flyEnabled then
                stopFly()
            end
            return
        end

        local root = character:FindFirstChild("HumanoidRootPart") or character.PrimaryPart
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if not root or not humanoid then
            return
        end

        if G.Fly then
            if not flyEnabled or not flyVelocity or not flyVelocity.Parent
                or not flyAttachment or not flyAttachment.Parent or flyRoot ~= root then
                stopFly()
                flyEnabled = true
                flyRoot = root
                flyHumanoid = humanoid
                oldPlatformStand = humanoid.PlatformStand
                humanoid.PlatformStand = true

                flyAttachment = Instance.new("Attachment")
                flyAttachment.Name = "PD_FlyAtt"
                flyAttachment.Position = Vector3.zero
                flyAttachment.Parent = root

                flyVelocity = Instance.new("LinearVelocity")
                flyVelocity.Name = "PD_FlyLV"
                flyVelocity.Attachment0 = flyAttachment
                flyVelocity.MaxForce = 1000000 -- MaxForce é number, não Vector3.
                flyVelocity.VectorVelocity = Vector3.zero
                flyVelocity.RelativeTo = Enum.ActuatorRelativeTo.World
                flyVelocity.Parent = root
            end

            local camera = Workspace.CurrentCamera
            if not camera or not flyVelocity then
                return
            end

            local cameraCFrame = camera.CFrame
            local forward = Vector3.new(cameraCFrame.LookVector.X, 0, cameraCFrame.LookVector.Z)
            local right = Vector3.new(cameraCFrame.RightVector.X, 0, cameraCFrame.RightVector.Z)

            if forward.Magnitude < 0.01 and right.Magnitude > 0.01 then
                forward = Vector3.new(0, 1, 0):Cross(right.Unit)
            end
            if forward.Magnitude > 0.01 then
                forward = forward.Unit
            end
            if right.Magnitude < 0.01 and forward.Magnitude > 0.01 then
                right = Vector3.new(-forward.Z, 0, forward.X)
            elseif right.Magnitude > 0.01 then
                right = right.Unit
            end

            local movement = Vector3.zero
            local touchGui = PlayerGui:FindFirstChild("TouchGui")
            local touchControlFrame = touchGui and touchGui:FindFirstChild("TouchControlFrame")
            local dynamicThumbstick = touchControlFrame
                and touchControlFrame:FindFirstChild("DynamicThumbstickFrame")

            if dynamicThumbstick then
                local middle = dynamicThumbstick:FindFirstChild("ThumbstickMiddle")
                    or dynamicThumbstick:FindFirstChildWhichIsA("ImageLabel")
                if middle then
                    local deltaX = (middle.AbsolutePosition.X + middle.AbsoluteSize.X / 2)
                        - (dynamicThumbstick.AbsolutePosition.X + dynamicThumbstick.AbsoluteSize.X / 2)
                    local deltaY = (middle.AbsolutePosition.Y + middle.AbsoluteSize.Y / 2)
                        - (dynamicThumbstick.AbsolutePosition.Y + dynamicThumbstick.AbsoluteSize.Y / 2)
                    local maxDistance = math.max(
                        dynamicThumbstick.AbsoluteSize.X,
                        dynamicThumbstick.AbsoluteSize.Y
                    ) / 2

                    if maxDistance > 0 then
                        local touchX = math.clamp(deltaX / maxDistance, -1, 1)
                        local touchY = math.clamp(deltaY / maxDistance, -1, 1)
                        if math.abs(touchX) > 0.12 or math.abs(touchY) > 0.12 then
                            movement += forward * -touchY + right * touchX
                        end
                    end
                end
            end

            if flyKeys[Enum.KeyCode.W] then movement += forward end
            if flyKeys[Enum.KeyCode.S] then movement -= forward end
            if flyKeys[Enum.KeyCode.A] then movement -= right end
            if flyKeys[Enum.KeyCode.D] then movement += right end
            if movement.Magnitude > 1 then
                movement = movement.Unit
            end

            local vertical = 0
            if flyKeys[Enum.KeyCode.Space] or flyInput.jumpHeld then
                vertical += 1
            end
            if flyKeys[Enum.KeyCode.LeftShift] or flyInput.descendHeld then
                vertical -= 1
            end
            vertical = math.clamp(vertical, -1, 1)

            flyVelocity.VectorVelocity = movement * 60 + Vector3.new(0, vertical * 60, 0)
        elseif flyEnabled then
            stopFly()
        end
    end)
end))

-- Noclip, Anti Void e Anti-AFK.
local noclipOriginal = {}

trackConnection(LocalPlayer.CharacterAdded:Connect(function()
    table.clear(noclipOriginal)
end))

local function applyNoclip()
    if not _G.PD_NoclipEnabled then
        return
    end

    local character = LocalPlayer.Character
    if not character then
        return
    end

    for _, descendant in ipairs(character:GetDescendants()) do
        if descendant:IsA("BasePart") then
            if noclipOriginal[descendant] == nil then
                noclipOriginal[descendant] = descendant.CanCollide
            end
            descendant.CanCollide = false
        end
    end
end

local function restoreNoclip()
    for part, originalValue in pairs(noclipOriginal) do
        if part and part.Parent then
            pcall(function()
                part.CanCollide = originalValue
            end)
        end
        noclipOriginal[part] = nil
    end
end

trackConnection(RunService.Stepped:Connect(function()
    pcall(function()
        if _G.PD_NoclipEnabled then
            applyNoclip()
        elseif next(noclipOriginal) ~= nil then
            restoreNoclip()
        end
    end)
end))

trackConnection(RunService.Heartbeat:Connect(function()
    pcall(function()
        local root = getCharacterParts()
        if not root then
            return
        end

        if G["Anti Void"] and root.Position.Y < -50 then
            root.CFrame = root.CFrame + Vector3.new(0, 100, 0)
        end
    end)
end))

if type(hookmetamethod) == "function" and not _G.PD_NoclipHookInstalled then
    _G.PD_NoclipHookInstalled = true
    pcall(function()
        local oldNewIndex
        oldNewIndex = hookmetamethod(game, "__newindex", function(self, property, value)
            if _G.PD_NoclipEnabled and property == "CanCollide" and value == true then
                local ok, isBasePart = pcall(function()
                    return self:IsA("BasePart")
                end)
                local character = LocalPlayer.Character
                if ok and isBasePart and character and self:IsDescendantOf(character) then
                    return
                end
            end
            return oldNewIndex(self, property, value)
        end)
    end)
end

task.spawn(function()
    while PD_GENERATION == _G.PD_Generation do
        task.wait(15)
        if G["Anti-AFK"] then
            pcall(function()
                VirtualUser:CaptureController()
                VirtualUser:ClickButton2(Vector2.new())
            end)
        end
    end
end)

-- Visuais: guarda e restaura os valores originais ao desligar.
local originalLighting = {
    Brightness = Lighting.Brightness,
    ClockTime = Lighting.ClockTime,
    Ambient = Lighting.Ambient,
    FogEnd = Lighting.FogEnd,
    GlobalShadows = Lighting.GlobalShadows,
}
local originalTextureProperties = setmetatable({}, { __mode = "k" })

local function setTextureProperty(instance, property, replacement)
    local ok, original = pcall(function() return instance[property] end)
    if not ok then return end
    local saved = originalTextureProperties[instance]
    if not saved then saved = {}; originalTextureProperties[instance] = saved end
    if saved[property] == nil then saved[property] = original end
    pcall(function() instance[property] = replacement end)
end

local function restoreTextureProperties()
    for instance, properties in pairs(originalTextureProperties) do
        if instance and instance.Parent then
            for property, original in pairs(properties) do
                pcall(function() instance[property] = original end)
            end
        end
        originalTextureProperties[instance] = nil
    end
end

local function updateVisuals()
    local fullbright = G.Fullbright == true
    local increaseFPS = G["Aumentar FPS"] == true
    local hideTextures = G["Desativar Texturas"] == true or increaseFPS

    if fullbright then
        Lighting.Brightness = 2
        Lighting.ClockTime = 14
        Lighting.Ambient = Color3.fromRGB(180, 180, 180)
    else
        Lighting.Brightness = originalLighting.Brightness
        Lighting.ClockTime = originalLighting.ClockTime
        Lighting.Ambient = originalLighting.Ambient
    end

    if increaseFPS then
        Lighting.GlobalShadows = false
        Lighting.FogEnd = 500
    else
        Lighting.GlobalShadows = originalLighting.GlobalShadows
        Lighting.FogEnd = fullbright and 100000 or originalLighting.FogEnd
    end

    if hideTextures then
        for _, descendant in ipairs(Workspace:GetDescendants()) do
            if descendant:IsA("Decal") or descendant:IsA("Texture") then
                setTextureProperty(descendant, "Transparency", 1)
            elseif descendant:IsA("MeshPart") then
                setTextureProperty(descendant, "TextureID", "")
            elseif descendant:IsA("SpecialMesh") then
                setTextureProperty(descendant, "TextureId", "")
            elseif descendant:IsA("SurfaceAppearance") then
                setTextureProperty(descendant, "ColorMap", "")
                setTextureProperty(descendant, "MetalnessMap", "")
                setTextureProperty(descendant, "NormalMap", "")
                setTextureProperty(descendant, "RoughnessMap", "")
            elseif descendant:IsA("ParticleEmitter") or descendant:IsA("Trail")
                or descendant:IsA("Beam") then
                setTextureProperty(descendant, "Texture", "")
            end
        end
    else
        restoreTextureProperties()
    end
end

task.spawn(function()
    while PD_GENERATION == _G.PD_Generation do
        task.wait(1)
        pcall(updateVisuals)
    end
end)

print("Projecto Dandy's | Dandy's World v12.2 carregado!")
