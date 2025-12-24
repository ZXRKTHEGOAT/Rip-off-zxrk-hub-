--// ZXRK HUB — FIXED RGB + MINIMIZE (ONE SCRIPT) //--

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local hrp = character:WaitForChild("HumanoidRootPart")

-- SETTINGS
local BRAINROT_NAME = "Brainrot"
local BRAINROT_VALUE = "Power"
local CARPET_NAME = "Flying Carpet"
local TP_DISTANCE = 60
local STEAL_DISTANCE = 10
local STEAL_COOLDOWN = 1

local remote = ReplicatedStorage:FindFirstChild("AdminBrainrotEvent")

local autoSteal = true
local autoBlock = true
local stealCooldowns = {}

-- remove old gui
pcall(function()
    player.PlayerGui.ZXRK_HUB:Destroy()
end)

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "ZXRK_HUB"
gui.ResetOnSpawn = false
gui.Parent = player.PlayerGui

local main = Instance.new("Frame")
main.Parent = gui
main.Size = UDim2.new(0,360,0,320)
main.Position = UDim2.new(0.5,-180,0.5,-160)
main.BackgroundColor3 = Color3.fromRGB(25,25,30)
main.BorderSizePixel = 0
main.Active = true
main.Draggable = true
main.ClipsDescendants = true

-- 🌈 RGB BACKGROUND (FIXED)
local rgb = Instance.new("Frame")
rgb.Parent = main
rgb.Size = UDim2.new(1,0,1,0)
rgb.Position = UDim2.new(0,0,0,0)
rgb.BorderSizePixel = 0
rgb.ZIndex = 0

local gradient = Instance.new("UIGradient")
gradient.Parent = rgb
gradient.Rotation = 0

-- RGB animation
task.spawn(function()
    while true do
        for i = 0,360,1 do
            gradient.Rotation = i
            task.wait(0.02)
        end
    end
end)

-- CONTENT HOLDER (everything above RGB)
local content = Instance.new("Frame")
content.Parent = main
content.BackgroundTransparency = 1
content.Size = UDim2.new(1,0,1,0)
content.ZIndex = 2

local layout = Instance.new("UIListLayout", content)
layout.Padding = UDim.new(0,10)
layout.HorizontalAlignment = Enum.HorizontalAlignment.Center

local title = Instance.new("TextLabel")
title.Parent = content
title.Size = UDim2.new(1,0,0,45)
title.Text = "ZXRK HUB"
title.Font = Enum.Font.GothamBold
title.TextSize = 24
title.TextColor3 = Color3.new(1,1,1)
title.BackgroundTransparency = 1

local function makeButton(text)
    local b = Instance.new("TextButton")
    b.Parent = content
    b.Size = UDim2.new(0,320,0,40)
    b.Text = text
    b.Font = Enum.Font.Gotham
    b.TextSize = 16
    b.TextColor3 = Color3.new(1,1,1)
    b.BackgroundColor3 = Color3.fromRGB(40,40,55)
    b.BorderSizePixel = 0
    return b
end

-- Minimize
local minimized = false
local minimizeBtn = makeButton("Minimize")

minimizeBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    for _,v in ipairs(content:GetChildren()) do
        if v:IsA("TextButton") and v ~= minimizeBtn then
            v.Visible = not minimized
        end
    end
    main.Size = minimized and UDim2.new(0,360,0,90) or UDim2.new(0,360,0,320)
    minimizeBtn.Text = minimized and "Expand" or "Minimize"
end)

-- Equip carpet
local function equipCarpet()
    local tool = player.Backpack:FindFirstChild(CARPET_NAME)
    if tool then humanoid:EquipTool(tool) end
end

-- Phase TP
local function phaseTo(cf)
    equipCarpet()
    for _,v in ipairs(character:GetDescendants()) do
        if v:IsA("BasePart") then v.CanCollide = false end
    end
    hrp.CFrame = cf
    task.wait(0.15)
    for _,v in ipairs(character:GetDescendants()) do
        if v:IsA("BasePart") then v.CanCollide = true end
    end
end

local function tpForward()
    phaseTo(hrp.CFrame * CFrame.new(0,0,-TP_DISTANCE))
end

local function getBestBrainrotPlayer()
    local best, val = nil, -math.huge
    for _,plr in ipairs(Players:GetPlayers()) do
        if plr ~= player and plr.Character then
            local brainrot =
                plr.Backpack:FindFirstChild(BRAINROT_NAME) or
                plr.Character:FindFirstChild(BRAINROT_NAME)
            if brainrot then
                local v = brainrot:FindFirstChild(BRAINROT_VALUE)
                if v and v.Value > val then
                    val = v.Value
                    best = plr
                end
            end
        end
    end
    return best
end

local function tpToBestBrainrot()
    local t = getBestBrainrotPlayer()
    if t and t.Character then
        local r = t.Character:FindFirstChild("HumanoidRootPart")
        if r then phaseTo(r.CFrame * CFrame.new(0,0,-3)) end
    end
end

makeButton("TP To Best Brainrot").MouseButton1Click:Connect(tpToBestBrainrot)
makeButton("TP Forward (Phase Walls)").MouseButton1Click:Connect(tpForward)

local stealBtn = makeButton("Auto Steal : ON")
stealBtn.MouseButton1Click:Connect(function()
    autoSteal = not autoSteal
    stealBtn.Text = "Auto Steal : " .. (autoSteal and "ON" or "OFF")
end)

local blockBtn = makeButton("Auto Block : ON")
blockBtn.MouseButton1Click:Connect(function()
    autoBlock = not autoBlock
    blockBtn.Text = "Auto Block : " .. (autoBlock and "ON" or "OFF")
end)

-- Auto steal loop
RunService.Heartbeat:Connect(function()
    if not (autoSteal or autoBlock) then return end
    for _,plr in ipairs(Players:GetPlayers()) do
        if plr ~= player and plr.Character then
            local r = plr.Character:FindFirstChild("HumanoidRootPart")
            if r and (r.Position - hrp.Position).Magnitude <= STEAL_DISTANCE then
                if not stealCooldowns[plr] or tick() - stealCooldowns[plr] >= STEAL_COOLDOWN then
                    stealCooldowns[plr] = tick()
                    if remote then
                        remote:FireServer(plr, autoSteal, autoBlock)
                    end
                end
            end
        end
    end
end)

-- Toggle UI
UIS.InputBegan:Connect(function(i,gp)
    if gp then return end
    if i.KeyCode == Enum.KeyCode.RightShift then
        gui.Enabled = not gui.Enabled
    end
end)
