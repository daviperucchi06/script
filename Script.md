-- Redline — ESP e aim configuráveis para Solara V3
-- Botão direito: segurar para mirar
-- F4: minimizar/restaurar | F5: alternar ESP | F6: alternar aim
-- A imagem pitoco.png é carregada por getcustomasset.

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local localPlayer = Players.LocalPlayer

local env = (type(getgenv) == "function" and getgenv()) or _G
if type(env.__REDLINE_CLEANUP) == "function" then
    pcall(env.__REDLINE_CLEANUP)
end

local config = {
    EspEnabled = true,
    EspBoxes = true,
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

local running = true
local aimHeld = false
local uiVisible = true
local connections = {}
local drawings = {}
local espObjects = {}

local RED = Color3.fromRGB(235, 42, 55)
local DARK_RED = Color3.fromRGB(105, 18, 27)
local PANEL = Color3.fromRGB(15, 16, 19)
local ROW = Color3.fromRGB(29, 30, 36)
local TEXT = Color3.fromRGB(240, 240, 244)
local MUTED = Color3.fromRGB(155, 158, 168)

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

local function hideObjects(objects)
    if not objects then
        return
    end

    for _, drawing in pairs(objects) do
        pcall(function()
            drawing.Visible = false
        end)
    end
end

local function destroyObjects(objects)
    if not objects then
        return
    end

    for _, drawing in pairs(objects) do
        removeDrawing(drawing)
    end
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

                if projected.Z <= 0.05 then
                    return nil
                end

                if projected.X ~= projected.X or projected.Y ~= projected.Y then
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

    -- Drawing e WorldToViewportPoint usam coordenadas a partir do viewport,
    -- sem adicionar o recuo da barra superior do Roblox.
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

    -- 0 = movimento instantâneo; 100 = movimento mínimo, mas contínuo.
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
    Size = UDim2.fromOffset(440, 490),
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
local toggleRefreshers = {}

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

    toggleRefreshers[key] = refresh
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
addInfoRow(infoPage, "F5  —  ESP", "Alterna todos os desenhos de ESP.")
addInfoRow(infoPage, "F6  —  Aim", "Alterna o aim; segure o botão direito.")
addInfoRow(infoPage, "Solara V3", "Painel local, sem bibliotecas externas.")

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

for index, name in ipairs({ "VISUALS", "AIM", "INFO" }) do
    local button = makeButton(tabbar, name)
    button.LayoutOrder = index
    button.Size = UDim2.new(1 / 3, -6, 1, 0)
    button.TextSize = 11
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
        if toggleRefreshers.EspEnabled then
            toggleRefreshers.EspEnabled()
        end
    elseif input.KeyCode == Enum.KeyCode.F6 then
        config.AimEnabled = not config.AimEnabled
        if toggleRefreshers.AimEnabled then
            toggleRefreshers.AimEnabled()
        end
    end
end)

connect(UserInputService.InputEnded, function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        aimHeld = false
    end
end)

gui.Enabled = true
