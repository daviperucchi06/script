-- Redline — ESP e aim configuráveis para Solara V3
-- Botão direito: segurar para mirar
-- F4: minimizar/restaurar | F5: alternar ESP | F6: alternar aim
-- Configs: aba CONFIG; arquivos ficam em RedlineConfigs no workspace do Solara.

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local HttpService = game:GetService("HttpService")

local localPlayer = Players.LocalPlayer

local env = (type(getgenv) == "function" and getgenv()) or _G
if type(env.__REDLINE_CLEANUP) == "function" then
    pcall(env.__REDLINE_CLEANUP)
end

local defaultConfig = {
    EspEnabled = true,
    EspBoxes = true,
    EspSkeleton = true,
    EspNames = true,
    EspHealth = true,
    EspDistance = true,
    EspTeamCheck = true,
    EspMaxDistance = 1500,

    AimEnabled = true,
    AimShowFov = true,
    AimTeamCheck = true,
    AimVisibleCheck = false,
    AimPart = "Head",
    AimFov = 140,
    AimSmooth = 0,
    AimMaxDistance = 1500,
}

local config = table.clone(defaultConfig)
local running = true
local aimHeld = false
local uiVisible = true
local connections = {}
local drawings = {}
local espObjects = {}
local configRefreshers = {}

local RED = Color3.fromRGB(235, 42, 55)
local DARK_RED = Color3.fromRGB(105, 18, 27)
local PANEL = Color3.fromRGB(15, 16, 19)
local ROW = Color3.fromRGB(29, 30, 36)
local TEXT = Color3.fromRGB(240, 240, 244)
local MUTED = Color3.fromRGB(155, 158, 168)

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

local function visitDrawings(value, callback)
    if type(value) == "table" then
        for _, child in pairs(value) do
            visitDrawings(child, callback)
        end
    else
        pcall(callback, value)
    end
end

local function hideObjects(objects)
    if not objects then
        return
    end

    visitDrawings(objects, function(drawing)
        drawing.Visible = false
    end)
end

local function removeDrawing(drawing)
    if drawing then
        pcall(function()
            drawing:Remove()
        end)
    end
end

local function destroyObjects(objects)
    if not objects then
        return
    end

    visitDrawings(objects, removeDrawing)
end

local function cleanup()
    if not running then
        return
    end

    running = false
    aimHeld = false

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

    if env.__REDLINE_GUI then
        pcall(function()
            env.__REDLINE_GUI:Destroy()
        end)
    end

    env.__REDLINE_GUI = nil
    env.__REDLINE_CLEANUP = nil
end

env.__REDLINE_CLEANUP = cleanup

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

local function sameEspTeam(player)
    return config.EspTeamCheck
        and localPlayer.Team ~= nil
        and player.Team ~= nil
        and player.Team == localPlayer.Team
end

local function sameAimTeam(player)
    return config.AimTeamCheck
        and localPlayer.Team ~= nil
        and player.Team ~= nil
        and player.Team == localPlayer.Team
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
    if head and head:IsA("BasePart") then
        local center = camera:WorldToViewportPoint(head.Position)
        local edge = camera:WorldToViewportPoint(
            head.Position + camera.CFrame.RightVector * (head.Size.X * 0.5)
        )

        if center.Z > 0 and edge.Z > 0 then
            local radius = math.clamp(
                (Vector2.new(center.X, center.Y) - Vector2.new(edge.X, edge.Y)).Magnitude,
                2,
                50
            )
            objects.headCircle.Position = Vector2.new(center.X, center.Y)
            objects.headCircle.Radius = radius
            objects.headCircle.Visible = true
        else
            objects.headCircle.Visible = false
        end
    else
        objects.headCircle.Visible = false
    end
end

local function updateEsp(player, camera, localRoot)
    local objects = ensureEspObjects(player)
    local character = player.Character
    local humanoid = getAliveHumanoid(character)
    local root = getRoot(character)

    if not config.EspEnabled
        or player == localPlayer
        or not humanoid
        or not root
        or not localRoot
        or sameEspTeam(player)
    then
        hideObjects(objects)
        return
    end

    local distance = (root.Position - localRoot.Position).Magnitude
    if distance > config.EspMaxDistance then
        hideObjects(objects)
        return
    end

    if config.EspSkeleton then
        updateSkeleton(objects, camera, character, humanoid)
    else
        hideObjects(objects.skeletonLines)
        objects.headCircle.Visible = false
    end

    local minX, minY, maxX, maxY = projectCharacterBounds(camera, character)
    if not minX then
        hideObjects(objects)
        return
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
        objects.healthFill.Color = Color3.fromRGB(
            math.floor(255 * (1 - healthRatio)),
            math.floor(220 * healthRatio),
            45
        )
    end
end

local function getAimPart(character)
    if not character then
        return nil
    end

    if config.AimPart == "HumanoidRootPart" then
        return getRoot(character)
    end

    return character:FindFirstChild("Head")
end

local function isFocused()
    if type(isrbxactive) ~= "function" then
        return true
    end

    local ok, active = pcall(isrbxactive)
    return ok and active == true
end

local function hasLineOfSight(camera, targetCharacter, targetPart)
    local localCharacter = localPlayer.Character
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = localCharacter and { localCharacter } or {}
    params.IgnoreWater = true

    local origin = camera.CFrame.Position
    local direction = targetPart.Position - origin
    local result = workspace:Raycast(origin, direction, params)

    return result == nil or result.Instance:IsDescendantOf(targetCharacter)
end

local function acquireAimTarget(camera, localRoot, center)
    local bestPart = nil
    local bestScreenDistance = config.AimFov

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= localPlayer and not sameAimTeam(player) then
            local character = player.Character
            local humanoid = getAliveHumanoid(character)
            local root = getRoot(character)
            local part = getAimPart(character)

            if humanoid and root and part then
                local worldDistance = (root.Position - localRoot.Position).Magnitude

                if worldDistance <= config.AimMaxDistance then
                    local projected = camera:WorldToViewportPoint(part.Position)

                    if projected.Z > 0 then
                        local screenDistance = (
                            Vector2.new(projected.X, projected.Y) - center
                        ).Magnitude

                        if screenDistance <= bestScreenDistance then
                            local visible = not config.AimVisibleCheck
                                or hasLineOfSight(camera, character, part)

                            if visible then
                                bestScreenDistance = screenDistance
                                bestPart = part
                            end
                        end
                    end
                end
            end
        end
    end

    return bestPart
end

local function roundPixel(value)
    if value >= 0 then
        return math.floor(value + 0.5)
    end
    return math.ceil(value - 0.5)
end

local function updateFrame()
    if not running then
        return
    end

    local camera = workspace.CurrentCamera
    if not camera then
        fovCircle.Visible = false
        return
    end

    -- A projeção do ESP, do FOV e do alvo usa o mesmo espaço do Drawing.
    local center = camera.ViewportSize * 0.5
    fovCircle.Position = center
    fovCircle.Radius = config.AimFov
    fovCircle.Visible = config.AimEnabled and config.AimShowFov

    local localCharacter = localPlayer.Character
    local localHumanoid = getAliveHumanoid(localCharacter)
    local localRoot = localHumanoid and getRoot(localCharacter) or nil

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= localPlayer then
            updateEsp(player, camera, localRoot)
        end
    end

    if not config.AimEnabled or not aimHeld or not localRoot or not isFocused() then
        return
    end

    local part = acquireAimTarget(camera, localRoot, center)
    if not part then
        return
    end

    local projected = camera:WorldToViewportPoint(part.Position)
    local delta = Vector2.new(projected.X, projected.Y) - center

    -- 0 = instantâneo; 100 = suavização máxima, ainda com movimento contínuo.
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

connect(RunService.RenderStepped, updateFrame)

connect(Players.PlayerRemoving, function(player)
    destroyObjects(espObjects[player])
    espObjects[player] = nil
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
        TextSize = 13,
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
guiParent = guiParent or localPlayer:WaitForChild("PlayerGui")

local gui = makeInstance("ScreenGui", {
    Name = "RedlinePanel",
    ResetOnSpawn = false,
    IgnoreGuiInset = true,
    DisplayOrder = 9999,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
}, guiParent)
env.__REDLINE_GUI = gui

local panel = makeInstance("Frame", {
    Name = "Panel",
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new(0.5, 0, 0.5, 0),
    Size = UDim2.fromOffset(440, 510),
    BackgroundColor3 = PANEL,
    BorderSizePixel = 0,
}, gui)
addCorner(panel, 12)
addStroke(panel, DARK_RED, 1.5, 0.05)

local topbar = makeInstance("Frame", {
    Name = "Topbar",
    Size = UDim2.new(1, 0, 0, 52),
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

local title = makeLabel(topbar, "REDLINE", 18, TEXT, Enum.Font.GothamBold)
title.Position = UDim2.fromOffset(16, 5)
title.Size = UDim2.new(1, -120, 0, 24)

local subtitle = makeLabel(topbar, "ROBLOX  /  SOLARA V3", 10, MUTED, Enum.Font.GothamMedium)
subtitle.Position = UDim2.fromOffset(17, 29)
subtitle.Size = UDim2.new(1, -130, 0, 15)

local closeButton = makeButton(topbar, "×")
closeButton.Size = UDim2.fromOffset(30, 28)
closeButton.Position = UDim2.new(1, -42, 0, 12)
closeButton.TextSize = 20
closeButton.BackgroundColor3 = Color3.fromRGB(55, 23, 29)

local minimizeButton = makeButton(topbar, "−")
minimizeButton.Size = UDim2.fromOffset(30, 28)
minimizeButton.Position = UDim2.new(1, -78, 0, 12)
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
    Name = "RedlineRestore",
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

local fallbackLabel = makeLabel(restoreButton, "P", 24, TEXT, Enum.Font.GothamBold)
fallbackLabel.Size = UDim2.fromScale(1, 1)
fallbackLabel.TextXAlignment = Enum.TextXAlignment.Center
fallbackLabel.Visible = iconAsset == nil
fallbackLabel.ZIndex = 101

if not iconAsset then
    warn("[Redline] Imagem não encontrada. Coloque pitoco.png na pasta workspace do Solara.")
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
    Position = UDim2.fromOffset(12, 62),
    Size = UDim2.new(1, -24, 0, 36),
    BackgroundTransparency = 1,
}, panel)

makeInstance("UIListLayout", {
    FillDirection = Enum.FillDirection.Horizontal,
    Padding = UDim.new(0, 8),
    SortOrder = Enum.SortOrder.LayoutOrder,
}, tabbar)

local pageHolder = makeInstance("Frame", {
    Position = UDim2.fromOffset(12, 106),
    Size = UDim2.new(1, -24, 1, -118),
    BackgroundTransparency = 1,
    ClipsDescendants = true,
}, panel)

local pages = {}
local tabs = {}
local activeTab = "VISUALS"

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
        local alpha = math.clamp((config[key] - minimum) / (maximum - minimum), 0, 1)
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

local function addInfoRow(parent, titleText, detailText)
    local row = makeInstance("Frame", {
        Size = UDim2.new(1, -4, 0, 54),
        BackgroundColor3 = ROW,
        BorderSizePixel = 0,
    }, parent)
    addCorner(row, 8)

    local titleLabel = makeLabel(row, titleText, 13, TEXT, Enum.Font.GothamBold)
    titleLabel.Position = UDim2.fromOffset(12, 6)
    titleLabel.Size = UDim2.new(1, -20, 0, 18)

    local detail = makeLabel(row, detailText, 11, MUTED, Enum.Font.Gotham)
    detail.Position = UDim2.fromOffset(12, 29)
    detail.Size = UDim2.new(1, -20, 0, 16)
end

local visualPage = makePage("VISUALS")
addSection(visualPage, "ESP  /  VISUALS")
addToggle(visualPage, "ESP ativado", "EspEnabled", "Desliga ou liga todos os marcadores.")
addToggle(visualPage, "Caixas", "EspBoxes")
addToggle(visualPage, "Esqueleto", "EspSkeleton", "Desenha braços, tronco, pernas e cabeça.")
addToggle(visualPage, "Nome do jogador", "EspNames")
addToggle(visualPage, "Barra de vida", "EspHealth")
addToggle(visualPage, "Distância", "EspDistance")
addToggle(visualPage, "Ignorar aliados", "EspTeamCheck")
addSlider(visualPage, "Distância máxima do ESP", "EspMaxDistance", 100, 3000, 50, " studs")

local aimPage = makePage("AIM")
addSection(aimPage, "AIM  /  CONTROLE")
addToggle(aimPage, "Aim ativado", "AimEnabled", "Segure o botão direito para acompanhar o alvo.")
addToggle(aimPage, "Círculo de FOV", "AimShowFov")
addToggle(aimPage, "Ignorar aliados", "AimTeamCheck")
addToggle(aimPage, "Checagem de visibilidade", "AimVisibleCheck", "Evita escolher alvos atrás de obstáculos.")
addChoice(aimPage, "Parte do alvo", "AimPart", { "Head", "HumanoidRootPart" })
addSlider(aimPage, "FOV", "AimFov", 30, 400, 5, " px")
addSlider(aimPage, "Suavização (0 = instantânea)", "AimSmooth", 0, 100, 1, "%")
addSlider(aimPage, "Distância máxima do aim", "AimMaxDistance", 100, 3000, 50, " studs")

local infoPage = makePage("INFO")
addSection(infoPage, "REDLINE  /  ATALHOS")
addInfoRow(infoPage, "F4  —  Painel", "Minimiza ou restaura a janela.")
addInfoRow(infoPage, "F5  —  ESP", "Alterna os desenhos de ESP.")
addInfoRow(infoPage, "F6  —  Aim", "Alterna o aim; segure o botão direito.")
addInfoRow(infoPage, "Configs", "Salve, exporte ou importe na aba CONFIG.")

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
    AimFov = { 30, 400 },
    AimSmooth = { 0, 100 },
    AimMaxDistance = { 100, 3000 },
}

local validAimParts = {
    Head = true,
    HumanoidRootPart = true,
}

local function ensureFolder(path)
    if type(isfolder) ~= "function" or type(makefolder) ~= "function" then
        return false, "API de pastas indisponível."
    end

    local ok, exists = pcall(isfolder, path)
    if ok and exists then
        return true
    end

    local made, err = pcall(makefolder, path)
    if not made then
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
        return nil, "Use somente letras, números, _ ou - no nome."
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
        return false, "API writefile indisponível no executor."
    end

    local ok, json = pcall(function()
        return HttpService:JSONEncode(configPayload())
    end)
    if not ok then
        return false, "Falha ao gerar JSON: " .. tostring(json)
    end

    local wrote, err = pcall(writefile, path, json)
    if not wrote then
        return false, "Falha ao gravar arquivo: " .. tostring(err)
    end

    return true
end

local function validateImportedSettings(decoded)
    if type(decoded) ~= "table" then
        return nil, "O JSON não contém um objeto de configuração."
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
        elseif key == "AimPart" then
            if not validAimParts[value] then
                return nil, "Parte de aim inválida."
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
    configStatus.TextColor3 = ok and Color3.fromRGB(110, 220, 145) or RED
end

local function exportConfig()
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

    local exportOk, exportError = ensureFolder(EXPORT_FOLDER)
    if not exportOk then
        configStatus.Text = exportError
        configStatus.TextColor3 = RED
        return
    end

    local path = EXPORT_FOLDER .. "/" .. name .. "-export.json"
    local ok, err = writeConfig(path)
    configStatus.Text = ok and ("Exportado: " .. path) or err
    configStatus.TextColor3 = ok and Color3.fromRGB(110, 220, 145) or RED
end

local function importConfig()
    local name, nameError = normalizeConfigName()
    if not name then
        configStatus.Text = nameError
        configStatus.TextColor3 = RED
        return
    end

    if type(isfile) ~= "function" or type(readfile) ~= "function" then
        configStatus.Text = "API de leitura de arquivos indisponível."
        configStatus.TextColor3 = RED
        return
    end

    local candidates = {
        CONFIG_FOLDER .. "/" .. name .. ".json",
        EXPORT_FOLDER .. "/" .. name .. "-export.json",
    }

    local path
    for _, candidate in ipairs(candidates) do
        local ok, exists = pcall(isfile, candidate)
        if ok and exists then
            path = candidate
            break
        end
    end

    if not path then
        configStatus.Text = "Config não encontrada. Tente salvar ou exportar primeiro."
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

    local validated, validationError = validateImportedSettings(decoded)
    if not validated then
        configStatus.Text = validationError
        configStatus.TextColor3 = RED
        return
    end

    for key, value in pairs(validated) do
        config[key] = value
    end

    refreshConfigUI()
    configStatus.Text = "Importado: " .. path
    configStatus.TextColor3 = Color3.fromRGB(110, 220, 145)
end

connect(saveButton.Activated, saveConfig)
connect(exportButton.Activated, exportConfig)
connect(importButton.Activated, importConfig)

local function selectTab(name)
    for pageName, page in pairs(pages) do
        page.Visible = pageName == name
    end

    for tabName, button in pairs(tabs) do
        local selected = tabName == name
        button.BackgroundColor3 = selected and DARK_RED or ROW
        button.TextColor3 = selected and TEXT or MUTED
    end
end

for index, name in ipairs({ "VISUALS", "AIM", "INFO", "CONFIG" }) do
    local button = makeButton(tabbar, name)
    button.LayoutOrder = index
    button.Size = UDim2.new(1 / 4, -6, 1, 0)
    button.TextSize = 10
    button.Font = Enum.Font.GothamBold
    tabs[name] = button

    connect(button.Activated, function()
        activeTab = name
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
