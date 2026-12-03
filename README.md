
--[[
    VOX SEAS LOCAL TOOLS
    Version: 1.0
    Design: Dark Premium
    Platform: Roblox Studio / iPad
    Local dashboard only
]]

--==================================================
-- MODULE 1: SERVICES
--==================================================

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

--==================================================
-- MODULE 2: THEME
--==================================================

local Theme = {
    Background = Color3.fromRGB(11, 13, 19),
    Panel = Color3.fromRGB(19, 22, 31),
    Card = Color3.fromRGB(27, 31, 42),
    Border = Color3.fromRGB(46, 51, 66),
    Text = Color3.fromRGB(240, 242, 248),
    Muted = Color3.fromRGB(145, 151, 168),
    Accent = Color3.fromRGB(133, 108, 255),
    Green = Color3.fromRGB(74, 205, 143),
    Red = Color3.fromRGB(235, 90, 110)
}

--==================================================
-- MODULE 3: LOCAL STORAGE
--==================================================

local Storage = {
    Values = {}
}

function Storage:Set(key, value)
    self.Values[key] = value
end

function Storage:Get(key, default)
    local value = self.Values[key]

    if value == nil then
        return default
    end

    return value
end

-- Session only. No filesystem access.

--==================================================
-- MODULE 4: GUI HELPERS
--==================================================

local function Create(class, properties, parent)
    local obj = Instance.new(class)

    for property, value in pairs(properties) do
        obj[property] = value
    end

    obj.Parent = parent
    return obj
end

local function Round(object, radius)
    Create("UICorner", {
        CornerRadius = UDim.new(0, radius)
    }, object)
end

local function Outline(object)
    Create("UIStroke", {
        Color = Theme.Border,
        Thickness = 1
    }, object)
end

local function Label(parent, text, size, position)
    return Create("TextLabel", {
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = Theme.Text,
        TextSize = size,
        Font = Enum.Font.GothamMedium,
        TextXAlignment = Enum.TextXAlignment.Left,
        Position = position,
        Size = UDim2.new(1, -20, 0, 30)
    }, parent)
end

local function Button(parent, text, callback)
    local b = Create("TextButton", {
        Size = UDim2.new(1, 0, 0, 42),
        BackgroundColor3 = Theme.Card,
        Text = text,
        TextColor3 = Theme.Text,
        TextSize = 13,
        Font = Enum.Font.GothamMedium,
        AutoButtonColor = true
    }, parent)

    Round(b, 9)
    Outline(b)

    b.Activated:Connect(callback)

    return b
end

local function MakeCard(parent, height)
    local card = Create("Frame", {
        Size = UDim2.new(1, 0, 0, height),
        BackgroundColor3 = Theme.Panel
    }, parent)

    Round(card, 12)
    Outline(card)

    return card
end

--==================================================
-- MODULE 5: MAIN INTERFACE
--==================================================

local GUI = Create("ScreenGui", {
    Name = "VoxSeasLocalTools",
    ResetOnSpawn = false,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling
}, PlayerGui)

local Scale = Create("UIScale", {
    Scale = UIS.TouchEnabled and 0.90 or 1
}, GUI)

local Main = Create("Frame", {
    Name = "Main",
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromScale(0.5, 0.5),
    Size = UDim2.fromOffset(570, 400),
    BackgroundColor3 = Theme.Background,
    ClipsDescendants = true
}, GUI)

Round(Main, 16)
Outline(Main)

Create("UISizeConstraint", {
    MinSize = Vector2.new(320, 340),
    MaxSize = Vector2.new(650, 500)
}, Main)

--==================================================
-- MODULE 6: HEADER
--==================================================

local Header = Create("Frame", {
    Size = UDim2.new(1, 0, 0, 65),
    BackgroundColor3 = Theme.Panel
}, Main)

local Logo = Label(
    Header,
    "VOX SEAS",
    17,
    UDim2.fromOffset(18, 5)
)

Logo.Font = Enum.Font.GothamBold

local Sub = Label(
    Header,
    "DARK PREMIUM  /  LOCAL TOOLS",
    9,
    UDim2.fromOffset(19, 32)
)

Sub.TextColor3 = Theme.Muted

local Close = Create("TextButton", {
    Size = UDim2.fromOffset(36, 36),
    Position = UDim2.new(1, -48, 0, 14),
    BackgroundColor3 = Theme.Card,
    Text = "×",
    TextColor3 = Theme.Text,
    TextSize = 23
}, Header)

Round(Close, 9)

Close.Activated:Connect(function()
    GUI.Enabled = false
end)

--==================================================
-- MODULE 7: DRAG SYSTEM - TOUCH + MOUSE
--==================================================

local dragging = false
local dragStart
local startPosition

Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch
    or input.UserInputType == Enum.UserInputType.MouseButton1 then

        dragging = true
        dragStart = input.Position
        startPosition = Main.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging then
        if input.UserInputType == Enum.UserInputType.Touch
        or input.UserInputType == Enum.UserInputType.MouseMovement then

            local delta = input.Position - dragStart

            Main.Position = UDim2.new(
                startPosition.X.Scale,
                startPosition.X.Offset + delta.X,
                startPosition.Y.Scale,
                startPosition.Y.Offset + delta.Y
            )
        end
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch
    or input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)

--==================================================
-- MODULE 8: NAVIGATION
--==================================================

local Sidebar = Create("Frame", {
    Position = UDim2.fromOffset(12, 78),
    Size = UDim2.new(0, 140, 1, -90),
    BackgroundTransparency = 1
}, Main)

local NavLayout = Create("UIListLayout", {
    Padding = UDim.new(0, 9),
    SortOrder = Enum.SortOrder.LayoutOrder
}, Sidebar)

local Content = Create("Frame", {
    Position = UDim2.fromOffset(164, 78),
    Size = UDim2.new(1, -176, 1, -90),
    BackgroundTransparency = 1
}, Main)

local Pages = {}
local NavButtons = {}

local function CreatePage(name)
    local page = Create("ScrollingFrame", {
        Name = name,
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 3,
        ScrollBarImageColor3 = Theme.Accent,
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
        CanvasSize = UDim2.new(),
        Visible = false
    }, Content)

    Create("UIListLayout", {
        Padding = UDim.new(0, 10),
        SortOrder = Enum.SortOrder.LayoutOrder
    }, page)

    Pages[name] = page

    local nav = Create("TextButton", {
        Size = UDim2.new(1, 0, 0, 40),
        BackgroundColor3 = Theme.Panel,
        Text = "  " .. name,
        TextColor3 = Theme.Muted,
        TextSize = 12,
        Font = Enum.Font.GothamMedium,
        TextXAlignment = Enum.TextXAlignment.Left
    }, Sidebar)

    Round(nav, 9)

    NavButtons[name] = nav

    nav.Activated:Connect(function()
        for pageName, otherPage in pairs(Pages) do
            otherPage.Visible = pageName == name
        end

        for buttonName, otherButton in pairs(NavButtons) do
            otherButton.BackgroundColor3 =
                buttonName == name and Theme.Accent or Theme.Panel

            otherButton.TextColor3 =
                buttonName == name and Theme.Text or Theme.Muted
        end
    end)

    return page
end

local Dashboard = CreatePage("Overview")
local Quest = CreatePage("Quest Tracker")
local Session = CreatePage("Session")
local Notes = CreatePage("Notes")
local Settings = CreatePage("Settings")

--==================================================
-- MODULE 9: DASHBOARD
--==================================================

local Welcome = MakeCard(Dashboard, 85)

Label(
    Welcome,
    "WELCOME BACK",
    15,
    UDim2.fromOffset(14, 8)
).Font = Enum.Font.GothamBold

local WelcomeText = Label(
    Welcome,
    "Your personal RPG companion dashboard.",
    11,
    UDim2.fromOffset(14, 38)
)

WelcomeText.TextColor3 = Theme.Muted

local Status = MakeCard(Dashboard, 75)

Label(
    Status,
    "SYSTEM STATUS",
    13,
    UDim2.fromOffset(14, 7)
)

local StatusText = Label(
    Status,
    "● READY",
    12,
    UDim2.fromOffset(14, 36)
)

StatusText.TextColor3 = Theme.Green

local Info = MakeCard(Dashboard, 85)

Label(
    Info,
    "LOCAL MODE",
    13,
    UDim2.fromOffset(14, 7)
)

local InfoText = Label(
    Info,
    "Personal tools only. No game automation.",
    11,
    UDim2.fromOffset(14, 36)
)

InfoText.TextColor3 = Theme.Muted

--==================================================
-- MODULE 10: QUEST TRACKER
--==================================================

local TaskNames = {
    "Select farming objective",
    "Collect quest",
    "Defeat target enemies",
    "Return to NPC",
    "Collect rewards"
}

local TaskStates = {}

Label(
    Quest,
    "PERSONAL QUEST CHECKLIST",
    14,
    UDim2.fromOffset(4, 0)
)

local TaskButtons = {}

for index, taskName in ipairs(TaskNames) do
    TaskStates[index] = false

    local row = MakeCard(Quest, 45)

    local taskButton = Create("TextButton", {
        Size = UDim2.new(1, -16, 1, -8),
        Position = UDim2.fromOffset(8, 4),
        BackgroundTransparency = 1,
        Text = "□   " .. taskName,
        TextColor3 = Theme.Text,
        TextSize = 12,
        Font = Enum.Font.Gotham,
        TextXAlignment = Enum.TextXAlignment.Left
    }, row)

    TaskButtons[index] = taskButton

    taskButton.Activated:Connect(function()
        TaskStates[index] = not TaskStates[index]

        taskButton.Text =
            (TaskStates[index] and "☑   " or "□   ") .. taskName

        taskButton.TextColor3 =
            TaskStates[index] and Theme.Green or Theme.Text

        Storage:Set("Task" .. index, TaskStates[index])
    end)
end

Button(Quest, "RESET CHECKLIST", function()
    for index, taskName in ipairs(TaskNames) do
        TaskStates[index] = false
        Storage:Set("Task" .. index, false)

        TaskButtons[index].Text = "□   " .. taskName
        TaskButtons[index].TextColor3 = Theme.Text
    end
end)

--==================================================
-- MODULE 11: SESSION TIMER
--==================================================

local TimerCard = MakeCard(Session, 110)

local TimerText = Label(
    TimerCard,
    "00:00:00",
    28,
    UDim2.fromOffset(14, 12)
)

TimerText.Font = Enum.Font.GothamBold

local elapsed = 0
local startTime = 0
local running = false

local function FormatTime(value)
    local total = math.floor(value)

    local hours = math.floor(total / 3600)
    local minutes = math.floor((total % 3600) / 60)
    local seconds = total % 60

    return string.format(
        "%02d:%02d:%02d",
        hours,
        minutes,
        seconds
    )
end

local TimerButton

TimerButton = Button(Session, "START TIMER", function()
    if running then
        elapsed += os.clock() - startTime
        running = false
        TimerButton.Text = "RESUME TIMER"
    else
        startTime = os.clock()
        running = true
        TimerButton.Text = "PAUSE TIMER"
    end
end)

Button(Session, "RESET TIMER", function()
    elapsed = 0
    running = false

    TimerText.Text = "00:00:00"
    TimerButton.Text = "START TIMER"
end)

RunService.Heartbeat:Connect(function()
    if running and GUI.Parent then
        TimerText.Text = FormatTime(
            elapsed + os.clock() - startTime
        )
    end
end)

--==================================================
-- MODULE 12: NOTES
--==================================================

local NoteBox = Create("TextBox", {
    Size = UDim2.new(1, 0, 0, 170),
    BackgroundColor3 = Theme.Panel,
    TextColor3 = Theme.Text,
    PlaceholderColor3 = Theme.Muted,
    PlaceholderText = "Write your notes here...",
    Text = "",
    TextSize = 13,
    Font = Enum.Font.Gotham,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextYAlignment = Enum.TextYAlignment.Top,
    TextWrapped = true,
    ClearTextOnFocus = false,
    MultiLine = true
}, Notes)

Round(NoteBox, 10)
Outline(NoteBox)

Create("UIPadding", {
    PaddingTop = UDim.new(0, 12),
    PaddingLeft = UDim.new(0, 12),
    PaddingRight = UDim.new(0, 12)
}, NoteBox)

NoteBox:GetPropertyChangedSignal("Text"):Connect(function()
    Storage:Set("Notes", NoteBox.Text)
end)

--==================================================
-- MODULE 13: SETTINGS
--==================================================

local compact = false

Button(Settings, "TOGGLE COMPACT MODE", function()
    compact = not compact

    Main.Size = compact
        and UDim2.fromOffset(430, 350)
        or UDim2.fromOffset(570, 400)

    Storage:Set("Compact", compact)
end)

Button(Settings, "TOGGLE UI SCALE", function()
    Scale.Scale = Scale.Scale == 0.90 and 1 or 0.90
    Storage:Set("Scale", Scale.Scale)
end)

Button(Settings, "REOPEN DASHBOARD", function()
    GUI.Enabled = true
end)

local Disclaimer = MakeCard(Settings, 90)

Label(
    Disclaimer,
    "LOCAL CONFIGURATION",
    13,
    UDim2.fromOffset(14, 8)
)

local DisclaimerText = Label(
    Disclaimer,
    "Preferences and notes are temporary. They do not modify Vox Seas.",
    11,
    UDim2.fromOffset(14, 35)
)

DisclaimerText.TextColor3 = Theme.Muted
DisclaimerText.TextWrapped = true

--==================================================
-- MODULE 14: INITIALIZATION
--==================================================

for pageName, page in pairs(Pages) do
    page.Visible = pageName == "Overview"
end

for buttonName, button in pairs(NavButtons) do
    button.BackgroundColor3 =
        buttonName == "Overview" and Theme.Accent or Theme.Panel

    button.TextColor3 =
        buttonName == "Overview" and Theme.Text or Theme.Muted
end

print("VOX SEAS LOCAL TOOLS v1.0 LOADED")

