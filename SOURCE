--      ,----.          ,-.--,  _,.----.      ,----.              ,-,--.     _ __                  ,-.-. ,-----.--.      ,-----,--,  
--   ,-.--` , \.--.-.  /=/, .'.' .' -   \  ,-.--` , \   _.-.    ,-.'-  _\ .-`.' ,`.         ,--.-./=/ ,//` ` - /==/      | '-  -\==\ 
--  |==|-  _.-`\==\ -\/=/- / /==/  ,  ,-' |==|-  _.-` .-,.'|   /==/_ ,_.'/==/, -   \       /==/, ||=| -|`-'-. -|==|      \,--, '/==/ 
--  |==|   `.-. \==\ `-' ,/  |==|-   |  . |==|   `.-.|==|, |   \==\  \  |==| _ .=. |       \==\,  \ / ,|    | `|==|         /  /==/  
-- /==/_ ,    /  |==|,  - |  |==|_   `-' Y==/_ ,    /|==|- |    \==\ -\ |==| , '=',|        \==\ - ' - /    | -|==|        / -/==/   
-- |==|    .-'  /==/   ,   \ |==|   _  , |==|    .-' |==|, |    _\==\ ,\|==|-  '..'          \==\ ,   |     | `|==|       / `/==/    
-- |==|_  ,`-._/==/, .--, - \\==\.       /==|_  ,`-._|==|- `-._/==/\/ _ |==|,  |             |==| -  ,/   .-','|==| .=.  / -/==/     
-- /==/ ,     /\==\- \/=/ , / `-.`.___.-'/==/ ,     //==/ - , ,|==\ - , /==/ - |             \==\  _ /   /     \==\:=; :/ `/==/      
-- `--`-----``  `--`-'  `--`             `--`-----`` `--`-----' `--`---'`--`---'              `--`--'    `-----`---``=` `--`-`       

-- Thanks for using EXCELSP!

-- Gui to Lua

-- Instances:
local pg = game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui")
if pg:FindFirstChild("EXCEL") then return end

local ESPVersion = "V1.7"

local EXCEL = Instance.new("ScreenGui")
local ImageLabel = Instance.new("ImageLabel")
local UICorner = Instance.new("UICorner")
local UIAspectRatioConstraint = Instance.new("UIAspectRatioConstraint")
local c = Instance.new("ImageLabel")
local UICorner_2 = Instance.new("UICorner")
local n = Instance.new("TextLabel")
local s = Instance.new("TextLabel")
local v = Instance.new("TextLabel")
local ImageLabel_2 = Instance.new("ImageLabel")
local UICorner_3 = Instance.new("UICorner")
local p = Instance.new("ImageLabel")
local UICorner_4 = Instance.new("UICorner")
local UIAspectRatioConstraint_2 = Instance.new("UIAspectRatioConstraint")
local g = Instance.new("ImageLabel")
local UIAspectRatioConstraint_3 = Instance.new("UIAspectRatioConstraint")
local UICorner_5 = Instance.new("UICorner")
local gn = Instance.new("TextLabel")
local UICorner_6 = Instance.new("UICorner")
local su = Instance.new("TextLabel")
local UICorner_7 = Instance.new("UICorner")
local Frame = Instance.new("Frame")
local UIListLayout = Instance.new("UIListLayout")
local UICorner_8 = Instance.new("UICorner")
local UIPadding = Instance.new("UIPadding")
local b = Instance.new("TextButton")
local UICorner_9 = Instance.new("UICorner")
local Dragger = Instance.new("UIDragDetector")
local UIStroke = Instance.new("UIStroke")
local UIShadow = Instance.new("UIShadow")

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local MarketplaceService = game:GetService("MarketplaceService")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer

-- Performance tuning
local ROLE_FETCH_INTERVAL = 0.85
local ESP_UPDATE_INTERVAL = 0.12
local TRANSPARENCY_CHECK_INTERVAL = 1.0

-- Properties:

EXCEL.Name = "EXCEL"
EXCEL.Parent = pg
EXCEL.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
EXCEL.ResetOnSpawn = false

ImageLabel.Parent = EXCEL
ImageLabel.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
ImageLabel.BorderColor3 = Color3.fromRGB(0, 0, 0)
ImageLabel.BorderSizePixel = 0
ImageLabel.Position = UDim2.new(0.359144539, 69, 0.278052866, 60)
ImageLabel.Size = UDim2.new(0.233222708, 0, 0.344334453, 0)
ImageLabel.Image = "rbxassetid://114106503855102"
ImageLabel.ImageColor3 = Color3.fromRGB(0, 0, 0)
ImageLabel.ScaleType = Enum.ScaleType.Tile

Dragger.Parent = ImageLabel

UICorner.CornerRadius = UDim.new(0, 12)
UICorner.Parent = ImageLabel

UIAspectRatioConstraint.Parent = ImageLabel
UIAspectRatioConstraint.AspectRatio = 1.250
UIAspectRatioConstraint.AspectType = Enum.AspectType.ScaleWithParentSize
UIAspectRatioConstraint.DominantAxis = Enum.DominantAxis.Height

c.Name = "c"
c.Parent = ImageLabel
c.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
c.BorderColor3 = Color3.fromRGB(0, 0, 0)
c.BorderSizePixel = 0
c.Position = UDim2.new(0.243450463, 0, 0.0479233228, 0)
c.Size = UDim2.new(0.724600732, 0, 0.239616603, 0)
c.Image = "rbxassetid://109556922973177"
c.ImageColor3 = Color3.fromRGB(20, 20, 20)

UICorner_2.CornerRadius = UDim.new(0, 10)
UICorner_2.Parent = c

n.Name = "n"
n.Parent = c
n.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
n.BackgroundTransparency = 1.000
n.BorderColor3 = Color3.fromRGB(0, 0, 0)
n.BorderSizePixel = 0
n.Position = UDim2.new(0.03125, 0, 0.159999996, 0)
n.Size = UDim2.new(0.493749976, 0, 0.280000001, 0)
n.Font = Enum.Font.ArialBold
n.Text = "Hello, " .. LocalPlayer.DisplayName .. "."
n.TextColor3 = Color3.fromRGB(255, 255, 255)
n.TextScaled = true
n.TextSize = 14.000
n.TextWrapped = true
n.TextXAlignment = Enum.TextXAlignment.Left

s.Name = "s"
s.Parent = c
s.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
s.BackgroundTransparency = 1.000
s.BorderColor3 = Color3.fromRGB(0, 0, 0)
s.BorderSizePixel = 0
s.Position = UDim2.new(0.03125, 0, 0.439999998, 0)
s.Size = UDim2.new(0.493750006, 0, 0.150000006, 0)
s.Font = Enum.Font.Unknown
s.Text = "A cup of tea?"
s.TextColor3 = Color3.fromRGB(173, 173, 173)
s.TextScaled = true
s.TextSize = 14.000
s.TextWrapped = true
s.TextXAlignment = Enum.TextXAlignment.Left

v.Name = "v"
v.Parent = c
v.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
v.BackgroundTransparency = 1.000
v.BorderColor3 = Color3.fromRGB(0, 0, 0)
v.BorderSizePixel = 0
v.Position = UDim2.new(0.03125, 0, 0.709999979, 0)
v.Size = UDim2.new(0.493750006, 0, 0.13000001, 0)
v.Font = Enum.Font.Unknown
v.Text = "EXCELSP " .. ESPVersion
v.TextColor3 = Color3.fromRGB(173, 173, 173)
v.TextScaled = true
v.TextSize = 14.000
v.TextWrapped = true
v.TextXAlignment = Enum.TextXAlignment.Left

ImageLabel_2.Parent = c
ImageLabel_2.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
ImageLabel_2.BackgroundTransparency = 1.000
ImageLabel_2.BorderColor3 = Color3.fromRGB(0, 0, 0)
ImageLabel_2.BorderSizePixel = 0
ImageLabel_2.Position = UDim2.new(0.00529100467, 0, -0.00999999978, 0)
ImageLabel_2.Size = UDim2.new(1, 0, 1, 0)
ImageLabel_2.ZIndex = 0
ImageLabel_2.Image = "rbxassetid://109113095591661"
ImageLabel_2.ImageColor3 = Color3.fromRGB(20, 20, 20)

UICorner_3.CornerRadius = UDim.new(0, 10)
UICorner_3.Parent = ImageLabel_2

p.Name = "p"
p.Parent = ImageLabel
p.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
p.BorderColor3 = Color3.fromRGB(0, 0, 0)
p.BorderSizePixel = 0
p.Position = UDim2.new(0.0277955253, 0, 0.0455270074, 0)
p.Size = UDim2.new(0.192332283, 0, 0.254792273, 0)

UICorner_4.CornerRadius = UDim.new(1, 0)
UICorner_4.Parent = p

UIAspectRatioConstraint_2.Parent = p

g.Name = "g"
g.Parent = ImageLabel
g.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
g.BorderColor3 = Color3.fromRGB(0, 0, 0)
g.BorderSizePixel = 0
g.Position = UDim2.new(0.627700031, 0, 0.330671072, 0)
g.Size = UDim2.new(0.344185024, 0, 0.438099265, 0)
g.Image = "rbxasset://textures/ui/GuiImagePlaceholder.png"

UIAspectRatioConstraint_3.Parent = g

UICorner_5.Parent = g

gn.Name = "gn"
gn.Parent = g
gn.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
gn.BorderColor3 = Color3.fromRGB(0, 0, 0)
gn.BorderSizePixel = 0
gn.Position = UDim2.new(0, 0, 1.1051985, 0)
gn.Size = UDim2.new(0.99999994, 0, 0.166590512, 0)
gn.Font = Enum.Font.SourceSansBold
gn.Text = "GAMENAME"
gn.TextColor3 = Color3.fromRGB(255, 255, 255)
gn.TextScaled = true
gn.TextSize = 14.000
gn.TextWrapped = true

UICorner_6.Parent = gn

su.Name = "su"
su.Parent = g
su.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
su.BorderColor3 = Color3.fromRGB(0, 0, 0)
su.BorderSizePixel = 0
su.Position = UDim2.new(0, 0, 1.32731962, 0)
su.Size = UDim2.new(1, 0, 0.120745979, 0)
su.Font = Enum.Font.SourceSansItalic
su.Text = "Supported: Yes"
su.TextColor3 = Color3.fromRGB(188, 188, 188)
su.TextScaled = true
su.TextSize = 14.000
su.TextWrapped = true

UICorner_7.Parent = su

Frame.Parent = ImageLabel
Frame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
Frame.BackgroundTransparency = 0.800
Frame.BorderColor3 = Color3.fromRGB(0, 0, 0)
Frame.BorderSizePixel = 0
Frame.Position = UDim2.new(0.0277955253, 0, 0.333067089, 0)
Frame.Size = UDim2.new(0.566773057, 0, 0.620607018, 0)

UIListLayout.Parent = Frame
UIListLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
UIListLayout.SortOrder = Enum.SortOrder.LayoutOrder
UIListLayout.Padding = UDim.new(0.0500000007, 0)

UICorner_8.Parent = Frame

UIPadding.Parent = Frame
UIPadding.PaddingLeft = UDim.new(0.0179999992, 0)
UIPadding.PaddingRight = UDim.new(0.0175000001, 0)
UIPadding.PaddingTop = UDim.new(0.0250000004, 0)

-- Template button (kept unparented so UIListLayout doesn't show an extra row)
b.Name = "b"
b.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
b.BorderColor3 = Color3.fromRGB(0, 0, 0)
b.BorderSizePixel = 0
b.Size = UDim2.new(1, 0, 0.159999996, 0)
b.Font = Enum.Font.ArialBold
b.Text = "ENABLE ESP"
b.TextColor3 = Color3.fromRGB(255, 255, 255)
b.TextSize = 25.000
b.TextStrokeColor3 = Color3.fromRGB(153, 153, 153)
b.TextStrokeTransparency = 0.750
b.TextWrapped = true

UICorner_9.CornerRadius = UDim.new(0, 4)
UICorner_9.Parent = b

UIStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
UIStroke.BorderOffset = UDim.new(0, 0)
UIStroke.BorderStrokePosition = Enum.BorderStrokePosition.Outer
UIStroke.Color = Color3.fromRGB(113, 113, 113)
UIStroke.LineJoinMode = Enum.LineJoinMode.Round
UIStroke.StrokeSizingMode = Enum.StrokeSizingMode.FixedSize
UIStroke.Thickness = 0.5
UIStroke.Transparency = 0
UIStroke.Parent = ImageLabel

UIShadow.BlurRadius = UDim.new(0, 40)
UIShadow.Color = Color3.fromRGB(0, 0, 0)
UIShadow.Inset = false
UIShadow.Mode = Enum.ApplyShadowMode.Shape
UIShadow.Offset = UDim2.new(0, 0, 0, 0)
UIShadow.ShowBehindParent = false
UIShadow.Spread = UDim2.new(0, 0, 0, 0)
UIShadow.Transparency = 0.5
UIShadow.ZIndex = -1
UIShadow.Parent = ImageLabel

for _, inst in ipairs({ Frame, b, c, g, gn, su, p }) do
	local stroke = UIStroke:Clone()
	stroke.Parent = inst
end

-- Avatar thumbnail
task.spawn(function()
	local ok, content = pcall(function()
		return Players:GetUserThumbnailAsync(LocalPlayer.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size420x420)
	end)
	if ok then
		p.Image = content
	end
end)

-- Random subtitle
do
	local phrases = {
		"A cup of tea?",
		"Freshly brewed and ready.",
		"Stan Loona.",
		"WHAT THE FUCK?",
	}
	local rng = Random.new()
	s.Text = phrases[rng:NextInteger(1, #phrases)]
end

-- Game info
task.spawn(function()
	if game.PlaceId == 0 then
		return
	end
	local ok, info = pcall(function()
		return MarketplaceService:GetProductInfo(game.PlaceId, Enum.InfoType.Asset)
	end)
	if ok and info then
		gn.Text = info.Name
		if info.IconImageAssetId and info.IconImageAssetId ~= 0 then
			g.Image = "rbxassetid://" .. tostring(info.IconImageAssetId)
		else
			g.Image = "rbxthumb://type=GameIcon&id=" .. tostring(game.GameId) .. "&w=512&h=512"
		end
	end
end)

-- Role & Gun ESP state
local ROLE_COLORS = {
	Sheriff = Color3.fromRGB(41, 74, 225),
	Murder = Color3.fromRGB(199, 32, 32),
	Hero = Color3.fromRGB(255, 212, 58),
	Innocent = Color3.fromRGB(77, 200, 43),
}

local ESP_ENABLED = {
	Sheriff = true,
	Innocent = true,
	Hero = true,
	Murderer = true,
	Gun = true,
	GunGrab = false,
}

local gunDropHighlights = {}
local roles = {}
local Murder, Sheriff, Hero = nil, nil, nil
local cachedRemote = nil
local lastRoleFetch = -math.huge
local isFetchingRoles = false

local function IsAlive(player)
	if not player or type(roles) ~= "table" then
		return false
	end
	local entry = roles[player.Name]
	if type(entry) ~= "table" then
		return false
	end
	return not entry.Killed and not entry.Dead
end

local function isCharacterInLobby(character)
	local root = character and character:FindFirstChild("HumanoidRootPart")
	if not root then
		return false
	end
	local pos = root.Position
	local d1 = pos - LOBBY_CENTER
	if d1:Dot(d1) <= LOBBY_RADIUS_SQ then
		return true
	end
	local d2 = pos - LOBBY_CENTER2
	return d2:Dot(d2) <= LOBBY_RADIUS2_SQ
end

-- Gun Drop ESP
local function handleGunDrop(descendant)
	if not (descendant:IsA("BasePart") and string.lower(descendant.Name) == "gundrop") then
		return
	end

	local highlight = descendant:FindFirstChild("GunDropHighlight")
	if not highlight then
		highlight = Instance.new("Highlight")
		highlight.Name = "GunDropHighlight"
		highlight.FillTransparency = 0.5
		highlight.FillColor = Color3.fromRGB(255, 255, 0)
		highlight.OutlineColor = Color3.fromRGB(255, 255, 0)
		highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
		highlight.Adornee = descendant
		highlight.Parent = descendant
	end

	highlight.Enabled = ESP_ENABLED.Gun
	gunDropHighlights[descendant] = highlight
end

local function updateAllGunHighlights()
	for part, highlight in pairs(gunDropHighlights) do
		if not part.Parent or not highlight.Parent then
			gunDropHighlights[part] = nil
		else
			highlight.Enabled = ESP_ENABLED.Gun
		end
	end
end

-- Gun Grab
local function tryGrabGun(descendant)
	if not ESP_ENABLED.GunGrab then
		return
	end
	if not (descendant and descendant.Parent and descendant:IsA("BasePart") and string.lower(descendant.Name) == "gundrop") then
		return
	end

	local character = LocalPlayer.Character
	local root = character and character:FindFirstChild("HumanoidRootPart")
	if not character or not root then
		return
	end

	local backpack = LocalPlayer:FindFirstChild("Backpack")
	local hasKnife = character:FindFirstChild("Knife")
		or character:FindFirstChild("Murderer")
		or (backpack and (backpack:FindFirstChild("Knife") or backpack:FindFirstChild("Murderer")))
	if hasKnife then
		return
	end

	if isCharacterInLobby(character) then
		return
	end

	task.spawn(function()
		local ogCFrame = root.CFrame
		task.wait(0.075)
		if descendant.Parent and root.Parent then
			root.CFrame = descendant.CFrame
			task.wait(0.01)
			if root.Parent then
				root.CFrame = ogCFrame
			end
		end
	end)
end

local function grabExistingGuns()
	if not ESP_ENABLED.GunGrab then
		return
	end
	for _, descendant in ipairs(Workspace:GetDescendants()) do
		if descendant:IsA("BasePart") and string.lower(descendant.Name) == "gundrop" then
			tryGrabGun(descendant)
			break
		end
	end
end

local function getRoleRemote()
	if cachedRemote and cachedRemote.Parent then
		return cachedRemote
	end
	local remote = ReplicatedStorage:FindFirstChild("GetPlayerData", true)
	if remote and remote:IsA("RemoteFunction") then
		cachedRemote = remote
	end
	return cachedRemote
end

local function scheduleRoleRefresh()
	if isFetchingRoles then
		return
	end
	local now = os.clock()
	if now - lastRoleFetch < ROLE_FETCH_INTERVAL then
		return
	end
	lastRoleFetch = now

	local remote = getRoleRemote()
	if not remote then
		return
	end

	isFetchingRoles = true
	task.spawn(function()
		local ok, data = pcall(remote.InvokeServer, remote)
		if ok and type(data) == "table" then
			roles = data
			local murder, sheriff, hero = nil, nil, nil
			for playerName, info in pairs(data) do
				if type(info) == "table" then
					local role = info.Role
					if role == "Murderer" then
						murder = playerName
					elseif role == "Sheriff" then
						sheriff = playerName
					elseif role == "Hero" then
						hero = playerName
					end
				end
			end
			Murder, Sheriff, Hero = murder, sheriff, hero
		end
		isFetchingRoles = false
	end)
end

local function resolveRole(player)
	local sheriffPlayer = Sheriff and Players:FindFirstChild(Sheriff)
	local sheriffAlive = sheriffPlayer and IsAlive(sheriffPlayer) or false

	if player.Name == Sheriff and IsAlive(player) then
		return ROLE_COLORS.Sheriff, "Sheriff"
	elseif player.Name == Murder and IsAlive(player) then
		return ROLE_COLORS.Murder, "Murderer"
	elseif player.Name == Hero and IsAlive(player) and not sheriffAlive then
		return ROLE_COLORS.Hero, "Hero"
	else
		return ROLE_COLORS.Innocent, "Innocent"
	end
end

local function setupRoleEsp(player)
	if player == LocalPlayer then
		return
	end

	local connections = {}

	local function addEffect(character)
		local head = character:WaitForChild("Head", 5)
		local humanoid = character:WaitForChild("Humanoid", 5)
		if not head or not humanoid then
			return
		end

		local highlight = character:FindFirstChildOfClass("Highlight") or Instance.new("Highlight")
		highlight.FillTransparency = 0.9
		highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
		highlight.Parent = character

		local billboard = Instance.new("BillboardGui")
		billboard.Size = UDim2.new(0, 300, 0, 50)
		billboard.StudsOffset = Vector3.new(0, 2, 0)
		billboard.AlwaysOnTop = true
		billboard.Parent = head

		local label = Instance.new("TextLabel")
		label.Size = UDim2.new(1, 0, 1, 0)
		label.BackgroundTransparency = 1
		label.Font = Enum.Font.SourceSansBold
		label.TextSize = 20
		label.TextStrokeTransparency = 0
		label.Parent = billboard

		local lastVisible = nil
		local lastColor = nil
		local lastText = ""
		local accum = ESP_UPDATE_INTERVAL
		local transparencyAccum = TRANSPARENCY_CHECK_INTERVAL

		local function setVisible(visible)
			if lastVisible == visible then
				return
			end
			lastVisible = visible
			highlight.Enabled = visible
			billboard.Enabled = visible
		end

		local conn
		conn = RunService.Heartbeat:Connect(function(dt)
			if not character.Parent or not humanoid.Parent then
				conn:Disconnect()
				return
			end

			accum += dt
			if accum < ESP_UPDATE_INTERVAL then
				return
			end
			accum = 0

			scheduleRoleRefresh()

			if not IsAlive(player) or isCharacterInLobby(character) then
				setVisible(false)
				return
			end

			local color, roleName = resolveRole(player)

			if not ESP_ENABLED[roleName] then
				setVisible(false)
				return
			end

			setVisible(true)

			if lastColor ~= color then
				lastColor = color
				highlight.OutlineColor = color
				highlight.FillColor = color
				label.TextColor3 = color
			end

			local dist = 0
			local localRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
			if localRoot then
				dist = math.floor((localRoot.Position - head.Position).Magnitude)
			end

			local text = string.format(
				"Name: %s | %s | Health: %d%% | Studs: %d",
				player.Name,
				roleName,
				math.floor(humanoid.Health),
				dist
			)
			if text ~= lastText then
				lastText = text
				label.Text = text
			end

			transparencyAccum += ESP_UPDATE_INTERVAL
			if bodyPartNames and transparencyAccum >= TRANSPARENCY_CHECK_INTERVAL then
				transparencyAccum = 0
				for _, part in ipairs(character:GetChildren()) do
					if (part:IsA("BasePart") or part:IsA("MeshPart")) and bodyPartNames[part.Name] then
						if part.Transparency >= 1 then
							part.Transparency = 0.99
						end
					end
				end
			end
		end)

		table.insert(connections, conn)
	end

	table.insert(connections, player.CharacterAdded:Connect(addEffect))
	if player.Character then
		task.spawn(addEffect, player.Character)
	end

	Players.PlayerRemoving:Connect(function(leaving)
		if leaving == player then
			for _, conn in ipairs(connections) do
				conn:Disconnect()
			end
			table.clear(connections)
		end
	end)
end

-- Button loader
do
	local BUTTON_CONFIG = {
		{ key = "Sheriff",  name = "s",  label = "SHERIFF" },
		{ key = "Innocent", name = "i",  label = "INNOCENT" },
		{ key = "Hero",     name = "h",  label = "HERO" },
		{ key = "Murderer", name = "m",  label = "MURDERER" },
		{ key = "Gun",      name = "g",  label = "GUN ESP" },
		{ key = "GunGrab",  name = "gg", label = "GUN GRAB" },
	}

	local ON_COLOR = Color3.fromRGB(77, 200, 43)
	local OFF_COLOR = b.BackgroundColor3

	local function updateButtonAppearance(btn, cfg)
		local enabled = ESP_ENABLED[cfg.key]
		btn.Text = string.format("%s: %s", cfg.label, enabled and "ON" or "OFF")
		btn.BackgroundColor3 = enabled and ON_COLOR or OFF_COLOR
	end

	local function createToggleButton(cfg)
		local btn = b:Clone()
		btn.Parent = Frame
		btn.Name = cfg.name
		btn.Size = UDim2.new(1, 0, 0.121, 0)
		updateButtonAppearance(btn, cfg)

		btn.MouseButton1Click:Connect(function()
			ESP_ENABLED[cfg.key] = not ESP_ENABLED[cfg.key]
			updateButtonAppearance(btn, cfg)

			if cfg.key == "Gun" then
				updateAllGunHighlights()
			elseif cfg.key == "GunGrab" and ESP_ENABLED.GunGrab then
				grabExistingGuns()
			end
		end)
		return btn
	end

	local TARGET_UNIVERSES = {
		[66654135] = function()
			print("MM2 Detected | EXCELSP")
			for _, cfg in ipairs(BUTTON_CONFIG) do
				createToggleButton(cfg)
			end
			su.Text = "Supported: Yes"
		end,
		[9876543210] = function()
			su.Text = "Supported: Yes"
		end,
	}

	local universeId = game.GameId
	if TARGET_UNIVERSES[universeId] then
		TARGET_UNIVERSES[universeId]()
	elseif universeId ~= 0 then
		su.Text = "Supported: No"
	end
end

-- Attach Gun Drop ESP & Gun Grab listeners (MM2)
if game.GameId == 66654135 then
	for _, descendant in ipairs(Workspace:GetDescendants()) do
		handleGunDrop(descendant)
		tryGrabGun(descendant)
	end
	Workspace.DescendantAdded:Connect(function(descendant)
		handleGunDrop(descendant)
		tryGrabGun(descendant)
	end)
end

-- Attach ESP to current and future players
scheduleRoleRefresh()
for _, plr in ipairs(Players:GetPlayers()) do
	setupRoleEsp(plr)
end
Players.PlayerAdded:Connect(setupRoleEsp)
