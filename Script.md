-- PIRUKISX urban_reload v1
-- Solara V3
--
-- F4: minimizar/restaurar painel
-- F5: alternar ESP
-- F6: alternar aim visível
-- Aim visível: segure botão direito
--
-- Configurações JSON: workspace/RedlineConfigs no Solara.
-- Ícone: pitoco.png; se o caminho OneDrive falhar, coloque o arquivo
-- na pasta workspace do Solara.

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local HttpService = game:GetService("HttpService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer

local function resolveFireRemote()
    local remotes = ReplicatedStorage:FindFirstChild("Remotes")
    return remotes and remotes:FindFirstChild("Fire") or nil
end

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
    EspTracers = true,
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
    AimFovRainbow = false,
    AimFovRainbowSpeed = 0.5,
    AimFovThickness = 1.5,

    SilentEnabled = true,
    SilentUseFov = true,
    SilentShowFov = true,
    SilentTeamCheck = true,
    SilentVisibleCheck = false,
    SilentIncludeDummies = true,
    SilentPart = "Head",
    SilentFov = 140,
    SilentMaxDistance = 1500,
    SilentFovColorR = 235,
    SilentFovColorG = 42,
    SilentFovColorB = 55,
    SilentFovRainbow = false,
    SilentFovRainbowSpeed = 0.5,
    SilentFovThickness = 1.5,

    EspSkeletonThickness = 1.5,
    EspBoxThickness = 1.5,
    EspTracerThickness = 1.5,
    SpinbotEnabled = false,
    SpinbotSpeed = 720,
    SpinbotReverse = false,
    SpinbotJitter = false,
    SpinbotJitterAmount = 25,
    NoRecoilEnabled = false,
}

local config = table.clone(defaultConfig)

local running = true
local aimHeld = false
local lastPrimaryClick = -math.huge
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
local refreshPreviewVisuals
local stopSpinbot
local noRecoilClientState
local noRecoilStatus
local silentAimStatus
local aimStatus
local aimTargetPart
local aimInputErrorReported = false
local noRecoilBound = false
local noRecoilLoading = false
local spinbotState = {
    character = nil,
    humanoid = nil,
    autoRotate = nil,
    angle = 0,
    jitterElapsed = 0,
    jitterScale = 1,
}

local RED = Color3.fromRGB(39, 184, 238)
local DARK_RED = Color3.fromRGB(27, 105, 138)
local PANEL = Color3.fromRGB(14, 15, 19)
local ROW = Color3.fromRGB(24, 26, 32)
local TEXT = Color3.fromRGB(230, 233, 240)
local MUTED = Color3.fromRGB(116, 121, 134)
local GREEN = Color3.fromRGB(87, 208, 155)

local function setAimStatus(message, color)
    if aimStatus and (aimStatus.Text ~= message or aimStatus.TextColor3 ~= color) then
        aimStatus.Text = message
        aimStatus.TextColor3 = color
    end
end

local function setSilentStatus(message, color)
    if silentAimStatus and (silentAimStatus.Text ~= message or silentAimStatus.TextColor3 ~= color) then
        silentAimStatus.Text = message
        silentAimStatus.TextColor3 = color
    end
end

table.insert(connections, UserInputService.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        lastPrimaryClick = os.clock()
        setSilentStatus("Clique detectado; observando chamadas por 3 s.", MUTED)
    end
end))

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

    if stopSpinbot then
        stopSpinbot()
    end
    pcall(function()
        RunService:UnbindFromRenderStep("PIRUKISX_NoRecoil")
    end)
    noRecoilBound = false

    local hookState = env.__PIRUKISX_SILENT_HOOK
    if hookState then
        hookState.config = { SilentEnabled = false }
        if type(hookState.restore) == "function" then
            pcall(hookState.restore)
        end
    end
    env.__PIRUKISX_SILENT_HOOK = nil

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

local function applyNoRecoil()
    if not config.NoRecoilEnabled or not noRecoilClientState then
        return
    end

    pcall(function()
        noRecoilClientState.RecoilPitch = 0
        noRecoilClientState.RecoilYaw = 0
    end)
end

local function setNoRecoilEnabled(enabled)
    if not enabled then
        if noRecoilBound then
            pcall(function()
                RunService:UnbindFromRenderStep("PIRUKISX_NoRecoil")
            end)
            noRecoilBound = false
        end
        if noRecoilStatus then
            noRecoilStatus.Text = "No Recoil: OFF"
            noRecoilStatus.TextColor3 = MUTED
        end
        return
    end

    if noRecoilBound and noRecoilClientState then
        return
    end
    if noRecoilLoading then
        return
    end
    noRecoilLoading = true

    if noRecoilStatus then
        noRecoilStatus.Text = "No Recoil: carregando ClientState..."
        noRecoilStatus.TextColor3 = MUTED
    end

    task.spawn(function()
        local ok, stateOrError = pcall(function()
            local weapons = ReplicatedStorage:FindFirstChild("Weapons")
                or ReplicatedStorage:WaitForChild("Weapons", 8)
            if not weapons then
                error("ReplicatedStorage.Weapons não encontrado.")
            end

            local clientStateModule = weapons:FindFirstChild("ClientState")
                or weapons:WaitForChild("ClientState", 8)
            if not clientStateModule or not clientStateModule:IsA("ModuleScript") then
                error("Weapons.ClientState não encontrado ou não é ModuleScript.")
            end

            local state = require(clientStateModule)
            if type(state) ~= "table" then
                error("Weapons.ClientState não retornou uma tabela.")
            end
            return state
        end)

        if not running or not config.NoRecoilEnabled then
            noRecoilLoading = false
            return
        end

        if not ok then
            noRecoilLoading = false
            config.NoRecoilEnabled = false
            if configRefreshers.NoRecoilEnabled then
                configRefreshers.NoRecoilEnabled()
            end
            if noRecoilStatus then
                noRecoilStatus.Text = "No Recoil indisponível: " .. tostring(stateOrError)
                noRecoilStatus.TextColor3 = RED
            end
            return
        end

        noRecoilClientState = stateOrError
        local bound, bindError = pcall(function()
            RunService:BindToRenderStep(
                "PIRUKISX_NoRecoil",
                Enum.RenderPriority.Camera.Value - 1,
                applyNoRecoil
            )
        end)

        if not bound then
            noRecoilLoading = false
            config.NoRecoilEnabled = false
            if configRefreshers.NoRecoilEnabled then
                configRefreshers.NoRecoilEnabled()
            end
            if noRecoilStatus then
                noRecoilStatus.Text = "Falha ao ativar No Recoil: " .. tostring(bindError)
                noRecoilStatus.TextColor3 = RED
            end
            return
        end

        noRecoilBound = true
        noRecoilLoading = false
        if noRecoilStatus then
            noRecoilStatus.Text = "No Recoil: ativo"
            noRecoilStatus.TextColor3 = GREEN
        end
    end)
end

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
    objects.box.Thickness = config.EspBoxThickness
    objects.boxOutline.Thickness = config.EspBoxThickness + 2
    objects.name.Color = espColor
    objects.distance.Color = espColor
    objects.healthFill.Color = espColor
    objects.headCircle.Color = espColor
    objects.tracer.Color = espColor
    objects.tracer.Thickness = config.EspTracerThickness

    for _, line in ipairs(objects.skeletonLines) do
        line.Color = espColor
        line.Thickness = config.EspSkeletonThickness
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

local function acquireTarget(settings, camera, center, preferredPart)
    local localCharacter = LocalPlayer.Character
    local localHumanoid = getAliveHumanoid(localCharacter)
    local localRoot = getRoot(localCharacter)
    if not localHumanoid or not localRoot then
        return nil
    end

    local bestPart = nil
    local bestScreenDistance = math.huge
    local preferredPartFound = false

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and not isSameTeam(player, settings.TeamCheck) then
            local character = player.Character
            local humanoid = getAliveHumanoid(character)
            local root = getRoot(character)
            local part = getAimPart(character, settings.Part)

            if humanoid and root and part and part:IsA("BasePart") then
                local worldDistance = (root.Position - localRoot.Position).Magnitude
                if worldDistance <= settings.MaxDistance then
                    local projected, onScreen = camera:WorldToViewportPoint(part.Position)
                    if onScreen and projected.Z > 0 then
                        local screenDistance = (
                            Vector2.new(projected.X, projected.Y) - center
                        ).Magnitude
                        local withinFov = not settings.UseFOV
                            or screenDistance <= settings.FOV

                        if withinFov then
                            local visible = not settings.WallCheck
                                or isVisible(part, character)
                            if visible then
                                if preferredPart and part == preferredPart then
                                    preferredPartFound = true
                                elseif screenDistance < bestScreenDistance then
                                    bestPart = part
                                    bestScreenDistance = screenDistance
                                end
                            end
                        end
                    end
                end
            end
        end
    end

    return preferredPartFound and preferredPart or bestPart
end
local function isFocused()
    if type(isrbxactive) ~= "function" then
        return true
    end

    local ok, active = pcall(isrbxactive)
    return ok and active == true
end

local emptySilentGlass = {}

local function hasSilentSpawnShield(character)
    local shield = character:GetAttribute("SpawnShield")
    return shield == true
        or (type(shield) == "number" and Workspace:GetServerTimeNow() < shield)
end

local function getSilentDummiesFolder()
    local folder = Workspace:FindFirstChild("Dummies")
    if folder then
        return folder
    end

    local testZone = Workspace:FindFirstChild("TestZone")
    return testZone and testZone:FindFirstChild("Dummies") or nil
end

local function acquireSilentTarget(settings, camera, center, originOverride)
    if not camera then
        return nil
    end

    local localCharacter = LocalPlayer.Character
    local localHead = localCharacter and localCharacter:FindFirstChild("Head")
    local checkOrigin = originOverride
        or (localHead and localHead.Position)
        or camera.CFrame.Position
    local bestCharacter = nil
    local bestPart = nil
    local bestScreenDistance = math.huge
    local screenLimit = settings.SilentUseFov and settings.SilentFov or math.huge

    local function consider(character, player)
        if not character or not character:IsA("Model") or character == localCharacter then
            return
        end
        if player == LocalPlayer or (player and isSameTeam(player, settings.SilentTeamCheck)) then
            return
        end
        if player and player:GetAttribute("InTutorial") ~= nil then
            return
        end
        if character:GetAttribute("InSafeZone") or hasSilentSpawnShield(character) then
            return
        end

        local humanoid = getAliveHumanoid(character)
        local root = getRoot(character)
        local part = getAimPart(character, settings.SilentPart)
        if not humanoid or not root or not part or not part:IsA("BasePart") then
            return
        end

        if (root.Position - checkOrigin).Magnitude > settings.SilentMaxDistance then
            return
        end

        local projected, onScreen = camera:WorldToViewportPoint(part.Position)
        if not onScreen or projected.Z <= 0 then
            return
        end

        local screenDistance = (
            Vector2.new(projected.X, projected.Y) - center
        ).Magnitude
        if screenDistance > screenLimit or screenDistance >= bestScreenDistance then
            return
        end
        if settings.SilentVisibleCheck and not isVisible(part, character) then
            return
        end

        bestCharacter = character
        bestPart = part
        bestScreenDistance = screenDistance
    end

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            consider(player.Character, player)
        end
    end

    if settings.SilentIncludeDummies then
        local dummies = getSilentDummiesFolder()
        if dummies then
            for _, model in ipairs(dummies:GetChildren()) do
                consider(model, nil)
            end
        end
    end

    return bestCharacter, bestPart
end

local function rewriteSilentFireArgs(args, camera)
    local hookState = env.__PIRUKISX_SILENT_HOOK
    local settings = hookState and hookState.config
    if type(settings) ~= "table" or not settings.SilentEnabled then
        return nil, "Silent Aim desativado: ative a opção na aba SILENT."
    end
    if not camera then
        return nil, "Câmera indisponível no momento do disparo."
    end
    if not isFocused() then
        return nil, "Janela do Roblox sem foco no momento do disparo."
    end
    if typeof(args[1]) ~= "Vector3" then
        return nil, "Formato Fire inesperado: arg1="
            .. typeof(args[1])
            .. "; argumentos="
            .. tostring(args.n or #args)
            .. "."
    end

    local center = camera.ViewportSize * 0.5
    local targetCharacter, targetPart = acquireSilentTarget(
        settings,
        camera,
        center,
        args[1]
    )
    if not targetCharacter or not targetPart then
        return nil, "Nenhum alvo dentro do FOV, distância ou filtros atuais."
    end

    local targetPosition = targetPart.Position
    local delta = targetPosition - args[1]
    local direction = delta:Dot(delta) > 0.0001 and delta.Unit or args[2]
    local cameraOrigin = typeof(args[11]) == "Vector3"
        and args[11]
        or camera.CFrame.Position
    local cameraDelta = targetPosition - cameraOrigin
    local cameraDirection = cameraDelta:Dot(cameraDelta) > 0.0001
        and cameraDelta.Unit
        or direction

    if typeof(args[3]) == "string" then
        args[2] = direction
        args[11] = cameraOrigin
        args[12] = cameraDirection
        args[13] = targetPosition
        args.n = math.max(args.n, 13)
        return args, nil, targetCharacter
    end

    local rewritten = table.pack(
        args[1],
        direction,
        targetCharacter,
        targetPart.Name,
        targetPosition,
        nil,
        emptySilentGlass,
        nil,
        args[9],
        args[10],
        cameraOrigin,
        cameraDirection,
        targetPosition
    )
    return rewritten, nil, targetCharacter
end

local function installSilentHook()
    local requiredApis = {
        getrawmetatable = getrawmetatable,
        getnamecallmethod = getnamecallmethod,
        setreadonly = setreadonly,
    }
    for apiName, api in pairs(requiredApis) do
        if type(api) ~= "function" then
            setSilentStatus("Silent Aim indisponível: API " .. apiName .. " não encontrada.", RED)
            return
        end
    end

    local remote = resolveFireRemote()
    if not remote then
        setSilentStatus("Silent Aim indisponível: ReplicatedStorage.Remotes.Fire não encontrado.", RED)
        return
    end

    local methodName
    if remote:IsA("RemoteEvent") then
        methodName = "FireServer"
    elseif remote:IsA("RemoteFunction") then
        methodName = "InvokeServer"
    else
        setSilentStatus(
            "Silent Aim indisponível: Remotes.Fire é " .. remote.ClassName .. ", não um remote de servidor.",
            RED
        )
        return
    end

    local metaOk, gameMetatable = pcall(getrawmetatable, game)
    if not metaOk or type(gameMetatable) ~= "table" then
        setSilentStatus("Silent Aim indisponível: metatable do jogo inacessível.", RED)
        return
    end

    local previousState = env.__PIRUKISX_SILENT_HOOK
    if previousState and type(previousState.restore) == "function" then
        pcall(previousState.restore)
        if rawget(gameMetatable, "__namecall") == previousState.wrapper then
            setSilentStatus("Silent Aim indisponível: o hook anterior não pôde ser removido.", RED)
            return
        end
    end

    local originalNamecall = rawget(gameMetatable, "__namecall")
    if type(originalNamecall) ~= "function" then
        setSilentStatus("Silent Aim indisponível: __namecall original não encontrado.", RED)
        return
    end

    local hookState = {
        config = config,
        remote = remote,
        methodName = methodName,
        metatable = gameMetatable,
        originalNamecall = originalNamecall,
        wrapper = nil,
    }

    local function restoreNamecall()
        local current = rawget(gameMetatable, "__namecall")
        if current ~= hookState.wrapper then
            return
        end

        pcall(setreadonly, gameMetatable, false)
        pcall(rawset, gameMetatable, "__namecall", originalNamecall)
        pcall(setreadonly, gameMetatable, true)
    end
    hookState.restore = restoreNamecall
    env.__PIRUKISX_SILENT_HOOK = hookState

    local closureFactory = type(newcclosure) == "function"
        and newcclosure
        or function(callback)
            return callback
        end

    local wrapperOk, wrapperOrError = pcall(function()
        return closureFactory(function(self, ...)
            local methodOk, currentMethod = pcall(getnamecallmethod)
            local isRemoteCall = currentMethod == "FireServer" or currentMethod == "InvokeServer"
            if methodOk
                and isRemoteCall
                and os.clock() - lastPrimaryClick <= 3
                and typeof(self) == "Instance"
            then
                local observedArgs = table.pack(...)
                local argumentTypes = {}
                for index = 1, math.min(observedArgs.n, 6) do
                    argumentTypes[index] = typeof(observedArgs[index])
                end
                local remotePathOk, remotePath = pcall(function()
                    return self:GetFullName()
                end)
                setSilentStatus(
                    "Clique: "
                        .. (remotePathOk and remotePath or self.Name)
                        .. " ["
                        .. self.ClassName
                        .. "]"
                        .. "."
                        .. currentMethod
                        .. " args="
                        .. tostring(observedArgs.n)
                        .. " ["
                        .. table.concat(argumentTypes, ", ")
                        .. "]",
                    MUTED
                )
            end

            if methodOk
                and self == hookState.remote
                and currentMethod == hookState.methodName
            then
                local args = table.pack(...)
                local rewriteOk, rewritten, reason, targetCharacter = pcall(
                    rewriteSilentFireArgs,
                    args,
                    Workspace.CurrentCamera
                )

                if not rewriteOk then
                    setSilentStatus("Erro no hook Fire: " .. tostring(rewritten), RED)
                elseif rewritten then
                    setSilentStatus(
                        "Disparo redirecionado para "
                            .. (targetCharacter and targetCharacter.Name or "alvo"),
                        GREEN
                    )
                    return originalNamecall(
                        self,
                        table.unpack(rewritten, 1, rewritten.n)
                    )
                elseif reason then
                    setSilentStatus(reason, RED)
                end
            end

            return originalNamecall(self, ...)
        end)
    end)

    if not wrapperOk or type(wrapperOrError) ~= "function" then
        env.__PIRUKISX_SILENT_HOOK = nil
        setSilentStatus("Silent Aim indisponível: falha ao criar o hook.", RED)
        return
    end
    hookState.wrapper = wrapperOrError

    local unlocked, unlockError = pcall(setreadonly, gameMetatable, false)
    if not unlocked then
        env.__PIRUKISX_SILENT_HOOK = nil
        setSilentStatus("Silent Aim indisponível: setreadonly falhou: " .. tostring(unlockError), RED)
        return
    end

    local assigned, assignError = pcall(rawset, gameMetatable, "__namecall", hookState.wrapper)
    local relocked, relockError = pcall(setreadonly, gameMetatable, true)
    if not assigned or not relocked then
        restoreNamecall()
        env.__PIRUKISX_SILENT_HOOK = nil
        local reason = not assigned and assignError or relockError
        setSilentStatus("Silent Aim indisponível: instalação do hook falhou: " .. tostring(reason), RED)
        return
    end

    setSilentStatus(
        "Hook v4 ativo. Clique para capturar o remote do disparo.",
        GREEN
    )
end
local function roundPixel(value)
    if value >= 0 then
        return math.floor(value + 0.5)
    end
    return math.ceil(value - 0.5)
end

local function updateAim(camera, deltaTime)
    if not config.AimEnabled then
        aimTargetPart = nil
        setAimStatus("Aimbot desativado.", MUTED)
        return
    end
    if not aimHeld then
        aimTargetPart = nil
        setAimStatus("Segure o botão direito para acompanhar.", MUTED)
        return
    end
    if not isFocused() then
        aimTargetPart = nil
        setAimStatus("Aguardando o foco da janela Roblox.", MUTED)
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
    }, camera, center, aimTargetPart)

    if not part then
        aimTargetPart = nil
        setAimStatus("Nenhum alvo no FOV ou na distância definida.", MUTED)
        return
    end

    local projected, onScreen = camera:WorldToViewportPoint(part.Position)
    if not onScreen or projected.Z <= 0 then
        aimTargetPart = nil
        setAimStatus("Alvo saiu da tela.", MUTED)
        return
    end

    aimTargetPart = part
    local delta = Vector2.new(projected.X, projected.Y) - center
    local smooth = math.clamp(config.AimSmooth, 0, 100) / 100
    local amountAt60Hz = 0.005 + ((1 - smooth) ^ 2) * 0.995
    local frameTime = math.clamp(deltaTime or (1 / 60), 0, 0.1)
    local amount = 1 - ((1 - amountAt60Hz) ^ (frameTime * 60))
    local moveX = roundPixel(delta.X * amount)
    local moveY = roundPixel(delta.Y * amount)

    if moveX ~= 0 or moveY ~= 0 then
        local moved, moveError = pcall(function()
            Input.MoveMouse(moveX, moveY)
        end)
        if not moved then
            if not aimInputErrorReported then
                warn("[PIRUKISX] Input.MoveMouse falhou: " .. tostring(moveError))
                aimInputErrorReported = true
            end
            setAimStatus("Input.MoveMouse falhou: " .. tostring(moveError), RED)
            return
        end
        aimInputErrorReported = false
    end

    local targetName = part.Parent and part.Parent.Name or part.Name
    setAimStatus("Alvo travado: " .. targetName, GREEN)
end
stopSpinbot = function()
    local humanoid = spinbotState.humanoid
    if humanoid and humanoid.Parent and spinbotState.autoRotate ~= nil then
        pcall(function()
            humanoid.AutoRotate = spinbotState.autoRotate
        end)
    end

    spinbotState.character = nil
    spinbotState.humanoid = nil
    spinbotState.autoRotate = nil
    spinbotState.angle = 0
    spinbotState.jitterElapsed = 0
    spinbotState.jitterScale = 1
end

local function updateSpinbot(deltaTime)
    if not config.SpinbotEnabled then
        stopSpinbot()
        return
    end

    local character = LocalPlayer.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    local root = getRoot(character)
    if not character or not humanoid or humanoid.Health <= 0 or not root then
        stopSpinbot()
        return
    end

    if spinbotState.character ~= character then
        stopSpinbot()
        spinbotState.character = character
        spinbotState.humanoid = humanoid
        spinbotState.autoRotate = humanoid.AutoRotate
        spinbotState.angle = 0
        spinbotState.jitterElapsed = 0
        spinbotState.jitterScale = 1
        humanoid.AutoRotate = false
    end

    local dt = math.max(deltaTime or 0, 0)
    if config.SpinbotJitter then
        spinbotState.jitterElapsed += dt
        if spinbotState.jitterElapsed >= 0.15 then
            local jitter = math.clamp(config.SpinbotJitterAmount, 0, 100) / 100
            spinbotState.jitterScale = 1 + (math.random() * 2 - 1) * jitter
            spinbotState.jitterElapsed = 0
        end
    else
        spinbotState.jitterElapsed = 0
        spinbotState.jitterScale = 1
    end

    local direction = config.SpinbotReverse and -1 or 1
    spinbotState.angle = (spinbotState.angle
        + math.rad(config.SpinbotSpeed) * spinbotState.jitterScale * direction * dt)
        % (math.pi * 2)
    local position = root.Position
    root.CFrame = CFrame.new(position) * CFrame.Angles(0, spinbotState.angle, 0)
end

local function updateFrame(deltaTime)
    updateSpinbot(deltaTime)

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
    fovCircle.Color = config.AimFovRainbow
        and Color3.fromHSV((time() * math.clamp(config.AimFovRainbowSpeed, 0.1, 2)) % 1, 1, 1)
        or rgbColor(config.AimFovColorR, config.AimFovColorG, config.AimFovColorB)
    fovCircle.Thickness = config.AimFovThickness
    fovCircle.Visible = config.AimEnabled and config.AimShowFov

    silentFovCircle.Position = center
    silentFovCircle.Radius = config.SilentFov
    silentFovCircle.Color = config.SilentFovRainbow
        and Color3.fromHSV((time() * math.clamp(config.SilentFovRainbowSpeed, 0.1, 2)) % 1, 1, 1)
        or rgbColor(config.SilentFovColorR, config.SilentFovColorG, config.SilentFovColorB)
    silentFovCircle.Thickness = config.SilentFovThickness
    silentFovCircle.Visible = config.SilentEnabled
        and config.SilentUseFov
        and config.SilentShowFov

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

    if refreshPreviewVisuals then
        refreshPreviewVisuals()
    end

    updateAim(camera, deltaTime)
end

local function safeUpdateFrame(deltaTime)
    local ok, err = pcall(updateFrame, deltaTime)

    if not ok then
        fovCircle.Visible = false
        silentFovCircle.Visible = false
        setAimStatus("Erro no frame: " .. tostring(err), RED)

        for _, objects in pairs(espObjects) do
            hideObjects(objects)
        end

        if not frameErrorReported then
            warn("[PIRUKISX] Loop do frame interrompido: " .. tostring(err))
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
    return makeInstance("UIStroke", {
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
    Size = UDim2.fromOffset(1060, 600),
    BackgroundColor3 = PANEL,
    BorderSizePixel = 0,
}, gui)
addCorner(panel, 12)
addStroke(panel, DARK_RED, 1.5, 0.05)

local topbar = makeInstance("Frame", {
    Name = "Topbar",
    Size = UDim2.new(1, 0, 0, 48),
    BackgroundColor3 = Color3.fromRGB(17, 18, 23),
    BorderSizePixel = 0,
}, panel)
addCorner(topbar, 12)

makeInstance("Frame", {
    Position = UDim2.new(0, 0, 1, -2),
    Size = UDim2.new(1, 0, 0, 2),
    BackgroundColor3 = RED,
    BorderSizePixel = 0,
}, topbar)

local title = makeLabel(topbar, "PIRUKISX  /  URBAN RELOAD", 13, TEXT, Enum.Font.GothamBold)
title.Position = UDim2.fromOffset(72, 0)
title.Size = UDim2.new(1, -220, 1, 0)

local accountLabel = makeLabel(topbar, "ADMIN  ·  Never", 10, MUTED, Enum.Font.GothamMedium)
accountLabel.Position = UDim2.new(1, -150, 0, 0)
accountLabel.Size = UDim2.fromOffset(92, 46)
accountLabel.TextXAlignment = Enum.TextXAlignment.Right

local closeButton = makeButton(topbar, "×")
closeButton.Size = UDim2.fromOffset(30, 28)
closeButton.Position = UDim2.new(1, -42, 0, 9)
closeButton.TextSize = 19
closeButton.BackgroundColor3 = Color3.fromRGB(55, 23, 29)

local minimizeButton = makeButton(topbar, "−")
minimizeButton.Size = UDim2.fromOffset(30, 28)
minimizeButton.Position = UDim2.new(1, -78, 0, 9)
minimizeButton.TextSize = 18
minimizeButton.BackgroundColor3 = Color3.fromRGB(55, 23, 29)

local restoreIconBase64 = [[
iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAAjVBMVEVHcEz09PT////////////19/n////////////////29vb////////7/P3////5+fn5+fni4uL////////w9PnW1tbKysr////Q0NDKysrJycnKysrAwMD////s7Oy52//R5/9zuv/m8v+JxP+r0/97vv+s1P+BwP+s1P+l0f/I4v/f39/e3t7Dw8PS0tIjPj13AAAAL3RSTlMAEUOBvWMHU87/mu/9/tu2bx+fI//1fTX/k/9FN4f6//////+v////4//9tu5zftHXhpsAAADvSURBVHgBzdFVgoMwEAbgqSA/JHX3wLI4978dnllpDtDvLTpGH2Yync0tatm2Te8cF4BHjuf6AkIulqv1n2MfApAbMAEsLNLmMBPDla2A0W5/mFDrCCNxOlNvDSN5udLAh9HlRoM7BAweVxo9Xxi9JJg808hSatgPQhWC7Un7iqJvtJ4qjtWLA6xJS6J2f5eqKI7j6KkDXIllKlZyp+IOX/BWLml+GAZA2n7AIToWae6wEXc3lOQciN0xaLNQGQw5bHkyWQDtTMw46Zx+m+AfMZ6zKf7Y8f/sKMBkcaN39mb8fFeUZGY7m/kyr270kRq6rxw1Co+6PwAAAABJRU5ErkJggg==
]]

local function decodeBase64(encoded)
    local alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
    local output = {}
    local accumulator = 0
    local bitCount = 0

    for character in encoded:gmatch("[A-Za-z0-9+/]") do
        local value = alphabet:find(character, 1, true) - 1
        accumulator = accumulator * 64 + value
        bitCount += 6

        if bitCount >= 8 then
            bitCount -= 8
            local byte = math.floor(accumulator / (2 ^ bitCount)) % 256
            output[#output + 1] = string.char(byte)
            accumulator %= 2 ^ bitCount
        end
    end

    return table.concat(output)
end

local iconPath = "PIRUKISX_restore.png"
if type(writefile) == "function" then
    pcall(writefile, iconPath, decodeBase64(restoreIconBase64))
end

local iconAsset
if type(getcustomasset) == "function" then
    local ok, result = pcall(getcustomasset, iconPath)
    if ok and type(result) == "string" and result ~= "" then
        iconAsset = result
    end
end

local restoreButton = makeInstance("ImageButton", {
    Name = "PIRUKISXRestore",
    Position = UDim2.new(0, 18, 0, 18),
    Size = UDim2.fromOffset(54, 54),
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
    warn("[PIRUKISX] Não foi possível carregar o ícone do botão de restauração.")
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

local restoreDragState
local restoreDragMoved = false

connect(restoreButton.InputBegan, function(input)
    if input.UserInputType ~= Enum.UserInputType.MouseButton1
        and input.UserInputType ~= Enum.UserInputType.Touch
    then
        return
    end

    restoreDragMoved = false
    restoreDragState = {
        input = input,
        pointer = input.Position,
        position = restoreButton.Position,
    }
end)

connect(UserInputService.InputChanged, function(input)
    if not restoreDragState then
        return
    end

    local isMouseMove = input.UserInputType == Enum.UserInputType.MouseMovement
    local isTouchMove = restoreDragState.input.UserInputType == Enum.UserInputType.Touch
        and input == restoreDragState.input
    if not isMouseMove and not isTouchMove then
        return
    end

    local delta = input.Position - restoreDragState.pointer
    if delta.Magnitude >= 3 then
        restoreDragMoved = true
    end

    local camera = workspace.CurrentCamera
    local viewport = camera and camera.ViewportSize or Vector2.new(1920, 1080)
    local start = restoreDragState.position
    local x = start.X.Offset + delta.X
    local y = start.Y.Offset + delta.Y
    x = math.clamp(x, 0, math.max(viewport.X - restoreButton.AbsoluteSize.X, 0))
    y = math.clamp(y, 0, math.max(viewport.Y - restoreButton.AbsoluteSize.Y, 0))
    restoreButton.Position = UDim2.fromOffset(x, y)
end)

connect(UserInputService.InputEnded, function(input)
    if restoreDragState and (
        input == restoreDragState.input
        or input.UserInputType == Enum.UserInputType.MouseButton1
    ) then
        restoreDragState = nil
    end
end)

connect(restoreButton.Activated, function()
    if not restoreDragMoved then
        setMinimized(false)
    end
    restoreDragMoved = false
end)

local rail = makeInstance("Frame", {
    Name = "IconRail",
    Position = UDim2.fromOffset(0, 48),
    Size = UDim2.new(0, 54, 1, -48),
    BackgroundColor3 = Color3.fromRGB(17, 18, 23),
    BorderSizePixel = 0,
}, panel)

local railLogo = makeLabel(rail, "P", 22, RED, Enum.Font.GothamBlack)
railLogo.Position = UDim2.fromOffset(0, 10)
railLogo.Size = UDim2.new(1, 0, 0, 38)
railLogo.TextXAlignment = Enum.TextXAlignment.Center

local sidebar = makeInstance("Frame", {
    Name = "Navigation",
    Position = UDim2.fromOffset(54, 48),
    Size = UDim2.new(0, 226, 1, -48),
    BackgroundColor3 = Color3.fromRGB(18, 19, 24),
    BorderSizePixel = 0,
}, panel)

local searchBox = makeInstance("TextBox", {
    Name = "Search",
    Position = UDim2.fromOffset(14, 14),
    Size = UDim2.new(1, -28, 0, 34),
    BackgroundColor3 = Color3.fromRGB(25, 26, 32),
    BorderSizePixel = 0,
    ClearTextOnFocus = false,
    PlaceholderText = "Search",
    PlaceholderColor3 = MUTED,
    Text = "",
    TextColor3 = TEXT,
    TextSize = 12,
    Font = Enum.Font.Gotham,
    TextXAlignment = Enum.TextXAlignment.Left,
}, sidebar)
addCorner(searchBox, 6)
makeInstance("UIPadding", { PaddingLeft = UDim.new(0, 12) }, searchBox)

local navHeading = makeLabel(sidebar, "TOOLS", 10, MUTED, Enum.Font.GothamBold)
navHeading.Position = UDim2.fromOffset(16, 60)
navHeading.Size = UDim2.new(1, -32, 0, 22)

local tabList = makeInstance("Frame", {
    Name = "TabList",
    Position = UDim2.fromOffset(8, 86),
    Size = UDim2.new(1, -16, 0, 220),
    BackgroundTransparency = 1,
}, sidebar)
makeInstance("UIListLayout", {
    Padding = UDim.new(0, 5),
    SortOrder = Enum.SortOrder.LayoutOrder,
}, tabList)

local pageHeader = makeInstance("Frame", {
    Name = "PageHeader",
    Position = UDim2.fromOffset(280, 48),
    Size = UDim2.new(1, -280, 0, 48),
    BackgroundColor3 = PANEL,
    BorderSizePixel = 0,
}, panel)
local breadcrumb = makeLabel(pageHeader, "◈  ESP  /  Players", 12, TEXT, Enum.Font.GothamBold)
breadcrumb.Position = UDim2.fromOffset(24, 0)
breadcrumb.Size = UDim2.new(1, -48, 1, 0)

local pageHolder = makeInstance("Frame", {
    Position = UDim2.fromOffset(280, 96),
    Size = UDim2.new(1, -280, 1, -96),
    BackgroundTransparency = 1,
    ClipsDescendants = true,
}, panel)

local preview = makeInstance("Frame", {
    Name = "PreviewPanel",
    Position = UDim2.new(0.55, 8, 0, 14),
    Size = UDim2.new(0.45, -24, 1, -28),
    BackgroundColor3 = Color3.fromRGB(17, 18, 23),
    BorderSizePixel = 0,
}, pageHolder)
addCorner(preview, 8)
addStroke(preview, Color3.fromRGB(37, 39, 47), 1, 0.15)

local previewTitle = makeLabel(preview, "PLAYER PREVIEW", 10, MUTED, Enum.Font.GothamBold)
previewTitle.Position = UDim2.fromOffset(18, 12)
previewTitle.Size = UDim2.new(1, -36, 0, 22)

local previewStage = makeInstance("Frame", {
    Position = UDim2.new(0.5, -112, 0.5, -170),
    Size = UDim2.fromOffset(224, 340),
    BackgroundColor3 = Color3.fromRGB(22, 24, 29),
    BorderSizePixel = 0,
    ClipsDescendants = true,
}, preview)
addCorner(previewStage, 10)
local previewStageStroke = addStroke(previewStage, Color3.fromRGB(110, 116, 128), 1.5, 0.05)

local previewViewport = makeInstance("ViewportFrame", {
    Name = "PlayerCharacterViewport",
    Size = UDim2.fromScale(1, 1),
    BackgroundTransparency = 1,
    Ambient = Color3.fromRGB(190, 195, 205),
    LightColor = Color3.fromRGB(255, 255, 255),
    LightDirection = Vector3.new(-1, -1, -1),
    ZIndex = 2,
}, previewStage)

local previewCamera = Instance.new("Camera")
previewCamera.FieldOfView = 32
previewCamera.Parent = previewViewport
previewViewport.CurrentCamera = previewCamera

local previewWorld = Instance.new("WorldModel")
previewWorld.Parent = previewViewport

local previewModel
local function refreshPreviewModel(character)
    character = character or LocalPlayer.Character
    if previewModel then
        previewModel:Destroy()
        previewModel = nil
    end
    if not character or not character.Parent then
        return false
    end

    local descendants = character:GetDescendants()
    local archivableStates = {}
    archivableStates[character] = character.Archivable
    character.Archivable = true
    for _, descendant in ipairs(descendants) do
        archivableStates[descendant] = descendant.Archivable
        descendant.Archivable = true
    end

    local cloned, clone = pcall(function()
        return character:Clone()
    end)
    for instance, wasArchivable in pairs(archivableStates) do
        pcall(function()
            instance.Archivable = wasArchivable
        end)
    end
    if not cloned or not clone then
        return false
    end

    for _, descendant in ipairs(clone:GetDescendants()) do
        if descendant:IsA("Script")
            or descendant:IsA("LocalScript")
            or descendant:IsA("ModuleScript")
            or descendant:IsA("Tool")
        then
            descendant:Destroy()
        elseif descendant:IsA("Animator") then
            descendant:Destroy()
        elseif descendant:IsA("BasePart") then
            descendant.Anchored = true
            descendant.CanCollide = false
            descendant.CanTouch = false
            descendant.CanQuery = false
            descendant.CastShadow = false
        end
    end

    clone.Parent = previewWorld
    clone:PivotTo(CFrame.new(0, 0, 0) * CFrame.Angles(0, math.pi, 0))
    local boundsCFrame, boundsSize = clone:GetBoundingBox()
    local focus = boundsCFrame.Position
    local halfHeight = math.max(boundsSize.Y * 0.5, 1)
    local viewDistance = halfHeight / math.tan(math.rad(previewCamera.FieldOfView * 0.5)) * 1.12
    previewCamera.CFrame = CFrame.lookAt(
        focus + Vector3.new(0, boundsSize.Y * 0.015, viewDistance),
        focus
    )
    previewModel = clone
    return true
end

local function queuePreviewRefresh(character)
    task.spawn(function()
        for _ = 1, 12 do
            if refreshPreviewModel(character) then
                return
            end
            task.wait(0.25)
        end
    end)
end

queuePreviewRefresh()

connect(LocalPlayer.CharacterAdded, function(character)
    task.wait(0.35)
    queuePreviewRefresh(character)
end)

connect(LocalPlayer.CharacterAppearanceLoaded, function(character)
    if character == LocalPlayer.Character then
        queuePreviewRefresh(character)
    end
end)

local previewBoxOutline = makeInstance("Frame", {
    Name = "EspBoxOutlinePreview",
    Position = UDim2.new(0.17, 0, 0.075, 0),
    Size = UDim2.new(0.66, 0, 0.86, 0),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,
    ZIndex = 3,
}, previewStage)
local previewBoxOutlineStroke = addStroke(previewBoxOutline, Color3.fromRGB(0, 0, 0), 3.5, 0)

local previewBox = makeInstance("Frame", {
    Name = "EspBoxPreview",
    Position = UDim2.new(0.18, 0, 0.055, 0),
    Size = UDim2.new(0.64, 0, 0.89, 0),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,
    ZIndex = 4,
}, previewStage)
local previewBoxStroke = addStroke(previewBox, RED, 1.5, 0)

local previewSkeletonLines = {}
for index = 1, #R15_BONES do
    previewSkeletonLines[index] = makeInstance("Frame", {
        Name = "SkeletonLine" .. index,
        AnchorPoint = Vector2.new(0.5, 0.5),
        BackgroundColor3 = RED,
        BorderSizePixel = 0,
        ZIndex = 4,
    }, previewStage)
end

local previewHeadMarker = makeInstance("Frame", {
    Name = "HeadMarker",
    Position = UDim2.new(0.435, 0, 0.105, 0),
    Size = UDim2.new(0.13, 0, 0, 29),
    BackgroundTransparency = 1,
    ZIndex = 4,
}, previewStage)
local previewHeadStroke = addStroke(previewHeadMarker, RED, 1.5, 0)
addCorner(previewHeadMarker, 20)

local previewTracer = makeInstance("Frame", {
    Name = "TracerPreview",
    AnchorPoint = Vector2.new(0.5, 0.5),
    BackgroundColor3 = RED,
    BorderSizePixel = 0,
    ZIndex = 4,
}, previewStage)

local previewHealthBack = makeInstance("Frame", {
    Position = UDim2.new(0.125, 0, 0.08, 0),
    Size = UDim2.new(0, 5, 0.84, 0),
    BackgroundColor3 = Color3.fromRGB(0, 0, 0),
    BorderSizePixel = 0,
    ZIndex = 4,
}, previewStage)
local previewHealthFill = makeInstance("Frame", {
    Position = UDim2.new(0.125, 1, 0.08, 0),
    Size = UDim2.new(0, 3, 0.84, 0),
    BackgroundColor3 = RED,
    BorderSizePixel = 0,
    ZIndex = 5,
}, previewStage)

local previewEspName = makeLabel(previewStage, LocalPlayer.DisplayName, 11, RED, Enum.Font.GothamBold)
previewEspName.Position = UDim2.new(0.05, 0, 0.005, 0)
previewEspName.Size = UDim2.new(0.9, 0, 0, 20)
previewEspName.TextXAlignment = Enum.TextXAlignment.Center
previewEspName.ZIndex = 5

local previewDistance = makeLabel(previewStage, "150 studs", 10, RED, Enum.Font.GothamBold)
previewDistance.Position = UDim2.new(0.05, 0, 0.94, 0)
previewDistance.Size = UDim2.new(0.9, 0, 0, 18)
previewDistance.TextXAlignment = Enum.TextXAlignment.Center
previewDistance.ZIndex = 5

local previewCaption = makeLabel(preview, "WALLHACK PREVIEW", 10, MUTED, Enum.Font.GothamBold)
previewCaption.Position = UDim2.new(0, 12, 1, -34)
previewCaption.Size = UDim2.new(1, -24, 0, 20)
previewCaption.TextXAlignment = Enum.TextXAlignment.Center

local function setPreviewLine(line, x1, y1, x2, y2, thickness, color)
    local width = previewStage.AbsoluteSize.X
    local height = previewStage.AbsoluteSize.Y
    local startPoint = Vector2.new(x1 * width, y1 * height)
    local endPoint = Vector2.new(x2 * width, y2 * height)
    local delta = endPoint - startPoint
    line.Position = UDim2.fromOffset(
        (startPoint.X + endPoint.X) * 0.5,
        (startPoint.Y + endPoint.Y) * 0.5
    )
    line.Size = UDim2.fromOffset(math.max(delta.Magnitude, 1), math.max(thickness, 1))
    line.Rotation = math.deg(math.atan2(delta.Y, delta.X))
    line.BackgroundColor3 = color
end

refreshPreviewVisuals = function()
    local enabled = config.EspEnabled
    local color = getEspColor()
    local viewportSize = previewStage.AbsoluteSize
    if viewportSize.X <= 0 or viewportSize.Y <= 0 then
        return
    end

    previewEspName.Visible = enabled and config.EspNames
    previewEspName.Text = LocalPlayer.DisplayName ~= LocalPlayer.Name
        and (LocalPlayer.DisplayName .. "  @" .. LocalPlayer.Name)
        or LocalPlayer.Name
    previewEspName.TextColor3 = color
    previewDistance.Visible = enabled and config.EspDistance
    previewDistance.TextColor3 = color
    previewHealthBack.Visible = enabled and config.EspHealth
    previewHealthFill.Visible = enabled and config.EspHealth
    previewHealthFill.BackgroundColor3 = color

    local liveHumanoid = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
    local healthRatio = liveHumanoid
        and math.clamp(liveHumanoid.Health / math.max(liveHumanoid.MaxHealth, 1), 0, 1)
        or 1

    if not previewModel or not previewModel.Parent then
        previewBox.Visible = false
        previewBoxOutline.Visible = false
        previewHeadMarker.Visible = false
        previewTracer.Visible = false
        for _, line in ipairs(previewSkeletonLines) do
            line.Visible = false
        end
        return
    end

    local boundsOk, boundsCFrame, boundsSize = pcall(function()
        return previewModel:GetBoundingBox()
    end)
    if not boundsOk then
        return
    end

    local half = boundsSize * 0.5
    local minX, minY = math.huge, math.huge
    local maxX, maxY = -math.huge, -math.huge
    for xSign = -1, 1, 2 do
        for ySign = -1, 1, 2 do
            for zSign = -1, 1, 2 do
                local corner = Vector3.new(half.X * xSign, half.Y * ySign, half.Z * zSign)
                local worldCorner = boundsCFrame:PointToWorldSpace(corner)
                local screen = previewCamera:WorldToViewportPoint(worldCorner)
                if screen.Z > 0 then
                    minX = math.min(minX, screen.X)
                    minY = math.min(minY, screen.Y)
                    maxX = math.max(maxX, screen.X)
                    maxY = math.max(maxY, screen.Y)
                end
            end
        end
    end

    local validBounds = minX < maxX and minY < maxY
    previewBox.Visible = enabled and config.EspBoxes and validBounds
    previewBoxOutline.Visible = previewBox.Visible
    if validBounds then
        local boxHeight = maxY - minY
        local healthX = math.max(minX - 0.035, 0.02)
        previewBox.Position = UDim2.fromScale(minX, minY)
        previewBox.Size = UDim2.fromScale(maxX - minX, maxY - minY)
        previewBoxOutline.Position = previewBox.Position
        previewBoxOutline.Size = previewBox.Size
        previewEspName.Position = UDim2.fromScale(0.05, math.max(minY - 0.06, 0.005))
        previewDistance.Position = UDim2.fromScale(0.05, math.min(maxY + 0.005, 0.95))
        previewHealthBack.Position = UDim2.fromScale(healthX, minY)
        previewHealthBack.Size = UDim2.new(0, 5, boxHeight, 0)
        previewHealthFill.Position = UDim2.new(
            healthX,
            1,
            minY + boxHeight * (1 - healthRatio),
            0
        )
        previewHealthFill.Size = UDim2.new(0, 3, boxHeight * healthRatio, 0)
    end
    previewBoxStroke.Color = color
    previewBoxStroke.Thickness = config.EspBoxThickness
    previewBoxOutlineStroke.Thickness = config.EspBoxThickness + 2

    local humanoid = previewModel:FindFirstChildOfClass("Humanoid")
    local bones = humanoid and humanoid.RigType == Enum.HumanoidRigType.R15 and R15_BONES or R6_BONES
    for index, line in ipairs(previewSkeletonLines) do
        local bone = bones[index]
        local firstPart = bone and previewModel:FindFirstChild(bone[1])
        local secondPart = bone and previewModel:FindFirstChild(bone[2])
        local visible = enabled and config.EspSkeleton
            and firstPart and secondPart
            and firstPart:IsA("BasePart") and secondPart:IsA("BasePart")
        line.Visible = visible == true

        if visible then
            local firstScreen = previewCamera:WorldToViewportPoint(firstPart.Position)
            local secondScreen = previewCamera:WorldToViewportPoint(secondPart.Position)
            line.Visible = firstScreen.Z > 0 and secondScreen.Z > 0
            if line.Visible then
                setPreviewLine(
                    line,
                firstScreen.X,
                firstScreen.Y,
                secondScreen.X,
                secondScreen.Y,
                    config.EspSkeletonThickness,
                    color
                )
            end
        end
    end

    local head = previewModel:FindFirstChild("Head")
    previewHeadMarker.Visible = enabled and config.EspSkeleton and head ~= nil and head:IsA("BasePart")
    previewHeadStroke.Color = color
    previewHeadStroke.Thickness = config.EspSkeletonThickness
    if previewHeadMarker.Visible then
        local headCenter = previewCamera:WorldToViewportPoint(head.Position)
        local headEdge = previewCamera:WorldToViewportPoint(
            head.Position + previewCamera.CFrame.RightVector * (head.Size.X * 0.5)
        )
        if headCenter.Z > 0 and headEdge.Z > 0 then
            local radiusPixels = math.max(
                (Vector2.new(
                    (headCenter.X - headEdge.X) * viewportSize.X,
                    (headCenter.Y - headEdge.Y) * viewportSize.Y
                )).Magnitude,
                2
            )
            local radiusX = radiusPixels / viewportSize.X
            local radiusY = radiusPixels / viewportSize.Y
            previewHeadMarker.Position = UDim2.fromScale(
                headCenter.X - radiusX,
                headCenter.Y - radiusY
            )
            previewHeadMarker.Size = UDim2.fromScale(radiusX * 2, radiusY * 2)
        else
            previewHeadMarker.Visible = false
        end
    end

    local root = getRoot(previewModel)
    previewTracer.Visible = enabled and config.EspTracers and root ~= nil
    previewTracer.BackgroundColor3 = color
    if previewTracer.Visible then
        local rootScreen = previewCamera:WorldToViewportPoint(root.Position)
        if rootScreen.Z > 0 then
            setPreviewLine(
                previewTracer,
                0.5, 0.99,
                rootScreen.X,
                rootScreen.Y,
                config.EspTracerThickness,
                color
            )
        else
            previewTracer.Visible = false
        end
    end
end
local function makePage(name)
    local page = makeInstance("ScrollingFrame", {
        Name = name,
        Position = UDim2.fromOffset(12, 12),
        Size = UDim2.new(0.55, -18, 1, -24),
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

local function addToggle(parent, labelText, key, description, onChanged)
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
        refresh()
        if onChanged then
            onChanged(config[key])
        end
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
addSlider(espPage, "Espessura do esqueleto", "EspSkeletonThickness", 1, 5, 0.5, " px")
addSlider(espPage, "Espessura da caixa", "EspBoxThickness", 1, 5, 0.5, " px")
addSlider(espPage, "Espessura da linha até jogador", "EspTracerThickness", 1, 5, 0.5, " px")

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
aimStatus = makeLabel(aimPage, "Aimbot: aguardando botão direito.", 10, MUTED, Enum.Font.Gotham)
aimStatus.Size = UDim2.new(1, -4, 0, 30)
aimStatus.TextWrapped = true

addSection(aimPage, "COR E CONTORNO DO FOV")
addToggle(aimPage, "RGB dinâmico", "AimFovRainbow")
addSlider(aimPage, "Velocidade RGB", "AimFovRainbowSpeed", 0.1, 2, 0.1, "x")
addSlider(aimPage, "Espessura do FOV", "AimFovThickness", 1, 5, 0.5, " px")
addSlider(aimPage, "Vermelho", "AimFovColorR", 0, 255, 1)
addSlider(aimPage, "Verde", "AimFovColorG", 0, 255, 1)
addSlider(aimPage, "Azul", "AimFovColorB", 0, 255, 1)

local silentPage = makePage("SILENT")
addSection(silentPage, "SILENT AIM  /  DISPARO")
silentAimStatus = makeLabel(silentPage, "Silent Aim: aguardando hook.", 10, MUTED, Enum.Font.Gotham)
silentAimStatus.Size = UDim2.new(1, -4, 0, 30)
silentAimStatus.TextWrapped = true
addToggle(silentPage, "Silent Aim ativado", "SilentEnabled", "Redireciona o disparo para o alvo selecionado.")
addToggle(silentPage, "Limitar pelo FOV", "SilentUseFov")
addToggle(silentPage, "Círculo de FOV", "SilentShowFov")
addToggle(silentPage, "Ignorar aliados", "SilentTeamCheck")
addToggle(silentPage, "Checagem de visibilidade", "SilentVisibleCheck")
addToggle(silentPage, "Incluir dummies", "SilentIncludeDummies")
addChoice(silentPage, "Parte do alvo", "SilentPart", { "Head", "HumanoidRootPart", "UpperTorso" })
addSlider(silentPage, "FOV", "SilentFov", 30, 400, 5, " px")
addSlider(silentPage, "Distância máxima", "SilentMaxDistance", 100, 3000, 50, " studs")
local silentAimNote = makeLabel(
    silentPage,
    "A direção é ajustada no disparo; suavização do cursor não se aplica.",
    10,
    MUTED,
    Enum.Font.Gotham
)
silentAimNote.Size = UDim2.new(1, -4, 0, 30)
addSection(silentPage, "COR E CONTORNO DO FOV")
addToggle(silentPage, "RGB dinâmico", "SilentFovRainbow")
addSlider(silentPage, "Velocidade RGB", "SilentFovRainbowSpeed", 0.1, 2, 0.1, "x")
addSlider(silentPage, "Espessura do FOV", "SilentFovThickness", 1, 5, 0.5, " px")
addSlider(silentPage, "Vermelho", "SilentFovColorR", 0, 255, 1)
addSlider(silentPage, "Verde", "SilentFovColorG", 0, 255, 1)
addSlider(silentPage, "Azul", "SilentFovColorB", 0, 255, 1)

local miscPage = makePage("MISC")
addSection(miscPage, "MISC  /  MOVIMENTO")
addToggle(miscPage, "Spinbot", "SpinbotEnabled", "Gira o personagem enquanto estiver ativado.")
addSlider(miscPage, "Velocidade", "SpinbotSpeed", 60, 3600, 30, " °/s")
addToggle(miscPage, "Sentido inverso", "SpinbotReverse", "Inverte a direção da rotação.")
addToggle(miscPage, "Jitter de velocidade", "SpinbotJitter", "Varia a velocidade em intervalos curtos.")
addSlider(miscPage, "Intensidade do jitter", "SpinbotJitterAmount", 0, 100, 1, "%")
addSection(miscPage, "COMBATE")
addToggle(miscPage, "No Recoil", "NoRecoilEnabled", "Remove o recuo vertical e horizontal.", setNoRecoilEnabled)
noRecoilStatus = makeLabel(miscPage, "No Recoil: OFF", 10, MUTED, Enum.Font.Gotham)
noRecoilStatus.Size = UDim2.new(1, -4, 0, 24)
noRecoilStatus.TextWrapped = true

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
    AimFovRainbowSpeed = { 0.1, 2 },
    AimFovThickness = { 1, 5 },
    SilentFov = { 30, 400 },
    SilentMaxDistance = { 100, 3000 },
    SilentFovColorR = { 0, 255 },
    SilentFovColorG = { 0, 255 },
    SilentFovColorB = { 0, 255 },
    SilentFovRainbowSpeed = { 0.1, 2 },
    SilentFovThickness = { 1, 5 },
    EspSkeletonThickness = { 1, 5 },
    EspBoxThickness = { 1, 5 },
    EspTracerThickness = { 1, 5 },
    SpinbotSpeed = { 60, 3600 },
    SpinbotJitterAmount = { 0, 100 },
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
    setNoRecoilEnabled(config.NoRecoilEnabled)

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
        button.BackgroundColor3 = selected and Color3.fromRGB(27, 74, 94) or Color3.fromRGB(18, 19, 24)
        button.TextColor3 = selected and TEXT or MUTED
    end

    local labels = {
        ESP = "◉   Wallhack  /  Players",
        AIM = "◈   Aim Assistance  /  Aimbot",
        SILENT = "◈   Silent Aim  /  Fire",
        MISC = "⚙   Misc  /  Movement",
        CONFIG = "⚙   Settings  /  Configs",
    }
    breadcrumb.Text = labels[name] or name
    previewTitle.Text = name == "CONFIG" and "CONFIGURATION" or "PLAYER PREVIEW"
end

for index, name in ipairs({ "ESP", "AIM", "SILENT", "MISC", "CONFIG" }) do
    local labels = {
        ESP = "◉   Players",
        AIM = "◈   Aimbot",
        SILENT = "◈   Silent Aim",
        MISC = "⚙   Misc",
        CONFIG = "⚙   Configs",
    }
    local button = makeButton(tabList, labels[name])
    button.LayoutOrder = index
    button.Size = UDim2.new(1, 0, 0, 36)
    button.TextSize = 11
    button.Font = Enum.Font.GothamBold
    button.TextXAlignment = Enum.TextXAlignment.Left
    makeInstance("UIPadding", { PaddingLeft = UDim.new(0, 10) }, button)
    tabs[name] = button

    connect(button.Activated, function()
        selectTab(name)
    end)
end

connect(searchBox:GetPropertyChangedSignal("Text"), function()
    local query = string.lower(searchBox.Text)
    for name, button in pairs(tabs) do
        local text = string.lower(button.Text)
        button.Visible = query == "" or string.find(text, query, 1, true) ~= nil
    end
end)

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
        aimTargetPart = nil
        setAimStatus("Segure o botão direito para acompanhar.", MUTED)
    end
end)

gui.Enabled = true
installSilentHook()
