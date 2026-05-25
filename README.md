local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera

-- GUI Tasarımları (Kod otomatik oluşturur)
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "FlyMenuGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Açma / Kapatma Ana Butonu (Ekranın solunda durur)
local toggleMenuBtn = Instance.new("TextButton")
toggleMenuBtn.Name = "ToggleMenuBtn"
toggleMenuBtn.Size = UDim2.new(0, 50, 0, 50)
toggleMenuBtn.Position = UDim2.new(0, 20, 0.5, -25)
toggleMenuBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
toggleMenuBtn.Text = "FLY"
toggleMenuBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleMenuBtn.Font = Enum.Font.SourceSansBold
toggleMenuBtn.TextSize = 18
toggleMenuBtn.BorderSizePixel = 0
toggleMenuBtn.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = toggleMenuBtn

-- Ana Panel
local mainPanel = Instance.new("Frame")
mainPanel.Name = "MainPanel"
mainPanel.Size = UDim2.new(0, 200, 0, 150)
mainPanel.Position = UDim2.new(0, 80, 0.5, -75)
mainPanel.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
mainPanel.Visible = false
mainPanel.BorderSizePixel = 0
mainPanel.Parent = screenGui

local corner2 = corner:Clone()
corner2.Parent = mainPanel

local panelTitle = Instance.new("TextLabel")
panelTitle.Size = UDim2.new(1, 0, 0, 40)
panelTitle.BackgroundTransparency = 1
panelTitle.Text = "FLY CONTROL"
panelTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
panelTitle.Font = Enum.Font.SourceSansBold
panelTitle.TextSize = 20
panelTitle.Parent = mainPanel

-- Uçuşu Başlatma/Durdurma Butonu (Panel İçindeki)
local flyActionBtn = Instance.new("TextButton")
flyActionBtn.Name = "FlyActionBtn"
flyActionBtn.Size = UDim2.new(0, 160, 0, 45)
flyActionBtn.Position = UDim2.new(0.5, -80, 0.5, -10)
flyActionBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
flyActionBtn.Text = "FLY: OFF"
flyActionBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
flyActionBtn.Font = Enum.Font.SourceSansBold
flyActionBtn.TextSize = 18
flyActionBtn.BorderSizePixel = 0
flyActionBtn.Parent = mainPanel

local corner3 = corner:Clone()
corner3.Parent = flyActionBtn

-- Hız Ayarı Yazısı
local speedLabel = Instance.new("TextLabel")
speedLabel.Size = UDim2.new(1, 0, 0, 30)
speedLabel.Position = UDim2.new(0, 0, 1, -35)
speedLabel.BackgroundTransparency = 1
speedLabel.Text = "Speed: 50"
speedLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
speedLabel.Font = Enum.Font.SourceSans
speedLabel.TextSize = 14
speedLabel.Parent = mainPanel

-- MOBİL İÇİN DİKEY HAREKET BUTONLARI (Sadece uçarken sağda çıkarlar)
local mobileControls = Instance.new("Frame")
mobileControls.Name = "MobileControls"
mobileControls.Size = UDim2.new(0, 70, 0, 150)
mobileControls.Position = UDim2.new(1, -100, 0.5, -75)
mobileControls.BackgroundTransparency = 1
mobileControls.Visible = false
mobileControls.Parent = screenGui

local upBtn = Instance.new("TextButton")
upBtn.Name = "UpBtn"
upBtn.Size = UDim2.new(1, 0, 0, 60)
upBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
upBtn.Text = "▲"
upBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
upBtn.Font = Enum.Font.SourceSansBold
upBtn.TextSize = 24
upBtn.Parent = mobileControls
local cornerUp = corner:Clone()
cornerUp.Parent = upBtn

local downBtn = Instance.new("TextButton")
downBtn.Name = "DownBtn"
downBtn.Size = UDim2.new(1, 0, 0, 60)
downBtn.Position = UDim2.new(0, 0, 1, -60)
downBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
downBtn.Text = "▼"
downBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
downBtn.Font = Enum.Font.SourceSansBold
downBtn.TextSize = 24
downBtn.Parent = mobileControls
local cornerDown = corner:Clone()
cornerDown.Parent = downBtn

-- FLY MEKANİZMASI DEĞİŞKENLERİ
local isFlying = false
local flySpeed = 50

local bodyGyro = nil
local bodyVelocity = nil
local renderConnection = nil

local moveUp = false
local moveDown = false

-- Paneli Aç / Kapat
toggleMenuBtn.MouseButton1Click:Connect(function()
	mainPanel.Visible = not mainPanel.Visible
end)

-- Uçma Fonksiyonunu Başlat/Durdur
local function toggleFly()
	local character = player.Character
	if not character then return end
	local humanoid = character:FindFirstChildOfClass("Humanoid")
	local rootPart = character:FindFirstChild("HumanoidRootPart")
	if not humanoid or not rootPart then return end

	isFlying = not isFlying

	if isFlying then
		flyActionBtn.Text = "FLY: ON"
		flyActionBtn.BackgroundColor3 = Color3.fromRGB(50, 180, 50)
		mobileControls.Visible = true

		-- Karakter fiziğini uçuza uyarla
		bodyGyro = Instance.new("BodyGyro")
		bodyGyro.P = 9e4
		bodyGyro.maxTorque = Vector3.new(9e5, 9e5, 9e5)
		bodyGyro.cframe = rootPart.CFrame
		bodyGyro.Parent = rootPart

		bodyVelocity = Instance.new("BodyVelocity")
		bodyVelocity.velocity = Vector3.new(0, 0.1, 0)
		bodyVelocity.maxForce = Vector3.new(9e5, 9e5, 9e5)
		bodyVelocity.Parent = rootPart

		humanoid.PlatformStand = true

		-- Uçuş Döngüsü (Her karede pozisyon hesaplar)
		renderConnection = RunService.RenderStepped:Connect(function()
			if not rootPart or not bodyGyro or not bodyVelocity then return end

			local moveDirection = humanoid.MoveDirection
			local cameraCFrame = camera.CFrame
			local velocity = Vector3.new(0, 0, 0)

			-- Karakterin baktığı yöne doğru gitmesini sağla (Kamera takibi)
			if moveDirection.Magnitude > 0 then
				local forwardVector = cameraCFrame.LookVector
				local rightVector = cameraCFrame.RightVector
				
				-- Joystick veya klavye yönleri
				local localMove = cameraCFrame:VectorToObjectSpace(moveDirection)
				velocity = (forwardVector * -localMove.Z) + (rightVector * localMove.X)
			end

			-- Mobil butonlarla dikey hareket (Yukarı / Aşağı)
			if moveUp then
				velocity = velocity + Vector3.new(0, 1, 0)
			elseif moveDown then
				velocity = velocity - Vector3.new(0, 1, 0)
			end

			-- Hızı uygula ve havada dik durmasını sağla
			if velocity.Magnitude > 0 then
				bodyVelocity.velocity = velocity.Unit * flySpeed
			else
				bodyVelocity.velocity = Vector3.new(0, 0, 0)
			end

			bodyGyro.cframe = cameraCFrame
		end)
	else
		-- Uçmayı Kapat temizliği yap
		flyActionBtn.Text = "FLY: OFF"
		flyActionBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
		mobileControls.Visible = false

		if renderConnection then renderConnection:Disconnect() renderConnection = nil end
		if bodyGyro then bodyGyro:Destroy() bodyGyro = nil end
		if bodyVelocity then bodyVelocity:Destroy() bodyVelocity = nil end
		if humanoid then humanoid.PlatformStand = false end
	end
end

-- Buton Tetikleyicileri
flyActionBtn.MouseButton1Click:Connect(toggleFly)

-- Mobil Yukarı/Aşağı Buton Algılamaları
upBtn.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
		moveUp = true
	end
end)
upBtn.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
		moveUp = false
	end
end)

downBtn.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
		moveDown = true
	end
end)
downBtn.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
		moveDown = false
	end
end)

-- Karakter ölürse sistemi sıfırla
player.CharacterRemoving:Connect(function()
	if isFlying then
		isFlying = false
		if renderConnection then renderConnection:Disconnect() renderConnection = nil end
		mobileControls.Visible = false
	end
end)
