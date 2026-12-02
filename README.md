--[[ KRLL X UI TEMPLATE V18.2 - BLOCO 1/3 ]]

local P, R, U, T = game:GetService("Players"), game:GetService("RunService"), game:GetService("UserInputService"), game:GetService("TweenService")
local L = game:GetService("Lighting")
local lp = P.LocalPlayer
local pg = lp:WaitForChild("PlayerGui")

local Conexoes = {}
local rodando = true

local function Conectar(evento, funcao)
    local conn = evento:Connect(funcao)
    table.insert(Conexoes, conn)
    return conn
end

local function LimparConexoes()
    rodando = false
    for _, conn in ipairs(Conexoes) do
        if conn and typeof(conn) == "RBXScriptConnection" then conn:Disconnect() end
    end
    Conexoes = {}
end

pcall(function()
    if pg:FindFirstChild("KRLLX_UI") then pg.KRLLX_UI:Destroy() end
    local h = gethui and gethui()
    if h and h:FindFirstChild("KRLLX_UI") then h.KRLLX_UI:Destroy() end
end)

local sg = Instance.new("ScreenGui")
sg.Name = "KRLLX_UI"; sg.IgnoreGuiInset = true; sg.ResetOnSpawn = false; sg.DisplayOrder = 999
local hui = nil
pcall(function() hui = gethui() end)
if hui and typeof(hui) == "Instance" then sg.Parent = hui else sg.Parent = pg end

local function C(c, p, f) local o = Instance.new(c); for k, v in pairs(p) do o[k] = v end; o.Parent = f; return o end

local TC = Color3.fromRGB(100, 200, 255)
local W = Color3.new(1, 1, 1)
local DB = Color3.fromRGB(20, 20, 20)

local op = false
local savedMbPos = UDim2.new(0.5, -175, 0, 50)
local POKE_ID = "rbxassetid://81020759420821"

local currentSpeed = 16
local currentJump = 50
local fullbrightAtivo = false
local fullbrightOrigSalvo = false
local lightingOrig = {}
local antiLagAtivo = false
local efeitosSalvos = {}
local noclipConn = nil
local noclipOriginal = {}
local puloInfinitoAtivo = false

local antiLagExcecoes = {
    "HackProgress", "HackEffect", "ButtonEffect", "ClickEffect",
    "ComputerEffect", "InteractionEffect", "UIEffect", "PlayerEffect",
    "RagdollEffect", "GetUpEffect", "ReviveEffect"
}

-- SPLASH
local ig=C("Frame",{Size=UDim2.fromScale(1,1),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=1,ZIndex=10000},sg)
local function makeFullGlow(rot, thickness)
    local f = C("Frame", {Size=UDim2.fromScale(1,1), Position=UDim2.fromScale(0,0), BackgroundColor3=TC, BackgroundTransparency=1, ZIndex=10001, BorderSizePixel=0}, ig)
    local g = Instance.new("UIGradient"); g.Rotation = rot; g.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 0), NumberSequenceKeypoint.new(thickness * 0.4, 0.8), NumberSequenceKeypoint.new(thickness, 1), NumberSequenceKeypoint.new(1, 1)}); g.Parent = f
    return f
end
local gTop = makeFullGlow(90, 0.04); local gBot = makeFullGlow(270, 0.04)
local lc=C("Frame",{Size=UDim2.fromOffset(300,120),Position=UDim2.new(0.5, 0, 1.5, 0),AnchorPoint=Vector2.new(0.5,0.5),BackgroundTransparency=1,ZIndex=10002},ig)
C("TextLabel",{Size=UDim2.new(1,0,0,75),BackgroundTransparency=1,Text="KRLL X",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=70,TextXAlignment=Enum.TextXAlignment.Center,ZIndex=10003},lc)
C("TextLabel",{Size=UDim2.new(1,0,0,50),Position=UDim2.new(0,0,0,70),BackgroundTransparency=1,Text="V18.2",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=45,TextXAlignment=Enum.TextXAlignment.Center,ZIndex=10003},lc)

-- FPS
local fpsBox=C("Frame",{Size=UDim2.fromOffset(115,50),Position=UDim2.new(1,-130,0,10),BackgroundColor3=DB,BackgroundTransparency=0.3,ZIndex=10000},sg)
C("UICorner",{CornerRadius=UDim.new(0,10)},fpsBox); C("UIStroke",{Color=TC, Thickness=1, Transparency=0.5}, fpsBox)
local fpsLabel = C("TextLabel",{Size=UDim2.new(1,-10,1,0),Position=UDim2.fromOffset(10,0),BackgroundTransparency=1,Text="FPS: --\nPLAYERS: --",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=10001},fpsBox)
local fpsDrag, fpsStart, fpsOrig = false, nil, nil
Conectar(fpsBox.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag = true; fpsStart = i.Position; fpsOrig = fpsBox.Position end end)
Conectar(U.InputChanged, function(i) if fpsDrag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local delta = i.Position - fpsStart; local cam = workspace.CurrentCamera; if not cam then return end; local vps = cam.ViewportSize; local scaleX, scaleY = fpsOrig.X.Scale, fpsOrig.Y.Scale; local absX = (vps.X * scaleX) + fpsOrig.X.Offset + delta.X; local absY = (vps.Y * scaleY) + fpsOrig.Y.Offset + delta.Y; local sizeX, sizeY = fpsBox.AbsoluteSize.X, fpsBox.AbsoluteSize.Y; if vps.X > sizeX then absX = math.clamp(absX, 0, vps.X - sizeX) else absX = 0 end; if vps.Y > sizeY then absY = math.clamp(absY, 0, vps.Y - sizeY) else absY = 0 end; fpsBox.Position = UDim2.new(scaleX, absX - (vps.X * scaleX), scaleY, absY - (vps.Y * scaleY)) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag = false end end)

local frames=0; local lastTime=os.clock()
Conectar(R.RenderStepped, function()
    if not rodando then return end
    frames=frames+1
    if os.clock()-lastTime>=1 then 
        fpsLabel.Text = "FPS: "..frames.."\nPLAYERS: "..#P:GetPlayers()
        frames=0; lastTime=os.clock() 
    end
end)

-- MENU BAR (com ≡)
local mb=C("Frame",{Size=UDim2.fromOffset(350,20),Position=savedMbPos,BackgroundColor3=DB,BackgroundTransparency=0.4,Visible=false,ZIndex=999,ClipsDescendants=true},sg)
C("UICorner",{CornerRadius=UDim.new(0,10)},mb)
local shine = C("Frame", {Size=UDim2.new(0, 50, 1, 0), Position=UDim2.new(-1, 0, 0, 0), BackgroundColor3=Color3.fromRGB(200, 230, 255), BackgroundTransparency=0.5, ZIndex=998}, mb)
local shGrad = Instance.new("UIGradient"); shGrad.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 1),NumberSequenceKeypoint.new(0.5, 0),NumberSequenceKeypoint.new(1, 1)}); shGrad.Parent = shine
task.spawn(function() while rodando and mb.Parent do shine.Position = UDim2.new(-1, 0, 0, 0); local tw = T:Create(shine, TweenInfo.new(1.5, Enum.EasingStyle.Linear), {Position = UDim2.new(1.5, 0, 0, 0)}); tw:Play(); tw.Completed:Wait(); task.wait(2.5) end end)
C("TextLabel",{Size=UDim2.fromOffset(50,20),Position=UDim2.fromOffset(15,0),BackgroundTransparency=1,Text="V18.2",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=11,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=1000},mb)
C("TextLabel",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Text="K R L L X",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=14,ZIndex=1000},mb)
local mp=C("TextButton",{Size=UDim2.fromOffset(40,20),Position=UDim2.new(1,-45,0,0),BackgroundTransparency=1,Text="≡",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=18,TextXAlignment=Enum.TextXAlignment.Center,TextYAlignment=Enum.TextYAlignment.Center,ZIndex=1001},mb)
local dM,sM,oM=false,nil,nil
Conectar(mb.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then local mouse = i.Position; local mpPos = mp.AbsolutePosition; local mpSize = mp.AbsoluteSize; if mouse.X >= mpPos.X and mouse.X <= mpPos.X + mpSize.X and mouse.Y >= mpPos.Y and mouse.Y <= mpPos.Y + mpSize.Y then return end; dM=true;sM=i.Position;oM=mb.Position end end)
Conectar(U.InputChanged, function(i) if dM and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local delta=i.Position-sM; local cam=workspace.CurrentCamera; if not cam then return end; local vps=cam.ViewportSize; local scaleX,scaleY=oM.X.Scale,oM.Y.Scale; local absX=(vps.X*scaleX)+oM.X.Offset+delta.X; local absY=(vps.Y*scaleY)+oM.Y.Offset+delta.Y; local sizeX,sizeY=mb.AbsoluteSize.X,mb.AbsoluteSize.Y; if vps.X>sizeX then absX=math.clamp(absX,0,vps.X-sizeX) else absX=0 end; if vps.Y>sizeY then absY=math.clamp(absY,36,vps.Y-sizeY) else absY=36 end; mb.Position=UDim2.new(scaleX,absX-(vps.X*scaleX),scaleY,absY-(vps.Y*scaleY)); savedMbPos=mb.Position end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dM=false end end)

-- PAINEL
local mf=C("Frame",{Size=UDim2.fromOffset(500,300),Position=UDim2.new(.5,-250,.5,-150),BackgroundColor3=DB,BackgroundTransparency=0.35,Visible=false,ZIndex=10},sg)
C("UICorner",{CornerRadius=UDim.new(0,20)},mf)

local tb=C("Frame",{Size=UDim2.new(1,0,0,50),BackgroundTransparency=1,ZIndex=11},mf)
pcall(function() C("ImageLabel",{Size=UDim2.fromOffset(35,35),Position=UDim2.fromOffset(8,7),BackgroundTransparency=1,Image=POKE_ID,ScaleType=Enum.ScaleType.Fit,ZIndex=12},tb) end)
C("TextLabel",{Size=UDim2.fromOffset(150,20),Position=UDim2.fromOffset(50,15),BackgroundTransparency=1,Text="K R L L X",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=18,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},tb)
C("TextLabel",{Size=UDim2.fromOffset(180,15),Position=UDim2.fromOffset(8,33),BackgroundTransparency=1,Text="FLEE THE FACILITY",TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=12},tb)
local mBtn=C("TextButton",{Size=UDim2.fromOffset(35,35),Position=UDim2.new(1,-75,0,7.5),BackgroundTransparency=1,Text="-",TextColor3=W,Font=Enum.Font.GothamBold,TextSize=24,ZIndex=12},tb)
local cBtn=C("TextButton",{Size=UDim2.fromOffset(35,35),Position=UDim2.new(1,-40,0,7.5),BackgroundTransparency=1,Text="X",TextColor3=TC,Font=Enum.Font.GothamBold,TextSize=22,ZIndex=12},tb)

local sb=C("Frame",{Size=UDim2.new(0,130,1,-75),Position=UDim2.fromOffset(15,60),BackgroundColor3=DB,BackgroundTransparency=0.5,ZIndex=11},mf)
C("UICorner",{CornerRadius=UDim.new(0,16)},sb)
local ca=C("Frame",{Size=UDim2.new(1,-165,1,-75),Position=UDim2.fromOffset(150,60),BackgroundColor3=Color3.fromRGB(15,15,15),BackgroundTransparency=0.6,ZIndex=11},mf)
C("UICorner",{CornerRadius=UDim.new(0,16)},ca)
ca.ClipsDescendants = true

-- ABAS (3 ABAS)
local tabs = {}
local tabNames = {"CREDITOS", "PRINCIPAL", "ESP"}
local tabKeys = {"creditos", "principal", "esp"}
local tabIcons = {
    creditos = "rbxassetid://108257502910949", principal = "rbxassetid://73672364355291", esp = "rbxassetid://109715023501388"
}
for i, key in ipairs(tabKeys) do
    local isActive = (i == 1)
    local btn = C("TextButton",{Size=UDim2.new(1,-20,0,30),Position=UDim2.fromOffset(10, 10 + (i-1)*34),BackgroundColor3=isActive and TC or Color3.fromRGB(50,50,50),Text="       "..tabNames[i],TextColor3=isActive and DB or W,Font=Enum.Font.GothamBlack,TextSize=12,ZIndex=13,TextXAlignment=Enum.TextXAlignment.Left},sb)
    C("UICorner",{CornerRadius=UDim.new(0,8)},btn)
    if tabIcons[key] then pcall(function() C("ImageLabel",{Size=UDim2.fromOffset(16,16),Position=UDim2.fromOffset(6,7),BackgroundTransparency=1,Image=tabIcons[key],ScaleType=Enum.ScaleType.Fit,ZIndex=14},btn) end) end
    tabs[i] = btn
end
local pages = {}
for i = 1, 3 do pages[i] = C("ScrollingFrame", {Size = UDim2.new(1,0,1,0), BackgroundTransparency = 1, Visible = (i==1), ZIndex = 12, ScrollBarThickness = 3, ScrollBarImageColor3 = TC, CanvasSize = UDim2.fromOffset(0, 500)}, ca) end
local function ChangeTab(index) 
    for i, btn in ipairs(tabs) do 
        local active = (i == index)
        T:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = active and TC or Color3.fromRGB(50,50,50), TextColor3 = active and DB or W}):Play()
        pages[i].Visible = active 
    end 
end
for i, btn in ipairs(tabs) do Conectar(btn.MouseButton1Click, function() ChangeTab(i) end) end
--[[ KRLL X UI TEMPLATE V18.2 - BLOCO 2/3 ]]

-- HELPERS
local function criarSlider(parent, posY, titulo, minV, maxV, inicial, callback)
    local frame = C("Frame", {Size = UDim2.new(1, -20, 0, 50), Position = UDim2.fromOffset(10, posY), BackgroundColor3 = Color3.fromRGB(30, 35, 45), BackgroundTransparency = 0.2, ZIndex = 13}, parent)
    C("UICorner", {CornerRadius = UDim.new(0, 8)}, frame)
    local label = C("TextLabel", {Size = UDim2.new(1, -20, 0, 20), Position = UDim2.fromOffset(10, 5), BackgroundTransparency = 1, Text = titulo .. ": " .. math.floor(inicial), TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 14, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 14}, frame)
    local track = C("Frame", {Size = UDim2.new(1, -20, 0, 12), Position = UDim2.fromOffset(10, 30), BackgroundColor3 = Color3.fromRGB(20, 25, 40), ZIndex = 14}, frame)
    C("UICorner", {CornerRadius = UDim.new(1, 0)}, track)
    local fill = C("Frame", {Size = UDim2.new((inicial - minV) / (maxV - minV), 0, 1, 0), BackgroundColor3 = TC, ZIndex = 15}, track)
    C("UICorner", {CornerRadius = UDim.new(1, 0)}, fill)
    local dragging = false
    local function updateSlider(x)
        local relX = math.clamp((x - track.AbsolutePosition.X) / track.AbsoluteSize.X, 0, 1)
        local valor = math.floor(minV + (maxV - minV) * relX)
        fill.Size = UDim2.new(relX, 0, 1, 0)
        label.Text = titulo .. ": " .. valor
        callback(valor)
    end
    Conectar(track.InputBegan, function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dragging = true; updateSlider(i.Position.X) end end)
    Conectar(U.InputChanged, function(i) if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then updateSlider(i.Position.X) end end)
    Conectar(U.InputEnded, function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dragging = false end end)
    return label
end

local function criarToggle(parent, posY, titulo, subtitulo, callback)
    local btn = C("TextButton", {Size = UDim2.new(1, -20, 0, 45), Position = UDim2.fromOffset(10, posY), BackgroundColor3 = Color3.fromRGB(45, 45, 45), BackgroundTransparency = 0.4, Text = "", ZIndex = 14}, parent)
    C("UICorner", {CornerRadius = UDim.new(0, 8)}, btn)
    C("TextLabel", {Size = UDim2.new(1, -70, 0, 20), Position = UDim2.fromOffset(10, 4), BackgroundTransparency = 1, Text = titulo, TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 15}, btn)
    if subtitulo then C("TextLabel", {Size = UDim2.new(1, -70, 0, 15), Position = UDim2.fromOffset(10, 23), BackgroundTransparency = 1, Text = subtitulo, TextColor3 = Color3.fromRGB(150,150,150), Font = Enum.Font.GothamBold, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 15}, btn) end
    local track = C("Frame", {Size = UDim2.fromOffset(36, 20), Position = UDim2.new(1, -48, 0.5, -10), BackgroundColor3 = Color3.fromRGB(80, 80, 80), ZIndex = 15}, btn)
    C("UICorner", {CornerRadius = UDim.new(1, 0)}, track)
    local knob = C("Frame", {Size = UDim2.fromOffset(16, 16), Position = UDim2.fromOffset(2, 2), BackgroundColor3 = W, ZIndex = 16}, track)
    C("UICorner", {CornerRadius = UDim.new(1, 0)}, knob)
    local ativo = false
    Conectar(btn.MouseButton1Click, function()
        ativo = not ativo
        if ativo then T:Create(track, TweenInfo.new(0.2), {BackgroundColor3 = TC}):Play(); T:Create(knob, TweenInfo.new(0.2), {Position = UDim2.fromOffset(18, 2)}):Play()
        else T:Create(track, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(80, 80, 80)}):Play(); T:Create(knob, TweenInfo.new(0.2), {Position = UDim2.fromOffset(2, 2)}):Play() end
        callback(ativo)
    end)
    return btn
end

local function getTargetPart(inst)
    if inst:IsA("Model") then return inst.PrimaryPart or inst:FindFirstChildWhichIsA("BasePart")
    elseif inst:IsA("BasePart") then return inst end
    return nil
end

-- CREDITOS
local credPage = pages[1]
local avatar = C("ImageLabel", {Size = UDim2.fromOffset(80, 80), Position = UDim2.fromOffset(10, 10), BackgroundColor3 = Color3.fromRGB(30,30,30), ZIndex = 13, Image = ""}, credPage)
C("UICorner", {CornerRadius = UDim.new(0, 8)}, avatar)
pcall(function() avatar.Image = P:GetUserThumbnailAsync(lp.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size420x420) end)

local credBox = C("Frame", {Size = UDim2.new(1, -110, 0, 80), Position = UDim2.fromOffset(100, 10), BackgroundColor3 = Color3.fromRGB(45, 45, 45), BackgroundTransparency = 0.3, ZIndex = 13}, credPage)
C("UICorner", {CornerRadius = UDim.new(0, 8)}, credBox)
C("TextLabel", {Size = UDim2.new(1, 0, 0, 20), Position = UDim2.fromOffset(0, 10), BackgroundTransparency = 1, Text = "CREDITOS", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 16, ZIndex = 14}, credBox)
C("TextLabel", {Size = UDim2.new(1, 0, 0, 16), Position = UDim2.fromOffset(0, 35), BackgroundTransparency = 1, Text = "Criador: YGOR", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 12, ZIndex = 14}, credBox)
C("TextLabel", {Size = UDim2.new(1, 0, 0, 16), Position = UDim2.fromOffset(0, 55), BackgroundTransparency = 1, Text = "Ajudante: ju", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 12, ZIndex = 14}, credBox)

local infoBox = C("Frame", {Size = UDim2.new(1, -20, 0, 130), Position = UDim2.fromOffset(10, 100), BackgroundColor3 = Color3.fromRGB(45, 45, 45), BackgroundTransparency = 0.3, ZIndex = 13}, credPage)
C("UICorner", {CornerRadius = UDim.new(0, 8)}, infoBox)
local execName = "Desconhecido"
pcall(function() execName = identifyexecutor() end)
C("TextLabel", {Size = UDim2.new(1, -20, 0, 20), Position = UDim2.fromOffset(10, 15), BackgroundTransparency = 1, Text = "Nome: " .. lp.DisplayName, TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 14, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 14}, infoBox)
C("TextLabel", {Size = UDim2.new(1, -20, 0, 20), Position = UDim2.fromOffset(10, 50), BackgroundTransparency = 1, Text = "Jogo: Flee The Facility", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 14, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 14}, infoBox)
C("TextLabel", {Size = UDim2.new(1, -20, 0, 20), Position = UDim2.fromOffset(10, 85), BackgroundTransparency = 1, Text = "Executor: " .. execName, TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 14, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 14}, infoBox)

-- PRINCIPAL
local mainPage = pages[2]
mainPage.CanvasSize = UDim2.fromOffset(0, 400)

local labelVel = criarSlider(mainPage, 10, "Velocidade", 16, 200, 16, function(v) currentSpeed = v end)
local labelPul = criarSlider(mainPage, 68, "Pulo", 50, 300, 50, function(v) currentJump = v end)

-- LOOP UNIFICADO OTIMIZADO
task.spawn(function()
    local tickCount = 0
    while rodando do
        task.wait(0.3)
        tickCount = tickCount + 1
        local char = lp.Character
        if char then
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum and hum.Health > 0 then
                local state = hum:GetState()
                if state ~= Enum.HumanoidStateType.Ragdoll and state ~= Enum.HumanoidStateType.Seated and state ~= Enum.HumanoidStateType.Dead and state ~= Enum.HumanoidStateType.Physics then
                    if math.abs(hum.WalkSpeed - currentSpeed) > 1 then hum.WalkSpeed = currentSpeed end
                    if math.abs(hum.JumpPower - currentJump) > 1 then hum.UseJumpPower = true; hum.JumpPower = currentJump end
                end
            end
        end
        if fullbrightAtivo and tickCount % 2 == 0 then
            L.Brightness = 2; L.ClockTime = 12
            L.Ambient = Color3.fromRGB(200, 200, 200)
            L.OutdoorAmbient = Color3.fromRGB(200, 200, 200)
            L.FogEnd = 100000; L.FogStart = 0
            L.GlobalShadows = false
            local atm = L:FindFirstChildOfClass("Atmosphere")
            if atm then atm.Density = 0 end
            for _, obj in ipairs(L:GetChildren()) do
                if obj:IsA("ColorCorrectionEffect") then
                    local name = obj.Name:lower()
                    if not (name:find("ui") or name:find("hack") or name:find("computer") or name:find("button") or name:find("interaction")) then
                        obj.Brightness = 0; obj.Contrast = 0; obj.TintColor = Color3.new(1, 1, 1)
                    end
                end
            end
        end
    end
end)

criarToggle(mainPage, 126, "PULO INFINITO", "Pule quantas vezes quiser no ar", function(ativo) puloInfinitoAtivo = ativo end)
Conectar(U.JumpRequest, function()
    if not puloInfinitoAtivo then return end
    local char = lp.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum and hum.Health > 0 then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
end)

criarToggle(mainPage, 181, "FULLBRIGHT", "Ve no escuro", function(ativo)
    fullbrightAtivo = ativo
    if ativo and not fullbrightOrigSalvo then
        lightingOrig = {Brightness = L.Brightness, ClockTime = L.ClockTime, Ambient = L.Ambient, OutdoorAmbient = L.OutdoorAmbient, FogEnd = L.FogEnd, FogStart = L.FogStart, GlobalShadows = L.GlobalShadows}
        fullbrightOrigSalvo = true
    elseif not ativo and fullbrightOrigSalvo then
        for k, v in pairs(lightingOrig) do pcall(function() L[k] = v end) end
        fullbrightOrigSalvo = false
    end
end)

criarToggle(mainPage, 236, "NOCLIP", "Atravessa as paredes", function(ativo)
    if noclipConn then pcall(function() noclipConn:Disconnect() end); noclipConn = nil end
    if ativo then
        noclipOriginal = {}
        noclipConn = R.Stepped:Connect(function()
            local char = lp.Character
            if char then 
                for _, v in ipairs(char:GetDescendants()) do 
                    if v:IsA("BasePart") then
                        if noclipOriginal[v] == nil then noclipOriginal[v] = v.CanCollide end
                        if v.CanCollide then v.CanCollide = false end
                    end 
                end 
            end
        end)
        table.insert(Conexoes, noclipConn)
    else
        for part, originalValue in pairs(noclipOriginal) do
            if part and part.Parent then pcall(function() part.CanCollide = originalValue end) end
        end
        noclipOriginal = {}
    end
end)

criarToggle(mainPage, 291, "ANTI-LAG", "Remove fumaca, luzes, etc.", function(ativo)
    antiLagAtivo = ativo
    if ativo then
        for _, obj in ipairs(workspace:GetDescendants()) do
            if obj:IsA("ParticleEmitter") or obj:IsA("Fire") or obj:IsA("Smoke") or obj:IsA("Sparkles") or obj:IsA("Light") then
                local isExcecao = false
                for _, exc in ipairs(antiLagExcecoes) do if obj.Name:lower():find(exc:lower()) then isExcecao = true; break end end
                local parent = obj.Parent
                while parent and parent ~= workspace do
                    if parent.Name and (parent.Name:lower():find("computer") or parent.Name:lower():find("hack") or parent.Name:lower():find("button") or parent.Name:lower():find("ui")) then isExcecao = true; break end
                    parent = parent.Parent
                end
                if not isExcecao and obj.Enabled then obj.Enabled = false; table.insert(efeitosSalvos, obj) end
            end
        end
    else
        for _, obj in ipairs(efeitosSalvos) do if obj and obj.Parent then pcall(function() obj.Enabled = true end) end end
        efeitosSalvos = {}
    end
end)

-- ESP
local espPage = pages[3]
espPage.CanvasSize = UDim2.fromOffset(0, 350)
local espConfig = { computers = false, players = false, exit = false, capsules = false }
local espAtivos = {} 
local espRunning = false
local espLastObjScan = 0

local function computadorPronto(inst)
    local screen = inst:FindFirstChild("Screen")
    if screen and screen:IsA("BasePart") then
        local c = screen.Color
        if c.G > 0.3 and c.G > c.R + 0.1 and c.G > c.B + 0.1 then return true end
    end
    return false
end

local function isBeast(char)
    if not char then return false end
    if char:FindFirstChild("Hammer") then return true end
    if char:FindFirstChild("Beast") or char:FindFirstChild("BeastPowers") then return true end
    local plr = P:GetPlayerFromCharacter(char)
    if plr then
        local status = plr:GetAttribute("Status") or plr:GetAttribute("Role") or plr:GetAttribute("RoleName")
        if status and (string.find(string.lower(tostring(status)), "beast") or string.find(string.lower(tostring(status)), "marret")) then return true end
        if plr.Team and string.find(string.lower(plr.Team.Name), "beast") then return true end
    end
    return false
end

local function criarESP(inst, cor, texto, tipo)
    if not inst or not inst.Parent then return end
    if espAtivos[inst] and espAtivos[inst].tipo == tipo then 
        if espAtivos[inst].cor ~= cor then
            espAtivos[inst].cor = cor
            espAtivos[inst].highlight.FillColor = cor
            espAtivos[inst].highlight.OutlineColor = cor
            espAtivos[inst].label.TextColor3 = cor
            espAtivos[inst].baseText = texto
        end
        return 
    end
    if espAtivos[inst] then
        pcall(function() espAtivos[inst].highlight:Destroy() end)
        pcall(function() espAtivos[inst].billboard:Destroy() end)
        espAtivos[inst] = nil
    end
    local targetPart = getTargetPart(inst)
    if not targetPart then return end
    local h = Instance.new("Highlight")
    h.FillColor = cor; h.FillTransparency = 0.5; h.OutlineColor = cor; h.OutlineTransparency = 0
    h.Adornee = inst; h.Parent = sg
    local bb = Instance.new("BillboardGui")
    bb.Size = UDim2.new(0, 150, 0, 40); bb.StudsOffset = Vector3.new(0, 2, 0)
    bb.AlwaysOnTop = true; bb.Adornee = targetPart; bb.MaxDistance = 1000; bb.Parent = targetPart
    local tl = Instance.new("TextLabel")
    tl.Size = UDim2.new(1, 0, 1, 0); tl.BackgroundTransparency = 1; tl.TextColor3 = cor
    tl.TextStrokeTransparency = 0; tl.Font = Enum.Font.GothamBlack; tl.TextSize = 14; tl.Text = texto; tl.Parent = bb
    espAtivos[inst] = {highlight = h, billboard = bb, label = tl, tipo = tipo, baseText = texto, cor = cor, targetPart = targetPart}
end

local function limparESPTipo(tipo)
    for inst, data in pairs(espAtivos) do
        if data.tipo == tipo then
            pcall(function() data.highlight:Destroy() end); pcall(function() data.billboard:Destroy() end)
            espAtivos[inst] = nil
        end
    end
end

local function limparTodosESP()
    for inst, data in pairs(espAtivos) do
        pcall(function() data.highlight:Destroy() end); pcall(function() data.billboard:Destroy() end)
        espAtivos[inst] = nil
    end
end

local function isDescendantOfMarcado(inst)
    for m in pairs(espAtivos) do if inst:IsDescendantOf(m) then return true end end
    return false
end

local function scanObjetos()
    if not (espConfig.computers or espConfig.exit or espConfig.capsules) then return end
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj.Parent and not espAtivos[obj] and not isDescendantOfMarcado(obj) then
            local n = obj.Name
            if espConfig.computers and n == "ComputerTable" then
                local pronto = computadorPronto(obj)
                local cor = pronto and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(0, 100, 255)
                criarESP(obj, cor, pronto and "PRONTO" or "", "computers")
            end
            if espConfig.exit and (n == "Exit" or n == "ExitDoor" or n == "Escape" or n == "Saida" or n == "Saída") then
                criarESP(obj, Color3.fromRGB(255, 255, 0), "", "exit")
            end
            if espConfig.capsules and (n == "Capsule" or n == "Pod" or n == "FreezePod" or n == "Contain") then
                criarESP(obj, Color3.fromRGB(173, 216, 230), "", "capsules")
            end
        end
    end
end

local function scanPlayers()
    if not espConfig.players then return end
    for _, plr in ipairs(P:GetPlayers()) do
        if plr ~= lp and plr.Character then
            local isB = isBeast(plr.Character)
            local cor = isB and Color3.fromRGB(255, 0, 0) or Color3.fromRGB(0, 255, 0)
            local txt = isB and "MARRETAO" or plr.Name
            criarESP(plr.Character, cor, txt, "players")
        end
    end
end

local function atualizarESP()
    local char = lp.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    for inst, data in pairs(espAtivos) do
        if not inst or not inst.Parent then
            pcall(function() data.highlight:Destroy() end); pcall(function() data.billboard:Destroy() end)
            espAtivos[inst] = nil
        else
            if data.tipo == "players" then
                local pChar = P:GetPlayerFromCharacter(inst)
                if pChar and pChar.Character then
                    data.targetPart = pChar.Character:FindFirstChild("HumanoidRootPart") or data.targetPart
                end
            end
            local pos = data.targetPart and data.targetPart.Position or Vector3.new()
            local dist = math.floor((hrp.Position - pos).Magnitude)
            local studsText = " [" .. dist .. " studs]"
            if data.tipo == "computers" then
                local pronto = computadorPronto(inst)
                local cor = pronto and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(0, 100, 255)
                local novoTexto = pronto and "PRONTO" or ""
                if data.baseText ~= novoTexto then
                    data.baseText = novoTexto; data.cor = cor
                    data.highlight.FillColor = cor; data.highlight.OutlineColor = cor; data.label.TextColor3 = cor
                end
            elseif data.tipo == "players" then
                local plr = P:GetPlayerFromCharacter(inst)
                if plr then
                    local isB = isBeast(inst)
                    local cor = isB and Color3.fromRGB(255, 0, 0) or Color3.fromRGB(0, 255, 0)
                    local txt = isB and "MARRETAO" or plr.Name
                    if data.baseText ~= txt then
                        data.baseText = txt; data.cor = cor
                        data.highlight.FillColor = cor; data.highlight.OutlineColor = cor; data.label.TextColor3 = cor
                    end
                end
            elseif data.tipo == "exit" then
                data.baseText = "SAIDA"
            end
            if data.baseText ~= "" then data.label.Text = data.baseText .. studsText
            else data.label.Text = studsText end
        end
    end
end

local function iniciarLoopESP()
    if espRunning then return end
    espRunning = true
    task.spawn(function()
        pcall(scanPlayers); pcall(scanObjetos)
        while espRunning and rodando do
            task.wait(0.2)
            pcall(atualizarESP)
            espLastObjScan = espLastObjScan + 0.2
            if espLastObjScan >= 2.0 then pcall(scanPlayers); pcall(scanObjetos); espLastObjScan = 0 end
            if not (espConfig.computers or espConfig.players or espConfig.exit or espConfig.capsules) then
                espRunning = false; limparTodosESP(); break
            end
        end
    end)
end

local function toggleESP(tipo, ativo)
    espConfig[tipo] = ativo
    if ativo then
        if tipo == "players" then pcall(scanPlayers) else pcall(scanObjetos) end
        iniciarLoopESP()
    else
        limparESPTipo(tipo)
    end
end

criarToggle(espPage, 10, "ESP COMPUTADORES", "Mostra os PCs no mapa", function(a) toggleESP("computers", a) end)
criarToggle(espPage, 65, "ESP PLAYERS", "Sobreviventes e Besta", function(a) toggleESP("players", a) end)
criarToggle(espPage, 120, "ESP SAIDA", "Mostra a porta de saida", function(a) toggleESP("exit", a) end)
criarToggle(espPage, 175, "ESP CAPSULAS", "Mostra as capsulas", function(a) toggleESP("capsules", a) end)
--[[ KRLL X UI TEMPLATE V18.2 - BLOCO 3/3 ]]

-- ABRIR/FECHAR
local function TUI()
    op = not op
    if op then
        T:Create(mb, TweenInfo.new(0.35, Enum.EasingStyle.Quart, Enum.EasingDirection.InOut), {
            BackgroundTransparency = 1,
            Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)
        }):Play()
        task.delay(0.35, function() if mb and mb.Parent then mb.Visible = false; mb.BackgroundTransparency = 0.4 end end)
        mf.Visible = true
        mf.Position = UDim2.new(0.5, -250, 1.2, 0)
        mf.BackgroundTransparency = 0.35
        T:Create(mf, TweenInfo.new(0.5, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, -250, 0.5, -150)}):Play()
    else
        local cT = T:Create(mf, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.5, -250, 1.2, 0)})
        cT:Play()
        cT.Completed:Connect(function()
            if mf and mf.Parent then mf.Visible = false end
            mb.Visible = true; mb.BackgroundTransparency = 1
            mb.Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)
            T:Create(mb, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = savedMbPos, BackgroundTransparency = 0.4}):Play()
        end)
    end
end

Conectar(mp.MouseButton1Click, function() TUI() end)
Conectar(mBtn.MouseButton1Click, function() TUI() end)

-- ARRASTAR
local dr,ds2,dp=false,nil,nil
Conectar(tb.InputBegan, function(i) 
    if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then 
        local pos=i.Position
        if pos.X>mBtn.AbsolutePosition.X then return end
        dr=true; ds2=i.Position; dp=Vector2.new(mf.AbsolutePosition.X, mf.AbsolutePosition.Y)
    end 
end)
Conectar(U.InputChanged, function(i) 
    if dr and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then 
        local cam=workspace.CurrentCamera; if not cam then return end
        local vps=cam.ViewportSize
        local newX = math.clamp(dp.X + (i.Position.X - ds2.X), 0, math.max(0, vps.X - mf.AbsoluteSize.X))
        local newY = math.clamp(dp.Y + (i.Position.Y - ds2.Y), 0, math.max(0, vps.Y - mf.AbsoluteSize.Y))
        mf.Position = UDim2.fromOffset(newX, newY)
    end 
end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dr=false end end)

-- FECHAR
Conectar(cBtn.MouseButton1Click, function() 
    LimparConexoes()
    if noclipConn then pcall(function() noclipConn:Disconnect() end); noclipConn = nil end
    noclipOriginal = {}
    limparTodosESP()
    efeitosSalvos = {}
    if sg and sg.Parent then sg:Destroy() end
end)

-- SPLASH
task.spawn(function()
    local splashActive = true
    pcall(function()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency=0.3}):Play(); task.wait(1.5)
        T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
        T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
        task.wait(2.0)
        task.spawn(function() 
            while rodando and ig.Parent and splashActive do 
                T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.6}):Play()
                T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.6}):Play()
                task.wait(1.5)
                if not splashActive then break end
                T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
                T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
                task.wait(1.5) 
            end 
        end)
        local tw1 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)})
        tw1:Play(); tw1.Completed:Wait(); task.wait(0.8)
        local tw2 = T:Create(lc, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.25, 0, 0.5, 0)})
        tw2:Play(); tw2.Completed:Wait(); task.wait(0.5)
        pcall(function()
            local pokeImg = C("ImageLabel", {Size = UDim2.fromOffset(280, 280), Position = UDim2.new(0.82, -140, 1.5, 0), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1, Image = POKE_ID, ScaleType = Enum.ScaleType.Fit, ZIndex = 10003}, ig)
            T:Create(pokeImg, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.82, -140, 0.5, 0)}):Play()
            task.wait(3.0)
            T:Create(pokeImg, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.82, -140, 1.5, 0)}):Play()
            task.wait(1); pokeImg:Destroy()
        end)
        local tw3 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)})
        tw3:Play(); tw3.Completed:Wait(); task.wait(1.0)
        splashActive = false; task.wait(0.1)
        T:Create(gTop, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        T:Create(gBot, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        local tw4 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.new(0.5, 0, -0.5, 0)})
        tw4:Play(); task.wait(1.2); ig:Destroy()
    end)
    if not mf.Visible then TUI() end
end)
