-- LocalScript: Coloque em StarterPlayerScripts
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Criar a interface gráfica minimalista
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "EdwardSystem"
screenGui.ResetOnSpawn = false

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 120, 0, 80)
mainFrame.Position = UDim2.new(0, 10, 0, 10)
mainFrame.BackgroundColor3 = Color3.fromRGB(0, 100, 200)
mainFrame.BackgroundTransparency = 0.3
mainFrame.Active = true
mainFrame.Parent = screenGui

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 8)
UICorner.Parent = mainFrame

-- Botão Salvar
local saveButton = Instance.new("TextButton")
saveButton.Name = "SaveBtn"
saveButton.Size = UDim2.new(0.8, 0, 0.4, 0)
saveButton.Position = UDim2.new(0.1, 0, 0.1, 0)
saveButton.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
saveButton.BackgroundTransparency = 0.2
saveButton.Text = "SALVAR"
saveButton.TextColor3 = Color3.fromRGB(255, 255, 255)
saveButton.TextScaled = true
saveButton.Font = Enum.Font.GothamMedium
saveButton.Parent = mainFrame

local saveCorner = Instance.new("UICorner")
saveCorner.CornerRadius = UDim.new(0, 6)
saveCorner.Parent = saveButton

-- Botão Flutuar
local floatButton = Instance.new("TextButton")
floatButton.Name = "FloatBtn"
floatButton.Size = UDim2.new(0.8, 0, 0.4, 0)
floatButton.Position = UDim2.new(0.1, 0, 0.55, 0)
floatButton.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
floatButton.BackgroundTransparency = 0.2
floatButton.Text = "FLUTUAR"
floatButton.TextColor3 = Color3.fromRGB(255, 255, 255)
floatButton.TextScaled = true
floatButton.Font = Enum.Font.GothamMedium
floatButton.Parent = mainFrame

local floatCorner = Instance.new("UICorner")
floatCorner.CornerRadius = UDim.new(0, 6)
floatCorner.Parent = floatButton

screenGui.Parent = playerGui

-- Variáveis simples
local isFloating = false
local savedPosition = nil
local floatConnection = nil

-- Função ultra simples para salvar
local function savePosition()
    local character = player.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        savedPosition = character.HumanoidRootPart.Position
        floatButton.BackgroundColor3 = Color3.fromRGB(0, 200, 100)
        floatButton.Text = "FLUTUAR ✓"
    end
end

-- Função ultra simples para flutuar
local function startFloating()
    if isFloating then
        -- Parar flutuação
        isFloating = false
        floatButton.BackgroundColor3 = Color3.fromRGB(0, 200, 100)
        floatButton.Text = "FLUTUAR ✓"
        
        if floatConnection then
            floatConnection:Disconnect()
        end
        
        local character = player.Character
        if character and character:FindFirstChild("HumanoidRootPart") then
            character.HumanoidRootPart.Velocity = Vector3.new(0, 0, 0)
            if character:FindFirstChild("Humanoid") then
                character.Humanoid.PlatformStand = false
            end
        end
        return
    end
    
    if not savedPosition then return end
    
    local character = player.Character
    if not character or not character:FindFirstChild("HumanoidRootPart") then return end
    
    isFloating = true
    floatButton.BackgroundColor3 = Color3.fromRGB(255, 80, 80)
    floatButton.Text = "PARAR"
    
    local humanoidRootPart = character.HumanoidRootPart
    local humanoid = character:FindFirstChild("Humanoid")
    
    if humanoid then
        humanoid.PlatformStand = true
    end
    
    -- Sistema de movimento simples e estável
    floatConnection = RunService.Heartbeat:Connect(function()
        if not isFloating or not character or not humanoidRootPart then
            if floatConnection then
                floatConnection:Disconnect()
            end
            return
        end
        
        -- Altura 4
        local target = savedPosition + Vector3.new(0, 4, 0)
        local direction = (target - humanoidRootPart.Position)
        local distance = direction.Magnitude
        
        if distance < 3 then
            startFloating() -- Para automaticamente
            return
        end
        
        -- Movimento direto e simples
        humanoidRootPart.Velocity = direction.Unit * 25
    end)
end

-- Eventos diretos
saveButton.MouseButton1Click:Connect(savePosition)
floatButton.MouseButton1Click:Connect(startFloating)

-- Sistema de arrastar simples
local dragging = false
local dragInput, dragStart, startPos

mainFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = mainFrame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

mainFrame.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement and dragging then
        dragInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart
        mainFrame.Position = UDim2.new(
            startPos.X.Scale, startPos.X.Offset + delta.X,
            startPos.Y.Scale, startPos.Y.Offset + delta.Y
        )
    end
end)

-- Limpeza automática
player.CharacterAdded:Connect(function(character)
    startFloating() -- Para qualquer flutuação ativa
end)

-- Tecla H para mostrar/ocultar
UserInputService.InputBegan:Connect(function(input)
    if input.KeyCode == Enum.KeyCode.H then
        mainFrame.Visible = not mainFrame.Visible
    end
end)

print("Edward System - Altura 4")
