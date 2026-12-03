--[[ KRLL X V18.02 - BLOCO 1/3 - CORRIGIDO ]]

local P, R, U, T = game:GetService("Players"), game:GetService("RunService"), game:GetService("UserInputService"), game:GetService("TweenService")
local L = game:GetService("Lighting")
local MarketplaceService = game:GetService("MarketplaceService")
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
        pcall(function() if conn and typeof(conn) == "RBXScriptConnection" then conn:Disconnect() end end)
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
local exName = identifyexecutor and identifyexecutor() or "Mobile"
local mapName = game.Name
local gameId = game.PlaceId
if gameId == 0 then gameId = game.GameId end
local pcallSuccess, gameInfo = pcall(function() return MarketplaceService:GetProductInfo(gameId) end)
if pcallSuccess and gameInfo and gameInfo.Name and gameInfo.Name ~= "" then mapName = gameInfo.Name end
local AI = "rbxthumb://type=Avatar&id="..lp.UserId.."&w=420&h=420"
local POKE_ID = "rbxassetid://81020759420821"

local Lang = "pt"
local L_UI = {
    pt = {
        creditos = "CREDITOS", principal = "PRINCIPAL", esp = "ESP",
        vel = "Velocidade", pulo = "Pulo",
        mapa = "MAPA", tempo = "TEMPO DE CRIACAO", desc = "Esse Script foi desenvolvido em 7 ou 8 meses de muito trabalho e dedicacao.", online = "Jogadores online",
        criador = "criador: YGOR", ajudante = "ajudante: Vinicius",
        fechar_titulo = "FECHAR O K R L L X?", sim = "SIM", nao = "NAO",
        loading = "Carregando...",
        puloInf = "PULO INFINITO", puloInfSub = "Pule quantas vezes quiser no ar",
        fullbright = "FULLBRIGHT", fullbrightSub = "Ve no escuro (otimizado)",
        noclip = "NOCLIP", noclipSub = "Atravessa paredes (desativa ao deitar)",
        antiLag = "ANTI-LAG", antiLagSub = "Remove fumaca, luzes, etc.",
        espComp = "ESP COMPUTADORES", espCompSub = "Mostra os PCs no mapa",
        espPlay = "ESP PLAYERS", espPlaySub = "Sobreviventes e Besta",
        espSai = "ESP SAIDA", espSaiSub = "Mostra a porta de saida",
        espCap = "ESP CAPSULAS", espCapSub = "Mostra as capsulas",
        marretao = "MARRETAO", pronto = "PRONTO", saida = "SAIDA", studs = "studs"
    },
    en = {
        creditos = "CREDITS", principal = "MAIN", esp = "ESP",
        vel = "Speed", pulo = "Jump",
        mapa = "MAP", tempo = "CREATION TIME", desc = "This Script was developed over 7 or 8 months of hard work and dedication.", online = "Players online",
        criador = "creator: YGOR", ajudante = "helper: Vinicius",
        fechar_titulo = "CLOSE K R L L X?", sim = "YES", nao = "NO",
        loading = "Loading...",
        puloInf = "INFINITE JUMP", puloInfSub = "Jump as many times as you want in the air",
        fullbright = "FULLBRIGHT", fullbrightSub = "See in the dark (optimized)",
        noclip = "NOCLIP", noclipSub = "Walk through walls (disables when down)",
        antiLag = "ANTI-LAG", antiLagSub = "Remove smoke, lights, etc.",
        espComp = "COMPUTER ESP", espCompSub = "Shows PCs on the map",
        espPlay = "PLAYER ESP", espPlaySub = "Survivors and Beast",
        espSai = "EXIT ESP", espSaiSub = "Shows the exit door",
        espCap = "CAPSULE ESP", espCapSub = "Shows the capsules",
        marretao = "BEAST", pronto = "READY", saida = "EXIT", studs = "studs"
    }
}

local uiTexts = {}
local function getT(key) return L_UI[Lang][key] or key end

local frames=0; local lastTime=os.clock()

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
C("TextLabel",{Size=UDim2.new(1,0,0,50),Position=UDim2.new(0,0,0,70),BackgroundTransparency=1,Text="V18.02",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=45,TextXAlignment=Enum.TextXAlignment.Center,ZIndex=10003},lc)

-- FPS
local fpsBox=C("Frame",{Size=UDim2.fromOffset(115,50),Position=UDim2.new(1,-130,0,10),BackgroundColor3=DB,BackgroundTransparency=0.3,ZIndex=10000},sg)
C("UICorner",{CornerRadius=UDim.new(0,10)},fpsBox); C("UIStroke",{Color=TC, Thickness=1, Transparency=0.5}, fpsBox)
local fpsLabel = C("TextLabel",{Size=UDim2.new(1,-10,1,0),Position=UDim2.fromOffset(10,0),BackgroundTransparency=1,Text="FPS: --\nPLAYERS: --",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=10001},fpsBox)
local fpsDrag, fpsStart, fpsOrig = false, nil, nil
Conectar(fpsBox.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag = true; fpsStart = i.Position; fpsOrig = fpsBox.Position end end)
Conectar(U.InputChanged, function(i) if fpsDrag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local delta = i.Position - fpsStart; local cam = workspace.CurrentCamera; if not cam then return end; local vps = cam.ViewportSize; local scaleX, scaleY = fpsOrig.X.Scale, fpsOrig.Y.Scale; local absX = (vps.X * scaleX) + fpsOrig.X.Offset + delta.X; local absY = (vps.Y * scaleY) + fpsOrig.Y.Offset + delta.Y; local sizeX, sizeY = fpsBox.AbsoluteSize.X, fpsBox.AbsoluteSize.Y; if vps.X > sizeX then absX = math.clamp(absX, 0, vps.X - sizeX) else absX = 0 end; if vps.Y > sizeY then absY = math.clamp(absY, 0, vps.Y - sizeY) else absY = 0 end; fpsBox.Position = UDim2.new(scaleX, absX - (vps.X * scaleX), scaleY, absY - (vps.Y * scaleY)) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag = false end end)
Conectar(R.RenderStepped, function()
    if not rodando then return end
    frames=frames+1
    if os.clock()-lastTime>=1 then 
        fpsLabel.Text = "FPS: "..frames.."\nPLAYERS: "..#P:GetPlayers()
        frames=0; lastTime=os.clock() 
    end
end)

-- MENU BAR
local mb=C("Frame",{Size=UDim2.fromOffset(350,20),Position=savedMbPos,BackgroundColor3=DB,BackgroundTransparency=0.4,Visible=false,ZIndex=999,ClipsDescendants=true},sg)
C("UICorner",{CornerRadius=UDim.new(0,10)},mb)
local shine = C("Frame", {Size=UDim2.new(0, 50, 1, 0), Position=UDim2.new(-1, 0, 0, 0), BackgroundColor3=Color3.fromRGB(200, 230, 255), BackgroundTransparency=0.5, ZIndex=998}, mb)
local shGrad = Instance.new("UIGradient"); shGrad.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 1),NumberSequenceKeypoint.new(0.5, 0),NumberSequenceKeypoint.new(1, 1)}); shGrad.Parent = shine
task.spawn(function() while rodando and mb.Parent do shine.Position = UDim2.new(-1, 0, 0, 0); local tw = T:Create(shine, TweenInfo.new(1.5, Enum.EasingStyle.Linear), {Position = UDim2.new(1.5, 0, 0, 0)}); tw:Play(); tw.Completed:Wait(); task.wait(2.5) end end)
C("TextLabel",{Size=UDim2.fromOffset(50,20),Position=UDim2.fromOffset(15,0),BackgroundTransparency=1,Text="V18.02",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=11,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=1000},mb)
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
C("TextLabel",{Size=UDim2.fromOffset(150,15),Position=UDim2.fromOffset(8,33),BackgroundTransparency=1,Text="MAPA: "..mapName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=12},tb)
local mBtn=C("TextButton",{Size=UDim2.fromOffset(35,35),Position=UDim2.new(1,-75,0,7.5),BackgroundTransparency=1,Text="-",TextColor3=W,Font=Enum.Font.GothamBold,TextSize=24,ZIndex=12},tb)
local cBtn=C("TextButton",{Size=UDim2.fromOffset(35,35),Position=UDim2.new(1,-40,0,7.5),BackgroundTransparency=1,Text="X",TextColor3=TC,Font=Enum.Font.GothamBold,TextSize=22,ZIndex=12},tb)

local sb=C("Frame",{Size=UDim2.new(0,130,1,-75),Position=UDim2.fromOffset(15,60),BackgroundColor3=DB,BackgroundTransparency=0.5,ZIndex=11},mf)
C("UICorner",{CornerRadius=UDim.new(0,16)},sb)
local ca=C("Frame",{Size=UDim2.new(1,-165,1,-75),Position=UDim2.fromOffset(150,60),BackgroundColor3=Color3.fromRGB(15,15,15),BackgroundTransparency=0.6,ZIndex=11},mf)
C("UICorner",{CornerRadius=UDim.new(0,16)},ca)

-- ABAS (3 ABAS)
local tabs = {}
local tabNames = {"creditos", "principal", "esp"}
local tabIcons = {
    creditos = "rbxassetid://108257502910949",
    principal = "rbxassetid://73672364355291",
    esp = "rbxassetid://109715023501388"
}
for i, key in ipairs(tabNames) do
    local isActive = (i == 1)
    local btn = C("TextButton",{Size=UDim2.new(1,-20,0,30),Position=UDim2.fromOffset(10, 10 + (i-1)*34),BackgroundColor3=isActive and TC or Color3.fromRGB(50,50,50),Text="       "..getT(key),TextColor3=isActive and DB or W,Font=Enum.Font.GothamBlack,TextSize=12,ZIndex=13,TextXAlignment=Enum.TextXAlignment.Left},sb)
    C("UICorner",{CornerRadius=UDim.new(0,8)},btn)
    if tabIcons[key] then
        pcall(function() C("ImageLabel",{Size=UDim2.fromOffset(16,16),Position=UDim2.fromOffset(6,7),BackgroundTransparency=1,Image=tabIcons[key],ScaleType=Enum.ScaleType.Fit,ZIndex=14},btn) end)
    end
    tabs[i] = btn
    table.insert(uiTexts, {obj = btn, key = key, type = "Text"})
end

local pageCanvas = {430, 350, 250}
local pages = {}
for i = 1, 3 do
    pages[i] = C("ScrollingFrame", {
        Size = UDim2.new(1,0,1,0),
        BackgroundTransparency = 1,
        Visible = (i==1),
        ZIndex = 12,
        ScrollBarThickness = 4,
        ScrollBarImageColor3 = TC,
        CanvasSize = UDim2.fromOffset(0, pageCanvas[i])
    }, ca)
end

local function ChangeTab(index) 
    for i, btn in ipairs(tabs) do 
        local active = (i == index)
        T:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = active and TC or Color3.fromRGB(50,50,50), TextColor3 = active and DB or W}):Play()
        pages[i].Visible = active 
    end 
end
for i, btn in ipairs(tabs) do Conectar(btn.MouseButton1Click, function() ChangeTab(i) end) end

-- HELPERS
local aS=nil
Conectar(U.InputChanged, function(i) if aS and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local sx=math.clamp((i.Position.X-aS.b.AbsolutePosition.X)/aS.b.AbsoluteSize.X,0,1);aS.f.Size=UDim2.new(sx,0,1,0);local v=math.floor(aS.m+(aS.x-aS.m)*sx);aS.l.Text=getT(aS.key)..": "..v;aS.c(v) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then aS=nil end end)

local function Ctg(p,tKey,dKey,y,cb,defOn) 
    local f=C("Frame",{Size=UDim2.new(1,-10,0,45),Position=UDim2.fromOffset(5,y),BackgroundTransparency=1,ZIndex=12},p)
    local tObj = C("TextLabel",{Size=UDim2.new(1,-50,0,18),Position=UDim2.fromOffset(0,2),BackgroundTransparency=1,Text=getT(tKey),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},f)
    local dObj = C("TextLabel",{Size=UDim2.new(1,-50,0,14),Position=UDim2.fromOffset(0,20),BackgroundTransparency=1,Text=getT(dKey),TextColor3=Color3.fromRGB(150,150,150),Font=Enum.Font.GothamMedium,TextSize=9,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},f)
    table.insert(uiTexts, {obj = tObj, key = tKey, type = "Text"}); table.insert(uiTexts, {obj = dObj, key = dKey, type = "Text"})
    local s=C("TextButton",{Size=UDim2.fromOffset(40,20),Position=UDim2.new(1,-45,.5,-10),BackgroundColor3=Color3.fromRGB(60,60,60),Text="",ZIndex=13},f); C("UICorner",{CornerRadius=UDim.new(1,0)},s)
    local c=C("Frame",{Size=UDim2.fromOffset(16,16),Position=UDim2.new(0,2,.5,-8),BackgroundColor3=W,ZIndex=14},s); C("UICorner",{CornerRadius=UDim.new(1,0)},c)
    local o=defOn or false; if o then s.BackgroundColor3=TC;c.Position=UDim2.new(1,-18,.5,-8) end
    cb(o)
    Conectar(s.MouseButton1Click, function() 
        o=not o
        T:Create(s,TweenInfo.new(.2),{BackgroundColor3=o and TC or Color3.fromRGB(60,60,60)}):Play()
        T:Create(c,TweenInfo.new(.2),{Position=o and UDim2.new(1,-18,.5,-8) or UDim2.new(0,2,.5,-8)}):Play()
        cb(o) 
    end)
end

local function Csl(p,tKey,y,mn,mx,df,cb) 
    local f=C("Frame",{Size=UDim2.new(1,-10,0,50),Position=UDim2.fromOffset(5,y),BackgroundTransparency=1,ZIndex=12},p)
    local l=C("TextLabel",{Size=UDim2.new(1,0,0,15),BackgroundTransparency=1,Text=getT(tKey)..": "..df,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},f)
    table.insert(uiTexts, {obj = l, key = tKey, type = "Slider", val = df})
    local b=C("Frame",{Size=UDim2.new(1,0,0,12),Position=UDim2.fromOffset(0,25),BackgroundColor3=Color3.fromRGB(60,60,60),ZIndex=13},f); C("UICorner",{CornerRadius=UDim.new(1,0)},b)
    local fl=C("Frame",{Size=UDim2.new((df-mn)/(mx-mn),0,1,0),BackgroundColor3=TC,ZIndex=14},b); C("UICorner",{CornerRadius=UDim.new(1,0)},fl)
    Conectar(b.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then aS={b=b,f=fl,l=l,m=mn,x=mx,t=getT(tKey),c=cb,key=tKey}; local sx=math.clamp((i.Position.X-b.AbsolutePosition.X)/b.AbsoluteSize.X,0,1);fl.Size=UDim2.new(sx,0,1,0);local v=math.floor(mn+(mx-mn)*sx);l.Text=getT(tKey)..": "..v;cb(v) end end)
end

local function getTargetPart(inst)
    if inst:IsA("Model") then return inst.PrimaryPart or inst:FindFirstChildWhichIsA("BasePart")
    elseif inst:IsA("BasePart") then return inst end
    return nil
end

-- ABA CRÉDITOS
local p0 = pages[1]

local avBox=C("Frame",{Size=UDim2.fromOffset(80,80),Position=UDim2.fromOffset(15,15),BackgroundColor3=W,ZIndex=13},p0)
C("UICorner",{CornerRadius=UDim.new(0,10)},avBox)
C("ImageLabel",{Size=UDim2.new(1,-4,1,-4),Position=UDim2.fromOffset(2,2),BackgroundTransparency=1,Image=AI,ZIndex=14},avBox)

local crdBox=C("Frame",{Size=UDim2.new(1,-115,0,80),Position=UDim2.fromOffset(105,15),BackgroundColor3=Color3.fromRGB(50,50,50),BackgroundTransparency=0.2,ZIndex=13},p0)
C("UICorner",{CornerRadius=UDim.new(0,10)},crdBox)
local crdTitle = C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,8),BackgroundTransparency=1,Text=getT("creditos"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=14,ZIndex=14},crdBox); table.insert(uiTexts, {obj = crdTitle, key = "creditos", type = "Text"})
local criadorLabel = C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,32),BackgroundTransparency=1,Text=getT("criador"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,ZIndex=14},crdBox); table.insert(uiTexts, {obj = criadorLabel, key = "criador", type = "Text"})
local ajudanteLabel = C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,52),BackgroundTransparency=1,Text=getT("ajudante"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,ZIndex=14},crdBox); table.insert(uiTexts, {obj = ajudanteLabel, key = "ajudante", type = "Text"})

local mapContainer = C("Frame",{Size=UDim2.new(1,-30,0,195),Position=UDim2.fromOffset(15,105),BackgroundColor3=Color3.fromRGB(50,50,50),BackgroundTransparency=0.2,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},mapContainer)
local mapPhotoBox = C("Frame",{Size=UDim2.new(1,-20,0,130),Position=UDim2.fromOffset(10,10),BackgroundTransparency=1,ClipsDescendants=true,ZIndex=14},mapContainer); C("UICorner",{CornerRadius=UDim.new(0,8)},mapPhotoBox)
local loadingTxt = C("TextLabel",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text=getT("loadingTxt = C("TextLabel",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text=getT("loading"),TextColor3=Color3.fromRGB(150,150,150),Font=Enum.Font.GothamBold,TextSize=12,ZIndex=14},mapPhotoBox); table.insert(uiTexts, {obj = loadingTxt, key = "loading", type = "Text"})
local mapImg = C("ImageLabel",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ScaleType=Enum.ScaleType.Crop,ZIndex=15},mapPhotoBox)
task.spawn(function()
    if pcallSuccess and gameInfo and gameInfo.IconImageAssetId and gameInfo.IconImageAssetId ~= 0 then mapImg.Image = "rbxthumb://type=Asset&id="..gameInfo.IconImageAssetId.."&w=420&h=420" else mapImg.Image = "rbxthumb://type=GameIcon&id="..gameId.."&w=420&h=420" end
    task.wait(1); if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end
end)
task.delay(4, function() if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end end)
C("TextLabel",{Size=UDim2.new(1,-20,0,25),Position=UDim2.fromOffset(10,145),BackgroundTransparency=1,Text=mapName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=14,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=14},mapContainer)
local jogadoresLabel = C("TextLabel",{Size=UDim2.new(1,-20,0,20),Position=UDim2.fromOffset(10,165),BackgroundTransparency=1,Text=#P:GetPlayers().." "..getT("online"),TextColor3=TC,Font=Enum.Font.GothamMedium,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=14},mapContainer); table.insert(uiTexts, {obj = jogadoresLabel, key = "online", type = "Players"})

local infoB=C("Frame",{Size=UDim2.fromOffset(80,100),Position=UDim2.fromOffset(15,310),BackgroundColor3=Color3.fromRGB(50,50,50),BackgroundTransparency=0.2,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},infoB)
C("TextLabel",{Size=UDim2.new(1,-8,0,20),Position=UDim2.fromOffset(4,8),BackgroundTransparency=1,Text=lp.Name,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextWrapped=true,ZIndex=14},infoB)
C("TextLabel",{Size=UDim2.new(1,-8,0,20),Position=UDim2.fromOffset(4,40),BackgroundTransparency=1,Text=mapName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextWrapped=true,ZIndex=14},infoB)
C("TextLabel",{Size=UDim2.new(1,-8,0,20),Position=UDim2.fromOffset(4,70),BackgroundTransparency=1,Text=exName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextWrapped=true,ZIndex=14},infoB)

local tmpBox=C("Frame",{Size=UDim2.new(1,-115,0,100),Position=UDim2.fromOffset(105,310),BackgroundColor3=Color3.fromRGB(50,50,50),BackgroundTransparency=0.2,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},tmpBox)
local tmpTitle = C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,15),BackgroundTransparency=1,Text=getT("tempo"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=12,ZIndex=14},tmpBox); table.insert(uiTexts, {obj = tmpTitle, key = "tempo", type = "Text"})
local tmpDesc = C("TextLabel",{Size=UDim2.new(1,-10,0,40),Position=UDim2.fromOffset(5,40),BackgroundTransparency=1,Text=getT("desc"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextWrapped=true,ZIndex=14},tmpBox); table.insert(uiTexts, {obj = tmpDesc, key = "desc", type = "Text"})
--[[ KRLL X V18.02 - BLOCO 2/3 - CORRIGIDO ]]

-- ABA PRINCIPAL
local p1 = pages[2]

Csl(p1, "vel", 10, 16, 200, 16, function(v) currentSpeed = v end)
Csl(p1, "pulo", 65, 50, 300, 50, function(v) currentJump = v end)

-- LOOP OTIMIZADO (Fullbright corrigido - sem piscar)
task.spawn(function()
    local lastFullbright = 0
    while rodando do
        task.wait(0.3)
        
        -- Speed/Jump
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
        
        -- Fullbright (a cada 1 segundo, sem piscar)
        if fullbrightAtivo and os.clock() - lastFullbright >= 1.0 then
            lastFullbright = os.clock()
            
            -- Só atualiza se os valores estiverem diferentes (evita piscar)
            if L.Brightness ~= 2 then L.Brightness = 2 end
            if L.ClockTime ~= 12 then L.ClockTime = 12 end
            if L.FogEnd ~= 100000 then L.FogEnd = 100000 end
            if L.FogStart ~= 0 then L.FogStart = 0 end
            if L.GlobalShadows ~= false then L.GlobalShadows = false end
            
            local targetAmbient = Color3.fromRGB(200, 200, 200)
            if L.Ambient ~= targetAmbient then L.Ambient = targetAmbient end
            if L.OutdoorAmbient ~= targetAmbient then L.OutdoorAmbient = targetAmbient end
            
            local atm = L:FindFirstChildOfClass("Atmosphere")
            if atm and atm.Density ~= 0 then atm.Density = 0 end
            
            for _, obj in ipairs(L:GetChildren()) do
                if obj:IsA("ColorCorrectionEffect") then
                    local name = obj.Name:lower()
                    -- Filtra mais efeitos do jogo
                    if not (name:find("ui") or name:find("hack") or name:find("computer") or 
                            name:find("button") or name:find("interaction") or name:find("screen") or
                            name:find("monitor") or name:find("display")) then
                        if obj.Brightness ~= 0 then obj.Brightness = 0 end
                        if obj.Contrast ~= 0 then obj.Contrast = 0 end
                        local white = Color3.new(1, 1, 1)
                        if obj.TintColor ~= white then obj.TintColor = white end
                    end
                end
            end
        end
    end
end)

Ctg(p1, "puloInf", "puloInfSub", 120, function(ativo) puloInfinitoAtivo = ativo end, false)
Conectar(U.JumpRequest, function()
    if not puloInfinitoAtivo then return end
    local char = lp.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum and hum.Health > 0 then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
end)

Ctg(p1, "fullbright", "fullbrightSub", 170, function(ativo)
    fullbrightAtivo = ativo
    if ativo and not fullbrightOrigSalvo then
        lightingOrig = {Brightness = L.Brightness, ClockTime = L.ClockTime, Ambient = L.Ambient, OutdoorAmbient = L.OutdoorAmbient, FogEnd = L.FogEnd, FogStart = L.FogStart, GlobalShadows = L.GlobalShadows}
        fullbrightOrigSalvo = true
    elseif not ativo and fullbrightOrigSalvo then
        for k, v in pairs(lightingOrig) do pcall(function() L[k] = v end) end
        fullbrightOrigSalvo = false
    end
end, false)

-- NOCLIP INTELIGENTE (desativa durante Ragdoll/interação)
Ctg(p1, "noclip", "noclipSub", 220, function(ativo)
    if noclipConn then pcall(function() noclipConn:Disconnect() end); noclipConn = nil end
    if ativo then
        noclipOriginal = {}
        noclipConn = R.Stepped:Connect(function()
            local char = lp.Character
            if char then 
                local hum = char:FindFirstChildOfClass("Humanoid")
                
                -- Desativa noclip se estiver deitado/sentado/morto
                if hum then
                    local state = hum:GetState()
                    if state == Enum.HumanoidStateType.Ragdoll or 
                       state == Enum.HumanoidStateType.Seated or 
                       state == Enum.HumanoidStateType.Dead or
                       state == Enum.HumanoidStateType.Physics then
                        -- Restaura colisão imediatamente
                        for part, originalValue in pairs(noclipOriginal) do
                            if part and part.Parent then
                                pcall(function() part.CanCollide = originalValue end)
                            end
                        end
                        return
                    end
                end
                
                -- Aplica noclip apenas se estiver em pé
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
end, false)

Ctg(p1, "antiLag", "antiLagSub", 270, function(ativo)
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
end, false)

-- ABA ESP
local p2 = pages[3]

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
                criarESP(obj, cor, pronto and getT("pronto") or "", "computers")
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
            local txt = isB and getT("marretao") or plr.Name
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
            local studsText = " [" .. dist .. " " .. getT("studs") .. "]"
            if data.tipo == "computers" then
                local pronto = computadorPronto(inst)
                local cor = pronto and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(0, 100, 255)
                local novoTexto = pronto and getT("pronto") or ""
                if data.baseText ~= novoTexto then
                    data.baseText = novoTexto; data.cor = cor
                    data.highlight.FillColor = cor; data.highlight.OutlineColor = cor; data.label.TextColor3 = cor
                end
            elseif data.tipo == "players" then
                local plr = P:GetPlayerFromCharacter(inst)
                if plr then
                    local isB = isBeast(inst)
                    local cor = isB and Color3.fromRGB(255, 0, 0) or Color3.fromRGB(0, 255, 0)
                    local txt = isB and getT("marretao") or plr.Name
                    if data.baseText ~= txt then
                        data.baseText = txt; data.cor = cor
                        data.highlight.FillColor = cor; data.highlight.OutlineColor = cor; data.label.TextColor3 = cor
                    end
                end
            elseif data.tipo == "exit" then
                data.baseText = getT("saida")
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

Ctg(p2, "espComp", "espCompSub", 10, function(a) toggleESP("computers", a) end, false)
Ctg(p2, "espPlay", "espPlaySub", 60, function(a) toggleESP("players", a) end, false)
Ctg(p2, "espSai", "espSaiSub", 110, function(a) toggleESP("exit", a) end, false)
Ctg(p2, "espCap", "espCapSub", 160, function(a) toggleESP("capsules", a) end, false)
--[[ KRLL X V18.02 - BLOCO 3/3 - CORRIGIDO ]]

-- ABRIR/FECHAR
local function TUI()
    op = not op
    if op then
        T:Create(mb, TweenInfo.new(0.35, Enum.EasingStyle.Quart, Enum.EasingDirection.InOut), {
            BackgroundTransparency = 1,
            Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)
        }):Play()
        task.delay(0.35, function()
            if mb and mb.Parent then mb.Visible = false; mb.BackgroundTransparency = 0.4 end
        end)
        mf.Visible = true
        mf.Position = UDim2.new(0.5, -250, 1.2, 0)
        mf.BackgroundTransparency = 0.35
        T:Create(mf, TweenInfo.new(0.5, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, -250, 0.5, -150)}):Play()
    else
        local cT = T:Create(mf, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.5, -250, 1.2, 0)})
        cT:Play()
        cT.Completed:Connect(function()
            if mf and mf.Parent then mf.Visible = false end
            mb.Visible = true
            mb.BackgroundTransparency = 1
            mb.Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)
            T:Create(mb, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {
                Position = savedMbPos,
                BackgroundTransparency = 0.4
            }):Play()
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
        local cam=workspace.CurrentCamera
        if not cam then return end
        local vps=cam.ViewportSize
        local newX = dp.X + (i.Position.X - ds2.X)
        local newY = dp.Y + (i.Position.Y - ds2.Y)
        local sizeX, sizeY = mf.AbsoluteSize.X, mf.AbsoluteSize.Y
        newX = math.clamp(newX, 0, math.max(0, vps.X - sizeX))
        newY = math.clamp(newY, 0, math.max(0, vps.Y - sizeY))
        mf.Position = UDim2.fromOffset(newX, newY)
    end 
end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dr=false end end)

-- CONFIRMAÇÃO DE FECHAMENTO
local cG2=C("Frame",{Size=UDim2.fromOffset(300,180),Position=UDim2.new(.5,-150,.5,-90),BackgroundColor3=DB,BackgroundTransparency=0.1,Visible=false,ZIndex=10000},sg); C("UICorner",{CornerRadius=UDim.new(0,16)},cG2); C("UIStroke",{Color=TC,Thickness=1.5},cG2)
local fecharTitle = C("TextLabel",{Size=UDim2.new(1,-20,0,60),Position=UDim2.fromOffset(10,10),BackgroundTransparency=1,Text=getT("fechar_titulo"),TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=15,TextWrapped=true,ZIndex=10001,TextXAlignment=Enum.TextXAlignment.Center},cG2); table.insert(uiTexts, {obj = fecharTitle, key = "fechar_titulo", type = "Text"})
local yB=C("TextButton",{Size=UDim2.fromOffset(110,35),Position=UDim2.new(0,20,1,-50),BackgroundTransparency=1,Text=getT("sim"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=16,ZIndex=10001},cG2); table.insert(uiTexts, {obj = yB, key = "sim", type = "Text"})
local nB=C("TextButton",{Size=UDim2.fromOffset(110,35),Position=UDim2.new(1,-130,1,-50),BackgroundTransparency=1,Text=getT("nao"),TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=16,ZIndex=10001},cG2); table.insert(uiTexts, {obj = nB, key = "nao", type = "Text"})
Conectar(cBtn.MouseButton1Click, function() cG2.Visible=true; cG2.Position = UDim2.new(0.5, -150, 1.2, 0); T:Create(cG2, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, -150, 0.5, -90)}):Play() end)
Conectar(nB.MouseButton1Click, function() local cT = T:Create(cG2, TweenInfo.new(0.2), {Position=UDim2.new(0.5, -150, 1.2, 0)}); cT:Play(); cT.Completed:Connect(function() cG2.Visible=false end) end)
Conectar(yB.MouseButton1Click, function() 
    LimparConexoes()
    if noclipConn then pcall(function() noclipConn:Disconnect() end); noclipConn = nil end
    noclipOriginal = {}
    limparTodosESP()
    efeitosSalvos = {}
    sg:Destroy() 
end)

-- SPLASH ANIMADO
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
