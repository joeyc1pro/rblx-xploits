-- NOVA (fly, ESP and more) by Claude
-- Features: Fly, Player ESP, Neon UI, No Shadows

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local rootPart = character:WaitForChild("HumanoidRootPart")

-- State
local flyEnabled = false
local espEnabled = false
local flySpeed = 50
local flyConnection = nil
local espConnection = nil
local bodyGyro = nil
local bodyVelocity = nil
local espBoxes = {}

-- ============================================================
-- COLORS (dark neon theme)
-- ============================================================
local C = {
    bg      = Color3.fromRGB(14, 15, 26),
    card    = Color3.fromRGB(24, 26, 43),
    hover   = Color3.fromRGB(33, 36, 58),
    off     = Color3.fromRGB(55, 59, 88),
    text    = Color3.fromRGB(240, 242, 255),
    subtext = Color3.fromRGB(140, 146, 184),
    white   = Color3.fromRGB(255, 255, 255),
    cyan    = Color3.fromRGB(0, 215, 255),
    purple  = Color3.fromRGB(160, 95, 255),
    pink    = Color3.fromRGB(255, 75, 150),
}

-- ============================================================
-- FULL BRIGHT (no shadows)
-- ============================================================
local lighting = game:GetService("Lighting")

-- Remember how the game looked, so switching this off puts it back
local normalLighting = {
    GlobalShadows = lighting.GlobalShadows,
    Brightness = lighting.Brightness,
    Ambient = lighting.Ambient,
    OutdoorAmbient = lighting.OutdoorAmbient,
}
local hiddenEffects = {}
local fullBrightEnabled = false

local function setFullBright(state)
    fullBrightEnabled = state
    if state then
        lighting.GlobalShadows = false
        lighting.Brightness = 3
        lighting.Ambient = Color3.fromRGB(180, 180, 180)
        lighting.OutdoorAmbient = Color3.fromRGB(200, 200, 200)
        for _, effect in ipairs(lighting:GetChildren()) do
            if (effect:IsA("DepthOfFieldEffect") or effect:IsA("BloomEffect")) and effect.Enabled then
                effect.Enabled = false
                table.insert(hiddenEffects, effect)
            end
        end
    else
        for property, value in pairs(normalLighting) do
            lighting[property] = value
        end
        for _, effect in ipairs(hiddenEffects) do
            effect.Enabled = true
        end
        table.clear(hiddenEffects)
    end
end

setFullBright(true)

-- ============================================================
-- UI SETUP
-- ============================================================
local PANEL_W, PANEL_H, HEADER_H = 570, 312, 52
local SIDEBAR_W = 130
local CARD_W, CARD_H, GAP, PAD = 203, 76, 10, 12

local THEMES = {
    { name = "Neon",
      bg = Color3.fromRGB(14, 15, 26), card = Color3.fromRGB(24, 26, 43), hover = Color3.fromRGB(33, 36, 58),
      off = Color3.fromRGB(55, 59, 88), subtext = Color3.fromRGB(140, 146, 184),
      cyan = Color3.fromRGB(0, 215, 255), purple = Color3.fromRGB(160, 95, 255), pink = Color3.fromRGB(255, 75, 150) },
    { name = "Ocean",
      bg = Color3.fromRGB(8, 20, 30), card = Color3.fromRGB(14, 33, 48), hover = Color3.fromRGB(21, 46, 66),
      off = Color3.fromRGB(40, 70, 92), subtext = Color3.fromRGB(130, 170, 192),
      cyan = Color3.fromRGB(45, 225, 200), purple = Color3.fromRGB(40, 165, 245), pink = Color3.fromRGB(80, 115, 255) },
    { name = "Sunset",
      bg = Color3.fromRGB(28, 15, 22), card = Color3.fromRGB(46, 25, 34), hover = Color3.fromRGB(62, 34, 45),
      off = Color3.fromRGB(92, 56, 68), subtext = Color3.fromRGB(195, 150, 160),
      cyan = Color3.fromRGB(255, 185, 60), purple = Color3.fromRGB(255, 115, 70), pink = Color3.fromRGB(240, 65, 140) },
    { name = "Toxic",
      bg = Color3.fromRGB(12, 20, 14), card = Color3.fromRGB(21, 34, 24), hover = Color3.fromRGB(30, 48, 33),
      off = Color3.fromRGB(52, 76, 56), subtext = Color3.fromRGB(145, 180, 150),
      cyan = Color3.fromRGB(150, 255, 60), purple = Color3.fromRGB(40, 220, 110), pink = Color3.fromRGB(20, 190, 160) },
    { name = "Crimson",
      bg = Color3.fromRGB(22, 11, 13), card = Color3.fromRGB(38, 18, 22), hover = Color3.fromRGB(53, 25, 30),
      off = Color3.fromRGB(82, 45, 50), subtext = Color3.fromRGB(190, 140, 145),
      cyan = Color3.fromRGB(255, 95, 95), purple = Color3.fromRGB(225, 40, 65), pink = Color3.fromRGB(255, 130, 70) },
}

local painted = {}          -- every object color that came from the theme
local gradients = {}        -- every rainbow-style fade
local toggleRefreshers = {} -- redraws each tile's switch

local function colorName(color)
    for name, value in pairs(C) do
        if value == color then return name end
    end
    return nil
end

local function neonSequence()
    return ColorSequence.new({
        ColorSequenceKeypoint.new(0, C.cyan),
        ColorSequenceKeypoint.new(0.5, C.purple),
        ColorSequenceKeypoint.new(1, C.pink),
    })
end

-- Small helper so each UI object takes a few lines instead of many
local function make(className, props, parent)
    local object = Instance.new(className)
    for key, value in pairs(props) do
        object[key] = value
        if typeof(value) == "Color3" then
            local name = colorName(value)
            if name then
                table.insert(painted, { object = object, property = key, name = name })
            end
        end
    end
    object.Parent = parent
    return object
end

local function round(object, radius)
    make("UICorner", { CornerRadius = radius or UDim.new(0, 10) }, object)
end

local function outline(object, color, transparency, thickness)
    return make("UIStroke", {
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
        Color = color,
        Transparency = transparency,
        Thickness = thickness or 1,
    }, object)
end

local function neon(object, rotation)
    local gradient = make("UIGradient", {
        Color = neonSequence(),
        Rotation = rotation or 0,
    }, object)
    table.insert(gradients, gradient)
end

local function label(parent, text, size, font, color, position, boxSize)
    return make("TextLabel", {
        BackgroundTransparency = 1,
        Text = text,
        TextSize = size,
        Font = font,
        TextColor3 = color,
        TextXAlignment = Enum.TextXAlignment.Left,
        Position = position,
        Size = boxSize,
    }, parent)
end

local function tween(object, goal)
    TweenService:Create(object, TweenInfo.new(0.16, Enum.EasingStyle.Quad), goal):Play()
end

local function isPress(input)
    return input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch
end

local screenGui = make("ScreenGui", {
    Name = "NovaUI",
    ResetOnSpawn = false,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
}, player:WaitForChild("PlayerGui"))

local camera = workspace.CurrentCamera

-- Shrink the window on small screens
local function fitScale()
    local size = camera.ViewportSize
    return math.clamp(math.min(size.X / (PANEL_W + 40), size.Y / (PANEL_H + 60)), 0.45, 1)
end

local startScale = fitScale()

local mainFrame = make("Frame", {
    Name = "MainFrame",
    Size = UDim2.fromOffset(PANEL_W, PANEL_H),
    Position = UDim2.new(0.5, -math.floor(PANEL_W * startScale / 2), 0.5, -math.floor(PANEL_H * startScale / 2)),
    BackgroundColor3 = C.bg,
    BackgroundTransparency = 0.04,
    BorderSizePixel = 0,
    Active = true,
    ClipsDescendants = true,
}, screenGui)
round(mainFrame, UDim.new(0, 14))
neon(outline(mainFrame, C.white, 0, 2), 45)

local uiScale = make("UIScale", { Scale = startScale }, mainFrame)
camera:GetPropertyChangedSignal("ViewportSize"):Connect(function()
    uiScale.Scale = fitScale()
end)

-- Header (drag this to move the window)
local header = make("Frame", {
    Size = UDim2.new(1, 0, 0, HEADER_H),
    BackgroundTransparency = 1,
    Active = true,
}, mainFrame)

local titleLabel = label(header, "NOVA", 22, Enum.Font.GothamBlack, C.white,
    UDim2.fromOffset(18, 8), UDim2.fromOffset(90, 24))
neon(titleLabel)

local statusLabel = label(header, "All features off", 11, Enum.Font.Gotham, C.subtext,
    UDim2.fromOffset(18, 32), UDim2.fromOffset(200, 14))

local minBtn = make("TextButton", {
    Size = UDim2.fromOffset(28, 28),
    Position = UDim2.new(1, -40, 0, 12),
    BackgroundColor3 = C.card,
    BorderSizePixel = 0,
    Text = "-",
    TextSize = 18,
    Font = Enum.Font.GothamBold,
    TextColor3 = C.text,
}, header)
round(minBtn, UDim.new(0, 8))

local accentLine = make("Frame", {
    Size = UDim2.new(1, -28, 0, 2),
    Position = UDim2.new(0, 14, 1, -2),
    BackgroundColor3 = C.white,
    BorderSizePixel = 0,
}, header)
neon(accentLine)

local content = make("Frame", {
    Name = "Content",
    Size = UDim2.new(1, 0, 1, -HEADER_H),
    Position = UDim2.fromOffset(0, HEADER_H),
    BackgroundTransparency = 1,
}, mainFrame)

-- ============================================================
-- SIDE TABS
-- ============================================================
local sidebar = make("Frame", {
    Size = UDim2.new(0, SIDEBAR_W - 10, 1, -20),
    Position = UDim2.fromOffset(10, 10),
    BackgroundColor3 = C.card,
    BackgroundTransparency = 0.45,
    BorderSizePixel = 0,
}, content)
round(sidebar)

local tabs = {}

local currentTab = "Movement"

local function selectTab(name)
    currentTab = name
    for tabName, tab in pairs(tabs) do
        local selected = tabName == name
        tab.page.Visible = selected
        tab.bar.Visible = selected
        tab.button.BackgroundTransparency = selected and 0 or 1
        tab.button.TextColor3 = selected and C.white or C.subtext
    end
end

local function createTab(name, order)
    local button = make("TextButton", {
        Size = UDim2.new(1, -12, 0, 36),
        Position = UDim2.fromOffset(6, 6 + (order - 1) * 42),
        BackgroundColor3 = C.hover,
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        AutoButtonColor = false,
        Text = name,
        TextSize = 13,
        Font = Enum.Font.GothamBold,
        TextColor3 = C.subtext,
    }, sidebar)
    round(button, UDim.new(0, 8))

    local bar = make("Frame", {
        Size = UDim2.fromOffset(3, 18),
        Position = UDim2.new(0, 5, 0.5, -9),
        BackgroundColor3 = C.white,
        BorderSizePixel = 0,
        Visible = false,
    }, button)
    round(bar, UDim.new(1, 0))
    neon(bar, 90)

    local page = make("Frame", {
        Name = name,
        Size = UDim2.new(1, -SIDEBAR_W - 12, 1, 0),
        Position = UDim2.fromOffset(SIDEBAR_W + 12, 0),
        BackgroundTransparency = 1,
        Visible = false,
    }, content)

    tabs[name] = { button = button, bar = bar, page = page }
    button.MouseButton1Click:Connect(function() selectTab(name) end)
    return page
end

local movePage   = createTab("Movement", 1)
local visualPage = createTab("Visuals", 2)
local extraPage  = createTab("Extras", 3)
local settingsPage = createTab("Settings", 4)
selectTab("Movement")

local hideHint = label(sidebar, "` hides menu", 10, Enum.Font.Gotham, C.subtext,
    UDim2.new(0, 0, 1, -24), UDim2.new(1, 0, 0, 14))
hideHint.TextXAlignment = Enum.TextXAlignment.Center

-- Top-left corner of a grid square (column and row start at 1)
local function gridPosition(column, row)
    return UDim2.fromOffset((column - 1) * (CARD_W + GAP), PAD + (row - 1) * (CARD_H + GAP))
end

-- ============================================================
-- DRAGGING (mouse and touch)
-- ============================================================
local dragInput, dragStart, frameStart = nil, nil, nil

header.InputBegan:Connect(function(input)
    if isPress(input) then
        dragInput = input
        dragStart = input.Position
        frameStart = mainFrame.AbsolutePosition - screenGui.AbsolutePosition
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if not dragInput then return end
    if input == dragInput or input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        local limit = screenGui.AbsoluteSize - mainFrame.AbsoluteSize
        mainFrame.Position = UDim2.fromOffset(
            math.clamp(frameStart.X + delta.X, 0, math.max(0, limit.X)),
            math.clamp(frameStart.Y + delta.Y, 0, math.max(0, limit.Y))
        )
    end
end)

-- ============================================================
-- SLIDERS
-- ============================================================
local walkSpeed = 40
local speedEnabled = false
local activeSlider = nil -- the slider being dragged right now

local ESP_MIN_RANGE, ESP_MAX_RANGE = 50, 2000
local espRange = ESP_MAX_RANGE -- the far right means "no limit"
local healthFilterEnabled = false
local MIN_HEALTH = 5

local function createSlider(page, position, width, titleText, minValue, maxValue, startValue, onChange, format)
    format = format or tostring
    local sliderCard = make("Frame", {
        Size = UDim2.fromOffset(width, 62),
        Position = position,
        BackgroundColor3 = C.card,
        BorderSizePixel = 0,
    }, page)
    round(sliderCard)

    label(sliderCard, titleText, 13, Enum.Font.GothamMedium, C.text,
        UDim2.fromOffset(12, 9), UDim2.new(0.65, 0, 0, 18))

    local valueLabel = label(sliderCard, format(startValue), 16, Enum.Font.GothamBlack, C.cyan,
        UDim2.new(0.5, 0, 0, 9), UDim2.new(0.5, -12, 0, 18))
    valueLabel.TextXAlignment = Enum.TextXAlignment.Right

    local track = make("Frame", {
        Size = UDim2.new(1, -28, 0, 6),
        Position = UDim2.fromOffset(14, 41),
        BackgroundColor3 = C.off,
        BorderSizePixel = 0,
    }, sliderCard)
    round(track, UDim.new(1, 0))

    local startRatio = (startValue - minValue) / (maxValue - minValue)

    local fill = make("Frame", {
        Size = UDim2.fromScale(startRatio, 1),
        BackgroundColor3 = C.white,
        BorderSizePixel = 0,
    }, track)
    round(fill, UDim.new(1, 0))
    neon(fill)

    local knob = make("Frame", {
        Size = UDim2.fromOffset(14, 14),
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(startRatio, 0.5),
        BackgroundColor3 = C.white,
        BorderSizePixel = 0,
        ZIndex = 3,
    }, track)
    round(knob, UDim.new(1, 0))
    outline(knob, C.cyan, 0.3, 3)

    -- Invisible, taller click area so the slider is easy to grab
    local hit = make("TextButton", {
        Size = UDim2.new(1, 0, 0, 24),
        Position = UDim2.new(0, 0, 0.5, -12),
        BackgroundTransparency = 1,
        Text = "",
        ZIndex = 4,
    }, track)

    local function setValue(value)
        local ratio = (value - minValue) / (maxValue - minValue)
        fill.Size = UDim2.fromScale(ratio, 1)
        knob.Position = UDim2.fromScale(ratio, 0.5)
        valueLabel.Text = format(value)
        onChange(value)
    end

    local function setFromX(x)
        local ratio = math.clamp((x - track.AbsolutePosition.X) / track.AbsoluteSize.X, 0, 1)
        setValue(math.floor(minValue + ratio * (maxValue - minValue)))
    end

    hit.InputBegan:Connect(function(input)
        if isPress(input) then
            activeSlider = setFromX
            setFromX(input.Position.X)
        end
    end)

    return setValue
end

local DEFAULT_FLY_SPEED, DEFAULT_WALK_SPEED = flySpeed, walkSpeed

local SLIDER_Y = PAD + 2 * (CARD_H + GAP)

local setFlySlider = createSlider(movePage, UDim2.fromOffset(0, SLIDER_Y), CARD_W, "Fly Speed", 10, 200, flySpeed, function(value)
    flySpeed = value
end)

local setWalkSlider = createSlider(movePage, UDim2.fromOffset(CARD_W + GAP, SLIDER_Y), CARD_W, "Walk Speed", 16, 100, walkSpeed, function(value)
    walkSpeed = value
    if speedEnabled then humanoid.WalkSpeed = walkSpeed end
end)

local setRangeSlider = createSlider(visualPage, UDim2.fromOffset(0, SLIDER_Y), CARD_W * 2 + GAP, "ESP Range (studs)",
    ESP_MIN_RANGE, ESP_MAX_RANGE, espRange, function(value)
        espRange = value
    end, function(value)
        return value >= ESP_MAX_RANGE and "All" or tostring(value)
    end)

UserInputService.InputChanged:Connect(function(input)
    if activeSlider and (input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch) then
        activeSlider(input.Position.X)
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if isPress(input) then
        activeSlider = nil
        dragInput = nil
    end
end)

-- ============================================================
-- FEATURE TILES
-- ============================================================
local activeCount = 0

local function createToggle(page, column, row, titleText, description, onColor)
    local card = make("TextButton", {
        Size = UDim2.fromOffset(CARD_W, CARD_H),
        Position = gridPosition(column, row),
        BackgroundColor3 = C.card,
        BorderSizePixel = 0,
        AutoButtonColor = false,
        Text = "",
    }, page)
    round(card)
    local glow = outline(card, onColor, 1, 1.5)
    local accentName = colorName(onColor)

    label(card, titleText, 14, Enum.Font.GothamBold, C.text,
        UDim2.fromOffset(14, 15), UDim2.new(1, -72, 0, 18))
    local descriptionLabel = label(card, description, 11, Enum.Font.Gotham, C.subtext,
        UDim2.fromOffset(14, 49), UDim2.new(1, -24, 0, 14))

    local pill = make("Frame", {
        Size = UDim2.fromOffset(42, 22),
        Position = UDim2.new(1, -54, 0, 13),
        BackgroundColor3 = C.off,
        BorderSizePixel = 0,
    }, card)
    round(pill, UDim.new(1, 0))

    local knob = make("Frame", {
        Size = UDim2.fromOffset(16, 16),
        Position = UDim2.fromOffset(3, 3),
        BackgroundColor3 = C.white,
        BorderSizePixel = 0,
    }, pill)
    round(knob, UDim.new(1, 0))

    card.MouseEnter:Connect(function() tween(card, { BackgroundColor3 = C.hover }) end)
    card.MouseLeave:Connect(function() tween(card, { BackgroundColor3 = C.card }) end)

    local isOn = false
    local function setToggle(state)
        if state == isOn then return end
        isOn = state
        activeCount += state and 1 or -1
        statusLabel.Text = activeCount == 0 and "All features off" or (activeCount .. " of 8 active")

        tween(glow, { Transparency = state and 0.1 or 1 })
        tween(pill, { BackgroundColor3 = state and C[accentName] or C.off })
        tween(knob, { Position = UDim2.fromOffset(state and 23 or 3, 3) })
    end

    table.insert(toggleRefreshers, function()
        pill.BackgroundColor3 = isOn and C[accentName] or C.off
    end)

    return card, setToggle, descriptionLabel
end

local flyBtn,    setFlyToggle    = createToggle(movePage, 1, 1, "Fly",            "Space up, Shift down",  C.cyan)
local speedBtn,  setSpeedToggle  = createToggle(movePage, 2, 1, "Speed Boost",    "Run faster",            C.cyan)
local jumpBtn,   setJumpToggle   = createToggle(movePage, 1, 2, "Infinite Jump",  "Jump again in mid-air", C.purple)

local espBtn,    setEspToggle    = createToggle(visualPage, 1, 1, "Player ESP",    "Red outlines (H key)", C.pink)
local healthBtn, setHealthToggle = createToggle(visualPage, 2, 1, "Health Filter", "Hide 5 HP or less",    C.pink)
local brightBtn, setBrightToggle = createToggle(visualPage, 1, 2, "Full Bright",   "No shadows",           C.cyan)
setBrightToggle(true)
local OPTIMIZE_TEXT = "No textures, more FPS"
local optimizeBtn, setOptimizeToggle, optimizeText = createToggle(extraPage, 2, 1, "Optimize", OPTIMIZE_TEXT, C.purple)

local progressTrack = make("Frame", {
    Size = UDim2.new(1, -28, 0, 4),
    Position = UDim2.fromOffset(14, 68),
    BackgroundColor3 = C.off,
    BorderSizePixel = 0,
    Visible = false,
}, optimizeBtn)
round(progressTrack, UDim.new(1, 0))

local progressFill = make("Frame", {
    Size = UDim2.fromScale(0, 1),
    BackgroundColor3 = C.white,
    BorderSizePixel = 0,
}, progressTrack)
round(progressFill, UDim.new(1, 0))
neon(progressFill)

local tpBtn,     setTpToggle     = createToggle(extraPage, 1, 1, "Click Teleport", "Hold Left Ctrl and click", C.pink)

local controlsCard = make("Frame", {
    Size = UDim2.fromOffset(CARD_W * 2 + GAP, 148),
    Position = gridPosition(1, 2),
    BackgroundColor3 = C.card,
    BorderSizePixel = 0,
}, extraPage)
round(controlsCard)

label(controlsCard, "Controls", 14, Enum.Font.GothamBold, C.text,
    UDim2.fromOffset(14, 12), UDim2.new(1, -28, 0, 18))

local controls = {
    "H  -  Player ESP on/off",
    "`  -  Hide or show this window",
    "W A S D, Space, Left Shift  -  Move while flying",
    "Left Ctrl + click  -  Teleport (when turned on)",
}
for index, line in ipairs(controls) do
    label(controlsCard, line, 12, Enum.Font.Gotham, C.subtext,
        UDim2.fromOffset(14, 16 + index * 24), UDim2.new(1, -28, 0, 16))
end

local themeCard = make("Frame", {
    Size = UDim2.fromOffset(CARD_W * 2 + GAP, 112),
    Position = gridPosition(1, 1),
    BackgroundColor3 = C.card,
    BorderSizePixel = 0,
}, settingsPage)
round(themeCard)

label(themeCard, "Theme Colors", 14, Enum.Font.GothamBold, C.text,
    UDim2.fromOffset(14, 12), UDim2.new(1, -28, 0, 18))

local themeMarks = {}

local function applyTheme(theme)
    for name, value in pairs(theme) do
        if name ~= "name" then C[name] = value end
    end
    for _, entry in ipairs(painted) do
        entry.object[entry.property] = C[entry.name]
    end
    for _, gradient in ipairs(gradients) do
        gradient.Color = neonSequence()
    end
    for _, refresh in ipairs(toggleRefreshers) do
        refresh()
    end
    for themeName, mark in pairs(themeMarks) do
        mark.Transparency = themeName == theme.name and 0 or 1
    end
    selectTab(currentTab)
end

for index, theme in ipairs(THEMES) do
    local button = make("TextButton", {
        Size = UDim2.fromOffset(72, 60),
        Position = UDim2.fromOffset(14 + (index - 1) * 80, 40),
        BackgroundColor3 = C.off,
        BorderSizePixel = 0,
        Text = "",
    }, themeCard)
    round(button, UDim.new(0, 8))

    local mark = outline(button, C.white, index == 1 and 0 or 1, 2)
    themeMarks[theme.name] = mark

    local swatch = make("Frame", {
        Size = UDim2.new(1, -16, 0, 18),
        Position = UDim2.fromOffset(8, 10),
        BackgroundColor3 = C.white,
        BorderSizePixel = 0,
    }, button)
    round(swatch, UDim.new(1, 0))
    make("UIGradient", {
        Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0, theme.cyan),
            ColorSequenceKeypoint.new(0.5, theme.purple),
            ColorSequenceKeypoint.new(1, theme.pink),
        }),
    }, swatch)

    local nameLabel = label(button, theme.name, 11, Enum.Font.GothamBold, C.text,
        UDim2.fromOffset(0, 36), UDim2.new(1, 0, 0, 14))
    nameLabel.TextXAlignment = Enum.TextXAlignment.Center

    button.MouseButton1Click:Connect(function() applyTheme(theme) end)
end

local resetBtn = make("TextButton", {
    Size = UDim2.fromOffset(CARD_W * 2 + GAP, 46),
    Position = UDim2.fromOffset(0, PAD + 122),
    BackgroundColor3 = C.card,
    BorderSizePixel = 0,
    Text = "Reset Everything",
    TextSize = 14,
    Font = Enum.Font.GothamBold,
    TextColor3 = C.text,
}, settingsPage)
round(resetBtn)
outline(resetBtn, C.pink, 0.2, 1.5)

UserInputService.InputBegan:Connect(function(input)
    -- Roblox can mark ` as "already used" (it opens the inventory),
    -- so only ignore it while you are typing in a text box
    if input.KeyCode == Enum.KeyCode.Backquote and not UserInputService:GetFocusedTextBox() then
        screenGui.Enabled = not screenGui.Enabled
    end
end)

-- ============================================================
-- FLY LOGIC
-- ============================================================

local function enableFly()
    flyEnabled = true
    humanoid.PlatformStand = true

    bodyGyro = Instance.new("BodyGyro")
    bodyGyro.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
    bodyGyro.P = 9e4
    bodyGyro.Parent = rootPart

    bodyVelocity = Instance.new("BodyVelocity")
    bodyVelocity.Velocity = Vector3.zero
    bodyVelocity.MaxForce = Vector3.new(9e9, 9e9, 9e9)
    bodyVelocity.Parent = rootPart

    local camera = workspace.CurrentCamera
    flyConnection = RunService.RenderStepped:Connect(function()
        if not flyEnabled then return end
        local moveDir = Vector3.zero
        local cf = camera.CFrame
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then moveDir = moveDir + cf.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then moveDir = moveDir - cf.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then moveDir = moveDir - cf.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then moveDir = moveDir + cf.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then moveDir = moveDir + Vector3.new(0,1,0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then moveDir = moveDir - Vector3.new(0,1,0) end
        if moveDir.Magnitude > 0 then moveDir = moveDir.Unit end
        bodyVelocity.Velocity = moveDir * flySpeed
        bodyGyro.CFrame = cf
    end)
end

local function disableFly()
    flyEnabled = false
    if flyConnection then flyConnection:Disconnect(); flyConnection = nil end
    if bodyGyro then bodyGyro:Destroy(); bodyGyro = nil end
    if bodyVelocity then bodyVelocity:Destroy(); bodyVelocity = nil end
    humanoid.PlatformStand = false
end

-- ============================================================
-- ESP LOGIC
-- ============================================================

-- Everyone gets the same outline color (change these numbers to pick another)
local ESP_COLOR = Color3.fromRGB(255, 0, 0)

-- Holds the outlines and name tags. It is made by this LocalScript,
-- so only your own screen has it.
local espFolder = Instance.new("Folder")
espFolder.Name = "LocalESP"
espFolder.Parent = workspace

local function createEspForPlayer(target)
    if target == player then return end
    if espBoxes[target] then return end

    -- Outline that follows the shape of the character
    local highlight = Instance.new("Highlight")
    highlight.Name = "Outline_" .. target.Name
    highlight.FillTransparency = 1 -- 1 = no fill, outline only
    highlight.OutlineColor = ESP_COLOR
    highlight.OutlineTransparency = 0
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop -- visible through walls
    highlight.Enabled = false
    highlight.Parent = espFolder

    -- Name and distance above the head
    local billboard = Instance.new("BillboardGui")
    billboard.Name = "Tag_" .. target.Name
    billboard.AlwaysOnTop = true
    billboard.Size = UDim2.new(0, 160, 0, 36)
    billboard.StudsOffsetWorldSpace = Vector3.new(0, 3.5, 0)
    billboard.Enabled = false
    billboard.Parent = espFolder

    local nameLabel = Instance.new("TextLabel")
    nameLabel.Size = UDim2.new(1, 0, 0, 20)
    nameLabel.BackgroundTransparency = 1
    nameLabel.Text = target.Name
    nameLabel.TextColor3 = ESP_COLOR
    nameLabel.TextStrokeColor3 = Color3.new(0, 0, 0)
    nameLabel.TextStrokeTransparency = 0.3
    nameLabel.TextSize = 13
    nameLabel.Font = Enum.Font.GothamBold
    nameLabel.Parent = billboard

    local distLabel = Instance.new("TextLabel")
    distLabel.Size = UDim2.new(1, 0, 0, 16)
    distLabel.Position = UDim2.new(0, 0, 0, 20)
    distLabel.BackgroundTransparency = 1
    distLabel.Text = "? studs"
    distLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    distLabel.TextStrokeColor3 = Color3.new(0, 0, 0)
    distLabel.TextStrokeTransparency = 0.3
    distLabel.TextSize = 11
    distLabel.Font = Enum.Font.Gotham
    distLabel.Parent = billboard

    espBoxes[target] = { highlight = highlight, billboard = billboard, distLabel = distLabel }
end

local function removeEspForPlayer(target)
    local data = espBoxes[target]
    if data then
        data.highlight:Destroy()
        data.billboard:Destroy()
        espBoxes[target] = nil
    end
end

-- Connected once, so turning ESP off and on doesn't stack up copies
Players.PlayerAdded:Connect(function(p)
    if espEnabled then createEspForPlayer(p) end
end)
Players.PlayerRemoving:Connect(removeEspForPlayer)

local function enableEsp()
    espEnabled = true
    for _, p in ipairs(Players:GetPlayers()) do
        createEspForPlayer(p)
    end

    espConnection = RunService.RenderStepped:Connect(function()
        local myRoot = character:FindFirstChild("HumanoidRootPart")
        for target, data in pairs(espBoxes) do
            local targetChar = target.Character
            local hrp = targetChar and targetChar:FindFirstChild("HumanoidRootPart")
            local hum = targetChar and targetChar:FindFirstChildOfClass("Humanoid")
            local show = myRoot ~= nil and hrp ~= nil and hum ~= nil and hum.Health > 0

            if show and healthFilterEnabled and hum.Health <= MIN_HEALTH then
                show = false
            end

            if show then
                local distance = (myRoot.Position - hrp.Position).Magnitude
                if espRange < ESP_MAX_RANGE and distance > espRange then
                    show = false
                else
                    -- Re-point at the current character (handles respawns)
                    data.highlight.Adornee = targetChar
                    data.billboard.Adornee = hrp
                    data.distLabel.Text = math.floor(distance) .. " studs"
                end
            end

            data.highlight.Enabled = show
            data.billboard.Enabled = show
        end
    end)
end

local function disableEsp()
    espEnabled = false
    if espConnection then espConnection:Disconnect(); espConnection = nil end
    for target, _ in pairs(espBoxes) do
        removeEspForPlayer(target)
    end
end

-- ============================================================
-- SPEED BOOST, INFINITE JUMP, CLICK TELEPORT, FULL BRIGHT
-- ============================================================
local infiniteJumpEnabled = false
local clickTpEnabled = false
local normalWalkSpeed = humanoid.WalkSpeed

speedBtn.MouseButton1Click:Connect(function()
    speedEnabled = not speedEnabled
    if speedEnabled then
        normalWalkSpeed = humanoid.WalkSpeed
        humanoid.WalkSpeed = walkSpeed
    else
        humanoid.WalkSpeed = normalWalkSpeed
    end
    setSpeedToggle(speedEnabled)
end)

jumpBtn.MouseButton1Click:Connect(function()
    infiniteJumpEnabled = not infiniteJumpEnabled
    setJumpToggle(infiniteJumpEnabled)
end)

UserInputService.JumpRequest:Connect(function()
    -- Skipped while flying, because Space already means "go up" there
    if infiniteJumpEnabled and not flyEnabled and humanoid.Health > 0 then
        humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
    end
end)

tpBtn.MouseButton1Click:Connect(function()
    clickTpEnabled = not clickTpEnabled
    setTpToggle(clickTpEnabled)
end)

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed or not clickTpEnabled then return end
    if input.UserInputType ~= Enum.UserInputType.MouseButton1 then return end
    if not UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then return end

    local ray = workspace.CurrentCamera:ScreenPointToRay(input.Position.X, input.Position.Y)
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = { character }

    local result = workspace:Raycast(ray.Origin, ray.Direction * 1000, params)
    if result then
        -- Land a little above the spot so you don't get stuck in the floor
        local offset = result.Position + Vector3.new(0, 4, 0) - rootPart.Position
        character:PivotTo(character:GetPivot() + offset)
        rootPart.AssemblyLinearVelocity = Vector3.zero
    end
end)

healthBtn.MouseButton1Click:Connect(function()
    healthFilterEnabled = not healthFilterEnabled
    setHealthToggle(healthFilterEnabled)
end)

brightBtn.MouseButton1Click:Connect(function()
    setFullBright(not fullBrightEnabled)
    setBrightToggle(fullBrightEnabled)
end)

-- ============================================================
-- OPTIMIZE (FPS boost, only changes your own screen)
-- ============================================================
-- Removes textures and turns off costly effects. Parts keep the same weight and
-- grip, and switching it off puts everything back.
local EFFECT_CLASSES = { "ParticleEmitter", "Trail", "Beam", "Smoke", "Fire", "Sparkles", "SunRaysEffect", "BlurEffect" }

local KEEP_MATERIALS = { -- these change the look in ways players need to see
    [Enum.Material.Neon] = true,
    [Enum.Material.ForceField] = true,
    [Enum.Material.Glass] = true,
}

local optimizeEnabled = false
local optimizeRun = 0          -- goes up on every switch, so an old loop knows to stop
local changed = {}             -- [object] = list of { property name, original value }
local hiddenSurfaces = {}      -- [SurfaceAppearance] = the part it came from
local optimizeConnections = {}

local function turnDown(object, property, value)
    local original = object[property]
    if original == value then return end
    changed[object] = changed[object] or {}
    table.insert(changed[object], { property, original })
    object[property] = value
end

local function restore(object)
    local saved = changed[object]
    if not saved then return end
    for index = #saved, 1, -1 do
        object[saved[index][1]] = saved[index][2]
    end
    changed[object] = nil
end

-- Players and NPCs keep their faces and textures
local function isCharacterPiece(object)
    local model = object:FindFirstAncestorOfClass("Model")
    return model ~= nil and model:FindFirstChildOfClass("Humanoid") ~= nil
end

local function removeTextures(object)
    if isCharacterPiece(object) then return end

    if object:IsA("BasePart") then
        if not KEEP_MATERIALS[object.Material] then
            -- Lock in the current weight and grip before changing the material
            if object.CustomPhysicalProperties == nil then
                turnDown(object, "CustomPhysicalProperties", object.CurrentPhysicalProperties)
            end
            turnDown(object, "Material", Enum.Material.SmoothPlastic)
        end
        if object:IsA("MeshPart") then
            turnDown(object, "TextureID", "")
        end
    elseif object:IsA("Decal") then -- also covers Texture objects
        turnDown(object, "Transparency", 1)
    elseif object:IsA("SpecialMesh") then
        turnDown(object, "TextureId", "")
    elseif object:IsA("SurfaceAppearance") and object.Parent then
        hiddenSurfaces[object] = object.Parent
        object.Parent = nil
    end
end

local function optimizeObject(object)
    if object:IsA("BasePart") then
        if object:IsA("Terrain") then return end
        turnDown(object, "CastShadow", false)
    else
        for _, className in ipairs(EFFECT_CLASSES) do
            if object:IsA(className) then
                turnDown(object, "Enabled", false)
                return
            end
        end
    end
    removeTextures(object)
end

local function setOptimize(state, onProgress)
    optimizeEnabled = state
    optimizeRun += 1
    local thisRun = optimizeRun
    local terrain = workspace.Terrain

    if not state then
        for _, connection in ipairs(optimizeConnections) do
            connection:Disconnect()
        end
        table.clear(optimizeConnections)
        for object in pairs(changed) do
            restore(object)
        end
        for surface, part in pairs(hiddenSurfaces) do
            pcall(function() surface.Parent = part end) -- skips ones the game deleted
        end
        table.clear(hiddenSurfaces)
        return
    end

    for _, root in ipairs({ workspace, lighting }) do
        table.insert(optimizeConnections, root.DescendantAdded:Connect(optimizeObject))
        table.insert(optimizeConnections, root.DescendantRemoving:Connect(restore))
    end

    -- Calmer water
    local water = {
        WaterWaveSize = terrain.WaterWaveSize,
        WaterWaveSpeed = terrain.WaterWaveSpeed,
        WaterReflectance = terrain.WaterReflectance,
    }
    terrain.WaterWaveSize, terrain.WaterWaveSpeed, terrain.WaterReflectance = 0, 0, 0
    table.insert(optimizeConnections, { Disconnect = function()
        for property, value in pairs(water) do
            terrain[property] = value
        end
    end })

    -- Go through the map in small batches so the game doesn't freeze
    task.spawn(function()
        local startTime = os.clock()
        local objects = {}
        for _, root in ipairs({ workspace, lighting }) do
            for _, object in ipairs(root:GetDescendants()) do
                table.insert(objects, object)
            end
        end

        local total = #objects
        for index, object in ipairs(objects) do
            if optimizeRun ~= thisRun then return end -- switched off part way
            optimizeObject(object)
            if index % 250 == 0 then
                onProgress(index / total)
                task.wait()
            end
        end

        if optimizeRun == thisRun then
            onProgress(1, os.clock() - startTime)
        end
    end)
end

local function showProgress(fraction, seconds)
    progressFill.Size = UDim2.fromScale(fraction, 1)
    if seconds then
        optimizeText.Text = string.format("Done in %.2f seconds", seconds)
    else
        optimizeText.Text = string.format("Optimizing... %d%%", math.floor(fraction * 100))
    end
end

optimizeBtn.MouseButton1Click:Connect(function()
    local turningOn = not optimizeEnabled
    progressTrack.Visible = turningOn
    if turningOn then
        showProgress(0)
    else
        optimizeText.Text = OPTIMIZE_TEXT
    end
    setOptimizeToggle(turningOn)
    setOptimize(turningOn, showProgress)
end)

-- ============================================================
-- RESET EVERYTHING
-- ============================================================
resetBtn.MouseButton1Click:Connect(function()
    if flyEnabled then disableFly() end
    setFlyToggle(false)

    if speedEnabled then
        speedEnabled = false
        humanoid.WalkSpeed = normalWalkSpeed
    end
    setSpeedToggle(false)

    infiniteJumpEnabled = false
    setJumpToggle(false)

    clickTpEnabled = false
    setTpToggle(false)

    if espEnabled then disableEsp() end
    setEspToggle(false)

    healthFilterEnabled = false
    setHealthToggle(false)

    if fullBrightEnabled then setFullBright(false) end
    setBrightToggle(false)

    if optimizeEnabled then setOptimize(false) end
    setOptimizeToggle(false)
    progressTrack.Visible = false
    optimizeText.Text = OPTIMIZE_TEXT

    setFlySlider(DEFAULT_FLY_SPEED)
    setWalkSlider(DEFAULT_WALK_SPEED)
    setRangeSlider(ESP_MAX_RANGE)
end)

-- ============================================================
-- BUTTON EVENTS
-- ============================================================

flyBtn.MouseButton1Click:Connect(function()
    if flyEnabled then disableFly(); setFlyToggle(false)
    else enableFly(); setFlyToggle(true) end
end)

espBtn.MouseButton1Click:Connect(function()
    if espEnabled then disableEsp(); setEspToggle(false)
    else enableEsp(); setEspToggle(true) end
end)

-- ============================================================
-- KEYBINDS
-- ============================================================

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.H then
        if espEnabled then disableEsp(); setEspToggle(false)
        else enableEsp(); setEspToggle(true) end
    end
end)

-- ============================================================
-- MINIMIZE
-- ============================================================
local minimized = false
minBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    content.Visible = not minimized
    mainFrame.Size = UDim2.fromOffset(PANEL_W, minimized and HEADER_H or PANEL_H)
    minBtn.Text = minimized and "+" or "-"
end)

-- ============================================================
-- CHARACTER RESPAWN
-- ============================================================

player.CharacterAdded:Connect(function(newChar)
    character = newChar
    humanoid = newChar:WaitForChild("Humanoid")
    rootPart = newChar:WaitForChild("HumanoidRootPart")
    task.wait(0.5)
    -- Stop the old loops first so they don't run doubled after respawning
    if flyConnection then flyConnection:Disconnect(); flyConnection = nil end
    if speedEnabled then
        normalWalkSpeed = humanoid.WalkSpeed
        humanoid.WalkSpeed = walkSpeed
    end
    if flyEnabled then enableFly() end
end)

print("[NOVA] Loaded. H=ESP | `=Hide menu")
