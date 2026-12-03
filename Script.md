-- Painel de depuração visual para Roblox Studio.
-- O preview é local; as configurações são publicadas em PlayerGui.

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local C = {
    bg = Color3.fromRGB(13, 14, 18),
    rail = Color3.fromRGB(10, 11, 15),
    panel = Color3.fromRGB(19, 21, 27),
    card = Color3.fromRGB(24, 27, 34),
    hover = Color3.fromRGB(31, 35, 44),
    border = Color3.fromRGB(42, 47, 58),
    text = Color3.fromRGB(233, 237, 244),
    muted = Color3.fromRGB(132, 140, 154),
    accent = Color3.fromRGB(42, 185, 235),
    off = Color3.fromRGB(63, 68, 80),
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

local config = table.clone(defaults)
local controls = {}

local oldGui = playerGui:FindFirstChild("PIRUKISXDebugPanel")
if oldGui then
    oldGui:Destroy()
end

local oldSettings = playerGui:FindFirstChild("PIRUKISXDebugSettings")
if oldSettings then
    oldSettings:Destroy()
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

local function corner(object, radius)
    local item = Instance.new("UICorner")
    item.CornerRadius = UDim.new(0, radius or 8)
    item.Parent = object
    return item
end

local function addStroke(object, color, thickness, transparency)
    local item = Instance.new("UIStroke")
    item.Color = color or C.border
    item.Thickness = thickness or 1
    item.Transparency = transparency or 0
    item.Parent = object
    return item
end

local function label(parent, text, size, position, textSize, color, font)
    local item = Instance.new("TextLabel")
    item.BackgroundTransparency = 1
    item.Size = size
    item.Position = position
    item.Font = font or Enum.Font.Gotham
    item.Text = text
    item.TextSize = textSize or 13
    item.TextColor3 = color or C.text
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
main.BackgroundColor3 = C.bg
main.BorderSizePixel = 0
main.Active = true
main.Parent = gui
corner(main, 10)
addStroke(main, C.border, 1)

local scale = Instance.new("UIScale")
scale.Parent = main

local function updateScale()
    local camera = workspace.CurrentCamera
    if not camera then
        return
    end

    local size = camera.ViewportSize
    scale.Scale = math.clamp(
        math.min((size.X - 24) / 1040, (size.Y - 24) / 640),
        0.55,
        1
    )
end

updateScale()
if workspace.CurrentCamera then
    workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(updateScale)
end

-- Cabeçalho
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 52)
header.BackgroundColor3 = C.panel
header.BorderSizePixel = 0
header.Parent = main
corner(header, 10)

local headerCover = Instance.new("Frame")
headerCover.Position = UDim2.new(0, 0, 1, -10)
headerCover.Size = UDim2.new(1, 0, 0, 10)
headerCover.BackgroundColor3 = C.panel
headerCover.BorderSizePixel = 0
headerCover.Parent = header

local mark = Instance.new("Frame")
mark.Position = UDim2.new(0, 18, 0.5, -10)
mark.Size = UDim2.fromOffset(20, 20)
mark.BackgroundColor3 = C.accent
mark.BorderSizePixel = 0
mark.Parent = header
corner(mark, 6)

label(
    header,
    "PIRUKISX  /  DEBUG PANEL",
    UDim2.new(0, 270, 1, 0),
    UDim2.new(0, 48, 0, 0),
    14,
    C.text,
    Enum.Font.GothamBold
)

local headerHint = label(
    header,
    "VISUALS SETTINGS",
    UDim2.new(0, 220, 1, 0),
    UDim2.new(1, -265, 0, 0),
    10,
    C.muted,
    Enum.Font.GothamMedium
)
headerHint.TextXAlignment = Enum.TextXAlignment.Right

local hideButton = Instance.new("TextButton")
hideButton.Size = UDim2.fromOffset(34, 30)
hideButton.Position = UDim2.new(1, -44, 0.5, -15)
hideButton.BackgroundColor3 = C.card
hideButton.BorderSizePixel = 0
hideButton.Font = Enum.Font.GothamBold
hideButton.Text = "—"
hideButton.TextSize = 16
hideButton.TextColor3 = C.text
hideButton.Parent = header
corner(hideButton, 7)

local restoreButton = Instance.new("TextButton")
restoreButton.Name = "RestoreButton"
restoreButton.AnchorPoint = Vector2.new(0, 0.5)
restoreButton.Position = UDim2.new(0, 18, 0.5, 0)
restoreButton.Size = UDim2.fromOffset(52, 52)
restoreButton.BackgroundColor3 = C.panel
restoreButton.BorderSizePixel = 0
restoreButton.Font = Enum.Font.GothamBold
restoreButton.Text = "PX"
restoreButton.TextSize = 16
restoreButton.TextColor3 = C.accent
restoreButton.Visible = false
restoreButton.Parent = gui
corner(restoreButton, 14)
addStroke(restoreButton, C.accent, 1)

hideButton.MouseButton1Click:Connect(function()
    main.Visible = false
    restoreButton.Visible = true
end)

restoreButton.MouseButton1Click:Connect(function()
    main.Visible = true
    restoreButton.Visible = false
end)

-- Arrastar o painel pela barra superior
do
    local dragging = false
    local dragStart
    local startPosition

    header.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPosition = main.Position
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if not dragging then
            return
        end

        if input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch then
            local delta = input.Position - dragStart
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

-- Navegação lateral
local rail = Instance.new("Frame")
rail.Position = UDim2.new(0, 0, 0, 52)
rail.Size = UDim2.new(0, 58, 1, -52)
rail.BackgroundColor3 = C.rail
rail.BorderSizePixel = 0
rail.Parent = main

local railDivider = Instance.new("Frame")
railDivider.Position = UDim2.new(1, -1, 0, 0)
railDivider.Size = UDim2.new(0, 1, 1, 0)
railDivider.BackgroundColor3 = C.border
railDivider.BorderSizePixel = 0
railDivider.Parent = rail

local nav = Instance.new("Frame")
nav.Position = UDim2.new(0, 58, 0, 52)
nav.Size = UDim2.new(0, 190, 1, -52)
nav.BackgroundColor3 = C.panel
nav.BorderSizePixel = 0
nav.Parent = main

local navDivider = Instance.new("Frame")
navDivider.Position = UDim2.new(1, -1, 0, 0)
navDivider.Size = UDim2.new(0, 1, 1, 0)
navDivider.BackgroundColor3 = C.border
navDivider.BorderSizePixel = 0
navDivider.Parent = nav

label(
    nav,
    "CONFIGURAÇÃO",
    UDim2.new(1, -24, 0, 30),
    UDim2.new(0, 14, 0, 16),
    10,
    C.muted,
    Enum.Font.GothamBold
)

local content = Instance.new("Frame")
content.Name = "Content"
content.Position = UDim2.new(0, 248, 0, 52)
content.Size = UDim2.new(1, -248, 1, -52)
content.BackgroundTransparency = 1
content.Parent = main

local pages = {}
local pageButtons = {}

local function createPage(name)
    local page = Instance.new("ScrollingFrame")
    page.Name = name
    page.Position = UDim2.new(0, 12, 0, 10)
    page.Size = UDim2.new(1, -310, 1, -20)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 4
    page.ScrollBarImageColor3 = C.accent
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.CanvasSize = UDim2.new()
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

local visualsPage = createPage("Visuals")
local aimPage = createPage("Aim")
local configPage = createPage("Config")

local function selectPage(name)
    for pageName, page in pairs(pages) do
        page.Visible = pageName == name
    end

    for pageName, button in pairs(pageButtons) do
        local active = pageName == name
        button.BackgroundColor3 = active and C.hover or C.panel
        button.TextColor3 = active and C.accent or C.muted
    end

    headerHint.Text = string.upper(name) .. " SETTINGS"
end

local function makeNavButton(name, text, icon, index)
    local button = Instance.new("TextButton")
    button.Position = UDim2.new(0, 10, 0, 58 + (index - 1) * 46)
    button.Size = UDim2.new(1, -20, 0, 38)
    button.BackgroundColor3 = C.panel
    button.BorderSizePixel = 0
    button.AutoButtonColor = false
    button.Font = Enum.Font.GothamMedium
    button.Text = "  " .. icon .. "    " .. text
    button.TextSize = 12
    button.TextColor3 = C.muted
    button.TextXAlignment = Enum.TextXAlignment.Left
    button.Parent = nav
    corner(button, 7)

    button.MouseButton1Click:Connect(function()
        selectPage(name)
    end)

    pageButtons[name] = button
end

makeNavButton("Visuals", "Wallhack", "◈", 1)
makeNavButton("Aim", "Aimbot FOV", "◎", 2)
makeNavButton("Config", "Config", "⚙", 3)

-- Preview da interface: objetos fictícios, sem busca de jogadores.
local preview = Instance.new("Frame")
preview.Name = "Preview"
preview.AnchorPoint = Vector2.new(1, 0)
preview.Position = UDim2.new(1, -12, 0, 10)
preview.Size = UDim2.new(0, 282, 1, -20)
preview.BackgroundColor3 = C.panel
preview.BorderSizePixel = 0
preview.Parent = content
corner(preview, 9)
addStroke(preview, C.border, 1)

label(
    preview,
    "PREVIEW LOCAL",
    UDim2.new(1, -28, 0, 24),
    UDim2.new(0, 14, 0, 12),
    11,
    C.text,
    Enum.Font.GothamBold
)

label(
    preview,
    "Elementos de demonstração",
    UDim2.new(1, -28, 0, 18),
    UDim2.new(0, 14, 0, 36),
    10,
    C.muted
)

local previewArea = Instance.new("Frame")
previewArea.Position = UDim2.new(0, 12, 0, 68)
previewArea.Size = UDim2.new(1, -24, 1, -82)
previewArea.BackgroundColor3 = Color3.fromRGB(15, 17, 22)
previewArea.BorderSizePixel = 0
previewArea.ClipsDescendants = true
previewArea.Parent = preview
corner(previewArea, 8)

local gradient = Instance.new("UIGradient")
gradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(20, 25, 32)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(13, 15, 20)),
})
gradient.Rotation = 90
gradient.Parent = previewArea

local fovCircle = Instance.new("Frame")
fovCircle.Name = "FovPreview"
fovCircle.AnchorPoint = Vector2.new(0.5, 0.5)
fovCircle.Position = UDim2.fromScale(0.5, 0.48)
fovCircle.Size = UDim2.fromOffset(config.FovRadius * 2, config.FovRadius * 2)
fovCircle.BackgroundTransparency = 1
fovCircle.Parent = previewArea
corner(fovCircle, 999)
local fovStroke = addStroke(fovCircle, config.FovColor, config.FovThickness, 0.1)

local sampleBox = Instance.new("Frame")
sampleBox.Name = "SampleBox"
sampleBox.AnchorPoint = Vector2.new(0.5, 0.5)
sampleBox.Position = UDim2.fromScale(0.5, 0.48)
sampleBox.Size = UDim2.fromOffset(74, 138)
sampleBox.BackgroundTransparency = 1
sampleBox.Parent = previewArea
local boxStroke = addStroke(sampleBox, config.EspColor, config.BoxThickness, 0.05)

local sampleHead = Instance.new("Frame")
sampleHead.AnchorPoint = Vector2.new(0.5, 0.5)
sampleHead.Position = UDim2.new(0.5, 0, 0, 19)
sampleHead.Size = UDim2.fromOffset(24, 24)
sampleHead.BackgroundColor3 = config.EspColor
sampleHead.BorderSizePixel = 0
sampleHead.Parent = sampleBox
corner(sampleHead, 999)

local skeletonLines = {}

local function addPreviewLine(name, pointA, pointB)
    local line = Instance.new("Frame")
    line.Name = name
    line.AnchorPoint = Vector2.new(0.5, 0.5)
    line.BackgroundColor3 = config.EspColor
    line.BorderSizePixel = 0
    line.Parent = sampleBox

    table.insert(skeletonLines, {
        Instance = line,
        A = pointA,
        B = pointB,
    })
end

addPreviewLine("Torso", Vector2.new(37, 34), Vector2.new(37, 87))
addPreviewLine("LeftArm", Vector2.new(37, 43), Vector2.new(13, 72))
addPreviewLine("RightArm", Vector2.new(37, 43), Vector2.new(61, 72))
addPreviewLine("LeftLeg", Vector2.new(37, 87), Vector2.new(17, 130))
addPreviewLine("RightLeg", Vector2.new(37, 87), Vector2.new(57, 130))

local tracer = Instance.new("Frame")
tracer.Name = "TracerPreview"
tracer.AnchorPoint = Vector2.new(0.5, 0.5)
tracer.BackgroundColor3 = config.EspColor
tracer.BorderSizePixel = 0
tracer.Parent = previewArea

local caption = label(
    previewArea,
    "SAMPLE TARGET",
    UDim2.new(1, -16, 0, 18),
    UDim2.new(0, 8, 1, -24),
    9,
    C.muted,
    Enum.Font.GothamBold
)
caption.TextXAlignment = Enum.TextXAlignment.Center

local function placeLine(line, a, b, thickness)
    local delta = b - a
    line.Position = UDim2.fromOffset((a.X + b.X) / 2, (a.Y + b.Y) / 2)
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

    for _, segment in ipairs(skeletonLines) do
        local line = segment.Instance
        line.Visible = config.SkeletonEnabled
        line.BackgroundColor3 = config.EspColor
        placeLine(line, segment.A, segment.B, config.SkeletonThickness)
    end

    tracer.Visible = config.TracerEnabled
    tracer.BackgroundColor3 = config.EspColor

    local area = previewArea.AbsoluteSize
    local startPoint = Vector2.new(area.X / 2, area.Y - 34)
    local endPoint = Vector2.new(area.X / 2, area.Y * 0.48 + 68)
    placeLine(tracer, startPoint, endPoint, config.TracerThickness)
end

previewArea:GetPropertyChangedSignal("AbsoluteSize"):Connect(updatePreview)

local function changed()
    updatePreview()
    publishSettings()
end

local function createCard(parent, titleText, subtitleText)
    local card = Instance.new("Frame")
    card.Size = UDim2.new(1, -2, 0, 54)
    card.BackgroundColor3 = C.panel
    card.BorderSizePixel = 0
    card.Parent = parent
    corner(card, 8)
    addStroke(card, C.border, 1)

    label(
        card,
        titleText,
        UDim2.new(1, -80, 0, 20),
        UDim2.new(0, 12, 0, 9),
        12,
        C.text,
        Enum.Font.GothamBold
    )

    if subtitleText then
        label(
            card,
            subtitleText,
            UDim2.new(1, -24, 0, 16),
            UDim2.new(0, 12, 0, 31),
            10,
            C.muted
        )
        card.Size = UDim2.new(1, -2, 0, 62)
    end

    return card
end

local function addToggle(parent, id, titleText, initial, subtitleText, callback)
    local card = createCard(parent, titleText, subtitleText)

    local switch = Instance.new("TextButton")
    switch.AnchorPoint = Vector2.new(1, 0)
    switch.Position = UDim2.new(1, -12, 0, 12)
    switch.Size = UDim2.fromOffset(38, 20)
    switch.BackgroundColor3 = initial and C.accent or C.off
    switch.BorderSizePixel = 0
    switch.Text = ""
    switch.AutoButtonColor = false
    switch.Parent = card
    corner(switch, 999)

    local knob = Instance.new("Frame")
    knob.Size = UDim2.fromOffset(14, 14)
    knob.Position = initial and UDim2.new(1, -17, 0.5, -7) or UDim2.new(0, 3, 0.5, -7)
    knob.BackgroundColor3 = C.text
    knob.BorderSizePixel = 0
    knob.Parent = switch
    corner(knob, 999)

    local value = initial
    local function setValue(nextValue, notify)
        value = nextValue
        switch.BackgroundColor3 = value and C.accent or C.off
        knob.Position = value and UDim2.new(1, -17, 0.5, -7) or UDim2.new(0, 3, 0.5, -7)
        if notify then
            callback(value)
        end
    end

    switch.MouseButton1Click:Connect(function()
        setValue(not value, true)
    end)

    controls[id] = function(nextValue)
        setValue(nextValue, true)
    end
end

local function addSlider(parent, id, titleText, minimum, maximum, initial, callback, suffix)
    local card = createCard(parent, titleText)

    local readout = label(
        card,
        "",
        UDim2.new(0, 70, 0, 18),
        UDim2.new(1, -82, 0, 9),
        11,
        C.accent,
        Enum.Font.GothamBold
    )
    readout.TextXAlignment = Enum.TextXAlignment.Right

    local track = Instance.new("TextButton")
    track.Position = UDim2.new(0, 12, 0, 38)
    track.Size = UDim2.new(1, -24, 0, 8)
    track.BackgroundColor3 = C.border
    track.BorderSizePixel = 0
    track.Text = ""
    track.AutoButtonColor = false
    track.Parent = card
    corner(track, 999)

    local fill = Instance.new("Frame")
    fill.Size = UDim2.new(0, 0, 1, 0)
    fill.BackgroundColor3 = C.accent
    fill.BorderSizePixel = 0
    fill.Parent = track
    corner(fill, 999)

    local knob = Instance.new("Frame")
    knob.AnchorPoint = Vector2.new(0.5, 0.5)
    knob.Size = UDim2.fromOffset(14, 14)
    knob.BackgroundColor3 = C.text
    knob.BorderSizePixel = 0
    knob.Parent = track
    corner(knob, 999)

    local value = initial
    local dragging = false

    local function setValue(nextValue, notify)
        value = math.clamp(math.floor(nextValue + 0.5), minimum, maximum)
        local alpha = (value - minimum) / (maximum - minimum)
        fill.Size = UDim2.new(alpha, 0, 1, 0)
        knob.Position = UDim2.new(alpha, 0, 0.5, 0)
        readout.Text = tostring(value) .. (suffix or "")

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
    controls[id] = function(nextValue)
        setValue(nextValue, true)
    end
end

local function addSection(parent, text)
    local item = label(
        parent,
        text,
        UDim2.new(1, -2, 0, 22),
        UDim2.new(),
        10,
        C.muted,
        Enum.Font.GothamBold
    )
    item.LayoutOrder = -1
end

local function addColorSliders(parent, prefix, colorKey)
    local color = config[colorKey]
    local channels = {
        R = math.floor(color.R * 255 + 0.5),
        G = math.floor(color.G * 255 + 0.5),
        B = math.floor(color.B * 255 + 0.5),
    }

    local function applyColor()
        config[colorKey] = Color3.fromRGB(channels.R, channels.G, channels.B)
        changed()
    end

    for _, channel in ipairs({"R", "G", "B"}) do
        local channelName = channel
        addSlider(
            parent,
            prefix .. channelName,
            prefix .. " " .. channelName,
            0,
            255,
            channels[channelName],
            function(value)
                channels[channelName] = value
                applyColor()
            end
        )
    end
end

-- Página Visuals
addSection(visualsPage, "PLAYER VISUALS")

addToggle(visualsPage, "BoxEnabled", "Caixa de demonstração", config.BoxEnabled,
    "Exibida somente no preview local.", function(value)
        config.BoxEnabled = value
        changed()
    end)

addToggle(visualsPage, "SkeletonEnabled", "Esqueleto de demonstração", config.SkeletonEnabled,
    "Segmentos ilustrativos no preview.", function(value)
        config.SkeletonEnabled = value
        changed()
    end)

addToggle(visualsPage, "TracerEnabled", "Linha até o alvo de exemplo", config.TracerEnabled,
    "Linha desenhada dentro do preview.", function(value)
        config.TracerEnabled = value
        changed()
    end)

addSlider(visualsPage, "BoxThickness", "Espessura da caixa", 1, 8, config.BoxThickness,
    function(value)
        config.BoxThickness = value
        changed()
    end, " px")

addSlider(visualsPage, "SkeletonThickness", "Espessura do esqueleto", 1, 8, config.SkeletonThickness,
    function(value)
        config.SkeletonThickness = value
        changed()
    end, " px")

addSlider(visualsPage, "TracerThickness", "Espessura da linha", 1, 8, config.TracerThickness,
    function(value)
        config.TracerThickness = value
        changed()
    end, " px")

addSection(visualsPage, "COR DO ESP")
addColorSliders(visualsPage, "Esp", "EspColor")

addToggle(visualsPage, "EspRainbow", "RGB contínuo do ESP", config.EspRainbow,
    "Ciclo de cores no preview.", function(value)
        config.EspRainbow = value
        changed()
    end)

-- Página Aim: controles visuais do círculo, sem lógica de mira.
addSection(aimPage, "MARCADOR DE FOV")

addToggle(aimPage, "FovEnabled", "Exibir círculo de FOV", config.FovEnabled,
    "Círculo de referência no preview local.", function(value)
        config.FovEnabled = value
        changed()
    end)

addSlider(aimPage, "FovRadius", "Raio do círculo", 25, 180, config.FovRadius,
    function(value)
        config.FovRadius = value
        changed()
    end, " px")

addSlider(aimPage, "FovThickness", "Espessura do círculo", 1, 8, config.FovThickness,
    function(value)
        config.FovThickness = value
        changed()
    end, " px")

addSection(aimPage, "COR DO FOV")
addColorSliders(aimPage, "Fov", "FovColor")

addToggle(aimPage, "FovRainbow", "RGB contínuo do FOV", config.FovRainbow,
    "Ciclo de cores no círculo do preview.", function(value)
        config.FovRainbow = value
        changed()
    end)

-- Página Config
addSection(configPage, "ESTADO DA CONFIGURAÇÃO")

local infoCard = createCard(configPage, "Destino das configurações")
label(
    infoCard,
    "PlayerGui.PIRUKISXDebugSettings — atributos e evento local SettingsChanged.",
    UDim2.new(1, -24, 0, 30),
    UDim2.new(0, 12, 0, 31),
    10,
    C.muted
)
infoCard.Size = UDim2.new(1, -2, 0, 70)

local resetButton = Instance.new("TextButton")
resetButton.Size = UDim2.new(1, -2, 0, 40)
resetButton.BackgroundColor3 = C.card
resetButton.BorderSizePixel = 0
resetButton.Font = Enum.Font.GothamBold
resetButton.Text = "RESTAURAR PADRÕES"
resetButton.TextSize = 11
resetButton.TextColor3 = C.text
resetButton.Parent = configPage
corner(resetButton, 8)
addStroke(resetButton, C.border, 1)

resetButton.MouseButton1Click:Connect(function()
    for key, value in pairs(defaults) do
        config[key] = value
    end

    for key, setter in pairs(controls) do
        if key == "BoxEnabled"
            or key == "SkeletonEnabled"
            or key == "TracerEnabled"
            or key == "FovEnabled"
            or key == "EspRainbow"
            or key == "FovRainbow"
            or key == "BoxThickness"
            or key == "SkeletonThickness"
            or key == "TracerThickness"
            or key == "FovThickness"
            or key == "FovRadius" then
            setter(defaults[key])
        end
    end

    -- Atualiza também os seis sliders RGB.
    local function setColorSliders(prefix, color)
        local values = {
            R = math.floor(color.R * 255 + 0.5),
            G = math.floor(color.G * 255 + 0.5),
            B = math.floor(color.B * 255 + 0.5),
        }
        for channel, value in pairs(values) do
            local setter = controls[prefix .. channel]
            if setter then
                setter(value)
            end
        end
    end

    setColorSliders("Esp", defaults.EspColor)
    setColorSliders("Fov", defaults.FovColor)
    changed()
end)

-- O RGB contínuo atualiza o preview e publica as cores em intervalos curtos.
local rainbowClock = 0
local publishClock = 0

RunService.RenderStepped:Connect(function(deltaTime)
    if not config.EspRainbow and not config.FovRainbow then
        return
    end

    rainbowClock += deltaTime
    publishClock += deltaTime
    local rainbow = Color3.fromHSV((rainbowClock * 0.18) % 1, 0.9, 1)

    if config.EspRainbow then
        config.EspColor = rainbow
    end
    if config.FovRainbow then
        config.FovColor = rainbow
    end

    updatePreview()

    if publishClock >= 0.1 then
        publishClock = 0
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
