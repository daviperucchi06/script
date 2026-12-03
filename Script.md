-- PIRUKISX urban_reload v1
-- Solara V3
--
-- F4: minimizar/restaurar painel
-- F5: alternar ESP
-- F6: alternar aim visível
-- Aim visível: segure botão direito
--
-- Silent aim depende de o jogo usar Camera:ViewportPointToRay
-- ou Camera:ScreenPointToRay para construir o tiro.
-- Configurações JSON: workspace/RedlineConfigs no Solara.
-- Ícone: pitoco.png; se o caminho OneDrive falhar, coloque o arquivo
-- na pasta workspace do Solara.

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local HttpService = game:GetService("HttpService")

local LocalPlayer = Players.LocalPlayer
local env = (type(getgenv) == "function" and getgenv()) or _G

if type(env.__PIRUKISX_CLEANUP) == "function" then
    pcall(env.__PIRUKISX_CLEANUP)
end

local defaultConfig = {
    EspEnabled = true,
    EspBoxes = true,
    EspSkeleton = true,
    EspNames = true,
    EspHealth = true,
    EspDistance = true,
    EspTracers = false,
    EspTeamCheck = true,
    EspMaxDistance = 1500,

    EspRainbow = false,
    EspRainbowSpeed = 0.5,
    EspColorR = 235,
    EspColorG = 42,
    EspColorB = 55,

    AimEnabled = true,
    AimShowFov = true,
    AimTeamCheck = true,
    AimVisibleCheck = false,
    AimPart = "Head",
    AimFov = 140,
    AimSmooth = 0,
    AimMaxDistance = 1500,
    AimFovColorR = 235,
    AimFovColorG = 42,
    AimFovColorB = 55,

    SilentEnabled = false,
    SilentUseFOV = true,
    SilentMaxDistance = 350,
    SilentTeamCheck = true,
    SilentWallCheck = false,
    SilentPart = "Head",
    SilentHitChance = 100,
    SilentFOV = 130,
    SilentPrediction = 0,
    SilentFovColorR = 235,
    SilentFovColorG = 42,
    SilentFovColorB = 55,
}

local config = table.clone(defaultConfig)

local running = true
local aimHeld = false
local uiVisible = true
local connections = {}
local drawings = {}
local espObjects = {}
local espErrors = {}
local frameErrorReported = false
local configRefreshers = {}
local tabs = {}
local pages = {}
local activeTab = "ESP"
local silentStatus

local RED = Color3.fromRGB(235, 42, 55)
local DARK_RED = Color3.fromRGB(105, 18, 27)
local PANEL = Color3.fromRGB(15, 16, 19)
local ROW = Color3.fromRGB(29, 30, 36)
local TEXT = Color3.fromRGB(240, 240, 244)
local MUTED = Color3.fromRGB(155, 158, 168)
local GREEN = Color3.fromRGB(110, 220, 145)

local R15_BONES = {
    { "Head", "UpperTorso" },
    { "UpperTorso", "LowerTorso" },

    { "UpperTorso", "LeftUpperArm" },
    { "LeftUpperArm", "LeftLowerArm" },
    { "LeftLowerArm", "LeftHand" },

    { "UpperTorso", "RightUpperArm" },
    { "RightUpperArm", "RightLowerArm" },
    { "RightLowerArm", "RightHand" },

    { "LowerTorso", "LeftUpperLeg" },
    { "LeftUpperLeg", "LeftLowerLeg" },
    { "LeftLowerLeg", "LeftFoot" },

    { "LowerTorso", "RightUpperLeg" },
    { "RightUpperLeg", "RightLowerLeg" },
    { "RightLowerLeg", "RightFoot" },
}

local R6_BONES = {
    { "Head", "Torso" },
    { "Torso", "Left Arm" },
    { "Torso", "Right Arm" },
    { "Torso", "Left Leg" },
    { "Torso", "Right Leg" },
}

local function connect(signal, callback)
    local connection = signal:Connect(callback)
    table.insert(connections, connection)
    return connection
end

local function removeDrawing(drawing)
    if drawing then
        pcall(function()
            drawing:Remove()
        end)
    end
end

local function setDrawingVisible(drawing, visible)
    if drawing then
        pcall(function()
            drawing.Visible = visible
        end)
    end
end

local function hideObjects(objects)
    if not objects then
        return
    end

    for key, value in pairs(objects) do
        if key == "skeletonLines" then
            for _, line in ipairs(value) do
                setDrawingVisible(line, false)
            end
        else
            setDrawingVisible(value, false)
        end
    end
end

local function destroyObjects(objects)
    if not objects then
        return
    end

    for key, value in pairs(objects) do
        if key == "skeletonLines" then
            for _, line in ipairs(value) do
                removeDrawing(line)
            end
        else
            removeDrawing(value)
        end
    end
end

local function cleanup()
    if not running then
        return
    end

    running = false
    aimHeld = false

    local hookState = env.__PIRUKISX_SILENT_HOOK
    if hookState then
        hookState.config = { SilentEnabled = false }
    end

    for _, connection in ipairs(connections) do
        pcall(function()
            connection:Disconnect()
        end)
    end
    table.clear(connections)

    for _, objects in pairs(espObjects) do
        destroyObjects(objects)
    end
    table.clear(espObjects)

    for _, drawing in ipairs(drawings) do
        removeDrawing(drawing)
    end
    table.clear(drawings)

    if env.__PIRUKISX_GUI then
        pcall(function()
            env.__PIRUKISX_GUI:Destroy()
        end)
    end

    env.__PIRUKISX_GUI = nil
    env.__PIRUKISX_CLEANUP = nil
end

env.__PIRUKISX_CLEANUP = cleanup

local function makeDrawing(kind)
    local drawing = Drawing.new(kind)
    drawing.Visible = false
    table.insert(drawings, drawing)
    return drawing
end

local fovCircle = makeDrawing("Circle")
fovCircle.Color = RED
fovCircle.Thickness = 1.5
fovCircle.Filled = false
fovCircle.Transparency = 0.9

local silentFovCircle = makeDrawing("Circle")
silentFovCircle.Color = RED
silentFovCircle.Thickness = 1.5
silentFovCircle.Filled = false
silentFovCircle.Transparency = 0.9

local function rgbColor(r, g, b)
    return Color3.fromRGB(
        math.clamp(math.floor(r + 0.5), 0, 255),
        math.clamp(math.floor(g + 0.5), 0, 255),
        math.clamp(math.floor(b + 0.5), 0, 255)
    )
end

local function getEspColor()
    if config.EspRainbow then
        local speed = math.clamp(config.EspRainbowSpeed, 0.1, 2)
        return Color3.fromHSV((time() * speed) % 1, 1, 1)
    end

    return rgbColor(config.EspColorR, config.EspColorG, config.EspColorB)
end

local function getRoot(character)
    if not character then
        return nil
    end

    return character:FindFirstChild("HumanoidRootPart")
        or character:FindFirstChild("UpperTorso")
        or character:FindFirstChild("Torso")
end

local function getAliveHumanoid(character)
    if not character then
        return nil
    end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if humanoid and humanoid.Health > 0 then
        return humanoid
    end

    return nil
end

local function isSameTeam(player, enabled)
    return enabled
        and LocalPlayer.Team ~= nil
        and player.Team ~= nil
        and player.Team == LocalPlayer.Team
end

local function ensureEspObjects(player)
    if espObjects[player] then
        return espObjects[player]
    end

    local objects = {
        boxOutline = makeDrawing("Square"),
        box = makeDrawing("Square"),
        name = makeDrawing("Text"),
        distance = makeDrawing("Text"),
        healthBack = makeDrawing("Square"),
        healthFill = makeDrawing("Square"),
        headCircle = makeDrawing("Circle"),
        tracer = makeDrawing("Line"),
        skeletonLines = {},
    }

    objects.boxOutline.Color = Color3.fromRGB(0, 0, 0)
    objects.boxOutline.Thickness = 3
    objects.boxOutline.Filled = false

    objects.box.Color = RED
    objects.box.Thickness = 1.5
    objects.box.Filled = false

    objects.name.Color = TEXT
    objects.name.Size = 13
    objects.name.Center = true
    objects.name.Outline = true
    objects.name.OutlineColor = Color3.fromRGB(0, 0, 0)

    objects.distance.Color = TEXT
    objects.distance.Size = 12
    objects.distance.Center = true
    objects.distance.Outline = true
    objects.distance.OutlineColor = Color3.fromRGB(0, 0, 0)

    objects.healthBack.Color = Color3.fromRGB(0, 0, 0)
    objects.healthBack.Filled = true
    objects.healthFill.Filled = true

    objects.headCircle.Color = RED
    objects.headCircle.Thickness = 1.5
    objects.headCircle.Filled = false

    objects.tracer.Color = RED
    objects.tracer.Thickness = 1.5

    for index = 1, #R15_BONES do
        local line = makeDrawing("Line")
        line.Color = RED
        line.Thickness = 1.5
        objects.skeletonLines[index] = line
    end

    espObjects[player] = objects
    return objects
end

local function projectCharacterBounds(camera, character)
    local ok, boxCFrame, boxSize = pcall(function()
        return character:GetBoundingBox()
    end)

    if not ok or not boxCFrame or not boxSize then
        return nil
    end

    local half = boxSize * 0.5
    local minX, minY = math.huge, math.huge
    local maxX, maxY = -math.huge, -math.huge

    for xSign = -1, 1, 2 do
        for ySign = -1, 1, 2 do
            for zSign = -1, 1, 2 do
                local localCorner = Vector3.new(
                    half.X * xSign,
                    half.Y * ySign,
                    half.Z * zSign
                )
                local worldCorner = boxCFrame:PointToWorldSpace(localCorner)
                local projected = camera:WorldToViewportPoint(worldCorner)

                if projected.Z <= 0.05
                    or projected.X ~= projected.X
                    or projected.Y ~= projected.Y
                then
                    return nil
                end

                minX = math.min(minX, projected.X)
                minY = math.min(minY, projected.Y)
                maxX = math.max(maxX, projected.X)
                maxY = math.max(maxY, projected.Y)
            end
        end
    end

    local width = maxX - minX
    local height = maxY - minY

    if width < 2 or height < 4 or width > 3000 or height > 3000 then
        return nil
    end

    local viewport = camera.ViewportSize
    if maxX < 0 or minX > viewport.X or maxY < 0 or minY > viewport.Y then
        return nil
    end

    return minX, minY, maxX, maxY
end

local function updateSkeleton(objects, camera, character, humanoid)
    local bones = humanoid.RigType == Enum.HumanoidRigType.R15 and R15_BONES or R6_BONES
    local lineIndex = 0

    for _, bone in ipairs(bones) do
        lineIndex += 1

        local line = objects.skeletonLines[lineIndex]
        local firstPart = character:FindFirstChild(bone[1])
        local secondPart = character:FindFirstChild(bone[2])

        if firstPart and secondPart
            and firstPart:IsA("BasePart")
            and secondPart:IsA("BasePart")
        then
            local first = camera:WorldToViewportPoint(firstPart.Position)
            local second = camera:WorldToViewportPoint(secondPart.Position)

            if first.Z > 0 and second.Z > 0 then
                line.From = Vector2.new(first.X, first.Y)
                line.To = Vector2.new(second.X, second.Y)
                line.Visible = true
            else
                line.Visible = false
            end
        else
            line.Visible = false
        end
    end

    for index = lineIndex + 1, #objects.skeletonLines do
        objects.skeletonLines[index].Visible = false
    end

    local head = character:FindFirstChild("Head")
    if not head or not head:IsA("BasePart") then
        objects.headCircle.Visible = false
        return
    end

    local center = camera:WorldToViewportPoint(head.Position)
    local edge = camera:WorldToViewportPoint(
        head.Position + camera.CFrame.RightVector * (head.Size.X * 0.5)
    )

    if center.Z <= 0 or edge.Z <= 0 then
        objects.headCircle.Visible = false
        return
    end

    local radius = math.clamp(
        (Vector2.new(center.X, center.Y) - Vector2.new(edge.X, edge.Y)).Magnitude,
        2,
        50
    )

    objects.headCircle.Position = Vector2.new(center.X, center.Y)
    objects.headCircle.Radius = radius
    objects.headCircle.Visible = true
end

local function updateEsp(player, camera, localRoot)
    local objects = ensureEspObjects(player)
    local character = player.Character
    local humanoid = getAliveHumanoid(character)
    local root = getRoot(character)

    if not config.EspEnabled
        or not humanoid
        or not root
        or not localRoot
        or isSameTeam(player, config.EspTeamCheck)
    then
        hideObjects(objects)
        return
    end

    local distance = (root.Position - localRoot.Position).Magnitude
    if distance > config.EspMaxDistance then
        hideObjects(objects)
        return
    end

    local espColor = getEspColor()
    objects.box.Color = espColor
    objects.name.Color = espColor
    objects.distance.Color = espColor
    objects.healthFill.Color = espColor
    objects.headCircle.Color = espColor
    objects.tracer.Color = espColor

    for _, line in ipairs(objects.skeletonLines) do
        line.Color = espColor
    end

    if config.EspSkeleton then
        updateSkeleton(objects, camera, character, humanoid)
    else
        for _, line in ipairs(objects.skeletonLines) do
            line.Visible = false
        end
        objects.headCircle.Visible = false
    end

    local minX, minY, maxX, maxY = projectCharacterBounds(camera, character)
    if not minX then
        hideObjects(objects)
        return
    end

    local localScreen = camera:WorldToViewportPoint(localRoot.Position)
    local targetScreen = camera:WorldToViewportPoint(root.Position)

    objects.tracer.Visible = config.EspTracers
        and localScreen.Z > 0
        and targetScreen.Z > 0

    if objects.tracer.Visible then
        objects.tracer.From = Vector2.new(localScreen.X, localScreen.Y)
        objects.tracer.To = Vector2.new(targetScreen.X, targetScreen.Y)
    end

    local width = maxX - minX
    local height = maxY - minY
    local position = Vector2.new(minX, minY)
    local size = Vector2.new(width, height)

    objects.boxOutline.Visible = config.EspBoxes
    objects.box.Visible = config.EspBoxes
    objects.boxOutline.Position = position
    objects.boxOutline.Size = size
    objects.box.Position = position
    objects.box.Size = size

    objects.name.Visible = config.EspNames
    objects.name.Text = player.DisplayName ~= player.Name
        and (player.DisplayName .. "  @" .. player.Name)
        or player.Name
    objects.name.Position = Vector2.new((minX + maxX) * 0.5, minY - 17)

    objects.distance.Visible = config.EspDistance
    objects.distance.Text = string.format("%d studs", math.floor(distance + 0.5))
    objects.distance.Position = Vector2.new((minX + maxX) * 0.5, maxY + 2)

    local healthRatio = math.clamp(humanoid.Health / math.max(humanoid.MaxHealth, 1), 0, 1)
    objects.healthBack.Visible = config.EspHealth
    objects.healthFill.Visible = config.EspHealth

    if config.EspHealth then
        objects.healthBack.Position = Vector2.new(minX - 7, minY)
        objects.healthBack.Size = Vector2.new(4, height)

        local fillHeight = height * healthRatio
        objects.healthFill.Position = Vector2.new(minX - 6, maxY - fillHeight)
        objects.healthFill.Size = Vector2.new(2, fillHeight)
    end
end

local function getAimPart(character, partName)
    if not character then
        return nil
    end

    if partName == "HumanoidRootPart" then
        return getRoot(character)
    elseif partName == "UpperTorso" then
        return character:FindFirstChild("UpperTorso")
            or character:FindFirstChild("Torso")
    end

    return character:FindFirstChild("Head")
end

local function isVisible(targetPart, targetCharacter)
    local localCharacter = LocalPlayer.Character
    local camera = workspace.CurrentCamera
    if not camera then
        return false
    end

    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = localCharacter and { localCharacter } or {}
    params.IgnoreWater = true

    local origin = camera.CFrame.Position
    local direction = targetPart.Position - origin
    local result = workspace:Raycast(origin, direction, params)

    return result == nil or result.Instance:IsDescendantOf(targetCharacter)
end

local function acquireTarget(settings, camera, center)
    local localCharacter = LocalPlayer.Character
    local localRoot = getRoot(localCharacter)
    if not localRoot then
        return nil
    end

    local bestPart = nil
    local bestScreenDistance = settings.UseFOV and settings.FOV or math.huge

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and not isSameTeam(player, settings.TeamCheck) then
            local character = player.Character
            local humanoid = getAliveHumanoid(character)
            local root = getRoot(character)
            local part = getAimPart(character, settings.Part)

            if humanoid and root and part then
                local worldDistance = (root.Position - localRoot.Position).Magnitude

                if worldDistance <= settings.MaxDistance then
                    local projected = camera:WorldToViewportPoint(part.Position)

                    if projected.Z > 0 then
                        local screenDistance = (
                            Vector2.new(projected.X, projected.Y) - center
                        ).Magnitude

                        local withinFov = not settings.UseFOV
                            or screenDistance <= settings.FOV

                        if withinFov and screenDistance < bestScreenDistance then
                            local visible = not settings.WallCheck
                                or isVisible(part, character)

                            if visible then
                                bestPart = part
                                bestScreenDistance = screenDistance
                            end
                        end
                    end
                end
            end
        end
    end

    return bestPart
end

local function getSilentTarget()
    if not config.SilentEnabled then
        return nil
    end

    if math.random(1, 100) > config.SilentHitChance then
        return nil
    end

    local camera = workspace.CurrentCamera
    if not camera then
        return nil
    end

    return acquireTarget({
        UseFOV = config.SilentUseFOV,
        FOV = config.SilentFOV,
        MaxDistance = config.SilentMaxDistance,
        TeamCheck = config.SilentTeamCheck,
        WallCheck = config.SilentWallCheck,
        Part = config.SilentPart,
    }, camera, camera.ViewportSize * 0.5)
end

local function installSilentHook()
    local existingState = env.__PIRUKISX_SILENT_HOOK

    if existingState and existingState.installed then
        existingState.config = config
        existingState.getTarget = getSilentTarget
        return true, "Hook já instalado."
    end

    if type(getrawmetatable) ~= "function"
        or type(getnamecallmethod) ~= "function"
        or type(setreadonly) ~= "function"
    then
        return false, "API de metatable necessária não está disponível."
    end

    local okMeta, metatable = pcall(getrawmetatable, game)
    if not okMeta or type(metatable) ~= "table" then
        return false, "Não consegui obter a metatable de Instance."
    end

    local originalNamecall = rawget(metatable, "__namecall")
    if type(originalNamecall) ~= "function" then
        return false, "__namecall original inválido."
    end

    local state = {
        installed = false,
        config = config,
        getTarget = getSilentTarget,
        original = originalNamecall,
    }

    local unlocked, unlockError = pcall(setreadonly, metatable, false)
    if not unlocked then
        return false, "Não consegui liberar a metatable: " .. tostring(unlockError)
    end

    local installed, installError = pcall(function()
        metatable.__namecall = function(self, ...)
            local method = getnamecallmethod()
            local isCameraRay = self == workspace.CurrentCamera
                and (method == "ViewportPointToRay" or method == "ScreenPointToRay")

            local calledByExecutor = false
            if type(checkcaller) == "function" then
                pcall(function()
                    calledByExecutor = checkcaller()
                end)
            end

            if not isCameraRay
                or calledByExecutor
                or not state.config
                or not state.config.SilentEnabled
            then
                return state.original(self, ...)
            end

            local originalRay = state.original(self, ...)
            if typeof(originalRay) ~= "Ray" then
                return originalRay
            end

            local target
            local targetOk = pcall(function()
                target = state.getTarget()
            end)

            if not targetOk or not target or not target.Parent then
                return originalRay
            end

            local origin = originalRay.Origin
            local aimPosition = target.Position

            if state.config.SilentPrediction > 0 then
                aimPosition += target.AssemblyLinearVelocity * state.config.SilentPrediction
            end

            local direction = aimPosition - origin
            if direction.Magnitude <= 0.001 then
                return originalRay
            end

            return Ray.new(
                origin,
                direction.Unit * originalRay.Direction.Magnitude
            )
        end
    end)

    pcall(setreadonly, metatable, true)

    if not installed then
        return false, "Falha ao instalar __namecall: " .. tostring(installError)
    end

    state.installed = true
    env.__PIRUKISX_SILENT_HOOK = state
    return true, "Hook instalado."
end

local function isFocused()
    if type(isrbxactive) ~= "function" then
        return true
    end

    local ok, active = pcall(isrbxactive)
    return ok and active == true
end

local function roundPixel(value)
    if value >= 0 then
        return math.floor(value + 0.5)
    end
    return math.ceil(value - 0.5)
end

local function updateAim(camera)
    if not config.AimEnabled or not aimHeld or not isFocused() then
        return
    end

    local center = camera.ViewportSize * 0.5
    local part = acquireTarget({
        UseFOV = true,
        FOV = config.AimFov,
        MaxDistance = config.AimMaxDistance,
        TeamCheck = config.AimTeamCheck,
        WallCheck = config.AimVisibleCheck,
        Part = config.AimPart,
    }, camera, center)

    if not part then
        return
    end

    local projected = camera:WorldToViewportPoint(part.Position)
    if projected.Z <= 0 then
        return
    end

    local delta = Vector2.new(projected.X, projected.Y) - center
    local smooth = math.clamp(config.AimSmooth, 0, 100) / 100
    local amount = 0.005 + ((1 - smooth) ^ 2) * 0.995

    local moveX = roundPixel(delta.X * amount)
    local moveY = roundPixel(delta.Y * amount)

    if moveX ~= 0 or moveY ~= 0 then
        pcall(function()
            Input.MoveMouse(moveX, moveY)
        end)
    end
end

local function updateFrame()
    local camera = workspace.CurrentCamera
    if not camera then
        fovCircle.Visible = false
        silentFovCircle.Visible = false

        for _, objects in pairs(espObjects) do
            hideObjects(objects)
        end

        return
    end

    local center = camera.ViewportSize * 0.5

    fovCircle.Position = center
    fovCircle.Radius = config.AimFov
    fovCircle.Color = rgbColor(
        config.AimFovColorR,
        config.AimFovColorG,
        config.AimFovColorB
    )
    fovCircle.Visible = config.AimEnabled and config.AimShowFov

    silentFovCircle.Position = center
    silentFovCircle.Radius = config.SilentFOV
    silentFovCircle.Color = rgbColor(
        config.SilentFovColorR,
        config.SilentFovColorG,
        config.SilentFovColorB
    )
    silentFovCircle.Visible = config.SilentEnabled and config.SilentUseFOV

    local localCharacter = LocalPlayer.Character
    local localHumanoid = getAliveHumanoid(localCharacter)
    local localRoot = localHumanoid and getRoot(localCharacter) or nil
    local activePlayers = {}

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            activePlayers[player] = true

            local ok, err = pcall(updateEsp, player, camera, localRoot)
            if not ok then
                hideObjects(espObjects[player])

                if not espErrors[player] then
                    warn("[PIRUKISX] ESP falhou para " .. player.Name .. ": " .. tostring(err))
                    espErrors[player] = true
                end
            else
                espErrors[player] = nil
            end
        end
    end

    for player, objects in pairs(espObjects) do
        if player.Parent ~= Players then
            destroyObjects(objects)
            espObjects[player] = nil
            espErrors[player] = nil
        elseif not activePlayers[player] then
            hideObjects(objects)
        end
    end

    updateAim(camera)
end

local function safeUpdateFrame()
    local ok, err = pcall(updateFrame)

    if not ok then
        fovCircle.Visible = false
        silentFovCircle.Visible = false

        for _, objects in pairs(espObjects) do
            hideObjects(objects)
        end

        if not frameErrorReported then
            warn("[PIRUKISX] Loop do ESP interrompido: " .. tostring(err))
            frameErrorReported = true
        end
    else
        frameErrorReported = false
    end
end

connect(RunService.RenderStepped, safeUpdateFrame)

connect(Players.PlayerRemoving, function(player)
    destroyObjects(espObjects[player])
    espObjects[player] = nil
    espErrors[player] = nil
end)

local function makeInstance(className, properties, parent)
    local instance = Instance.new(className)
    for key, value in pairs(properties or {}) do
        instance[key] = value
    end
    instance.Parent = parent
    return instance
end

local function addCorner(instance, radius)
    makeInstance("UICorner", {
        CornerRadius = UDim.new(0, radius or 8),
    }, instance)
end

local function addStroke(instance, color, thickness, transparency)
    makeInstance("UIStroke", {
        Color = color or DARK_RED,
        Thickness = thickness or 1,
        Transparency = transparency or 0,
    }, instance)
end

local function makeLabel(parent, text, size, color, font)
    return makeInstance("TextLabel", {
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = color or TEXT,
        TextSize = size or 13,
        Font = font or Enum.Font.Gotham,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Center,
    }, parent)
end

local function makeButton(parent, text)
    local button = makeInstance("TextButton", {
        AutoButtonColor = false,
        BackgroundColor3 = ROW,
        Text = text,
        TextColor3 = TEXT,
        TextSize = 12,
        Font = Enum.Font.GothamMedium,
    }, parent)
    addCorner(button, 7)
    return button
end

local guiParent
if type(gethui) == "function" then
    local ok, result = pcall(gethui)
    if ok and result then
        guiParent = result
    end
end
guiParent = guiParent or LocalPlayer:WaitForChild("PlayerGui")

local gui = makeInstance("ScreenGui", {
    Name = "PIRUKISX_urban_reload_v1",
    ResetOnSpawn = false,
    IgnoreGuiInset = true,
    DisplayOrder = 9999,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
}, guiParent)
env.__PIRUKISX_GUI = gui

local panel = makeInstance("Frame", {
    Name = "MainPanel",
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new(0.5, 0, 0.5, 0),
    Size = UDim2.fromOffset(460, 540),
    BackgroundColor3 = PANEL,
    BorderSizePixel = 0,
}, gui)
addCorner(panel, 12)
addStroke(panel, DARK_RED, 1.5, 0.05)

local topbar = makeInstance("Frame", {
    Name = "Topbar",
    Size = UDim2.new(1, 0, 0, 54),
    BackgroundColor3 = Color3.fromRGB(20, 20, 24),
    BorderSizePixel = 0,
}, panel)
addCorner(topbar, 12)

makeInstance("Frame", {
    Position = UDim2.new(0, 0, 1, -10),
    Size = UDim2.new(1, 0, 0, 10),
    BackgroundColor3 = Color3.fromRGB(20, 20, 24),
    BorderSizePixel = 0,
}, topbar)

makeInstance("Frame", {
    Position = UDim2.new(0, 0, 1, -2),
    Size = UDim2.new(1, 0, 0, 2),
    BackgroundColor3 = RED,
    BorderSizePixel = 0,
}, topbar)

local title = makeLabel(topbar, "PIRUKISX urban_reload v1", 16, TEXT, Enum.Font.GothamBold)
title.Position = UDim2.fromOffset(16, 0)
title.Size = UDim2.new(1, -115, 1, 0)

local closeButton = makeButton(topbar, "×")
closeButton.Size = UDim2.fromOffset(30, 28)
closeButton.Position = UDim2.new(1, -42, 0, 13)
closeButton.TextSize = 19
closeButton.BackgroundColor3 = Color3.fromRGB(55, 23, 29)

local minimizeButton = makeButton(topbar, "−")
minimizeButton.Size = UDim2.fromOffset(30, 28)
minimizeButton.Position = UDim2.new(1, -78, 0, 13)
minimizeButton.TextSize = 18
minimizeButton.BackgroundColor3 = Color3.fromRGB(55, 23, 29)

local iconAsset
if type(getcustomasset) == "function" then
    for _, path in ipairs({
        "C:\\Users\\davip\\OneDrive\\Imagens\\pitoco.png",
        "pitoco.png",
    }) do
        local ok, result = pcall(getcustomasset, path)
        if ok and type(result) == "string" and result ~= "" then
            iconAsset = result
            break
        end
    end
end

local restoreButton = makeInstance("ImageButton", {
    Name = "PIRUKISXRestore",
    Position = UDim2.new(0, 16, 0, 120),
    Size = UDim2.fromOffset(76, 76),
    BackgroundColor3 = PANEL,
    BorderSizePixel = 0,
    AutoButtonColor = true,
    Image = iconAsset or "",
    ScaleType = Enum.ScaleType.Fit,
    Visible = false,
    ZIndex = 100,
}, gui)
addCorner(restoreButton, 14)
addStroke(restoreButton, RED, 2)

local fallbackIcon = makeLabel(restoreButton, "P", 24, TEXT, Enum.Font.GothamBold)
fallbackIcon.Size = UDim2.fromScale(1, 1)
fallbackIcon.TextXAlignment = Enum.TextXAlignment.Center
fallbackIcon.ZIndex = 101
fallbackIcon.Visible = iconAsset == nil

if not iconAsset then
    warn("[PIRUKISX] pitoco.png não encontrado. Coloque-o no workspace do Solara.")
end

local function setMinimized(minimized)
    uiVisible = not minimized
    panel.Visible = not minimized
    restoreButton.Visible = minimized
end

connect(minimizeButton.Activated, function()
    setMinimized(true)
end)

connect(closeButton.Activated, function()
    setMinimized(true)
end)

connect(restoreButton.Activated, function()
    setMinimized(false)
end)

local tabbar = makeInstance("Frame", {
    Position = UDim2.fromOffset(12, 64),
    Size = UDim2.new(1, -24, 0, 36),
    BackgroundTransparency = 1,
}, panel)

makeInstance("UIListLayout", {
    FillDirection = Enum.FillDirection.Horizontal,
    Padding = UDim.new(0, 8),
    SortOrder = Enum.SortOrder.LayoutOrder,
}, tabbar)

local pageHolder = makeInstance("Frame", {
    Position = UDim2.fromOffset(12, 108),
    Size = UDim2.new(1, -24, 1, -120),
    BackgroundTransparency = 1,
    ClipsDescendants = true,
}, panel)

local function makePage(name)
    local page = makeInstance("ScrollingFrame", {
        Name = name,
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 3,
        ScrollBarImageColor3 = RED,
        CanvasSize = UDim2.new(),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
        Visible = false,
    }, pageHolder)

    makeInstance("UIListLayout", {
        Padding = UDim.new(0, 8),
        SortOrder = Enum.SortOrder.LayoutOrder,
    }, page)

    makeInstance("UIPadding", {
        PaddingTop = UDim.new(0, 2),
        PaddingBottom = UDim.new(0, 10),
        PaddingLeft = UDim.new(0, 2),
        PaddingRight = UDim.new(0, 5),
    }, page)

    pages[name] = page
    return page
end

local function addSection(parent, text)
    local label = makeLabel(parent, text, 11, RED, Enum.Font.GothamBold)
    label.Size = UDim2.new(1, -4, 0, 22)
    return label
end

local function addToggle(parent, labelText, key, description)
    local row = makeInstance("Frame", {
        Size = UDim2.new(1, -4, 0, description and 54 or 44),
        BackgroundColor3 = ROW,
        BorderSizePixel = 0,
    }, parent)
    addCorner(row, 8)

    local label = makeLabel(row, labelText, 13, TEXT, Enum.Font.GothamMedium)
    label.Position = UDim2.fromOffset(12, description and 7 or 0)
    label.Size = UDim2.new(1, -76, 0, description and 20 or 44)

    if description then
        local hint = makeLabel(row, description, 10, MUTED, Enum.Font.Gotham)
        hint.Position = UDim2.fromOffset(12, 29)
        hint.Size = UDim2.new(1, -80, 0, 15)
    end

    local button = makeButton(row, "")
    button.Size = UDim2.fromOffset(42, 24)
    button.Position = UDim2.new(1, -54, 0.5, -12)

    local function refresh()
        local enabled = config[key]
        button.BackgroundColor3 = enabled and DARK_RED or Color3.fromRGB(43, 44, 50)
        button.Text = enabled and "ON" or "OFF"
        button.TextColor3 = enabled and Color3.fromRGB(255, 225, 227) or MUTED
    end

    configRefreshers[key] = refresh
    refresh()

    connect(button.Activated, function()
        config[key] = not config[key]

        if key == "SilentEnabled" and config[key] then
            local ok, message = installSilentHook()
            if not ok then
                config[key] = false
                silentStatus.Text = message
                silentStatus.TextColor3 = RED
            else
                silentStatus.Text = message
                silentStatus.TextColor3 = GREEN
            end
        end

        refresh()
    end)

    return row
end

local function addSlider(parent, labelText, key, minimum, maximum, step, suffix)
    local row = makeInstance("Frame", {
        Size = UDim2.new(1, -4, 0, 62),
        BackgroundColor3 = ROW,
        BorderSizePixel = 0,
    }, parent)
    addCorner(row, 8)

    local label = makeLabel(row, labelText, 12, TEXT, Enum.Font.GothamMedium)
    label.Position = UDim2.fromOffset(12, 6)
    label.Size = UDim2.new(1, -100, 0, 18)

    local valueLabel = makeLabel(row, "", 11, RED, Enum.Font.GothamBold)
    valueLabel.Position = UDim2.new(1, -86, 0, 6)
    valueLabel.Size = UDim2.fromOffset(72, 18)
    valueLabel.TextXAlignment = Enum.TextXAlignment.Right

    local track = makeInstance("TextButton", {
        AutoButtonColor = false,
        Text = "",
        Position = UDim2.fromOffset(12, 38),
        Size = UDim2.new(1, -24, 0, 8),
        BackgroundColor3 = Color3.fromRGB(53, 54, 61),
        BorderSizePixel = 0,
    }, row)
    addCorner(track, 5)

    local fill = makeInstance("Frame", {
        Size = UDim2.new(0, 0, 1, 0),
        BackgroundColor3 = RED,
        BorderSizePixel = 0,
    }, track)
    addCorner(fill, 5)

    local dragging = false

    local function refresh()
        local alpha = math.clamp(
            (config[key] - minimum) / (maximum - minimum),
            0,
            1
        )
        fill.Size = UDim2.new(alpha, 0, 1, 0)
        valueLabel.Text = tostring(config[key]) .. (suffix or "")
    end

    local function setFromX(x)
        local width = math.max(track.AbsoluteSize.X, 1)
        local alpha = math.clamp((x - track.AbsolutePosition.X) / width, 0, 1)
        local raw = minimum + (maximum - minimum) * alpha
        config[key] = math.clamp(
            math.floor((raw - minimum) / step + 0.5) * step + minimum,
            minimum,
            maximum
        )
        refresh()
    end

    configRefreshers[key] = refresh
    refresh()

    connect(track.InputBegan, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            setFromX(input.Position.X)
        end
    end)

    connect(UserInputService.InputChanged, function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
            setFromX(input.Position.X)
        end
    end)

    connect(UserInputService.InputEnded, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)

    return row
end

local function addChoice(parent, labelText, key, choices)
    local row = makeInstance("Frame", {
        Size = UDim2.new(1, -4, 0, 44),
        BackgroundColor3 = ROW,
        BorderSizePixel = 0,
    }, parent)
    addCorner(row, 8)

    local label = makeLabel(row, labelText, 13, TEXT, Enum.Font.GothamMedium)
    label.Position = UDim2.fromOffset(12, 0)
    label.Size = UDim2.new(1, -130, 1, 0)

    local button = makeButton(row, "")
    button.Size = UDim2.fromOffset(112, 28)
    button.Position = UDim2.new(1, -122, 0.5, -14)
    button.BackgroundColor3 = Color3.fromRGB(53, 28, 34)

    local function refresh()
        button.Text = tostring(config[key])
    end

    configRefreshers[key] = refresh
    refresh()

    connect(button.Activated, function()
        local current = table.find(choices, config[key]) or 0
        config[key] = choices[current % #choices + 1]
        refresh()
    end)

    return row
end

local espPage = makePage("ESP")
addSection(espPage, "ESP  /  VISUALS")
addToggle(espPage, "ESP ativado", "EspEnabled")
addToggle(espPage, "Caixas", "EspBoxes")
addToggle(espPage, "Esqueleto", "EspSkeleton", "Linhas nos membros e círculo na cabeça.")
addToggle(espPage, "Nome do jogador", "EspNames")
addToggle(espPage, "Barra de vida", "EspHealth")
addToggle(espPage, "Distância", "EspDistance")
addToggle(espPage, "Linha até jogador", "EspTracers", "Liga sua posição ao alvo.")
addToggle(espPage, "Ignorar aliados", "EspTeamCheck")
addSlider(espPage, "Distância máxima", "EspMaxDistance", 100, 3000, 50, " studs")

addSection(espPage, "COR DO ESP")
addToggle(espPage, "RGB animado", "EspRainbow", "Aplica um ciclo de cores a todos os elementos do ESP.")
addSlider(espPage, "Velocidade RGB", "EspRainbowSpeed", 0.1, 2, 0.1, "x")
addSlider(espPage, "Vermelho", "EspColorR", 0, 255, 1)
addSlider(espPage, "Verde", "EspColorG", 0, 255, 1)
addSlider(espPage, "Azul", "EspColorB", 0, 255, 1)

local aimPage = makePage("AIM")
addSection(aimPage, "AIM  /  CONTROLE")
addToggle(aimPage, "Aim visível", "AimEnabled", "Segure o botão direito para acompanhar.")
addToggle(aimPage, "Círculo de FOV", "AimShowFov")
addToggle(aimPage, "Ignorar aliados", "AimTeamCheck")
addToggle(aimPage, "Checagem de visibilidade", "AimVisibleCheck")
addChoice(aimPage, "Parte do alvo", "AimPart", { "Head", "HumanoidRootPart", "UpperTorso" })
addSlider(aimPage, "FOV", "AimFov", 30, 400, 5, " px")
addSlider(aimPage, "Suavização (0 = instantânea)", "AimSmooth", 0, 100, 1, "%")
addSlider(aimPage, "Distância máxima", "AimMaxDistance", 100, 3000, 50, " studs")

addSection(aimPage, "COR DO FOV")
addSlider(aimPage, "Vermelho", "AimFovColorR", 0, 255, 1)
addSlider(aimPage, "Verde", "AimFovColorG", 0, 255, 1)
addSlider(aimPage, "Azul", "AimFovColorB", 0, 255, 1)

local silentPage = makePage("SILENT")
addSection(silentPage, "SILENT AIM  /  CONFIGURAÇÕES")
addToggle(silentPage, "Silent aim ativado", "SilentEnabled", "Interpreta Camera Rays para selecionar alvo.")
addToggle(silentPage, "Usar FOV", "SilentUseFOV")
addToggle(silentPage, "Ignorar aliados", "SilentTeamCheck")
addToggle(silentPage, "Checagem de parede", "SilentWallCheck")
addChoice(silentPage, "Parte do alvo", "SilentPart", { "Head", "HumanoidRootPart", "UpperTorso" })
addSlider(silentPage, "FOV do silent aim", "SilentFOV", 10, 500, 5, " px")
addSlider(silentPage, "Chance de acerto", "SilentHitChance", 1, 100, 1, "%")
addSlider(silentPage, "Distância máxima", "SilentMaxDistance", 50, 1500, 25, " studs")
addSlider(silentPage, "Predição", "SilentPrediction", 0, 1, 0.01, " s")

addSection(silentPage, "COR DO FOV")
addSlider(silentPage, "Vermelho", "SilentFovColorR", 0, 255, 1)
addSlider(silentPage, "Verde", "SilentFovColorG", 0, 255, 1)
addSlider(silentPage, "Azul", "SilentFovColorB", 0, 255, 1)

silentStatus = makeLabel(silentPage, "Hook: ainda não instalado", 11, MUTED, Enum.Font.Gotham)
silentStatus.Size = UDim2.new(1, -4, 0, 32)
silentStatus.TextWrapped = true

local configPage = makePage("CONFIG")
addSection(configPage, "CONFIG  /  JSON")

local configNameLabel = makeLabel(configPage, "Nome do arquivo (sem extensão)", 12, TEXT, Enum.Font.GothamMedium)
configNameLabel.Size = UDim2.new(1, -4, 0, 22)

local configNameBox = makeInstance("TextBox", {
    ClearTextOnFocus = false,
    Text = "default",
    PlaceholderText = "ex.: minha_config",
    PlaceholderColor3 = MUTED,
    TextColor3 = TEXT,
    TextSize = 13,
    Font = Enum.Font.Gotham,
    TextXAlignment = Enum.TextXAlignment.Left,
    BackgroundColor3 = ROW,
    BorderSizePixel = 0,
    Size = UDim2.new(1, -4, 0, 38),
}, configPage)
addCorner(configNameBox, 8)

makeInstance("UIPadding", {
    PaddingLeft = UDim.new(0, 12),
    PaddingRight = UDim.new(0, 12),
}, configNameBox)

local configActions = makeInstance("Frame", {
    Size = UDim2.new(1, -4, 0, 38),
    BackgroundTransparency = 1,
}, configPage)

makeInstance("UIListLayout", {
    FillDirection = Enum.FillDirection.Horizontal,
    Padding = UDim.new(0, 8),
    SortOrder = Enum.SortOrder.LayoutOrder,
}, configActions)

local saveButton = makeButton(configActions, "Salvar")
saveButton.LayoutOrder = 1
saveButton.Size = UDim2.new(1 / 3, -6, 1, 0)
saveButton.BackgroundColor3 = DARK_RED

local exportButton = makeButton(configActions, "Exportar")
exportButton.LayoutOrder = 2
exportButton.Size = UDim2.new(1 / 3, -6, 1, 0)

local importButton = makeButton(configActions, "Importar")
importButton.LayoutOrder = 3
importButton.Size = UDim2.new(1 / 3, -6, 1, 0)

local configStatus = makeLabel(configPage, "Arquivos: RedlineConfigs/", 11, MUTED, Enum.Font.Gotham)
configStatus.Size = UDim2.new(1, -4, 0, 36)
configStatus.TextWrapped = true

local CONFIG_FOLDER = "RedlineConfigs"
local EXPORT_FOLDER = "RedlineConfigs/exports"

local numericRanges = {
    EspMaxDistance = { 100, 3000 },
    EspRainbowSpeed = { 0.1, 2 },
    EspColorR = { 0, 255 },
    EspColorG = { 0, 255 },
    EspColorB = { 0, 255 },

    AimFov = { 30, 400 },
    AimSmooth = { 0, 100 },
    AimMaxDistance = { 100, 3000 },
    AimFovColorR = { 0, 255 },
    AimFovColorG = { 0, 255 },
    AimFovColorB = { 0, 255 },

    SilentMaxDistance = { 50, 1500 },
    SilentHitChance = { 1, 100 },
    SilentFOV = { 10, 500 },
    SilentPrediction = { 0, 1 },
    SilentFovColorR = { 0, 255 },
    SilentFovColorG = { 0, 255 },
    SilentFovColorB = { 0, 255 },
}

local validPartNames = {
    Head = true,
    HumanoidRootPart = true,
    UpperTorso = true,
}

local function ensureFolder(path)
    if type(isfolder) ~= "function" or type(makefolder) ~= "function" then
        return false, "API de pastas indisponível."
    end

    local ok, exists = pcall(isfolder, path)
    if ok and exists then
        return true
    end

    local created, err = pcall(makefolder, path)
    if not created then
        return false, tostring(err)
    end

    return true
end

local function normalizeConfigName()
    local name = configNameBox.Text:gsub("^%s+", ""):gsub("%s+$", "")
    name = name:gsub("%.json$", "")

    if name == "" then
        return nil, "Digite um nome de arquivo."
    end

    if #name > 40 or not name:match("^[%w_-]+$") then
        return nil, "Use letras, números, _ ou - no nome."
    end

    return name
end

local function configPayload()
    return {
        version = 1,
        settings = table.clone(config),
    }
end

local function writeConfig(path)
    if type(writefile) ~= "function" then
        return false, "API writefile indisponível."
    end

    local encoded, json = pcall(function()
        return HttpService:JSONEncode(configPayload())
    end)
    if not encoded then
        return false, "Falha ao gerar JSON: " .. tostring(json)
    end

    local wrote, err = pcall(writefile, path, json)
    if not wrote then
        return false, "Falha ao gravar arquivo: " .. tostring(err)
    end

    return true
end

local function validateConfig(decoded)
    if type(decoded) ~= "table" then
        return nil, "O JSON não contém uma tabela."
    end

    local source = type(decoded.settings) == "table" and decoded.settings or decoded
    local validated = {}

    for key, defaultValue in pairs(defaultConfig) do
        local value = source[key]

        if value == nil then
            validated[key] = config[key]
        elseif type(value) ~= type(defaultValue) then
            return nil, "Tipo inválido no campo " .. key .. "."
        elseif type(value) == "number" then
            local range = numericRanges[key]

            if value ~= value or value == math.huge or value == -math.huge then
                return nil, "Número inválido no campo " .. key .. "."
            end

            if range and (value < range[1] or value > range[2]) then
                return nil, "Valor fora do limite no campo " .. key .. "."
            end

            validated[key] = value
        elseif key == "AimPart" or key == "SilentPart" then
            if not validPartNames[value] then
                return nil, "Parte inválida no campo " .. key .. "."
            end
            validated[key] = value
        else
            validated[key] = value
        end
    end

    return validated
end

local function refreshConfigUI()
    for _, refresh in pairs(configRefreshers) do
        pcall(refresh)
    end
end

local function saveConfig()
    local name, nameError = normalizeConfigName()
    if not name then
        configStatus.Text = nameError
        configStatus.TextColor3 = RED
        return
    end

    local folderOk, folderError = ensureFolder(CONFIG_FOLDER)
    if not folderOk then
        configStatus.Text = folderError
        configStatus.TextColor3 = RED
        return
    end

    local path = CONFIG_FOLDER .. "/" .. name .. ".json"
    local ok, err = writeConfig(path)
    configStatus.Text = ok and ("Salvo: " .. path) or err
    configStatus.TextColor3 = ok and GREEN or RED
end

local function exportConfig()
    local name, nameError = normalizeConfigName()
    if not name then
        configStatus.Text = nameError
        configStatus.TextColor3 = RED
        return
    end

    local baseOk, baseError = ensureFolder(CONFIG_FOLDER)
    if not baseOk then
        configStatus.Text = baseError
        configStatus.TextColor3 = RED
        return
    end

    local exportOk, exportError = ensureFolder(EXPORT_FOLDER)
    if not exportOk then
        configStatus.Text = exportError
        configStatus.TextColor3 = RED
        return
    end

    local path = EXPORT_FOLDER .. "/" .. name .. "-export.json"
    local ok, err = writeConfig(path)
    configStatus.Text = ok and ("Exportado: " .. path) or err
    configStatus.TextColor3 = ok and GREEN or RED
end

local function importConfig()
    local name, nameError = normalizeConfigName()
    if not name then
        configStatus.Text = nameError
        configStatus.TextColor3 = RED
        return
    end

    if type(isfile) ~= "function" or type(readfile) ~= "function" then
        configStatus.Text = "API de leitura indisponível."
        configStatus.TextColor3 = RED
        return
    end

    local paths = {
        CONFIG_FOLDER .. "/" .. name .. ".json",
        EXPORT_FOLDER .. "/" .. name .. "-export.json",
    }

    local path
    for _, candidate in ipairs(paths) do
        local ok, exists = pcall(isfile, candidate)
        if ok and exists then
            path = candidate
            break
        end
    end

    if not path then
        configStatus.Text = "Config não encontrada."
        configStatus.TextColor3 = RED
        return
    end

    local readOk, raw = pcall(readfile, path)
    if not readOk or type(raw) ~= "string" then
        configStatus.Text = "Falha ao ler: " .. path
        configStatus.TextColor3 = RED
        return
    end

    local decodeOk, decoded = pcall(function()
        return HttpService:JSONDecode(raw)
    end)
    if not decodeOk then
        configStatus.Text = "JSON inválido: " .. tostring(decoded)
        configStatus.TextColor3 = RED
        return
    end

    local validated, validationError = validateConfig(decoded)
    if not validated then
        configStatus.Text = validationError
        configStatus.TextColor3 = RED
        return
    end

    for key, value in pairs(validated) do
        config[key] = value
    end

    refreshConfigUI()

    if config.SilentEnabled then
        local ok, message = installSilentHook()
        silentStatus.Text = message
        silentStatus.TextColor3 = ok and GREEN or RED

        if not ok then
            config.SilentEnabled = false
            refreshConfigUI()
        end
    end

    configStatus.Text = "Importado: " .. path
    configStatus.TextColor3 = GREEN
end

connect(saveButton.Activated, saveConfig)
connect(exportButton.Activated, exportConfig)
connect(importButton.Activated, importConfig)

local function selectTab(name)
    activeTab = name

    for pageName, page in pairs(pages) do
        page.Visible = pageName == name
    end

    for tabName, button in pairs(tabs) do
        local selected = tabName == name
        button.BackgroundColor3 = selected and DARK_RED or ROW
        button.TextColor3 = selected and TEXT or MUTED
    end
end

for index, name in ipairs({ "ESP", "AIM", "SILENT", "CONFIG" }) do
    local button = makeButton(tabbar, name)
    button.LayoutOrder = index
    button.Size = UDim2.new(1 / 4, -6, 1, 0)
    button.TextSize = 10
    button.Font = Enum.Font.GothamBold
    tabs[name] = button

    connect(button.Activated, function()
        selectTab(name)
    end)
end

selectTab(activeTab)

local dragState
connect(topbar.InputBegan, function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragState = {
            pointer = input.Position,
            panel = panel.Position,
        }
    end
end)

connect(UserInputService.InputChanged, function(input)
    if dragState and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragState.pointer
        local start = dragState.panel

        panel.Position = UDim2.new(
            start.X.Scale,
            start.X.Offset + delta.X,
            start.Y.Scale,
            start.Y.Offset + delta.Y
        )
    end
end)

connect(UserInputService.InputEnded, function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragState = nil
    end
end)

connect(UserInputService.InputBegan, function(input, processed)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        aimHeld = true
        return
    end

    if processed then
        return
    end

    if input.KeyCode == Enum.KeyCode.F4 then
        setMinimized(uiVisible)
    elseif input.KeyCode == Enum.KeyCode.F5 then
        config.EspEnabled = not config.EspEnabled
        if configRefreshers.EspEnabled then
            configRefreshers.EspEnabled()
        end
    elseif input.KeyCode == Enum.KeyCode.F6 then
        config.AimEnabled = not config.AimEnabled
        if configRefreshers.AimEnabled then
            configRefreshers.AimEnabled()
        end
    end
end)

connect(UserInputService.InputEnded, function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        aimHeld = false
    end
end)

gui.Enabled = true
