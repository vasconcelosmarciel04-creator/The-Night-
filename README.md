-- HackerAI Key System + Aimbot + ESP Toggle
local player = game.Players.LocalPlayer
local camera = workspace.CurrentCamera
local mouse = player:GetMouse()
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local gui = Instance.new("ScreenGui")
gui.Name = "HackerAI_System"
gui.Parent = game.CoreGui

-- Configurações
local CORRECT_KEY = "FREE_7739423fcada9c865a5ba69d156ef2c0"
local keyValidated = false
local aimbotEnabled = false
local espEnabled = false
local fov = 200
local targets = {}

-- === KEY SYSTEM ===
local keyFrame = Instance.new("Frame")
keyFrame.Parent = gui
keyFrame.Size = UDim2.new(0, 350, 0, 280)
keyFrame.Position = UDim2.new(0.5, -175, 0.5, -140)
keyFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
keyFrame.BorderSizePixel = 0
keyFrame.Active = true
keyFrame.Draggable = true

local keyCorner = Instance.new("UICorner")
keyCorner.CornerRadius = UDim.new(0, 15)
keyCorner.Parent = keyFrame

local keyStroke = Instance.new("UIStroke")
keyStroke.Color = Color3.fromRGB(255, 0, 150)
keyStroke.Thickness = 2
keyStroke.Parent = keyFrame

-- Título
local keyTitle = Instance.new("TextLabel")
keyTitle.Parent = keyFrame
keyTitle.Size = UDim2.new(1, 0, 0, 50)
keyTitle.Position = UDim2.new(0, 0, 0, 10)
keyTitle.Text = "🔑 HackerAI Key System"
keyTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
keyTitle.BackgroundTransparency = 1
keyTitle.Font = Enum.Font.GothamBold
keyTitle.TextSize = 18

-- TextBox Key
local keyBox = Instance.new("TextBox")
keyBox.Parent = keyFrame
keyBox.Size = UDim2.new(0.85, 0, 0, 40)
keyBox.Position = UDim2.new(0.075, 0, 0, 70)
keyBox.Text = ""
keyBox.PlaceholderText = "Digite a Key aqui..."
keyBox.TextColor3 = Color3.fromRGB(255, 255, 255)
keyBox.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
keyBox.BorderSizePixel = 0
keyBox.Font = Enum.Font.Gotham
keyBox.TextSize = 14

local keyBoxCorner = Instance.new("UICorner")
keyBoxCorner.CornerRadius = UDim.new(0, 8)
keyBoxCorner.Parent = keyBox

-- Status Key
local keyStatus = Instance.new("TextLabel")
keyStatus.Parent = keyFrame
keyStatus.Size = UDim2.new(1, 0, 0, 25)
keyStatus.Position = UDim2.new(0, 0, 0, 115)
keyStatus.Text = ""
keyStatus.TextColor3 = Color3.fromRGB(255, 255, 0)
keyStatus.BackgroundTransparency = 1
keyStatus.Font = Enum.Font.Gotham
keyStatus.TextSize = 14

-- Submit Key
local submitKey = Instance.new("TextButton")
submitKey.Parent = keyFrame
submitKey.Size = UDim2.new(0.4, -5, 0, 40)
submitKey.Position = UDim2.new(0.075, 0, 0, 145)
submitKey.Text = "✅ SUBMIT KEY"
submitKey.TextColor3 = Color3.fromRGB(255, 255, 255)
submitKey.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
submitKey.Font = Enum.Font.GothamBold
submitKey.TextSize = 14
submitKey.BorderSizePixel = 0

local submitCorner = Instance.new("UICorner")
submitCorner.CornerRadius = UDim.new(0, 8)
submitCorner.Parent = submitKey

-- Get Key Button
local getKey = Instance.new("TextButton")
getKey.Parent = keyFrame
getKey.Size = UDim2.new(0.4, -5, 0, 40)
getKey.Position = UDim2.new(0.525, 0, 0, 145)
getKey.Text = "📋 GET KEY"
getKey.TextColor3 = Color3.fromRGB(255, 255, 255)
getKey.BackgroundColor3 = Color3.fromRGB(255, 170, 0)
getKey.Font = Enum.Font.GothamBold
getKey.TextSize = 14
getKey.BorderSizePixel = 0

local getCorner = Instance.new("UICorner")
getCorner.CornerRadius = UDim.new(0, 8)
getCorner.Parent = getKey

-- === LOADING SCREEN ===
local loadingFrame = Instance.new("Frame")
loadingFrame.Parent = gui
loadingFrame.Size = UDim2.new(0, 400, 0, 200)
loadingFrame.Position = UDim2.new(0.5, -200, 0.5, -100)
loadingFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
loadingFrame.BorderSizePixel = 0
loadingFrame.Visible = false

local loadingCorner = Instance.new("UICorner")
loadingCorner.CornerRadius = UDim.new(0, 20)
loadingCorner.Parent = loadingFrame

local loadingTitle = Instance.new("TextLabel")
loadingTitle.Parent = loadingFrame
loadingTitle.Size = UDim2.new(1, 0, 0, 60)
loadingTitle.Position = UDim2.new(0, 0, 0, 20)
loadingTitle.Text = "🔑 KEY USADA COM SUCESSO"
loadingTitle.TextColor3 = Color3.fromRGB(0, 255, 100)
loadingTitle.BackgroundTransparency = 1
loadingTitle.Font = Enum.Font.GothamBold
loadingTitle.TextSize = 22

local loadingBarFrame = Instance.new("Frame")
loadingBarFrame.Parent = loadingFrame
loadingBarFrame.Size = UDim2.new(0.9, 0, 0, 20)
loadingBarFrame.Position = UDim2.new(0.05, 0, 0, 100)
loadingBarFrame.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
loadingBarFrame.BorderSizePixel = 0

local loadingBarCorner = Instance.new("UICorner")
loadingBarCorner.CornerRadius = UDim.new(0, 10)
loadingBarCorner.Parent = loadingBarFrame

local loadingBar = Instance.new("Frame")
loadingBar.Parent = loadingBarFrame
loadingBar.Size = UDim2.new(0, 0, 1, 0)
loadingBar.BackgroundColor3 = Color3.fromRGB(0, 255, 100)
loadingBar.BorderSizePixel = 0

local loadingBarFill = Instance.new("UICorner")
loadingBarFill.CornerRadius = UDim.new(0, 10)
loadingBarFill.Parent = loadingBar

local loadingPercent = Instance.new("TextLabel")
loadingPercent.Parent = loadingFrame
loadingPercent.Size = UDim2.new(1, 0, 0, 30)
loadingPercent.Position = UDim2.new(0, 0, 0, 130)
loadingPercent.Text = "0%"
loadingPercent.TextColor3 = Color3.fromRGB(255, 255, 255)
loadingPercent.BackgroundTransparency = 1
loadingPercent.Font = Enum.Font.GothamBold
loadingPercent.TextSize = 24

-- === PANEL FLUTUANTE COM AIMBOT + ESP ===
local mainFrame = Instance.new("Frame")
mainFrame.Parent = gui
mainFrame.Size = UDim2.new(0, 140, 0, 140)
mainFrame.Position = UDim2.new(0, 20, 0, 20)
mainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
mainFrame.BackgroundTransparency = 0.1
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Draggable = true
mainFrame.Visible = false

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 12)
mainCorner.Parent = mainFrame

local mainStroke = Instance.new("UIStroke")
mainStroke.Color = Color3.fromRGB(0, 255, 0)
mainStroke.Thickness = 2
mainStroke.Parent = mainFrame

local mainTitle = Instance.new("TextLabel")
mainTitle.Parent = mainFrame
mainTitle.Size = UDim2.new(1, 0, 0, 25)
mainTitle.Position = UDim2.new(0, 0, 0, 5)
mainTitle.Text = "🎯 HackerAI Panel"
mainTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
mainTitle.BackgroundTransparency = 1
mainTitle.Font = Enum.Font.GothamBold
mainTitle.TextSize = 14

-- AIMBOT Toggle (TOP)
local aimbotToggle = Instance.new("TextButton")
aimbotToggle.Parent = mainFrame
aimbotToggle.Size = UDim2.new(0.9, 0, 0, 35)
aimbotToggle.Position = UDim2.new(0.05, 0, 0, 35)
aimbotToggle.Text = "🎯 Aimbot: OFF"
aimbotToggle.TextColor3 = Color3.fromRGB(255, 255, 255)
aimbotToggle.BackgroundColor3 = Color3.fromRGB(100, 0, 0)
aimbotToggle.Font = Enum.Font.GothamBold
aimbotToggle.TextSize = 13
aimbotToggle.BorderSizePixel = 0

local aimbotCorner = Instance.new("UICorner")
aimbotCorner.CornerRadius = UDim.new(0, 8)
aimbotCorner.Parent = aimbotToggle

-- ESP Toggle (BAIXO)
local espToggle = Instance.new("TextButton")
espToggle.Parent = mainFrame
espToggle.Size = UDim2.new(0.9, 0, 0, 35)
espToggle.Position = UDim2.new(0.05, 0, 0, 75)
espToggle.Text = "👁️ ESP: OFF"
espToggle.TextColor3 = Color3.fromRGB(255, 255, 255)
espToggle.BackgroundColor3 = Color3.fromRGB(100, 0, 0)
espToggle.Font = Enum.Font.GothamBold
espToggle.TextSize = 13
espToggle.BorderSizePixel = 0

local espCorner = Instance.new("UICorner")
espCorner.CornerRadius = UDim.new(0, 8)
espCorner.Parent = espToggle

local statusLabel = Instance.new("TextLabel")
statusLabel.Parent = mainFrame
statusLabel.Size = UDim2.new(1, 0, 0, 15)
statusLabel.Position = UDim2.new(0, 0, 1, -15)
statusLabel.Text = "Key required"
statusLabel.TextColor3 = Color3.fromRGB(255, 0, 0)
statusLabel.BackgroundTransparency = 1
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextSize = 12

-- === ESP SYSTEM ===
local function createESP(plr)
	if plr == player or targets[plr] or not keyValidated then return end
	
	local character = plr.Character or plr.CharacterAdded:Wait()
	if not character then return end
	
	local esp = {}
	targets[plr] = esp
	
	esp.box = Drawing.new("Square")
	esp.box.Thickness = 2
	esp.box.Color = Color3.fromRGB(255, 255, 0)
	esp.box.Filled = false
	esp.box.Transparency = 1
	esp.box.Visible = false
	
	esp.bone = Drawing.new("Line")
	esp.bone.Thickness = 3
	esp.bone.Color = Color3.fromRGB(255, 0, 0)
	esp.bone.Transparency = 1
	esp.bone.Visible = false
	
	esp.healthBar = Drawing.new("Line")
	esp.healthBar.Thickness = 4
	esp.healthBar.Color = Color3.fromRGB(0, 255, 0)
	esp.healthBar.Filled = false
	esp.healthBar.Transparency = 1
	esp.healthBar.Visible = false
	
	esp.healthText = Drawing.new("Text")
	esp.healthText.Size = 16
	esp.healthText.Color = Color3.fromRGB(255, 255, 255)
	esp.healthText.Outline = true
	esp.healthText.Font = 2
	esp.healthText.Visible = false
	
	esp.nameTag = Drawing.new("Text")
	esp.nameTag.Size = 16
	esp.nameTag.Color = Color3.fromRGB(255, 255, 255)
	esp.nameTag.Outline = true
	esp.nameTag.Font = 2
	esp.nameTag.Visible = false
	
	esp.distance = Drawing.new("Text")
	esp.distance.Size = 14
	esp.distance.Color = Color3.fromRGB(255, 255, 0)
	esp.distance.Outline = true
	esp.distance.Font = 2
	esp.distance.Visible = false
end

local function updateESP()
	for plr, esp in pairs(targets) do
		if plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") and plr.Character:FindFirstChild("Head") and plr.Character:FindFirstChild("Humanoid") and keyValidated then
			local humanoid = plr.Character.Humanoid
			local rootPart = plr.Character.HumanoidRootPart
			local head = plr.Character.Head
			
			if humanoid.Health > 0 then
				local rootPos, rootOnScreen = camera:WorldToViewportPoint(rootPart.Position)
				local headPos, headOnScreen = camera:WorldToViewportPoint(head.Position)
				local legPos, legOnScreen = camera:WorldToViewportPoint(rootPart.Position - Vector3.new(0, 3, 0))
				
				if rootOnScreen then
					local height = math.abs(rootPos.Y - legPos.Y)
					local width = height * 0.5
					
					esp.box.Size = Vector2.new(width, height)
					esp.box.Position = Vector2.new(rootPos.X - width/2, rootPos.Y - height/2)
					esp.box.Visible = espEnabled
					local distance = (rootPart.Position - player.Character.HumanoidRootPart.Position).Magnitude
					esp.box.Color = distance < 50 and Color3.fromRGB(255, 0, 0) or Color3.fromRGB(0, 255, 0)
					
					esp.bone.From = Vector2.new(camera.ViewportSize.X/2, camera.ViewportSize.Y/2)
					esp.bone.To = Vector2.new(headPos.X, headPos.Y)
					esp.bone.Visible = espEnabled
					
					local healthPercent = humanoid.Health / humanoid.MaxHealth
					esp.healthBar.From = Vector2.new(rootPos.X - width/2 - 6, rootPos.Y + height/2)
					esp.healthBar.To = Vector2.new(rootPos.X - width/2 - 6, rootPos.Y + height/2 - (height * healthPercent))
					esp.healthBar.Color = Color3.fromRGB(255 * (1-healthPercent), 255 * healthPercent, 0)
					esp.healthBar.Visible = espEnabled
					
					esp.nameTag.Text = plr.Name
					esp.nameTag.Position = Vector2.new(rootPos.X, rootPos.Y - height/2 - 20)
					esp.nameTag.Visible = espEnabled
					
					esp.healthText.Text = math.floor(humanoid.Health) .. " HP"
					esp.healthText.Position = Vector2.new(rootPos.X - width/2 - 20, rootPos.Y + height/2 + 5)
					esp.healthText.Visible = espEnabled
					
					esp.distance.Text = math.floor(distance) .. "m"
					esp.distance.Position = Vector2.new(rootPos.X, rootPos.Y - height/2 - 35)
					esp.distance.Visible = espEnabled
				else
					for _, obj in pairs(esp) do obj.Visible = false end
				end
			else
				for _, obj in pairs(esp) do obj.Visible = false end
			end
		else
			for _, obj in pairs(esp) do obj.Visible = false end
		end
	end
end

-- === FUNÇÕES ===
local function copyToClipboard(text)
	setclipboard(text)
end

local function activateFullSystem()
	keyFrame.Visible = false
	loadingFrame.Visible = true
	keyStatus.Text = "✅ KEY USADA COM SUCESSO"
	
	for i = 0, 100 do
		wait(0.03)
		loadingPercent.Text = i .. "%"
		loadingBar.Size = UDim2.new(i/100, 0, 1, 0)
	end
	
	wait(0.5)
	loadingFrame.Visible = false
	mainFrame.Visible = true
	keyValidated = true
	
	for _, plr in pairs(game.Players:GetPlayers()) do
		createESP(plr)
	end
	
	statusLabel.Text = "Active!"
	statusLabel.TextColor3 = Color3.fromRGB(0, 255, 0)
	print("🎉 HackerAI FULL SYSTEM ATIVADO!")
end

-- Events
getKey.MouseButton1Click:Connect(function()
	copyToClipboard("https://discord.gg/e5taagqtQs")
	keyStatus.Text = "📋 Discord copiado!"
	keyStatus.TextColor3 = Color3.fromRGB(0, 255, 100)
end)

submitKey.MouseButton1Click:Connect(function()
	local inputKey = string.upper(keyBox.Text)
	if inputKey == string.upper(CORRECT_KEY) then
		activateFullSystem()
	else
		keyStatus.Text = "❌ Key inválida!"
		keyStatus.TextColor3 = Color3.fromRGB(255, 0, 0)
		keyBox.Text = ""
		wait(2)
		keyStatus.Text = ""
	end
end)

-- Toggle Aimbot (TOP)
aimbotToggle.MouseButton1Click:Connect(function()
	aimbotEnabled = not aimbotEnabled
	aimbotToggle.Text = aimbotEnabled and "🎯 Aimbot: ON" or "🎯 Aimbot: OFF"
	aimbotToggle.BackgroundColor3 = aimbotEnabled and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(100, 0, 0)
end)

-- Toggle ESP (BAIXO)
espToggle.MouseButton1Click:Connect(function()
	espEnabled = not espEnabled
	espToggle.Text = espEnabled and "👁️ ESP: ON" or "👁️ ESP: OFF"
	espToggle.BackgroundColor3 = espEnabled and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(100, 0, 0)
end)

-- === AIMBOT ===
local function getClosestEnemy()
	local closest, closestDist = nil, math.huge
	local mousePos = Vector2.new(mouse.X, mouse.Y)
	
	for _, plr in pairs(game.Players:GetPlayers()) do
		if plr ~= player and plr.Character and plr.Character:FindFirstChild("Head") and plr.Character:FindFirstChild("Humanoid") and plr.Character.Humanoid.Health > 0 then
			local head = plr.Character.Head
			local screenPos, onScreen = camera:WorldToViewportPoint(head.Position)
			local dist = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude
			
			if onScreen and dist < closestDist and dist <= fov then
				closestDist = dist
				closest = head
			end
		end
	end
	return closest
end

-- === MAIN LOOPS ===
RunService.Heartbeat:Connect(function()
	if aimbotEnabled and keyValidated and player.Character then
		local target = getClosestEnemy()
		if target then
			camera.CFrame = camera.CFrame:Lerp(CFrame.lookAt(camera.CFrame.Position, target.Position), 0.4)
			statusLabel.Text = "Aimbot: " .. target.Parent.Name
			statusLabel.TextColor3 = Color3.fromRGB(0, 255, 0)
		else
			statusLabel.Text = "Aimbot: No target"
			statusLabel.TextColor3 = Color3.fromRGB(255, 255, 0)
		end
	else
		statusLabel.Text = aimbotEnabled and "Ready" or "OFF"
		statusLabel.TextColor3 = aimbotEnabled and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(150, 150, 150)
	end
end)

RunService.RenderStepped:Connect(updateESP)

-- Hotkeys
UserInputService.InputBegan:Connect(function(input)
	if input.KeyCode == Enum.KeyCode.F1 then
		espEnabled = not espEnabled
		espToggle.Text = espEnabled and "👁️ ESP: ON" or "👁️ ESP: OFF"
		espToggle.BackgroundColor3 = espEnabled and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(100, 0, 0)
	end
end)

-- Player events
game.Players.PlayerAdded:Connect(createESP)
game.Players.PlayerRemoving:Connect(function(plr)
	if targets[plr] then
		for _, drawing in pairs(targets[plr]) do
			pcall(function() drawing:Remove() end)
		end
		targets[plr] = nil
	end
end)

print("🔑 HackerAI carregado! Key: FREE_7739423fcada9c865a5ba69d156ef2c0")
