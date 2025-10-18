local plrs = game:GetService("Players")
local me = plrs.LocalPlayer
local input = game:GetService("UserInputService")
local run = game:GetService("RunService")
local camera = workspace.CurrentCamera
local tween = game:GetService("TweenService")
local light = game:GetService("Lighting")
local rp = game:GetService("ReplicatedStorage")
local content = game:GetService("ContentProvider")

local PlayersList = {}
local WhiteList = {}

local functions = {
  Fullbright = false,
  AutoOpenDoors = false,
  NoBarriers = false,
  NoGrinder = false,
  FastPickup = false,
  AutoPickupScraps = false,
  AutoPickupTools = false,
  AutopickupCrates = false,
  AutoPickupMoney = false,
  Infstamina = false,
  Nofalldamage = false,
  Noclip = false,
  FakeDown = true,
  Stopneckmove = false,
  Unbreaklimbs = false,
  SilentAim = false,
  AimBot = false,
  Instantreload = false,
  Meleeaura = false,
  RageBot = false,
  TrigerBot = false,
  RocketControl = false,
  ESP = false,
  ArmsChams = false,
    ToolsChams = false,
}

local SectionSettings = {
  SilentAim = {
    Draw = false,
    DrawSize = 50,
    DrawColor = Color3.new(1, 1, 1),
    TargetParts = {"Head"},
    CheckDowned = false,
    CheckWall = false,
    CheckTeam = false,
    CheckWhiteList = false,
  },
  Aimbot = {
    Draw = false,
    DrawSize = 50,
    DrawColor = Color3.new(1, 1, 1),
    TargetParts = {"Head"},
    CheckDowned = false,
    CheckWall = false,
    CheckTeam = false,
    CheckWhiteList = false,
    Velocity = false,
    Smooth = false,
    SmoothSize = 0.5
  },
    MeleeAura = {
    ShowAnim = false,
    TargetParts = {"Head"},
    CheckDowned = false,
    CheckTeam = false,
    CheckWhiteList = false,
    Distance = 15,
  },
  RageBot = {
    CheckDowned = false,
    CheckWhiteList = false
  },
  ESP = {
    Name = false,
    Box = false,
    Weapon = false,
    Highlught = false,
  }
}

local Methods = {
  Fly = "Bypass",
  Infstamina = "Getgc"
}

local index = {}
local index2 = {}
local sliderindex = {}

local cockie = {
  SilentAimCircle = nil,
  SilentAim_body = nil,
  ESPHighlight = nil,
  AimBotCircle = nil,
  aimbot_button = nil,
  Aimbot_body = nil,
  MeleeAura_body = nil,
}

local RUNS = {
  cameraFOV = nil,
  JumpHeight = nil,
  AutoOpenDoors = nil,
  AutopickupScraps = nil,
  AutopickupTools = nil,
  AutopickupCrates = nil,
  AutopickupMoney = nil,
    Infstamina = nil,
  Fly = nil,
  Noclip = nil,
  Meleeaura = nil,
  ESP = nil,
}

local funcindex = {
  Fullbright = {
    oldClockTime = nil,
    oldBrightness = nil,
  }
}

function Decrypt()
  local result = ""
  for i = 1, 50 do
    result = result..string.char(math.random(1, 200))
  end
  return result
end

local GUI = Instance.new("ScreenGui")
local Pcheck, Fcheck = pcall(function() GUI.Parent = game.CoreGui end) if Fcheck then GUI.Parent = me.PlayerGui end
GUI.Name = Decrypt()
GUI.ResetOnSpawn = false

local Menu = Instance.new("Frame")
Menu.Parent = GUI
Menu.Name = Decrypt()
Menu.BackgroundColor3 = Color3.new(0.0431373, 0.0431373, 0.0431373)
Menu.Position = UDim2.new(0.341, 0, 0.052, 0)
Menu.Size = UDim2.new(0.316, 0, 0.912, 0)
Menu.Active = true
Menu.Visible = true

local UICMenu = Instance.new("UICorner")
UICMenu.Parent = Menu
UICMenu.CornerRadius = UDim.new(0, 6)

local UISMenu = Instance.new("UIStroke")
UISMenu.Parent = Menu
UISMenu.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
UISMenu.Color = Color3.new(1, 0, 0)
UISMenu.LineJoinMode = Enum.LineJoinMode.Round
UISMenu.Thickness = 1.8

local dragg = Instance.new("Frame")
dragg.Parent = Menu
dragg.Name = Decrypt()
dragg.Active = true
dragg.BackgroundColor3 = Color3.new(0.0431373, 0.0431373, 0.0431373)
dragg.Position = UDim2.new(0, 0, 0, 0)
dragg.Size = UDim2.new(1, 0, 0.055, 0)
dragg.Active = true
dragg.Visible = true

local UICdragg = Instance.new("UICorner")
UICdragg.Parent = dragg
UICdragg.CornerRadius = UDim.new(0, 6)

local Ghost_Icon = Instance.new("ImageLabel")
Ghost_Icon.Parent = dragg
Ghost_Icon.Name = Decrypt()
Ghost_Icon.BackgroundTransparency = 1
Ghost_Icon.Position = UDim2.new(0, 3, 0.1, 0)
Ghost_Icon.Size = UDim2.new(0.078, 0, 0.914, 0)
Ghost_Icon.Image = "rbxassetid://83501732181441"
Ghost_Icon.Visible = true

local Ghost_Name = Instance.new("TextLabel")
Ghost_Name.Parent = dragg
Ghost_Name.Name = Decrypt()
Ghost_Name.BackgroundTransparency = 1
Ghost_Name.Position = UDim2.new(0.103, 0, 0.05, 0)
Ghost_Name.Size = UDim2.new(0.112, 0, 0.914, 0)
Ghost_Name.TextScaled = true
Ghost_Name.TextColor3 = Color3.new(1, 1, 1)
Ghost_Name.Text = "Ghost"
Ghost_Name.Visible = true

local UIGGhos_Name = Instance.new("UIGradient")
UIGGhos_Name.Parent = Ghost_Name
UIGGhos_Name.Color = ColorSequence.new({ColorSequenceKeypoint.new(0, Color3.new(1, 1, 1)), ColorSequenceKeypoint.new(1, Color3.new(1, 0, 0))})

local line1 = Instance.new("Frame")
line1.Parent = Menu
line1.Name = Decrypt()
line1.BackgroundColor3 = Color3.new(1, 0, 0)
line1.BorderColor3 = Color3.new(1, 0, 0)
line1.Position = UDim2.new(0, 0, 0.055, 0)
line1.Size = UDim2.new(0.998, 0, 0.0005, 0)
line1.Visible = true
local ScrollingMenus = Instance.new("ScrollingFrame")
ScrollingMenus.Parent = Menu
ScrollingMenus.BackgroundTransparency = 1
ScrollingMenus.Position = UDim2.new(0, 0, 0.056, 0)
ScrollingMenus.Size = UDim2.new(1, 0, 0.043, 0)
ScrollingMenus.ScrollBarThickness = 0
ScrollingMenus.ScrollingDirection = Enum.ScrollingDirection.X
ScrollingMenus.Visible = true

local UILScrolling = Instance.new("UIListLayout")
UILScrolling.Parent = ScrollingMenus
UILScrolling.Padding = UDim.new(0, 12)
UILScrolling.FillDirection = Enum.FillDirection.Horizontal
UILScrolling.SortOrder = Enum.SortOrder.LayoutOrder
UILScrolling.Wraps = false
UILScrolling.HorizontalAlignment = Enum.HorizontalAlignment.Left
UILScrolling.HorizontalFlex = Enum.UIFlexAlignment.None
UILScrolling.VerticalAlignment = Enum.VerticalAlignment.Top
UILScrolling.VerticalFlex = Enum.UIFlexAlignment.None

UILScrolling:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
  ScrollingMenus.CanvasSize = UDim2.new(0, (UILScrolling.AbsoluteContentSize.X * 1.03), 0, UILScrolling.AbsoluteContentSize.Y)
end)

local UIPScrolling = Instance.new("UIPadding")
UIPScrolling.Parent = ScrollingMenus
UIPScrolling.PaddingBottom = UDim.new(0, 0)
UIPScrolling.PaddingLeft = UDim.new(0, 7)
UIPScrolling.PaddingRight = UDim.new(0, 0)
UIPScrolling.PaddingTop = UDim.new(0.22, 0)

local line2 = Instance.new("Frame")
line2.Parent = Menu
line2.Name = Decrypt()
line2.BackgroundColor3 = Color3.new(1, 0, 0)
line2.BorderColor3 = Color3.new(1, 0, 0)
line2.Position = UDim2.new(0, 0, 0.1, 0)
line2.Size = UDim2.new(0.998, 0, 0.0005, 0)
line2.Visible = true

local MenusFolder = Instance.new("Folder")
MenusFolder.Parent = Menu
MenusFolder.Name = Decrypt()

local OpenClose = Instance.new("ImageButton")
OpenClose.Parent = GUI
OpenClose.Name = Decrypt()
OpenClose.BackgroundColor3 = Color3.new(0, 0, 0)
OpenClose.Position = UDim2.new(0.293, 0, 0.074, 0)
OpenClose.Size = UDim2.new(0.032, 0, 0.061, 0)
OpenClose.Image = "rbxassetid://71723095763813"
OpenClose.Visible = true

local UICOpenClose = Instance.new("UICorner")
UICOpenClose.Parent = OpenClose
UICOpenClose.CornerRadius = UDim.new(8, 8)

local UISOpenClose = Instance.new("UIStroke")
UISOpenClose.Parent = OpenClose
UISOpenClose.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
UISOpenClose.Color = Color3.new(1, 1, 1)
UISOpenClose.Thickness = 1

local UIAOpenClose = Instance.new("UIAspectRatioConstraint")
UIAOpenClose.Parent = OpenClose

function CharStats(plr)
  local folder = rp.CharStats[plr.Name]
  return folder
end

function Library()
  local Tabs = {}
  local Buttons = {}
  local Frames = {}

  function Tabs:MakeTab(Text)
    local TabButton = Instance.new("TextButton")
    TabButton.Par
