-- SpectatorUI - LocalScript (Place in StarterPlayerScripts or StarterGui)
-- Beautiful Spectator System with Movable Toggle Button & Player List

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local SoundService = game:GetService("SoundService")
local Camera = workspace.CurrentCamera

local LocalPlayer = Players.LocalPlayer
local CurrentTarget = nil
local TargetIndex = 1
local SpectatingActive = false
local OriginalCameraSubject = nil
local PlayerList = {}
local PlayerListOpen = false
local LastSpectatedPlayer = nil

-- Track character respawn connections
local CharacterConnection = nil

-- ═══════════════════════════════════════════
-- SOUND SYSTEM
-- ═══════════════════════════════════════════

local SoundFolder = Instance.new("Folder")
SoundFolder.Name = "SpectatorSounds"
SoundFolder.Parent = SoundService

local function CreateSound(name, soundId, volume, pitch)
	local sound = Instance.new("Sound")
	sound.Name = name
	sound.SoundId = soundId
	sound.Volume = volume or 0.5
	sound.PlaybackSpeed = pitch or 1
	sound.Parent = SoundFolder
	return sound
end

local ClickSound    = CreateSound("Click",     "rbxassetid://876939830", 0.3,  1.5)
local KeyPressSound = CreateSound("KeyPress",  "rbxassetid://876939830", 0.25, 1.8)
local ToggleOnSound = CreateSound("ToggleOn",  "rbxassetid://876939830", 0.4,  1.2)
local ToggleOffSound= CreateSound("ToggleOff", "rbxassetid://876939830", 0.35, 0.9)
local HoverSound    = CreateSound("Hover",     "rbxassetid://876939830", 0.1,  2.2)
local SwitchSound   = CreateSound("Switch",    "rbxassetid://876939830", 0.3,  1.6)
local OpenSound     = CreateSound("Open",      "rbxassetid://876939830", 0.3,  1.3)
local CloseSound    = CreateSound("Close",     "rbxassetid://876939830", 0.25, 1.0)
local SelectSound   = CreateSound("Select",    "rbxassetid://876939830", 0.35, 1.7)

local function PlaySound(sound)
	if sound and sound:IsA("Sound") then
		local clone = sound:Clone()
		clone.Parent = SoundFolder
		clone:Play()
		clone.Ended:Connect(function()
			clone:Destroy()
		end)
	end
end

-- ═══════════════════════════════════════════
-- CREATE SCREEN GUI
-- ═══════════════════════════════════════════

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "SpectatorUI"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.IgnoreGuiInset = true
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

-- ═══════════════════════════════════════════
-- COLOR PALETTE
-- ═══════════════════════════════════════════

local Colors = {
	Primary     = Color3.fromRGB(99,  102, 241),
	PrimaryDark = Color3.fromRGB(79,  70,  229),
	PrimaryLight= Color3.fromRGB(129, 140, 248),
	Secondary   = Color3.fromRGB(236, 72,  153),
	Background  = Color3.fromRGB(15,  23,  42),
	BackgroundLight = Color3.fromRGB(30, 41, 59),
	Surface     = Color3.fromRGB(51,  65,  85),
	SurfaceLight= Color3.fromRGB(71,  85,  105),
	TextPrimary = Color3.fromRGB(248, 250, 252),
	TextSecondary=Color3.fromRGB(148, 163, 184),
	Success     = Color3.fromRGB(34,  197, 94),
	Error       = Color3.fromRGB(239, 68,  68),
	Accent      = Color3.fromRGB(56,  189, 248),
	Warning     = Color3.fromRGB(251, 191, 36),
	PlayerOnline= Color3.fromRGB(34,  197, 94),
	SelectedBg  = Color3.fromRGB(30,  58,  95),
}

local Fonts = {
	Title = Enum.Font.GothamBold,
	Body  = Enum.Font.GothamMedium,
	Small = Enum.Font.Gotham,
}

-- ═══════════════════════════════════════════
-- UTILITY FUNCTIONS
-- ═══════════════════════════════════════════

local function CreateCorner(parent, radius)
	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(0, radius or 12)
	c.Parent = parent
	return c
end

local function CreateStroke(parent, color, thickness, transparency)
	local s = Instance.new("UIStroke")
	s.Color = color or Colors.Primary
	s.Thickness = thickness or 1.5
	s.Transparency = transparency or 0.5
	s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	s.Parent = parent
	return s
end

local function CreateGradient(parent, c1, c2, rotation)
	local g = Instance.new("UIGradient")
	g.Color = ColorSequence.new(c1 or Colors.Primary, c2 or Colors.PrimaryDark)
	g.Rotation = rotation or 45
	g.Parent = parent
	return g
end

local function CreateDropShadow(parent, size, transparency)
	local shadow = Instance.new("ImageLabel")
	shadow.Name = "Shadow"
	shadow.BackgroundTransparency = 1
	shadow.Image = "rbxassetid://6015897843"
	shadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
	shadow.ImageTransparency = transparency or 0.5
	shadow.ScaleType = Enum.ScaleType.Slice
	shadow.SliceCenter = Rect.new(49, 49, 450, 450)
	shadow.Size = UDim2.new(1, size or 40, 1, size or 40)
	shadow.Position = UDim2.new(0.5, 0, 0.5, 0)
	shadow.AnchorPoint = Vector2.new(0.5, 0.5)
	shadow.ZIndex = parent.ZIndex - 1
	shadow.Parent = parent
	return shadow
end

local function SmoothTween(obj, duration, props)
	local t = TweenService:Create(obj,
		TweenInfo.new(duration, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), props)
	t:Play()
	return t
end

local function BounceTween(obj, duration, props)
	local t = TweenService:Create(obj,
		TweenInfo.new(duration, Enum.EasingStyle.Back, Enum.EasingDirection.Out), props)
	t:Play()
	return t
end

-- ═══════════════════════════════════════════
-- CORE CAMERA FOLLOW — called whenever we
-- need to (re)attach the camera to a player.
-- ═══════════════════════════════════════════

--[[
	BindCameraToPlayer  disconnects any old
	CharacterAdded listener, then:
	  1. Immediately attaches to the player's
	     current character (if it exists).
	  2. Connects CharacterAdded so every future
	     respawn re-attaches automatically.
--]]
local function BindCameraToPlayer(player)
	-- Disconnect previous listener
	if CharacterConnection then
		CharacterConnection:Disconnect()
		CharacterConnection = nil
	end

	if not player then return end

	local function attachCamera(character)
		-- Wait for Humanoid to exist inside the new character
		local humanoid = character:FindFirstChildOfClass("Humanoid")
			or character:WaitForChild("Humanoid", 10)

		if humanoid and SpectatingActive and CurrentTarget == player then
			Camera.CameraSubject = humanoid
		end
	end

	-- Connect BEFORE checking current character so we never miss a spawn
	CharacterConnection = player.CharacterAdded:Connect(function(character)
		-- Yield a tiny moment so the character finishes loading
		task.wait(0.1)
		if SpectatingActive and CurrentTarget == player then
			attachCamera(character)
		end
	end)

	-- Attach to whatever character exists right now
	if player.Character then
		attachCamera(player.Character)
	end
end

-- ═══════════════════════════════════════════
-- MOVABLE TOGGLE BUTTON (RIGHT SIDE)
-- ═══════════════════════════════════════════

local ToggleButtonContainer = Instance.new("Frame")
ToggleButtonContainer.Name = "ToggleButtonContainer"
ToggleButtonContainer.Size = UDim2.new(0, 50, 0, 50)
ToggleButtonContainer.Position = UDim2.new(1, -60, 0.5, -25)
ToggleButtonContainer.BackgroundTransparency = 1
ToggleButtonContainer.Parent = ScreenGui

local ToggleButton = Instance.new("ImageButton")
ToggleButton.Name = "ToggleButton"
ToggleButton.Size = UDim2.new(1, 0, 1, 0)
ToggleButton.BackgroundColor3 = Colors.Primary
ToggleButton.AutoButtonColor = false
ToggleButton.Parent = ToggleButtonContainer
CreateCorner(ToggleButton, 25)

local toggleGradient = CreateGradient(ToggleButton, Colors.Primary, Colors.Secondary, 135)
local toggleStroke   = CreateStroke(ToggleButton, Colors.PrimaryLight, 2, 0.3)
CreateDropShadow(ToggleButton, 24, 0.4)

-- Animated Eye
local EyeContainer = Instance.new("Frame")
EyeContainer.Size = UDim2.new(0, 26, 0, 26)
EyeContainer.Position = UDim2.new(0.5, -13, 0.5, -13)
EyeContainer.BackgroundTransparency = 1
EyeContainer.Parent = ToggleButton

local EyeOuter = Instance.new("Frame")
EyeOuter.Size = UDim2.new(1, 0, 0.6, 0)
EyeOuter.Position = UDim2.new(0, 0, 0.2, 0)
EyeOuter.BackgroundColor3 = Colors.TextPrimary
EyeOuter.Parent = EyeContainer
CreateCorner(EyeOuter, 10)

local EyePupil = Instance.new("Frame")
EyePupil.Size = UDim2.new(0, 10, 0, 10)
EyePupil.Position = UDim2.new(0.5, -5, 0.5, -5)
EyePupil.BackgroundColor3 = Colors.Background
EyePupil.Parent = EyeOuter
CreateCorner(EyePupil, 5)

local EyeIris = Instance.new("Frame")
EyeIris.Size = UDim2.new(0, 4, 0, 4)
EyeIris.Position = UDim2.new(0.5, -2, 0.5, -2)
EyeIris.BackgroundColor3 = Colors.Accent
EyeIris.Parent = EyePupil
CreateCorner(EyeIris, 2)

local EyeShine = Instance.new("Frame")
EyeShine.Size = UDim2.new(0, 3, 0, 3)
EyeShine.Position = UDim2.new(0.7, 0, 0.15, 0)
EyeShine.BackgroundColor3 = Colors.TextPrimary
EyeShine.Parent = EyePupil
CreateCorner(EyeShine, 2)

local EyeLid = Instance.new("Frame")
EyeLid.Size = UDim2.new(1, 4, 0, 0)
EyeLid.Position = UDim2.new(0, -2, 0, -1)
EyeLid.BackgroundColor3 = Colors.Primary
EyeLid.BorderSizePixel = 0
EyeLid.ZIndex = EyeOuter.ZIndex + 1
EyeLid.Parent = EyeOuter
CreateCorner(EyeLid, 8)

-- Eye animations
task.spawn(function()
	while true do
		task.wait(math.random(20, 50) / 10)
		SmoothTween(EyeLid, 0.08, {Size = UDim2.new(1, 4, 1, 2)})
		task.wait(0.1)
		SmoothTween(EyeLid, 0.1,  {Size = UDim2.new(1, 4, 0, 0)})
	end
end)

task.spawn(function()
	while true do
		task.wait(math.random(15, 35) / 10)
		SmoothTween(EyePupil, 0.4, {
			Position = UDim2.new(0.5, -5 + math.random(-2,2),
								 0.5, -5 + math.random(-1,1))
		})
		task.wait(math.random(8, 20) / 10)
		SmoothTween(EyePupil, 0.3, {Position = UDim2.new(0.5,-5,0.5,-5)})
	end
end)

task.spawn(function()
	while true do
		SmoothTween(EyeIris, 1.5, {BackgroundColor3 = Colors.PrimaryLight})
		task.wait(1.5)
		SmoothTween(EyeIris, 1.5, {BackgroundColor3 = Colors.Accent})
		task.wait(1.5)
	end
end)

local PulseRing = Instance.new("Frame")
PulseRing.Size = UDim2.new(1, 0, 1, 0)
PulseRing.Position = UDim2.new(0.5, 0, 0.5, 0)
PulseRing.AnchorPoint = Vector2.new(0.5, 0.5)
PulseRing.BackgroundTransparency = 1
PulseRing.Parent = ToggleButton
CreateCorner(PulseRing, 25)
local pulseStroke = CreateStroke(PulseRing, Colors.Primary, 2, 0.5)

-- ═══════════════════════════════════════════
-- DRAGGING SYSTEM (IGNORES JOYSTICK)
-- ═══════════════════════════════════════════

local Dragging        = false
local DragStart       = nil
local StartPos        = nil
local DragThreshold   = 5
local WasDragged      = false
local ActiveDragInput = nil

local function IsInputOnButton(input)
	local pos     = input.Position
	local absPos  = ToggleButtonContainer.AbsolutePosition
	local absSize = ToggleButtonContainer.AbsoluteSize
	return pos.X >= absPos.X and pos.X <= absPos.X + absSize.X
		and pos.Y >= absPos.Y and pos.Y <= absPos.Y + absSize.Y
end

local function UpdateDrag(input)
	if not Dragging or not ActiveDragInput then return end
	local isMouse = input.UserInputType == Enum.UserInputType.MouseMovement
		and ActiveDragInput.UserInputType == Enum.UserInputType.MouseButton1
	local isTouch = input.UserInputType == Enum.UserInputType.Touch
		and input == ActiveDragInput
	if not isMouse and not isTouch then return end

	local delta = input.Position - DragStart
	if delta.Magnitude > DragThreshold then WasDragged = true end

	local vp      = Camera.ViewportSize
	local btnSize = ToggleButtonContainer.AbsoluteSize
	ToggleButtonContainer.Position = UDim2.new(0,
		math.clamp(StartPos.X.Offset + (StartPos.X.Scale * vp.X) + delta.X,
			0, vp.X - btnSize.X),
		0,
		math.clamp(StartPos.Y.Offset + (StartPos.Y.Scale * vp.Y) + delta.Y,
			0, vp.Y - btnSize.Y))
end

local function SnapToEdge()
	local vp      = Camera.ViewportSize
	local pos     = ToggleButtonContainer.AbsolutePosition
	local size    = ToggleButtonContainer.AbsoluteSize
	local padding = 10
	local targetX = (pos.X + size.X/2) < vp.X/2
		and padding or vp.X - size.X - padding
	local targetY = math.clamp(pos.Y, padding, vp.Y - size.Y - padding)
	SmoothTween(ToggleButtonContainer, 0.4,
		{Position = UDim2.new(0, targetX, 0, targetY)})
end

ToggleButton.InputBegan:Connect(function(input)
	local isMB1   = input.UserInputType == Enum.UserInputType.MouseButton1
	local isTouch = input.UserInputType == Enum.UserInputType.Touch
	if (isMB1 or isTouch) and IsInputOnButton(input) then
		Dragging       = true
		WasDragged     = false
		DragStart      = input.Position
		StartPos       = ToggleButtonContainer.Position
		ActiveDragInput= input
		SmoothTween(ToggleButton, 0.15, {Size = UDim2.new(0.9,0,0.9,0)})
		ToggleButton.AnchorPoint = Vector2.new(0.05, 0.05)
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if Dragging then UpdateDrag(input) end
end)

UserInputService.InputEnded:Connect(function(input)
	if not Dragging then return end
	local isMB1   = input.UserInputType == Enum.UserInputType.MouseButton1
		and ActiveDragInput
		and ActiveDragInput.UserInputType == Enum.UserInputType.MouseButton1
	local isTouch = input.UserInputType == Enum.UserInputType.Touch
		and input == ActiveDragInput
	if isMB1 or isTouch then
		Dragging       = false
		ActiveDragInput= nil
		SmoothTween(ToggleButton, 0.2, {Size = UDim2.new(1,0,1,0)})
		ToggleButton.AnchorPoint = Vector2.new(0, 0)
		if WasDragged then SnapToEdge() end
	end
end)

ToggleButton.MouseEnter:Connect(function()
	if not Dragging then
		PlaySound(HoverSound)
		SmoothTween(ToggleButton, 0.3, {Size = UDim2.new(1.1,0,1.1,0)})
		ToggleButton.AnchorPoint = Vector2.new(0.05, 0.05)
	end
end)

ToggleButton.MouseLeave:Connect(function()
	if not Dragging then
		SmoothTween(ToggleButton, 0.3, {Size = UDim2.new(1,0,1,0)})
		ToggleButton.AnchorPoint = Vector2.new(0, 0)
	end
end)

-- ═══════════════════════════════════════════
-- MAIN SPECTATOR PANEL
-- ═══════════════════════════════════════════

local MainPanel = Instance.new("Frame")
MainPanel.Name = "MainPanel"
MainPanel.Size = UDim2.new(0, 320, 0, 130)
MainPanel.Position = UDim2.new(0.5, -160, 1, 0)
MainPanel.BackgroundColor3 = Colors.Background
MainPanel.BackgroundTransparency = 0.05
MainPanel.Visible = false
MainPanel.Parent = ScreenGui
CreateCorner(MainPanel, 14)
CreateStroke(MainPanel, Colors.Primary, 1.5, 0.6)
CreateDropShadow(MainPanel, 40, 0.3)

local panelAccent = Instance.new("Frame")
panelAccent.Size = UDim2.new(1, 0, 0, 2)
panelAccent.BorderSizePixel = 0
panelAccent.Parent = MainPanel
CreateCorner(panelAccent, 14)
CreateGradient(panelAccent, Colors.Primary, Colors.Secondary, 90)

-- Player info row
local PlayerInfoSection = Instance.new("Frame")
PlayerInfoSection.Size = UDim2.new(1, -24, 0, 40)
PlayerInfoSection.Position = UDim2.new(0, 12, 0, 10)
PlayerInfoSection.BackgroundTransparency = 1
PlayerInfoSection.Parent = MainPanel

local AvatarFrame = Instance.new("Frame")
AvatarFrame.Size = UDim2.new(0, 36, 0, 36)
AvatarFrame.Position = UDim2.new(0, 0, 0, 2)
AvatarFrame.BackgroundColor3 = Colors.BackgroundLight
AvatarFrame.Parent = PlayerInfoSection
CreateCorner(AvatarFrame, 18)
CreateStroke(AvatarFrame, Colors.Primary, 1.5, 0.4)

local AvatarImage = Instance.new("ImageLabel")
AvatarImage.Size = UDim2.new(1,-4,1,-4)
AvatarImage.Position = UDim2.new(0,2,0,2)
AvatarImage.BackgroundTransparency = 1
AvatarImage.Image = ""
AvatarImage.Parent = AvatarFrame
CreateCorner(AvatarImage, 16)

local PlayerNameLabel = Instance.new("TextLabel")
PlayerNameLabel.Size = UDim2.new(0, 160, 0, 18)
PlayerNameLabel.Position = UDim2.new(0, 44, 0, 2)
PlayerNameLabel.BackgroundTransparency = 1
PlayerNameLabel.Text = "No Player"
PlayerNameLabel.TextColor3 = Colors.TextPrimary
PlayerNameLabel.TextSize = 14
PlayerNameLabel.Font = Fonts.Title
PlayerNameLabel.TextXAlignment = Enum.TextXAlignment.Left
PlayerNameLabel.TextTruncate = Enum.TextTruncate.AtEnd
PlayerNameLabel.Parent = PlayerInfoSection

local DisplayNameLabel = Instance.new("TextLabel")
DisplayNameLabel.Size = UDim2.new(0, 160, 0, 14)
DisplayNameLabel.Position = UDim2.new(0, 44, 0, 22)
DisplayNameLabel.BackgroundTransparency = 1
DisplayNameLabel.Text = "@username"
DisplayNameLabel.TextColor3 = Colors.TextSecondary
DisplayNameLabel.TextSize = 10
DisplayNameLabel.Font = Fonts.Small
DisplayNameLabel.TextXAlignment = Enum.TextXAlignment.Left
DisplayNameLabel.TextTruncate = Enum.TextTruncate.AtEnd
DisplayNameLabel.Parent = PlayerInfoSection

local PlayerCounter = Instance.new("TextLabel")
PlayerCounter.Size = UDim2.new(0, 50, 0, 36)
PlayerCounter.Position = UDim2.new(1,-50,0,2)
PlayerCounter.BackgroundTransparency = 1
PlayerCounter.Text = "0/0"
PlayerCounter.TextColor3 = Colors.Accent
PlayerCounter.TextSize = 16
PlayerCounter.Font = Fonts.Title
PlayerCounter.TextXAlignment = Enum.TextXAlignment.Right
PlayerCounter.Parent = PlayerInfoSection

local Divider = Instance.new("Frame")
Divider.Size = UDim2.new(1,-24,0,1)
Divider.Position = UDim2.new(0,12,0,54)
Divider.BackgroundColor3 = Colors.Surface
Divider.BackgroundTransparency = 0.5
Divider.BorderSizePixel = 0
Divider.Parent = MainPanel

-- ═══════════════════════════════════════════
-- NAVIGATION BUTTONS
-- ═══════════════════════════════════════════

local NavSection = Instance.new("Frame")
NavSection.Size = UDim2.new(1,-24,0,32)
NavSection.Position = UDim2.new(0,12,0,62)
NavSection.BackgroundTransparency = 1
NavSection.Parent = MainPanel

local StatusDot = Instance.new("Frame")
StatusDot.Size = UDim2.new(0,8,0,8)
StatusDot.Position = UDim2.new(0.5,-4,0,38)
StatusDot.BackgroundColor3 = Colors.Success
StatusDot.Parent = MainPanel
CreateCorner(StatusDot, 4)

local function CreateNavButton(name, text, icon, position, size, color)
	local btn = Instance.new("TextButton")
	btn.Name = name
	btn.Size = size
	btn.Position = position
	btn.BackgroundColor3 = color or Colors.BackgroundLight
	btn.Text = ""
	btn.AutoButtonColor = false
	btn.Parent = NavSection
	CreateCorner(btn, 8)
	CreateStroke(btn, Colors.Surface, 1, 0.6)

	local lbl = Instance.new("TextLabel")
	lbl.Name = "Label"
	lbl.Size = UDim2.new(1,0,1,0)
	lbl.BackgroundTransparency = 1
	lbl.Text = icon .. " " .. text
	lbl.TextColor3 = Colors.TextPrimary
	lbl.TextSize = 11
	lbl.Font = Fonts.Body
	lbl.Parent = btn

	btn.MouseEnter:Connect(function()
		PlaySound(HoverSound)
		SmoothTween(btn, 0.2, {BackgroundColor3 = Colors.Surface})
	end)
	btn.MouseLeave:Connect(function()
		SmoothTween(btn, 0.2, {BackgroundColor3 = color or Colors.BackgroundLight})
	end)
	btn.MouseButton1Down:Connect(function()
		PlaySound(ClickSound)
		SmoothTween(btn, 0.08, {
			Size = UDim2.new(size.X.Scale, size.X.Offset-4,
							 size.Y.Scale, size.Y.Offset-2)
		})
	end)
	btn.MouseButton1Up:Connect(function()
		SmoothTween(btn, 0.12, {Size = size})
	end)

	return btn, lbl
end

local navGap     = 6
local totalWidth = 320 - 24
local centerWidth= 90
local sideWidth  = math.floor((totalWidth - navGap*2 - centerWidth) / 2)

local PrevButton = CreateNavButton("Prev","Prev","◀",
	UDim2.new(0,0,0,0),
	UDim2.new(0,sideWidth,0,30), Colors.BackgroundLight)

local PlayersListButton, PlayersListBtnText = CreateNavButton("PlayersList","Players","☰",
	UDim2.new(0, sideWidth+navGap, 0, 0),
	UDim2.new(0, centerWidth, 0, 30), Colors.PrimaryDark)

local NextButton = CreateNavButton("Next","Next","▶",
	UDim2.new(0, sideWidth+navGap+centerWidth+navGap, 0, 0),
	UDim2.new(0, sideWidth, 0, 30), Colors.BackgroundLight)

-- ═══════════════════════════════════════════
-- PLAYER LIST PANEL
-- ═══════════════════════════════════════════

local PlayerListPanel = Instance.new("Frame")
PlayerListPanel.Name = "PlayerListPanel"
PlayerListPanel.Size = UDim2.new(0,280,0,0)
PlayerListPanel.Position = UDim2.new(0.5,-140,1,-155)
PlayerListPanel.AnchorPoint = Vector2.new(0,1)
PlayerListPanel.BackgroundColor3 = Colors.Background
PlayerListPanel.BackgroundTransparency = 0.02
PlayerListPanel.Visible = false
PlayerListPanel.ClipsDescendants = true
PlayerListPanel.ZIndex = 10
PlayerListPanel.Parent = ScreenGui
CreateCorner(PlayerListPanel, 14)
CreateStroke(PlayerListPanel, Colors.Primary, 1.5, 0.5)
CreateDropShadow(PlayerListPanel, 50, 0.25)

local listAccent = Instance.new("Frame")
listAccent.Size = UDim2.new(1,0,0,2)
listAccent.BorderSizePixel = 0
listAccent.ZIndex = 11
listAccent.Parent = PlayerListPanel
CreateCorner(listAccent, 14)
CreateGradient(listAccent, Colors.Accent, Colors.Primary, 90)

local ListHeader = Instance.new("Frame")
ListHeader.Size = UDim2.new(1,0,0,36)
ListHeader.Position = UDim2.new(0,0,0,4)
ListHeader.BackgroundTransparency = 1
ListHeader.ZIndex = 11
ListHeader.Parent = PlayerListPanel

local ListTitle = Instance.new("TextLabel")
ListTitle.Size = UDim2.new(0,150,0,36)
ListTitle.Position = UDim2.new(0,14,0,0)
ListTitle.BackgroundTransparency = 1
ListTitle.Text = "☰ Players"
ListTitle.TextColor3 = Colors.TextPrimary
ListTitle.TextSize = 13
ListTitle.Font = Fonts.Title
ListTitle.TextXAlignment = Enum.TextXAlignment.Left
ListTitle.ZIndex = 12
ListTitle.Parent = ListHeader

local ListCountLabel = Instance.new("TextLabel")
ListCountLabel.Size = UDim2.new(0,50,0,36)
ListCountLabel.Position = UDim2.new(1,-64,0,0)
ListCountLabel.BackgroundTransparency = 1
ListCountLabel.Text = "0"
ListCountLabel.TextColor3 = Colors.TextSecondary
ListCountLabel.TextSize = 11
ListCountLabel.Font = Fonts.Small
ListCountLabel.TextXAlignment = Enum.TextXAlignment.Right
ListCountLabel.ZIndex = 12
ListCountLabel.Parent = ListHeader

local ListCloseBtn = Instance.new("TextButton")
ListCloseBtn.Size = UDim2.new(0,26,0,26)
ListCloseBtn.Position = UDim2.new(1,-38,0,5)
ListCloseBtn.BackgroundColor3 = Colors.Surface
ListCloseBtn.Text = ""
ListCloseBtn.AutoButtonColor = false
ListCloseBtn.ZIndex = 12
ListCloseBtn.Parent = ListHeader
CreateCorner(ListCloseBtn, 13)

local ListCloseBtnText = Instance.new("TextLabel")
ListCloseBtnText.Size = UDim2.new(1,0,1,0)
ListCloseBtnText.BackgroundTransparency = 1
ListCloseBtnText.Text = "✕"
ListCloseBtnText.TextColor3 = Colors.TextSecondary
ListCloseBtnText.TextSize = 12
ListCloseBtnText.Font = Fonts.Body
ListCloseBtnText.ZIndex = 13
ListCloseBtnText.Parent = ListCloseBtn

ListCloseBtn.MouseEnter:Connect(function()
	PlaySound(HoverSound)
	SmoothTween(ListCloseBtn,     0.2, {BackgroundColor3 = Colors.Error})
	SmoothTween(ListCloseBtnText, 0.2, {TextColor3 = Colors.TextPrimary})
end)
ListCloseBtn.MouseLeave:Connect(function()
	SmoothTween(ListCloseBtn,     0.2, {BackgroundColor3 = Colors.Surface})
	SmoothTween(ListCloseBtnText, 0.2, {TextColor3 = Colors.TextSecondary})
end)

local ListDivider = Instance.new("Frame")
ListDivider.Size = UDim2.new(1,-20,0,1)
ListDivider.Position = UDim2.new(0,10,0,40)
ListDivider.BackgroundColor3 = Colors.Surface
ListDivider.BackgroundTransparency = 0.5
ListDivider.BorderSizePixel = 0
ListDivider.ZIndex = 11
ListDivider.Parent = PlayerListPanel

local ScrollFrame = Instance.new("ScrollingFrame")
ScrollFrame.Size = UDim2.new(1,-16,1,-50)
ScrollFrame.Position = UDim2.new(0,8,0,45)
ScrollFrame.BackgroundTransparency = 1
ScrollFrame.BorderSizePixel = 0
ScrollFrame.ScrollBarThickness = 3
ScrollFrame.ScrollBarImageColor3 = Colors.Primary
ScrollFrame.ScrollBarImageTransparency = 0.3
ScrollFrame.CanvasSize = UDim2.new(0,0,0,0)
ScrollFrame.ZIndex = 11
ScrollFrame.Parent = PlayerListPanel

local ListLayout = Instance.new("UIListLayout")
ListLayout.SortOrder = Enum.SortOrder.LayoutOrder
ListLayout.Padding = UDim.new(0,4)
ListLayout.Parent = ScrollFrame

local ListPadding = Instance.new("UIPadding")
ListPadding.PaddingTop = UDim.new(0,2)
ListPadding.PaddingBottom = UDim.new(0,6)
ListPadding.Parent = ScrollFrame

-- ═══════════════════════════════════════════
-- FORWARD DECLARATIONS
-- ═══════════════════════════════════════════

local RefreshPlayerList
local SpectatePlayerDirect
local HidePlayerList
local ShowPlayerList
local TogglePlayerList
local NextPlayerFunc
local PrevPlayerFunc

-- ═══════════════════════════════════════════
-- SPECTATOR CORE
-- ═══════════════════════════════════════════

local function GetAvailablePlayers()
	local list = {}
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer then
			table.insert(list, p)
		end
	end
	return list
end

local function UpdatePlayerInfo(player)
	if not player then
		PlayerNameLabel.Text  = "No Players"
		DisplayNameLabel.Text = ""
		PlayerCounter.Text    = "0/0"
		AvatarImage.Image     = ""
		return
	end

	PlayerNameLabel.Text  = player.DisplayName
	DisplayNameLabel.Text = "@" .. player.Name

	PlayerList = GetAvailablePlayers()
	for i, p in ipairs(PlayerList) do
		if p == player then TargetIndex = i break end
	end
	PlayerCounter.Text = TargetIndex .. "/" .. #PlayerList

	pcall(function()
		local img = Players:GetUserThumbnailAsync(
			player.UserId,
			Enum.ThumbnailType.HeadShot,
			Enum.ThumbnailSize.Size100x100)
		AvatarImage.Image = img
	end)

	PlayerNameLabel.TextTransparency  = 1
	DisplayNameLabel.TextTransparency = 1
	SmoothTween(PlayerNameLabel,  0.3, {TextTransparency = 0})
	SmoothTween(DisplayNameLabel, 0.3, {TextTransparency = 0})
end

-- Central function that switches who we're watching.
-- Always calls BindCameraToPlayer so respawns are tracked.
local function SetSpectateTarget(player)
	CurrentTarget       = player
	LastSpectatedPlayer = player
	UpdatePlayerInfo(player)
	BindCameraToPlayer(player)          -- <<< key fix
	if PlayerListOpen then
		RefreshPlayerList()
	end
end

SpectatePlayerDirect = function(player)
	if not player or player == LocalPlayer then return end
	PlayerList = GetAvailablePlayers()
	for i, p in ipairs(PlayerList) do
		if p == player then TargetIndex = i break end
	end
	SetSpectateTarget(player)
end

NextPlayerFunc = function()
	PlayerList = GetAvailablePlayers()
	if #PlayerList == 0 then UpdatePlayerInfo(nil) return end
	TargetIndex = TargetIndex % #PlayerList + 1
	PlaySound(SwitchSound)
	SetSpectateTarget(PlayerList[TargetIndex])
end

PrevPlayerFunc = function()
	PlayerList = GetAvailablePlayers()
	if #PlayerList == 0 then UpdatePlayerInfo(nil) return end
	TargetIndex = ((TargetIndex - 2) % #PlayerList) + 1
	PlaySound(SwitchSound)
	SetSpectateTarget(PlayerList[TargetIndex])
end

-- ═══════════════════════════════════════════
-- PLAYER LIST UI FUNCTIONS
-- ═══════════════════════════════════════════

local function ClearPlayerList()
	for _, c in ipairs(ScrollFrame:GetChildren()) do
		if c:IsA("Frame") then c:Destroy() end
	end
end

local function CreatePlayerEntry(player, index)
	local isCurrent = (CurrentTarget == player)

	local entry = Instance.new("Frame")
	entry.Name = "Entry_" .. player.Name
	entry.Size = UDim2.new(1,-4,0,42)
	entry.BackgroundColor3 = isCurrent and Colors.SelectedBg or Colors.BackgroundLight
	entry.BackgroundTransparency = isCurrent and 0 or 0.3
	entry.LayoutOrder = index
	entry.ZIndex = 12
	entry.Parent = ScrollFrame
	CreateCorner(entry, 8)
	if isCurrent then CreateStroke(entry, Colors.Accent, 1, 0.4) end

	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(1,0,1,0)
	btn.BackgroundTransparency = 1
	btn.Text = ""
	btn.ZIndex = 14
	btn.Parent = entry

	local aFrame = Instance.new("Frame")
	aFrame.Size = UDim2.new(0,30,0,30)
	aFrame.Position = UDim2.new(0,8,0.5,-15)
	aFrame.BackgroundColor3 = Colors.Surface
	aFrame.ZIndex = 13
	aFrame.Parent = entry
	CreateCorner(aFrame, 15)

	local aImg = Instance.new("ImageLabel")
	aImg.Size = UDim2.new(1,-2,1,-2)
	aImg.Position = UDim2.new(0,1,0,1)
	aImg.BackgroundTransparency = 1
	aImg.ZIndex = 13
	aImg.Parent = aFrame
	CreateCorner(aImg, 14)

	pcall(function()
		aImg.Image = Players:GetUserThumbnailAsync(
			player.UserId,
			Enum.ThumbnailType.HeadShot,
			Enum.ThumbnailSize.Size48x48)
	end)

	local nm = Instance.new("TextLabel")
	nm.Size = UDim2.new(0,130,0,16)
	nm.Position = UDim2.new(0,46,0,6)
	nm.BackgroundTransparency = 1
	nm.Text = player.DisplayName
	nm.TextColor3 = isCurrent and Colors.Accent or Colors.TextPrimary
	nm.TextSize = 12
	nm.Font = Fonts.Body
	nm.TextXAlignment = Enum.TextXAlignment.Left
	nm.TextTruncate = Enum.TextTruncate.AtEnd
	nm.ZIndex = 13
	nm.Parent = entry

	local un = Instance.new("TextLabel")
	un.Size = UDim2.new(0,130,0,12)
	un.Position = UDim2.new(0,46,0,23)
	un.BackgroundTransparency = 1
	un.Text = "@" .. player.Name
	un.TextColor3 = Colors.TextSecondary
	un.TextSize = 9
	un.Font = Fonts.Small
	un.TextXAlignment = Enum.TextXAlignment.Left
	un.TextTruncate = Enum.TextTruncate.AtEnd
	un.ZIndex = 13
	un.Parent = entry

	local dot = Instance.new("Frame")
	dot.Size = UDim2.new(0,6,0,6)
	dot.Position = UDim2.new(1,-50,0.5,-3)
	dot.BackgroundColor3 = Colors.PlayerOnline
	dot.ZIndex = 13
	dot.Parent = entry
	CreateCorner(dot, 3)

	local arrow = Instance.new("TextLabel")
	arrow.Size = UDim2.new(0,35,0,42)
	arrow.Position = UDim2.new(1,-40,0,0)
	arrow.BackgroundTransparency = 1
	arrow.Text = isCurrent and "👁" or "→"
	arrow.TextColor3 = isCurrent and Colors.Accent or Colors.TextSecondary
	arrow.TextSize = isCurrent and 16 or 14
	arrow.Font = Fonts.Body
	arrow.ZIndex = 13
	arrow.Parent = entry

	btn.MouseEnter:Connect(function()
		if CurrentTarget ~= player then
			PlaySound(HoverSound)
			SmoothTween(entry, 0.15,
				{BackgroundColor3 = Colors.Surface, BackgroundTransparency = 0})
		end
	end)
	btn.MouseLeave:Connect(function()
		if CurrentTarget ~= player then
			SmoothTween(entry, 0.15,
				{BackgroundColor3 = Colors.BackgroundLight, BackgroundTransparency = 0.3})
		end
	end)
	btn.MouseButton1Click:Connect(function()
		PlaySound(SelectSound)
		SpectatePlayerDirect(player)
	end)
end

RefreshPlayerList = function()
	ClearPlayerList()
	local players = GetAvailablePlayers()
	ListCountLabel.Text = tostring(#players)
	for i, p in ipairs(players) do
		CreatePlayerEntry(p, i)
	end
	ScrollFrame.CanvasSize =
		UDim2.new(0, 0, 0, #players * 46 + 8)
end

ShowPlayerList = function()
	if PlayerListOpen then return end
	PlayerListOpen = true
	PlaySound(OpenSound)
	RefreshPlayerList()
	PlayerListPanel.Visible = true

	local count  = #GetAvailablePlayers()
	local height = math.max(90, math.min(count * 46 + 55,
		math.min(320, Camera.ViewportSize.Y * 0.45)))

	PlayerListPanel.Size = UDim2.new(0,280,0,0)
	BounceTween(PlayerListPanel, 0.45, {Size = UDim2.new(0,280,0,height)})
	PlayersListBtnText.Text = "✕ Close"
	SmoothTween(PlayersListButton, 0.2, {BackgroundColor3 = Colors.Surface})
end

HidePlayerList = function()
	if not PlayerListOpen then return end
	PlayerListOpen = false
	PlaySound(CloseSound)
	SmoothTween(PlayerListPanel, 0.3, {Size = UDim2.new(0,280,0,0)})
	task.delay(0.3, function() PlayerListPanel.Visible = false end)
	PlayersListBtnText.Text = "☰ Players"
	SmoothTween(PlayersListButton, 0.2, {BackgroundColor3 = Colors.PrimaryDark})
end

TogglePlayerList = function()
	if PlayerListOpen then HidePlayerList() else ShowPlayerList() end
end

-- ═══════════════════════════════════════════
-- PANEL SHOW / HIDE
-- ═══════════════════════════════════════════

local function ShowPanel()
	MainPanel.Visible = true
	MainPanel.Position = UDim2.new(0.5,-160,1,50)
	BounceTween(MainPanel, 0.6, {Position = UDim2.new(0.5,-160,1,-150)})
	PlayerListPanel.Position = UDim2.new(0.5,-140,1,-155)
end

local function HidePanel()
	if PlayerListOpen then HidePlayerList() end
	SmoothTween(MainPanel, 0.4, {Position = UDim2.new(0.5,-160,1,50)})
	task.delay(0.4, function() MainPanel.Visible = false end)
end

-- ═══════════════════════════════════════════
-- ACTIVATE / DEACTIVATE
-- ═══════════════════════════════════════════

local function ActivateSpectator()
	SpectatingActive     = true
	OriginalCameraSubject= Camera.CameraSubject
	PlaySound(ToggleOnSound)

	PlayerList = GetAvailablePlayers()
	if #PlayerList == 0 then
		UpdatePlayerInfo(nil)
		ShowPanel()
		return
	end

	-- Resume last spectated player if still valid
	local resumeTarget = nil
	if LastSpectatedPlayer and LastSpectatedPlayer.Parent == Players then
		for i, p in ipairs(PlayerList) do
			if p == LastSpectatedPlayer then
				TargetIndex   = i
				resumeTarget  = p
				break
			end
		end
	end

	if not resumeTarget then
		TargetIndex  = 1
		resumeTarget = PlayerList[1]
	end

	SetSpectateTarget(resumeTarget)
	ShowPanel()

	SmoothTween(toggleStroke, 0.3, {Color = Colors.Success,                     Transparency = 0})
	SmoothTween(EyeIris,      0.3, {BackgroundColor3 = Colors.Success})
	SmoothTween(EyeOuter,     0.3, {BackgroundColor3 = Color3.fromRGB(200,255,220)})

	task.spawn(function()
		while SpectatingActive do
			SmoothTween(PulseRing,   1, {Size = UDim2.new(1.5,0,1.5,0)})
			SmoothTween(pulseStroke, 1, {Transparency = 1})
			task.wait(1)
			PulseRing.Size        = UDim2.new(1,0,1,0)
			pulseStroke.Transparency = 0.5
		end
	end)
end

local function DeactivateSpectator()
	SpectatingActive = false

	-- Disconnect character listener
	if CharacterConnection then
		CharacterConnection:Disconnect()
		CharacterConnection = nil
	end

	-- Save who we were watching
	if CurrentTarget then
		LastSpectatedPlayer = CurrentTarget
	end
	CurrentTarget = nil

	PlaySound(ToggleOffSound)

	-- Restore camera
	if OriginalCameraSubject and OriginalCameraSubject.Parent then
		Camera.CameraSubject = OriginalCameraSubject
	elseif LocalPlayer.Character then
		local h = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
		if h then Camera.CameraSubject = h end
	end

	HidePanel()

	SmoothTween(toggleStroke, 0.3, {Color = Colors.PrimaryLight, Transparency = 0.3})
	SmoothTween(EyeIris,      0.3, {BackgroundColor3 = Colors.Accent})
	SmoothTween(EyeOuter,     0.3, {BackgroundColor3 = Colors.TextPrimary})
	PulseRing.Size           = UDim2.new(1,0,1,0)
	pulseStroke.Transparency = 0.5
end

local function ToggleSpectator()
	if SpectatingActive then DeactivateSpectator() else ActivateSpectator() end
end

-- ═══════════════════════════════════════════
-- BUTTON CONNECTIONS
-- ═══════════════════════════════════════════

ToggleButton.MouseButton1Click:Connect(function()
	if not WasDragged then
		PlaySound(KeyPressSound)
		ToggleSpectator()
	end
end)

NextButton.MouseButton1Click:Connect(function()
	if SpectatingActive then NextPlayerFunc() end
end)

PrevButton.MouseButton1Click:Connect(function()
	if SpectatingActive then PrevPlayerFunc() end
end)

PlayersListButton.MouseButton1Click:Connect(function()
	if SpectatingActive then TogglePlayerList() end
end)

ListCloseBtn.MouseButton1Click:Connect(function()
	PlaySound(ClickSound)
	HidePlayerList()
end)

-- ═══════════════════════════════════════════
-- KEYBOARD SHORTCUTS
-- ═══════════════════════════════════════════

UserInputService.InputBegan:Connect(function(input, processed)
	if processed then return end
	if input.KeyCode == Enum.KeyCode.Tab then
		PlaySound(KeyPressSound)
		ToggleSpectator()
	end
	if SpectatingActive then
		if input.KeyCode == Enum.KeyCode.E or input.KeyCode == Enum.KeyCode.Right then
			NextPlayerFunc()
		elseif input.KeyCode == Enum.KeyCode.Q or input.KeyCode == Enum.KeyCode.Left then
			PrevPlayerFunc()
		elseif input.KeyCode == Enum.KeyCode.P then
			PlaySound(KeyPressSound)
			TogglePlayerList()
		end
	end
end)

-- ═══════════════════════════════════════════
-- PLAYER LEAVING / JOINING
-- ═══════════════════════════════════════════

Players.PlayerAdded:Connect(function()
	if PlayerListOpen then
		task.wait(0.5)
		RefreshPlayerList()
	end
end)

Players.PlayerRemoving:Connect(function(player)
	if LastSpectatedPlayer == player then
		LastSpectatedPlayer = nil
	end
	if SpectatingActive and CurrentTarget == player then
		task.wait(0.1)
		-- Disconnect old listener before switching
		if CharacterConnection then
			CharacterConnection:Disconnect()
			CharacterConnection = nil
		end
		NextPlayerFunc()
	end
	if PlayerListOpen then
		task.wait(0.2)
		RefreshPlayerList()
	end
end)

-- ═══════════════════════════════════════════
-- AMBIENT ANIMATIONS
-- ═══════════════════════════════════════════

task.spawn(function()
	local r = 0
	while true do
		r = (r + 1) % 360
		toggleGradient.Rotation = r
		task.wait(0.03)
	end
end)

task.spawn(function()
	while true do
		if SpectatingActive then
			SmoothTween(StatusDot, 0.6, {BackgroundTransparency = 0.5})
			task.wait(0.6)
			SmoothTween(StatusDot, 0.6, {BackgroundTransparency = 0})
			task.wait(0.6)
		else
			task.wait(0.5)
		end
	end
end)

-- ═══════════════════════════════════════════
-- INTRO ANIMATION
-- ═══════════════════════════════════════════

ToggleButtonContainer.Size = UDim2.new(0,0,0,0)
ToggleButtonContainer.Position = UDim2.new(1,-35,0.5,0)

task.delay(0.5, function()
	PlaySound(ToggleOnSound)
	BounceTween(ToggleButtonContainer, 0.8, {Size = UDim2.new(0,50,0,50)})
	ToggleButtonContainer.Position = UDim2.new(1,-60,0.5,-25)
end)
