-- PIRUKISX Debug Panel
-- LocalScript para Roblox Studio.
-- O preview usa elementos fictícios e não procura nem altera outros jogadores.

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local COLORS = {
    Background = Color3.fromRGB(13, 14, 18),
    Rail = Color3.fromRGB(10, 11, 15),
    Panel = Color3.fromRGB(19, 21, 27),
    Card = Color3.fromRGB(24, 27, 34),
    Active = Color3.fromRGB(31, 35, 44),
    Border = Color3.fromRGB(42, 47, 58),
    Text = Color3.fromRGB(233, 237, 244),
    Muted = Color3.fromRGB(132, 140, 154),
    Accent = Color3.fromRGB(42, 185, 235),
    Off = Color3.fromRGB(63, 68, 80),
}

local defaults = {
    BoxEnabled = true,
    SkeletonEnabled = true,
    TracerEnabled = true,
    FovEnabled = true,

    BoxThickness = 2,
    SkeletonThickness = 2,
    TracerThickness = 2,
    FovThickness = 2,
    FovRadius = 90,

    EspColor = Color3.fromRGB(42, 185, 235),
    FovColor = Color3.fromRGB(255, 85, 95),
    EspRainbow = false,
    FovRainbow = false,
}

local config = {}
for key, value in pairs(defaults) do
    config[key] = value
end

local controls = {}

local previousGui = playerGui:FindFirstChild("PIRUKISXDebugPanel")
if previousGui then
    previousGui:Destroy()
end

local previousSettings = playerGui:FindFirstChild("PIRUKISXDebugSettings")
if previousSettings then
    previousSettings:Destroy()
end

local settingsFolder = Instance.new("Folder")
settingsFolder.Name = "PIRUKISXDebugSettings"
settingsFolder.Parent = playerGui

local settingsChanged = Instance.new("BindableEvent")
settingsChanged.Name = "SettingsChanged"
settingsChanged.Parent = settingsFolder

local function publishSettings()
    for key, value in pairs(config) do
        settingsFolder:SetAttribute(key, value)
    end

    settingsChanged:Fire(config)
end

local function addCorner(object, radius)
    local item = Instance.new("UICorner")
    item.CornerRadius = UDim.new(0, radius or 8)
    item.Parent = object
    return item
end

local function addStroke(object, color, thickness)
    local item = Instance.new("UIStroke")
    item.Color = color or COLORS.Border
    item.Thickness = thickness or 1
    item.Parent = object
    return item
end

local function makeLabel(parent, text, size, position, textSize, color, font)
    local item = Instance.new("TextLabel")
    item.BackgroundTransparency = 1
    item.Size = size
    item.Position = position
    item.Font = font or Enum.Font.Gotham
    item.Text = text
    item.TextSize = textSize or 12
    item.TextColor3 = color or COLORS.Text
    item.TextXAlignment = Enum.TextXAlignment.Left
    item.TextYAlignment = Enum.TextYAlignment.Center
    item.Parent = parent
    return item
end

local gui = Instance.new("ScreenGui")
gui.Name = "PIRUKISXDebugPanel"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 50
gui.Parent = playerGui

local main = Instance.new("Frame")
main.Name = "Main"
main.AnchorPoint = Vector2.new(0.5, 0.5)
main.Position = UDim2.fromScale(0.5, 0.5)
main.Size = UDim2.fromOffset(1040, 640)
main.BackgroundColor3 = COLORS.Background
main.BorderSizePixel = 0
main.Parent = gui
addCorner(main, 10)
addStroke(main, COLORS.Border, 1)

local scale = Instance.new("UIScale")
scale.Parent = main

local function updateScale()
    local camera = workspace.CurrentCamera
    if not camera then
        return
    end

    local viewport = camera.ViewportSize
    scale.Scale = math.clamp(
        math.min((viewport.X - 24) / 1040, (viewport.Y - 24) / 640),
        0.55,
        1
    )
end

updateScale()

local camera = workspace.CurrentCamera
if camera then
    camera:GetPropertyChangedSignal("ViewportSize"):Connect(updateScale)
end

-- Cabeçalho
local header = Instance.new("Frame")
header.Name = "Header"
header.Size = UDim2.new(1, 0, 0, 52)
header.BackgroundColor3 = COLORS.Panel
header.BorderSizePixel = 0
header.Parent = main
addCorner(header, 10)

local headerCover = Instance.new("Frame")
headerCover.Position = UDim2.new(0, 0, 1, -10)
headerCover.Size = UDim2.new(1, 0, 0, 10)
headerCover.BackgroundColor3 = COLORS.Panel
headerCover.BorderSizePixel = 0
headerCover.Parent = header

local logoMark = Instance.new("Frame")
logoMark.Position = UDim2.new(0, 18, 0.5, -10)
logoMark.Size = UDim2.fromOffset(20, 20)
logoMark.BackgroundColor3 = COLORS.Accent
logoMark.BorderSizePixel = 0
logoMark.Parent = header
addCorner(logoMark, 6)

makeLabel(
    header,
    "PIRUKISX  /  DEBUG PANEL",
    UDim2.new(0, 280, 1, 0),
    UDim2.new(0, 48, 0, 0),
    14,
    COLORS.Text,
    Enum.Font.GothamBold
)

local headerHint = makeLabel(
    header,
    "VISUALS SETTINGS",
    UDim2.new(0, 220, 1, 0),
    UDim2.new(1, -265, 0, 0),
    10,
    COLORS.Muted,
    Enum.Font.GothamMedium
)
headerHint.TextXAlignment = Enum.TextXAlignment.Right

local minimizeButton = Instance.new("TextButton")
minimizeButton.Size = UDim2.fromOffset(34, 30)
minimizeButton.Position = UDim2.new(1, -44, 0.5, -15)
minimizeButton.BackgroundColor3 = COLORS.Card
minimizeButton.BorderSizePixel = 0
minimizeButton.Font = Enum.Font.GothamBold
minimizeButton.Text = "—"
minimizeButton.TextSize = 16
minimizeButton.TextColor3 = COLORS.Text
minimizeButton.Parent = header
addCorner(minimizeButton, 7)

local restoreButton = Instance.new("TextButton")
restoreButton.Name = "RestoreButton"
restoreButton.AnchorPoint = Vector2.new(0, 0.5)
restoreButton.Position = UDim2.new(0, 18, 0.5, 0)
restoreButton.Size = UDim2.fromOffset(52, 52)
restoreButton.BackgroundColor3 = COLORS.Panel
restoreButton.BorderSizePixel = 0
restoreButton.Font = Enum.Font.GothamBold
restoreButton.Text = "PX"
restoreButton.TextSize = 16
restoreButton.TextColor3 = COLORS.Accent
restoreButton.Visible = false
restoreButton.Parent = gui
addCorner(restoreButton, 14)
addStroke(restoreButton, COLORS.Accent, 1)

minimizeButton.MouseButton1Click:Connect(function()
    main.Visible = false
    restoreButton.Visible = true
end)

restoreButton.MouseButton1Click:Connect(function()
    main.Visible = true
    restoreButton.Visible = false
end)

-- Arrastar pela barra superior
do
    local dragging = false
    local startPointer
    local startPosition

    header.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            startPointer = input.Position
            startPosition = main.Position
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if not dragging then
            return
        end

        if input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch then
            local delta = input.Position - startPointer
            main.Position = UDim2.new(
                startPosition.X.Scale,
                startPosition.X.Offset + delta.X,
                startPosition.Y.Scale,
                startPosition.Y.Offset + delta.Y
            )
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
end

-- Trilho lateral e navegação
local rail = Instance.new("Frame")
rail.Position = UDim2.new(0, 0, 0, 52)
rail.Size = UDim2.new(0, 58, 1, -52)
rail.BackgroundColor3 = COLORS.Rail
rail.BorderSizePixel = 0
rail.Parent = main

local railDivider = Instance.new("Frame")
railDivider.Position = UDim2.new(1, -1, 0, 0)
railDivider.Size = UDim2.new(0, 1, 1, 0)
railDivider.BackgroundColor3 = COLORS.Border
railDivider.BorderSizePixel = 0
railDivider.Parent = rail

local nav = Instance.new("Frame")
nav.Position = UDim2.new(0, 58, 0, 52)
nav.Size = UDim2.new(0, 190, 1, -52)
nav.BackgroundColor3 = COLORS.Panel
nav.BorderSizePixel = 0
nav.Parent = main

local navDivider = Instance.new("Frame")
navDivider.Position = UDim2.new(1, -1, 0, 0)
navDivider.Size = UDim2.new(0, 1, 1, 0)
navDivider.BackgroundColor3 = COLORS.Border
navDivider.BorderSizePixel = 0
navDivider.Parent = nav

makeLabel(
    nav,
    "CONFIGURAÇÃO",
    UDim2.new(1, -24, 0, 30),
    UDim2.new(0, 14, 0, 16),
    10,
    COLORS.Muted,
    Enum.Font.GothamBold
)

local content = Instance.new("Frame")
content.Name = "Content"
content.Position = UDim2.new(0, 248, 0, 52)
content.Size = UDim2.new(1, -248, 1, -52)
content.BackgroundTransparency = 1
content.Parent = main

local pages = {}
local navButtons = {}

local function makePage(name)
    local page = Instance.new("ScrollingFrame")
    page.Name = name
    page.Position = UDim2.new(0, 12, 0, 10)
    page.Size = UDim2.new(1, -310, 1, -20)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 4
    page.ScrollBarImageColor3 = COLORS.Accent
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.CanvasSize = UDim2.new(0, 0, 0, 0)
    page.Visible = false
    page.Parent = content

    local list = Instance.new("UIListLayout")
    list.Padding = UDim.new(0, 10)
    list.SortOrder = Enum.SortOrder.LayoutOrder
    list.Parent = page

    local padding = Instance.new("UIPadding")
    padding.PaddingTop = UDim.new(0, 2)
    padding.PaddingBottom = UDim.new(0, 12)
    padding.PaddingLeft = UDim.new(0, 2)
    padding.PaddingRight = UDim.new(0, 8)
    padding.Parent = page

    pages[name] = page
    return page
end

local visualsPage = makePage("Visuals")
local aimPage = makePage("Aim")
local configPage = makePage("Config")

local function selectPage(name)
    for pageName, page in pairs(pages) do
        page.Visible = pageName == name
    end

    for pageName, button in pairs(navButtons) do
        local selected = pageName == name
        button.BackgroundColor3 = selected and COLORS.Active or COLORS.Panel
        button.TextColor3 = selected and COLORS.Accent or COLORS.Muted
    end

    headerHint.Text = string.upper(name) .. " SETTINGS"
end

local function makeNavButton(name, text, icon, index)
    local button = Instance.new("TextButton")
    button.Position = UDim2.new(0, 10, 0, 58 + (index - 1) * 46)
    button.Size = UDim2.new(1, -20, 0, 38)
    button.BackgroundColor3 = COLORS.Panel
    button.BorderSizePixel = 0
    button.AutoButtonColor = false
    button.Font = Enum.Font.GothamMedium
    button.Text = "  " .. icon .. "    " .. text
    button.TextSize = 12
    button.TextColor3 = COLORS.Muted
    button.TextXAlignment = Enum.TextXAlignment.Left
    button.Parent = nav
    addCorner(button, 7)

    button.MouseButton1Click:Connect(function()
        selectPage(name)
    end)

    navButtons[name] = button
end

makeNavButton("Visuals", "Wallhack", "◈", 1)
makeNavButton("Aim", "Aimbot FOV", "◎", 2)
makeNavButton("Config", "Config", "⚙", 3)

-- Preview fictício, sem leitura de personagens do jogo.
local preview = Instance.new("Frame")
preview.Name = "Preview"
preview.AnchorPoint = Vector2.new(1, 0)
preview.Position = UDim2.new(1, -12, 0, 10)
preview.Size = UDim2.new(0, 282, 1, -20)
preview.BackgroundColor3 = COLORS.Panel
preview.BorderSizePixel = 0
preview.Parent = content
addCorner(preview, 9)
addStroke(preview, COLORS.Border, 1)

makeLabel(
    preview,
    "PREVIEW LOCAL",
    UDim2.new(1, -28, 0, 24),
    UDim2.new(0, 14, 0, 12),
    11,
    COLORS.Text,
    Enum.Font.GothamBold
)

makeLabel(
    preview,
    "Elementos de demonstração",
    UDim2.new(1, -28, 0, 18),
    UDim2.new(0, 14, 0, 36),
    10,
    COLORS.Muted
)

local previewArea = Instance.new("Frame")
previewArea.Position = UDim2.new(0, 12, 0, 68)
previewArea.Size = UDim2.new(1, -24, 1, -82)
previewArea.BackgroundColor3 = Color3.fromRGB(15, 17, 22)
previewArea.BorderSizePixel = 0
previewArea.ClipsDescendants = true
previewArea.Parent = preview
addCorner(previewArea, 8)

local backgroundGradient = Instance.new("UIGradient")
backgroundGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(20, 25, 32)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(13, 15, 20)),
})
backgroundGradient.Rotation = 90
backgroundGradient.Parent = previewArea

local fovCircle = Instance.new("Frame")
fovCircle.Name = "FovPreview"
fovCircle.AnchorPoint = Vector2.new(0.5, 0.5)
fovCircle.Position = UDim2.fromScale(0.5, 0.48)
fovCircle.Size = UDim2.fromOffset(config.FovRadius * 2, config.FovRadius * 2)
fovCircle.BackgroundTransparency = 1
fovCircle.Parent = previewArea
addCorner(fovCircle, 999)
local fovStroke = addStroke(fovCircle, config.FovColor, config.FovThickness)

local sampleBox = Instance.new("Frame")
sampleBox.Name = "SampleBox"
sampleBox.AnchorPoint = Vector2.new(0.5, 0.5)
sampleBox.Position = UDim2.fromScale(0.5, 0.48)
sampleBox.Size = UDim2.fromOffset(74, 138)
sampleBox.BackgroundTransparency = 1
sampleBox.Parent = previewArea
local boxStroke = addStroke(sampleBox, config.EspColor, config.BoxThickness)

local sampleHead = Instance.new("Frame")
sampleHead.AnchorPoint = Vector2.new(0.5, 0.5)
sampleHead.Position = UDim2.new(0.5, 0, 0, 19)
sampleHead.Size = UDim2.fromOffset(24, 24)
sampleHead.BackgroundColor3 = config.EspColor
sampleHead.BorderSizePixel = 0
sampleHead.Parent = sampleBox
addCorner(sampleHead, 999)

local skeleton = {}

local function addSkeletonLine(name, pointA, pointB)
    local line = Instance.new("Frame")
    line.Name = name
    line.AnchorPoint = Vector2.new(0.5, 0.5)
    line.BackgroundColor3 = config.EspColor
    line.BorderSizePixel = 0
    line.Parent = sampleBox

    table.insert(skeleton, {
        Object = line,
        A = pointA,
        B = pointB,
    })
end

addSkeletonLine("Torso", Vector2.new(37, 34), Vector2.new(37, 87))
addSkeletonLine("LeftArm", Vector2.new(37, 43), Vector2.new(13, 72))
addSkeletonLine("RightArm", Vector2.new(37, 43), Vector2.new(61, 72))
addSkeletonLine("LeftLeg", Vector2.new(37, 87), Vector2.new(17, 130))
addSkeletonLine("RightLeg", Vector2.new(37, 87), Vector2.new(57, 130))

local tracer = Instance.new("Frame")
tracer.Name = "TracerPreview"
tracer.AnchorPoint = Vector2.new(0.5, 0.5)
tracer.BackgroundColor3 = config.EspColor
tracer.BorderSizePixel = 0
tracer.Parent = previewArea

local previewCaption = makeLabel(
    previewArea,
    "SAMPLE TARGET",
    UDim2.new(1, -16, 0, 18),
    UDim2.new(0, 8, 1, -24),
    9,
    COLORS.Muted,
    Enum.Font.GothamBold
)
previewCaption.TextXAlignment = Enum.TextXAlignment.Center

local function placeLine(line, pointA, pointB, thickness)
    local delta = pointB - pointA
    line.Position = UDim2.fromOffset(
        (pointA.X + pointB.X) / 2,
        (pointA.Y + pointB.Y) / 2
    )
    line.Size = UDim2.fromOffset(math.max(delta.Magnitude, 1), thickness)
    line.Rotation = math.deg(math.atan2(delta.Y, delta.X))
end

local function updatePreview()
    fovCircle.Visible = config.FovEnabled
    fovCircle.Size = UDim2.fromOffset(config.FovRadius * 2, config.FovRadius * 2)
    fovStroke.Color = config.FovColor
    fovStroke.Thickness = config.FovThickness

    sampleBox.Visible = config.BoxEnabled or config.SkeletonEnabled
    boxStroke.Enabled = config.BoxEnabled
    boxStroke.Color = config.EspColor
    boxStroke.Thickness = config.BoxThickness

    sampleHead.Visible = config.SkeletonEnabled
    sampleHead.BackgroundColor3 = config.EspColor

    for _, segment in ipairs(skeleton) do
        segment.Object.Visible = config.SkeletonEnabled
        segment.Object.BackgroundColor3 = config.EspColor
        placeLine(segment.Object, segment.A, segment.B, config.SkeletonThickness)
    end

    tracer.Visible = config.TracerEnabled
    tracer.BackgroundColor3 = config.EspColor

    local areaSize = previewArea.AbsoluteSize
    local startPoint = Vector2.new(areaSize.X / 2, areaSize.Y - 34)
    local endPoint = Vector2.new(areaSize.X / 2, areaSize.Y * 0.48 + 68)
    placeLine(tracer, startPoint, endPoint, config.TracerThickness)
end

previewArea:GetPropertyChangedSignal("AbsoluteSize"):Connect(updatePreview)

local function applyChange()
    updatePreview()
    publishSettings()
end

-- Cartões e controles
local function makeSection(parent, text)
    local item = makeLabel(
        parent,
        text,
        UDim2.new(1, -2, 0, 22),
        UDim2.new(),
        10,
        COLORS.Muted,
        Enum.Font.GothamBold
    )
    item.LayoutOrder = 0
end

local nextOrder = 0

local function giveOrder(object, page)
    nextOrder += 1
    object.LayoutOrder = nextOrder
    return object
end

local function makeCard(parent, title, subtitle, height)
    local card = Instance.new("Frame")
    card.Size = UDim2.new(1, -2, 0, height or 56)
    card.BackgroundColor3 = COLORS.Panel
    card.BorderSizePixel = 0
    card.Parent = parent
    addCorner(card, 8)
    addStroke(card, COLORS.Border, 1)

    makeLabel(
        card,
        title,
        UDim2.new(1, -90, 0, 20),
        UDim2.new(0, 12, 0, 8),
        12,
        COLORS.Text,
        Enum.Font.GothamBold
    )

    if subtitle then
        makeLabel(
            card,
            subtitle,
            UDim2.new(1, -24, 0, 16),
            UDim2.new(0, 12, 0, 31),
            10,
            COLORS.Muted
        )
    end

    return card
end

local function addToggle(parent, id, title, initial, subtitle, callback)
    local card = giveOrder(makeCard(parent, title, subtitle, subtitle and 62 or 46), parent)

    local switch = Instance.new("TextButton")
    switch.AnchorPoint = Vector2.new(1, 0)
    switch.Position = UDim2.new(1, -12, 0, 12)
    switch.Size = UDim2.fromOffset(38, 20)
    switch.BackgroundColor3 = initial and COLORS.Accent or COLORS.Off
    switch.BorderSizePixel = 0
    switch.Text = ""
    switch.AutoButtonColor = false
    switch.Parent = card
    addCorner(switch, 999)

    local knob = Instance.new("Frame")
    knob.Size = UDim2.fromOffset(14, 14)
    knob.BackgroundColor3 = COLORS.Text
    knob.BorderSizePixel = 0
    knob.Parent = switch
    addCorner(knob, 999)

    local value = initial

    local function setValue(newValue, notify)
        value = newValue
        switch.BackgroundColor3 = value and COLORS.Accent or COLORS.Off
        knob.Position = value
            and UDim2.new(1, -17, 0.5, -7)
            or UDim2.new(0, 3, 0.5, -7)

        if notify then
            callback(value)
        end
    end

    switch.MouseButton1Click:Connect(function()
        setValue(not value, true)
    end)

    setValue(initial, false)
    controls[id] = function(newValue)
        setValue(newValue, true)
    end
end

local function addSlider(parent, id, title, minimum, maximum, initial, suffix, callback)
    local card = giveOrder(makeCard(parent, title, nil, 68), parent)

    local valueLabel = makeLabel(
        card,
        "",
        UDim2.new(0, 72, 0, 18),
        UDim2.new(1, -84, 0, 8),
        11,
        COLORS.Accent,
        Enum.Font.GothamBold
    )
    valueLabel.TextXAlignment = Enum.TextXAlignment.Right

    local track = Instance.new("TextButton")
    track.Position = UDim2.new(0, 12, 0, 40)
    track.Size = UDim2.new(1, -24, 0, 8)
    track.BackgroundColor3 = COLORS.Border
    track.BorderSizePixel = 0
    track.Text = ""
    track.AutoButtonColor = false
    track.Parent = card
    addCorner(track, 999)

    local fill = Instance.new("Frame")
    fill.Size = UDim2.new(0, 0, 1, 0)
    fill.BackgroundColor3 = COLORS.Accent
    fill.BorderSizePixel = 0
    fill.Parent = track
    addCorner(fill, 999)

    local knob = Instance.new("Frame")
    knob.AnchorPoint = Vector2.new(0.5, 0.5)
    knob.Size = UDim2.fromOffset(14, 14)
    knob.BackgroundColor3 = COLORS.Text
    knob.BorderSizePixel = 0
    knob.Parent = track
    addCorner(knob, 999)

    local value = initial
    local dragging = false

    local function setValue(newValue, notify)
        value = math.clamp(math.floor(newValue + 0.5), minimum, maximum)
        local alpha = (value - minimum) / (maximum - minimum)

        fill.Size = UDim2.new(alpha, 0, 1, 0)
        knob.Position = UDim2.new(alpha, 0, 0.5, 0)
        valueLabel.Text = tostring(value) .. (suffix or "")

        if notify then
            callback(value)
        end
    end

    local function updateFromInput(input)
        local width = math.max(track.AbsoluteSize.X, 1)
        local alpha = math.clamp(
            (input.Position.X - track.AbsolutePosition.X) / width,
            0,
            1
        )
        setValue(minimum + alpha * (maximum - minimum), true)
    end

    track.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            updateFromInput(input)
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if dragging and (
            input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch
        ) then
            updateFromInput(input)
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)

    setValue(initial, false)
    controls[id] = function(newValue)
        setValue(newValue, true)
    end
end

local function addColorSliders(parent, prefix, colorKey)
    local color = config[colorKey]
    local channels = {
        R = math.floor(color.R * 255 + 0.5),
        G = math.floor(color.G * 255 + 0.5),
        B = math.floor(color.B * 255 + 0.5),
    }

    local function updateColor()
        config[colorKey] = Color3.fromRGB(channels.R, channels.G, channels.B)
        applyChange()
    end

    for _, channel in ipairs({"R", "G", "B"}) do
        local currentChannel = channel
        addSlider(
            parent,
            prefix .. currentChannel,
            prefix .. " " .. currentChannel,
            0,
            255,
            channels[currentChannel],
            "",
            function(value)
                channels[currentChannel] = value
                updateColor()
            end
        )
    end
end

-- Página Visuals
makeSection(visualsPage, "PLAYER VISUALS")

addToggle(visualsPage, "BoxEnabled", "Caixa de demonstração", config.BoxEnabled,
    "Exibida somente no preview local.", function(value)
        config.BoxEnabled = value
        applyChange()
    end)

addToggle(visualsPage, "SkeletonEnabled", "Esqueleto de demonstração", config.SkeletonEnabled,
    "Segmentos ilustrativos no preview.", function(value)
        config.SkeletonEnabled = value
        applyChange()
    end)

addToggle(visualsPage, "TracerEnabled", "Linha até o alvo de exemplo", config.TracerEnabled,
    "Linha desenhada dentro do preview.", function(value)
        config.TracerEnabled = value
        applyChange()
    end)

addSlider(visualsPage, "BoxThickness", "Espessura da caixa", 1, 8, config.BoxThickness, " px",
    function(value)
        config.BoxThickness = value
        applyChange()
    end)

addSlider(visualsPage, "SkeletonThickness", "Espessura do esqueleto", 1, 8, config.SkeletonThickness, " px",
    function(value)
        config.SkeletonThickness = value
        applyChange()
    end)

addSlider(visualsPage, "TracerThickness", "Espessura da linha", 1, 8, config.TracerThickness, " px",
    function(value)
        config.TracerThickness = value
        applyChange()
    end)

makeSection(visualsPage, "COR DO ESP")
addColorSliders(visualsPage, "Esp", "EspColor")

addToggle(visualsPage, "EspRainbow", "RGB contínuo do ESP", config.EspRainbow,
    "Ciclo de cores aplicado ao preview.", function(value)
        config.EspRainbow = value
        applyChange()
    end)

-- Página Aim: controles do círculo de referência, sem lógica de mira.
makeSection(aimPage, "MARCADOR DE FOV")

addToggle(aimPage, "FovEnabled", "Exibir círculo de FOV", config.FovEnabled,
    "Círculo de referência no preview local.", function(value)
        config.FovEnabled = value
        applyChange()
    end)

addSlider(aimPage, "FovRadius", "Raio do círculo", 25, 180, config.FovRadius, " px",
    function(value)
        config.FovRadius = value
        applyChange()
    end)

addSlider(aimPage, "FovThickness", "Espessura do círculo", 1, 8, config.FovThickness, " px",
    function(value)
        config.FovThickness = value
        applyChange()
    end)

makeSection(aimPage, "COR DO FOV")
addColorSliders(aimPage, "Fov", "FovColor")

addToggle(aimPage, "FovRainbow", "RGB contínuo do FOV", config.FovRainbow,
    "Ciclo de cores aplicado ao círculo do preview.", function(value)
        config.FovRainbow = value
        applyChange()
    end)

-- Página Config
makeSection(configPage, "ESTADO DA CONFIGURAÇÃO")

local destinationCard = giveOrder(makeCard(configPage, "Destino das configurações", nil, 64), configPage)
makeLabel(
    destinationCard,
    "PlayerGui.PIRUKISXDebugSettings — atributos e evento local SettingsChanged.",
    UDim2.new(1, -24, 0, 28),
    UDim2.new(0, 12, 0, 30),
    10,
    COLORS.Muted
)

local resetButton = Instance.new("TextButton")
resetButton.Size = UDim2.new(1, -2, 0, 40)
resetButton.BackgroundColor3 = COLORS.Card
resetButton.BorderSizePixel = 0
resetButton.Font = Enum.Font.GothamBold
resetButton.Text = "RESTAURAR PADRÕES"
resetButton.TextSize = 11
resetButton.TextColor3 = COLORS.Text
resetButton.Parent = configPage
addCorner(resetButton, 8)
addStroke(resetButton, COLORS.Border, 1)
giveOrder(resetButton, configPage)

resetButton.MouseButton1Click:Connect(function()
    for key, value in pairs(defaults) do
        config[key] = value
    end

    for _, id in ipairs({
        "BoxEnabled",
        "SkeletonEnabled",
        "TracerEnabled",
        "FovEnabled",
        "EspRainbow",
        "FovRainbow",
        "BoxThickness",
        "SkeletonThickness",
        "TracerThickness",
        "FovThickness",
        "FovRadius",
    }) do
        if controls[id] then
            controls[id](defaults[id])
        end
    end

    local function resetColorSliders(prefix, color)
        local channels = {
            R = math.floor(color.R * 255 + 0.5),
            G = math.floor(color.G * 255 + 0.5),
            B = math.floor(color.B * 255 + 0.5),
        }

        for channel, value in pairs(channels) do
            local id = prefix .. channel
            if controls[id] then
                controls[id](value)
            end
        end
    end

    resetColorSliders("Esp", defaults.EspColor)
    resetColorSliders("Fov", defaults.FovColor)
    applyChange()
end)

-- RGB contínuo para o preview; publica as cores a cada 0,1 segundo.
local rainbowTime = 0
local publishTime = 0

RunService.RenderStepped:Connect(function(deltaTime)
    if not config.EspRainbow and not config.FovRainbow then
        return
    end

    rainbowTime += deltaTime
    publishTime += deltaTime

    local color = Color3.fromHSV((rainbowTime * 0.18) % 1, 0.9, 1)

    if config.EspRainbow then
        config.EspColor = color
    end

    if config.FovRainbow then
        config.FovColor = color
    end

    updatePreview()

    if publishTime >= 0.1 then
        publishTime = 0
        publishSettings()
    end
end)

UserInputService.InputBegan:Connect(function(input, processed)
    if not processed and input.KeyCode == Enum.KeyCode.F4 then
        main.Visible = not main.Visible
        restoreButton.Visible = not main.Visible
    end
end)

selectPage("Visuals")
updatePreview()
publishSettings()
