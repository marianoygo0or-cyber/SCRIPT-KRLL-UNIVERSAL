-- K R L L X V13.1 (Premium Interface Azul + Pokémon + Game Logic Corrigida)
print("🔵 [1/1] Iniciando K R L L X V13.1...")

local P, R, U, T, L, M, VU = game:GetService("Players"), game:GetService("RunService"), game:GetService("UserInputService"), game:GetService("TweenService"), game:GetService("Lighting"), game:GetService("MarketplaceService"), game:GetService("VirtualUser")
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

-- CORES AZUL CLARO E POKÉMON
local TC = Color3.fromRGB(50, 170, 255)
local W = Color3.new(1, 1, 1)
local DB = Color3.fromRGB(20, 20, 20)
local POKEMON_ID = "rbxassetid://109702610166327"

local op = false
local savedMbPos = UDim2.new(0.5, -175, 0, 50)
local exName = identifyexecutor and identifyexecutor() or "Mobile"

local S = {Speed=16, Jump=50, IJ=false, Hit=false, HitboxSize=15, Aim=false, ESPp=false, Sit=false, Col=false, KB=false, AFK=true, Full=false, Warned=false, AntiLag1=false, AntiLag2=false, Noclip=false, AntiFling=false, MobileBtn=false}
local lagD1 = {}; local lagD2 = {}; local ncCache = {}; local acT = {}; local hbT = {}
local sel = nil; local isSpec = false;

local mapName = game.Name
local gameId = game.PlaceId
if gameId == 0 then gameId = game.GameId end

local pcallSuccess, gameInfo = pcall(function() return M:GetProductInfo(gameId) end)
if pcallSuccess and gameInfo and gameInfo.Name and gameInfo.Name ~= "" then mapName = gameInfo.Name end

local AI = "rbxthumb://type=Avatar&id="..lp.UserId.."&w=420&h=420"
task.wait(0.1)
-- ==========================================
-- SPLASH SCREEN COM POKÉMON
-- ==========================================
local ig = C("Frame", {Size=UDim2.fromScale(1,1), BackgroundColor3=Color3.new(0,0,0), BackgroundTransparency=1, ZIndex=10000}, sg)

local function makeFullGlow(rot, thickness)
    local f = C("Frame", {Size=UDim2.fromScale(1,1), Position=UDim2.fromScale(0,0), BackgroundColor3=TC, BackgroundTransparency=1, ZIndex=10001, BorderSizePixel=0}, ig)
    local g = Instance.new("UIGradient")
    g.Rotation = rot
    g.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 0), NumberSequenceKeypoint.new(thickness * 0.4, 0.8), NumberSequenceKeypoint.new(thickness, 1), NumberSequenceKeypoint.new(1, 1)})
    g.Parent = f
    return f
end

local gTop = makeFullGlow(90, 0.04)
local gBot = makeFullGlow(270, 0.04)

local lc = C("Frame", {Size=UDim2.fromOffset(300,120), Position=UDim2.new(0.5, 0, 1.5, 0), AnchorPoint=Vector2.new(0.5,0.5), BackgroundTransparency=1, ZIndex=10002}, ig)
local tv = C("TextLabel", {Size=UDim2.new(1,0,0,75), BackgroundTransparency=1, Text="KRLL X", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=70, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=10003}, lc)
local tv5 = C("TextLabel", {Size=UDim2.new(1,0,0,50), Position=UDim2.new(0,0,0,70), BackgroundTransparency=1, Text="V13.1", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=34, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=10003}, lc)

local pokemonImg = C("ImageLabel", {
    Size = UDim2.fromOffset(300, 300),
    Position = UDim2.new(0.75, 0, 1.5, 0),
    AnchorPoint = Vector2.new(0.5, 0.5),
    BackgroundTransparency = 1,
    Image = POKEMON_ID,
    ImageTransparency = 0,
    ScaleType = Enum.ScaleType.Fit,
    ZIndex = 10004
}, ig)
-- ==========================================
-- FPS + JOGADORES
-- ==========================================
local fpsBox = C("Frame", {Size=UDim2.fromOffset(115,50), Position=UDim2.new(1,-130,0,10), BackgroundColor3=DB, BackgroundTransparency=0.3, ZIndex=10000}, sg)
C("UICorner", {CornerRadius=UDim.new(0,10)}, fpsBox)
C("UIStroke", {Color=TC, Thickness=1, Transparency=0.5}, fpsBox)
local fpsLabel = C("TextLabel", {Size=UDim2.new(1,-10,1,0), Position=UDim2.fromOffset(10,0), BackgroundTransparency=1, Text="FPS: --\nJOGADORES: --", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=10001}, fpsBox)

local fpsDrag, fpsStart, fpsOrig = false, nil, nil
Conectar(fpsBox.InputBegan, function(i)
    if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
        fpsDrag = true; fpsStart = i.Position; fpsOrig = fpsBox.Position
    end
end)
Conectar(U.InputChanged, function(i)
    if fpsDrag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
        local delta = i.Position - fpsStart
        local cam = workspace.CurrentCamera; if not cam then return end
        local vps = cam.ViewportSize
        local scaleX, scaleY = fpsOrig.X.Scale, fpsOrig.Y.Scale
        local absX = (vps.X * scaleX) + fpsOrig.X.Offset + delta.X
        local absY = (vps.Y * scaleY) + fpsOrig.Y.Offset + delta.Y
        local sizeX, sizeY = fpsBox.AbsoluteSize.X, fpsBox.AbsoluteSize.Y
        if vps.X > sizeX then absX = math.clamp(absX, 0, vps.X - sizeX) else absX = 0 end
        if vps.Y > sizeY then absY = math.clamp(absY, 0, vps.Y - sizeY) else absY = 0 end
        fpsBox.Position = UDim2.new(scaleX, absX - (vps.X * scaleX), scaleY, absY - (vps.Y * scaleY))
    end
end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag = false end end)

local frames = 0; local lastTime = os.clock()
Conectar(R.RenderStepped, function()
    if not rodando then return end
    frames = frames + 1
    if os.clock() - lastTime >= 1 then 
        fpsLabel.Text = "FPS: "..frames.."\nJOGADORES: "..#P:GetPlayers()
        frames = 0; lastTime = os.clock() 
    end
end)

-- ==========================================
-- MENU BAR (ALINHAMENTO CORRIGIDO)
-- ==========================================
local mb = C("Frame", {Size=UDim2.fromOffset(350,20), Position=savedMbPos, BackgroundColor3=DB, BackgroundTransparency=0.4, Visible=false, ZIndex=999, ClipsDescendants=true}, sg)
C("UICorner", {CornerRadius=UDim.new(0,10)}, mb)

local shine = C("Frame", {Size=UDim2.new(0, 50, 1, 0), Position=UDim2.new(-1, 0, 0, 0), BackgroundColor3=Color3.fromRGB(220, 240, 255), BackgroundTransparency=0.5, ZIndex=998}, mb)
local shGrad = Instance.new("UIGradient")
shGrad.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(0.5, 0), NumberSequenceKeypoint.new(1, 1)})
shGrad.Parent = shine

task.spawn(function()
    while rodando and mb.Parent do
        shine.Position = UDim2.new(-1, 0, 0, 0)
        local tw = T:Create(shine, TweenInfo.new(1.5, Enum.EasingStyle.Linear), {Position = UDim2.new(1.5, 0, 0, 0)})
        tw:Play(); tw.Completed:Wait(); task.wait(2.5)
    end
end)

local mv = C("TextLabel", {
    Size = UDim2.fromOffset(50, 20),
    Position = UDim2.fromOffset(15, 0),
    BackgroundTransparency = 1,
    Text = "V13.1",
    TextColor3 = W,
    Font = Enum.Font.GothamBlack,
    TextSize = 11,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextYAlignment = Enum.TextYAlignment.Center,
    ZIndex = 1000
}, mb)

local mbl = C("TextLabel", {
    Size = UDim2.fromOffset(180, 20),
    Position = UDim2.fromOffset(85, 0),
    BackgroundTransparency = 1,
    Text = "K R L L X",
    TextColor3 = TC,
    Font = Enum.Font.GothamBlack,
    TextSize = 14,
    TextXAlignment = Enum.TextXAlignment.Center,
    TextYAlignment = Enum.TextYAlignment.Center,
    ZIndex = 1000
}, mb)

local mp = C("TextButton", {
    Size = UDim2.fromOffset(35, 20),
    Position = UDim2.fromOffset(310, 0),
    BackgroundTransparency = 1,
    Text = "≡",
    TextColor3 = TC,
    Font = Enum.Font.GothamBlack,
    TextSize = 20,
    TextXAlignment = Enum.TextXAlignment.Center,
    TextYAlignment = Enum.TextYAlignment.Center,
    AutoButtonColor = false,
    ZIndex = 1001
}, mb)

local dM, sM, oM, isDr = false, nil, nil, false
Conectar(mb.InputBegan, function(i) 
    if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then 
        local mouse = i.Position; local mpPos = mp.AbsolutePosition; local mpSize = mp.AbsoluteSize
        if mouse.X >= mpPos.X and mouse.X <= mpPos.X + mpSize.X and mouse.Y >= mpPos.Y and mouse.Y <= mpPos.Y + mpSize.Y then return end
        dM = true; isDr = false; sM = i.Position; oM = mb.Position 
    end 
end)
Conectar(U.InputChanged, function(i) 
    if dM and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then 
        local delta = i.Position - sM
        if delta.Magnitude > 5 then isDr = true end
        local cam = workspace.CurrentCamera; if not cam then return end
        local vps = cam.ViewportSize; local scaleX, scaleY = oM.X.Scale, oM.Y.Scale
        local absX = (vps.X * scaleX) + oM.X.Offset + delta.X; local absY = (vps.Y * scaleY) + oM.Y.Offset + delta.Y
        local sizeX, sizeY = mb.AbsoluteSize.X, mb.AbsoluteSize.Y
        if vps.X > sizeX then absX = math.clamp(absX, 0, vps.X - sizeX) else absX = 0 end
        if vps.Y > sizeY then absY = math.clamp(absY, 36, vps.Y - sizeY) else absY = 36 end
        mb.Position = UDim2.new(scaleX, absX - (vps.X * scaleX), scaleY, absY - (vps.Y * scaleY))
        savedMbPos = mb.Position
    end 
end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dM = false end end)
-- ==========================================
-- JANELA PRINCIPAL
-- ==========================================
local mf = C("Frame", {Size=UDim2.fromOffset(500,280), Position=UDim2.new(.5,-250,.5,-140), BackgroundColor3=DB, BackgroundTransparency=0.35, Visible=false, ClipsDescendants=true, ZIndex=10}, sg)
C("UICorner", {CornerRadius=UDim.new(0,20)}, mf)
local tb = C("Frame", {Size=UDim2.new(1,0,0,50), BackgroundTransparency=1, ZIndex=11}, mf)

local pokeIcon = C("ImageLabel", {
    Size = UDim2.fromOffset(36, 36),
    Position = UDim2.fromOffset(15, 7),
    BackgroundTransparency = 1,
    Image = POKEMON_ID,
    ImageTransparency = 0,
    ScaleType = Enum.ScaleType.Fit,
    ZIndex = 12
}, tb)

C("TextLabel", {Size=UDim2.fromOffset(150,20), Position=UDim2.fromOffset(58, 16), BackgroundTransparency=1, Text="K R L L X", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=18, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, tb)
C("TextLabel", {Size=UDim2.fromOffset(250,15), Position=UDim2.fromOffset(20, 42), BackgroundTransparency=1, Text="MAPA: "..mapName, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, TextTruncate=Enum.TextTruncate.AtEnd, ZIndex=12}, tb)
local mBtn = C("TextButton", {Size=UDim2.fromOffset(35,35), Position=UDim2.new(1,-75,0,7.5), BackgroundTransparency=1, Text="-", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=24, ZIndex=12}, tb)
local cBtn = C("TextButton", {Size=UDim2.fromOffset(35,35), Position=UDim2.new(1,-40,0,7.5), BackgroundTransparency=1, Text="X", TextColor3=TC, Font=Enum.Font.GothamBold, TextSize=22, ZIndex=12}, tb)

local sb = C("Frame", {Size=UDim2.new(0,130,1,-75), Position=UDim2.fromOffset(15,60), BackgroundColor3=DB, BackgroundTransparency=0.5, ZIndex=11}, mf)
C("UICorner", {CornerRadius=UDim.new(0,16)}, sb)
local ca = C("Frame", {Size=UDim2.new(1,-165,1,-75), Position=UDim2.fromOffset(150,60), BackgroundColor3=Color3.fromRGB(15,15,15), BackgroundTransparency=0.6, ClipsDescendants=true, ZIndex=11}, mf)
C("UICorner", {CornerRadius=UDim.new(0,16)}, ca)

local tabs, tw = {}, {}
local function Ct(t,y,isA) 
    local b = C("TextButton", {Size=UDim2.new(1,-20,0,28), Position=UDim2.fromOffset(10,y), BackgroundColor3=isA and TC or Color3.fromRGB(50,50,50), BackgroundTransparency=isA and 0 or 0.4, Text=t, TextColor3=isA and DB or W, Font=Enum.Font.GothamBlack, TextSize=13, ZIndex=13}, sb)
    C("UICorner", {CornerRadius=UDim.new(0,8)}, b)
    return b 
end
local t0,t1,t2,t3,t4,t5 = Ct("CRÉDITOS",10,true), Ct("PRINCIPAL",42,false), Ct("ESP",74,false), Ct("ANTI-CHEAT",106,false), Ct("SCRIPTS",138,false), Ct("CONFIG",170,false)
tabs = {t0,t1,t2,t3,t4,t5}
local function SetT(t) 
    for _,v in ipairs(tabs) do 
        if tw[v] then tw[v]:Cancel() end
        local a = (v==t)
        tw[v] = T:Create(v, TweenInfo.new(0.2, Enum.EasingStyle.Quart), {BackgroundColor3=a and TC or Color3.fromRGB(50,50,50), BackgroundTransparency=a and 0 or 0.4, TextColor3=a and DB or W})
        tw[v]:Play() 
    end 
end
SetT(t0)
-- ==========================================
-- HELPERS DE UI
-- ==========================================
local aS = nil
Conectar(U.InputChanged, function(i) 
    if aS and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then 
        local sx = math.clamp((i.Position.X-aS.b.AbsolutePosition.X)/aS.b.AbsoluteSize.X, 0, 1)
        aS.f.Size = UDim2.new(sx, 0, 1, 0)
        local v = math.floor(aS.m + (aS.x - aS.m) * sx)
        aS.l.Text = aS.t..": "..v
        aS.c(v) 
    end 
end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then aS=nil end end)

local function Ctg(p, t, d, y, cb, defOn) 
    local f = C("Frame", {Size=UDim2.new(1,-10,0,38), Position=UDim2.fromOffset(5,y), BackgroundTransparency=1, ZIndex=12}, p)
    C("TextLabel", {Size=UDim2.new(1,-40,0,18), BackgroundTransparency=1, Text=t, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, TextTruncate=Enum.TextTruncate.AtEnd, ZIndex=12}, f)
    C("TextLabel", {Size=UDim2.new(1,-40,0,15), Position=UDim2.fromOffset(0,16), BackgroundTransparency=1, Text=d, TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamMedium, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, TextTruncate=Enum.TextTruncate.AtEnd, ZIndex=12}, f)
    local s = C("TextButton", {Size=UDim2.fromOffset(34,16), Position=UDim2.new(1,-34,.5,-8), BackgroundColor3=Color3.fromRGB(60,60,60), BackgroundTransparency=0.2, Text="", ZIndex=13}, f)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, s)
    local c = C("Frame", {Size=UDim2.fromOffset(12,12), Position=UDim2.new(0,2,.5,-6), BackgroundColor3=W, ZIndex=14}, s)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, c)
    local o = defOn or false
    if o then s.BackgroundColor3=TC; c.Position=UDim2.new(1,-14,.5,-6) end
    cb(o)
    s.MouseButton1Click:Connect(function() 
        o = not o
        T:Create(s, TweenInfo.new(.2, Enum.EasingStyle.Quart), {BackgroundColor3=o and TC or Color3.fromRGB(60,60,60)}):Play()
        T:Create(c, TweenInfo.new(.2, Enum.EasingStyle.Quart), {Position=o and UDim2.new(1,-14,.5,-6) or UDim2.new(0,2,.5,-6)}):Play()
        cb(o) 
    end) 
end

local function Csl(p, t, y, mn, mx, df, cb) 
    local f = C("Frame", {Size=UDim2.new(1,-10,0,42), Position=UDim2.fromOffset(5,y), BackgroundTransparency=1, ZIndex=12}, p)
    local l = C("TextLabel", {Size=UDim2.new(1,0,0,15), BackgroundTransparency=1, Text=t..": "..df, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, f)
    local b = C("Frame", {Size=UDim2.new(1,0,0,12), Position=UDim2.fromOffset(0,22), BackgroundColor3=Color3.fromRGB(60,60,60), BackgroundTransparency=0.2, ZIndex=13}, f)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, b)
    local fl = C("Frame", {Size=UDim2.new((df-mn)/(mx-mn),0,1,0), BackgroundColor3=TC, ZIndex=14}, b)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, fl)
    Conectar(b.InputBegan, function(i) 
        if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then 
            aS = {b=b, f=fl, l=l, m=mn, x=mx, t=t, c=cb}
            local sx = math.clamp((i.Position.X-b.AbsolutePosition.X)/b.AbsoluteSize.X, 0, 1)
            fl.Size = UDim2.new(sx, 0, 1, 0)
            local v = math.floor(mn + (mx - mn) * sx)
            l.Text = t..": "..v
            cb(v) 
        end 
    end) 
end
-- ==========================================
-- PÁGINAS DO CONTEÚDO
-- ==========================================
local p0 = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.new(0, 0, 0, 430)}, ca)
local p1 = C("Frame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Visible=false, ZIndex=12}, ca)
local p2 = C("Frame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Visible=false, ZIndex=12}, ca)
local p3 = C("Frame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Visible=false, ZIndex=12}, ca)
local p4 = C("Frame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Visible=false, ZIndex=12}, ca)
local p5 = C("Frame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Visible=false, ZIndex=12}, ca)

-- ABA CRÉDITOS
local avBox = C("Frame", {Size=UDim2.fromOffset(80,80), Position=UDim2.fromOffset(15,15), BackgroundColor3=W, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, avBox)
C("ImageLabel", {Size=UDim2.new(1,-4,1,-4), Position=UDim2.fromOffset(2,2), BackgroundTransparency=1, Image=AI, ZIndex=14}, avBox)

local crdBox = C("Frame", {Size=UDim2.new(1,-115,0,80), Position=UDim2.fromOffset(105,15), BackgroundColor3=Color3.fromRGB(50,50,50), BackgroundTransparency=0.2, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, crdBox)
C("TextLabel", {Size=UDim2.new(1,0,0,20), Position=UDim2.fromOffset(0,8), BackgroundTransparency=1, Text="CRÉDITOS", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=14, ZIndex=14}, crdBox)
C("TextLabel", {Size=UDim2.new(1,0,0,20), Position=UDim2.fromOffset(0,32), BackgroundTransparency=1, Text="criador: YGOR", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, ZIndex=14}, crdBox)
C("TextLabel", {Size=UDim2.new(1,0,0,20), Position=UDim2.fromOffset(0,52), BackgroundTransparency=1, Text="ajudante: Vinícius", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, ZIndex=14}, crdBox)

local mapContainer = C("Frame", {Size=UDim2.new(1,-30,0,195), Position=UDim2.fromOffset(15,105), BackgroundColor3=Color3.fromRGB(50,50,50), BackgroundTransparency=0.2, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, mapContainer)
local mapPhotoBox = C("Frame", {Size=UDim2.new(1,-20,0,130), Position=UDim2.fromOffset(10,10), BackgroundTransparency=1, ClipsDescendants=true, ZIndex=14}, mapContainer)
C("UICorner", {CornerRadius=UDim.new(0,8)}, mapPhotoBox)
local loadingTxt = C("TextLabel", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Text="Carregando...", TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamBold, TextSize=12, ZIndex=14}, mapPhotoBox)
local mapImg = C("ImageLabel", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ScaleType=Enum.ScaleType.Crop, ZIndex=15}, mapPhotoBox)

task.spawn(function()
    if pcallSuccess and gameInfo and gameInfo.IconImageAssetId and gameInfo.IconImageAssetId ~= 0 then
        mapImg.Image = "rbxthumb://type=Asset&id="..gameInfo.IconImageAssetId.."&w=420&h=420"
    else
        mapImg.Image = "rbxthumb://type=GameIcon&id="..gameId.."&w=420&h=420"
    end
    task.wait(1)
    if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end
end)
task.delay(4, function() if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end end)

C("TextLabel", {Size=UDim2.new(1,-20,0,25), Position=UDim2.fromOffset(10,145), BackgroundTransparency=1, Text=mapName, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=14, TextXAlignment=Enum.TextXAlignment.Left, TextTruncate=Enum.TextTruncate.AtEnd, ZIndex=14}, mapContainer)
local jogadoresLabel = C("TextLabel", {Size=UDim2.new(1,-20,0,20), Position=UDim2.fromOffset(10,165), BackgroundTransparency=1, Text=#P:GetPlayers().." Jogadores online", TextColor3=TC, Font=Enum.Font.GothamMedium, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, mapContainer)
local function AtualizarJogadores() jogadoresLabel.Text = #P:GetPlayers().." Jogadores online" end
Conectar(P.PlayerAdded, AtualizarJogadores)
Conectar(P.PlayerRemoving, AtualizarJogadores)

local infoB = C("Frame", {Size=UDim2.fromOffset(80,100), Position=UDim2.fromOffset(15,310), BackgroundColor3=Color3.fromRGB(50,50,50), BackgroundTransparency=0.2, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, infoB)
C("TextLabel", {Size=UDim2.new(1,-8,0,20), Position=UDim2.fromOffset(4,8), BackgroundTransparency=1, Text="Nome: "..lp.Name, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=10, TextWrapped=true, ZIndex=14}, infoB)
C("TextLabel", {Size=UDim2.new(1,-8,0,20), Position=UDim2.fromOffset(4,40), BackgroundTransparency=1, Text="Mapa: "..mapName, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=10, TextWrapped=true, ZIndex=14}, infoB)
C("TextLabel", {Size=UDim2.new(1,-8,0,20), Position=UDim2.fromOffset(4,70), BackgroundTransparency=1, Text="Exec: "..exName, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=10, TextWrapped=true, ZIndex=14}, infoB)

local tmpBox = C("Frame", {Size=UDim2.new(1,-115,0,100), Position=UDim2.fromOffset(105,310), BackgroundColor3=Color3.fromRGB(50,50,50), BackgroundTransparency=0.2, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, tmpBox)
C("TextLabel", {Size=UDim2.new(1,0,0,20), Position=UDim2.fromOffset(0,15), BackgroundTransparency=1, Text="TEMPO DE CRIAÇÃO", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=12, ZIndex=14}, tmpBox)
C("TextLabel", {Size=UDim2.new(1,-10,0,40), Position=UDim2.fromOffset(5,40), BackgroundTransparency=1, Text="Esse Script foi desenvolvido em 7 ou 8 meses de muito trabalho e dedicação.", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=10, TextWrapped=true, ZIndex=14}, tmpBox)
-- ABA PRINCIPAL
local sc1 = C("ScrollingFrame", {Size=UDim2.new(1,-10,1,-10), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.fromOffset(0,570)}, p1)
Csl(sc1, "Velocidade", 0, 16, 150, 16, function(v) S.Speed=v end)
Csl(sc1, "Pulo", 50, 50, 150, 50, function(v) S.Jump=v end)
Ctg(sc1, "INFINITE JUMP", "Pule no ar", 100, function(v) S.IJ=v end)
Ctg(sc1, "HITBOX EXPANDER", "Aumenta a hitbox", 140, function(v) S.Hit=v end)
Csl(sc1, "Tamanho Hitbox", 180, 5, 50, S.HitboxSize, function(v) S.HitboxSize=v end)
Ctg(sc1, "NOCLIP", "Atravessa paredes", 235, function(v) S.Noclip=v end)
Ctg(sc1, "AIMBOT", "Trava a mira", 275, function(v) S.Aim=v end)
local btnFly = C("TextButton", {Size=UDim2.new(1,-10,0,35), Position=UDim2.fromOffset(5,320), BackgroundColor3=Color3.fromRGB(50,150,255), BackgroundTransparency=0.2, Text="ATIVAR FLY", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, ZIndex=13}, sc1)
C("UICorner", {CornerRadius=UDim.new(0,8)}, btnFly)
Conectar(btnFly.MouseButton1Click, function() pcall(function() loadstring(game:HttpGet("https://scriptblox.com/raw/Universal-Script-FLY-GUI-V3-V4-(MOBILE)-230975"))() end) end)
local bDrw = C("TextButton", {Size=UDim2.new(1,-10,0,30), Position=UDim2.fromOffset(5,365), BackgroundColor3=Color3.fromRGB(60,60,60), BackgroundTransparency=0.2, Text="VER JOGADORES ▼", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, ZIndex=12}, sc1)
C("UICorner", {CornerRadius=UDim.new(0,8)}, bDrw)
local pL = C("ScrollingFrame", {Size=UDim2.new(1,-10,0,120), Position=UDim2.fromOffset(5,400), BackgroundColor3=Color3.fromRGB(30,30,30), BackgroundTransparency=0.5, ScrollBarThickness=2, ScrollBarImageColor3=TC, CanvasSize=UDim2.fromOffset(0,0), Visible=false, ZIndex=12}, sc1)
C("UICorner", {CornerRadius=UDim.new(0,8)}, pL); C("UIListLayout", {Padding=UDim.new(0,4), SortOrder=Enum.SortOrder.LayoutOrder}, pL)
Conectar(bDrw.MouseButton1Click, function() pL.Visible = not pL.Visible end)
local bSp = C("TextButton", {Size=UDim2.new(0.31,0,0,30), Position=UDim2.fromOffset(5,530), BackgroundColor3=Color3.fromRGB(100,200,100), BackgroundTransparency=0.2, Text="ESPECTAR", TextColor3=DB, Font=Enum.Font.GothamBold, TextSize=11, ZIndex=13}, sc1)
C("UICorner", {CornerRadius=UDim.new(0,8)}, bSp)
local bTp = C("TextButton", {Size=UDim2.new(0.31,0,0,30), Position=UDim2.new(0.34,0,0,530), BackgroundColor3=TC, BackgroundTransparency=0.2, Text="TELEPORTE", TextColor3=DB, Font=Enum.Font.GothamBold, TextSize=11, ZIndex=13}, sc1)
C("UICorner", {CornerRadius=UDim.new(0,8)}, bTp)
local bSt = C("TextButton", {Size=UDim2.new(0.31,0,0,30), Position=UDim2.new(0.68,0,0,530), BackgroundColor3=Color3.fromRGB(200,50,50), BackgroundTransparency=0.2, Text="PARAR", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=11, ZIndex=13}, sc1)
C("UICorner", {CornerRadius=UDim.new(0,8)}, bSt)
-- ABA ESP
local sc2 = C("ScrollingFrame", {Size=UDim2.new(1,-10,1,-10), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, ScrollBarThickness=0, CanvasSize=UDim2.fromOffset(0,200)}, p2)
Ctg(sc2, "ESP PLAYERS", "Nome + Studs", 10, function(v) S.ESPp=v end)
local oldLight = nil
Ctg(sc2, "FULLBRIGHT", "Enxerga no escuro", 50, function(v)
    S.Full = v
    if S.Full then
        if not oldLight then oldLight = {Brightness=L.Brightness, Ambient=L.Ambient, OutdoorAmbient=L.OutdoorAmbient, FogEnd=L.FogEnd} end
        L.Brightness=3; L.Ambient=Color3.fromRGB(255,255,255); L.OutdoorAmbient=Color3.fromRGB(255,255,255); L.FogEnd=100000
    elseif oldLight then
        L.Brightness=oldLight.Brightness; L.Ambient=oldLight.Ambient; L.OutdoorAmbient=oldLight.OutdoorAmbient; L.FogEnd=oldLight.FogEnd
        oldLight = nil
    end
end)

-- ABA ANTI-CHEAT
local sc3 = C("ScrollingFrame", {Size=UDim2.new(1,-10,1,-10), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, ScrollBarThickness=0, CanvasSize=UDim2.fromOffset(0,300)}, p3)
Ctg(sc3, "ANTI SIT", "Não senta forçado", 10, function(v) S.Sit=v end)
Ctg(sc3, "ANTI COLISÃO", "Atravessa jogadores", 50, function(v) S.Col=v end)
Ctg(sc3, "SEM KNOCKBACK", "Trava velocidade", 90, function(v) S.KB=v end)
Ctg(sc3, "ANTI-AFK", "Não é kickado", 130, function(v) S.AFK=v end, true)
Ctg(sc3, "ANTI-FLING", "Não é jogado", 170, function(v) S.AntiFling=v end)
Ctg(sc3, "ANTI LAG V1", "Remove texturas", 210, function(v)
    S.AntiLag1 = v
    if S.AntiLag1 then
        task.spawn(function()
            if not rodando then return end
            for _,d in pairs(workspace:GetDescendants()) do
                if (d:IsA("Decal") or d:IsA("Texture")) and d.Transparency<1 then d.Transparency=1; table.insert(lagD1,d)
                elseif d:IsA("ParticleEmitter") or d:IsA("Trail") then if d.Enabled then d.Enabled=false; table.insert(lagD1,d) end end
            end
        end)
    else
        for _,d in ipairs(lagD1) do if d and d.Parent then if d:IsA("Decal") or d:IsA("Texture") then d.Transparency=0 else d.Enabled=true end end end
        table.clear(lagD1)
    end
end)
local oldLight2 = nil; local oldQuality = nil
Ctg(sc3, "ANTI LAG V2", "Modo Extremo", 250, function(v)
    S.AntiLag2 = v
    if S.AntiLag2 then
        if not oldLight2 then 
            oldLight2 = {GlobalShadows=L.GlobalShadows, EnvironmentDiffuseScale=L.EnvironmentDiffuseScale, EnvironmentSpecularScale=L.EnvironmentSpecularScale} 
            pcall(function() oldQuality = settings().Rendering.QualityLevel end)
        end
        L.GlobalShadows=false; L.EnvironmentDiffuseScale=0; L.EnvironmentSpecularScale=0
        pcall(function() settings().Rendering.QualityLevel = 1 end)
        task.spawn(function()
            if not rodando then return end
            for _,d in pairs(workspace:GetDescendants()) do
                if (d:IsA("Decal") or d:IsA("Texture")) and d.Transparency<1 then d.Transparency=1; table.insert(lagD2,d)
                elseif d:IsA("ParticleEmitter") or d:IsA("Trail") or d:IsA("Beam") or d:IsA("Smoke") or d:IsA("Fire") or d:IsA("Sparkles") then if d.Enabled~=false then d.Enabled=false; table.insert(lagD2,d) end end
            end
        end)
    else
        if oldLight2 then L.GlobalShadows=oldLight2.GlobalShadows; L.EnvironmentDiffuseScale=oldLight2.EnvironmentDiffuseScale; L.EnvironmentSpecularScale=oldLight2.EnvironmentSpecularScale; oldLight2=nil end
        pcall(function() settings().Rendering.QualityLevel = oldQuality or 21 end)
        for _,d in ipairs(lagD2) do if d and d.Parent then if d:IsA("Decal") or d:IsA("Texture") then d.Transparency=0 else d.Enabled=true end end end
        table.clear(lagD2)
    end
end)
-- ABA SCRIPTS
local sc4 = C("ScrollingFrame", {Size=UDim2.new(1,-10,1,-10), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.fromOffset(0,300)}, p4)
C("TextLabel", {Size=UDim2.new(1,0,0,30), BackgroundTransparency=1, Text="MENU DE SCRIPTS", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=16, ZIndex=13}, sc4)
local btnDropkick = C("TextButton", {Size=UDim2.new(1,-10,0,35), Position=UDim2.fromOffset(5,40), BackgroundColor3=Color3.fromRGB(50,50,50), BackgroundTransparency=0.2, Text="EXECUTAR DROPKICK", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, ZIndex=13}, sc4)
C("UICorner", {CornerRadius=UDim.new(0,8)}, btnDropkick)
Conectar(btnDropkick.MouseButton1Click, function() pcall(function() loadstring(game:HttpGet("https://scriptblox.com/raw/Universal-Script-Fe-DropKick-Script-165813"))() end) end)

-- ABA CONFIG
local sc5 = C("ScrollingFrame", {Size=UDim2.new(1,-10,1,-10), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.fromOffset(0,300)}, p5)
Ctg(sc5, "BOTÃO FLUTUANTE", "Transforma a barra em botão (K)", 10, function(v)
    S.MobileBtn = v
    if S.MobileBtn then
        if mb.Visible then savedMbPos = mb.Position end
        mb.Size = UDim2.fromOffset(45,45)
        local corner = mb:FindFirstChildOfClass("UICorner")
        if corner then corner.CornerRadius = UDim.new(1,0) end
        mv.Visible=false; mbl.Visible=false
        mp.Size = UDim2.new(1,0,1,0)
        mp.Position = UDim2.new(0,0,0,0)
        mp.Text = "K"
        mp.TextSize = 24
        mb.Position = UDim2.new(1, -60, 0, 60)
    else
        if mb.Visible then savedMbPos = mb.Position end
        mb.Size = UDim2.fromOffset(350,20)
        local corner = mb:FindFirstChildOfClass("UICorner")
        if corner then corner.CornerRadius = UDim.new(0,10) end
        mv.Visible=true; mbl.Visible=true
        mp.Size = UDim2.fromOffset(35,20)
        mp.Position = UDim2.fromOffset(310, 0)
        mp.Text = "≡"
        mp.TextSize = 20
        mb.Position = UDim2.new(0.5, -175, 0, 50)
    end
end)
Csl(sc5, "Transparência do Menu", 50, 0, 90, 0, function(v) mf.BackgroundTransparency = v / 100 end)
Ctg(sc5, "MOSTRAR FPS", "Liga/desliga contador", 100, function(v) fpsBox.Visible = v end, true)
-- ==========================================
-- LÓGICA DE UI
-- ==========================================
Conectar(t0.MouseButton1Click, function() SetT(t0); p0.Visible=true; p1.Visible=false; p2.Visible=false; p3.Visible=false; p4.Visible=false; p5.Visible=false end)
Conectar(t1.MouseButton1Click, function() SetT(t1); p0.Visible=false; p1.Visible=true; p2.Visible=false; p3.Visible=false; p4.Visible=false; p5.Visible=false end)
Conectar(t2.MouseButton1Click, function() SetT(t2); p0.Visible=false; p1.Visible=false; p2.Visible=true; p3.Visible=false; p4.Visible=false; p5.Visible=false end)
Conectar(t3.MouseButton1Click, function() SetT(t3); p0.Visible=false; p1.Visible=false; p2.Visible=false; p3.Visible=true; p4.Visible=false; p5.Visible=false end)
Conectar(t4.MouseButton1Click, function() SetT(t4); p0.Visible=false; p1.Visible=false; p2.Visible=false; p3.Visible=false; p4.Visible=true; p5.Visible=false end)
Conectar(t5.MouseButton1Click, function() SetT(t5); p0.Visible=false; p1.Visible=false; p2.Visible=false; p3.Visible=false; p4.Visible=false; p5.Visible=true end)

local isAnimating = false
local function TUI()
    if isAnimating then return end
    isAnimating = true
    op = not op
    if op then
        if mb.Visible then savedMbPos = mb.Position end
        mb.Visible = false
        mf.Position = UDim2.new(0.5, -250, 1.2, 0)
        mf.Visible = true
        local tw = T:Create(mf, TweenInfo.new(0.5, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, -250, 0.5, -140)})
        tw:Play()
        tw.Completed:Connect(function() isAnimating = false end)
    else
        local cT = T:Create(mf, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.new(0.5, -250, 1.2, 0)})
        cT:Play()
        cT.Completed:Connect(function()
            mf.Visible = false
            mb.Visible = true
            local targetPos = savedMbPos
            mb.Position = UDim2.new(targetPos.X.Scale, targetPos.X.Offset, targetPos.Y.Scale - 0.05, targetPos.Y.Offset)
            local tw2 = T:Create(mb, TweenInfo.new(.4, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = targetPos})
            tw2:Play()
            tw2.Completed:Connect(function() isAnimating = false end)
        end)
    end
end

Conectar(mp.MouseButton1Click, function() TUI() end)
Conectar(mBtn.MouseButton1Click, function() TUI() end)

local dr, ds2, dp = false, nil, nil
Conectar(tb.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then local pos=i.Position; if pos.X>cBtn.AbsolutePosition.X then return end; dr=true; ds2=i.Position; dp=mf.Position end end)
Conectar(U.InputChanged, function(i) if dr and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local cam=workspace.CurrentCamera; if not cam then return end; local vps=cam.ViewportSize; local scaleX,scaleY=dp.X.Scale,dp.Y.Scale; local absX=(vps.X*scaleX)+dp.X.Offset+(i.Position.X-ds2.X); local absY=(vps.Y*scaleY)+dp.Y.Offset+(i.Position.Y-ds2.Y); local sizeX,sizeY=mf.AbsoluteSize.X,mf.AbsoluteSize.Y; if vps.X>sizeX then absX=math.clamp(absX,0,vps.X-sizeX) else absX=0 end; if vps.Y>sizeY then absY=math.clamp(absY,36,vps.Y-sizeY) else absY=36 end; mf.Position=UDim2.new(scaleX,absX-(vps.X*scaleX),scaleY,absY-(vps.Y*scaleY)) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dr=false end end)

-- CONFIRM CLOSE
local cG2 = C("Frame", {Size=UDim2.fromOffset(300,180), Position=UDim2.new(.5,-150,.5,-90), BackgroundColor3=DB, BackgroundTransparency=0.1, Visible=false, ZIndex=10000}, sg)
C("UICorner", {CornerRadius=UDim.new(0,16)}, cG2); C("UIStroke", {Color=TC, Thickness=1.5}, cG2)
C("TextLabel", {Size=UDim2.new(1,-20,0,60), Position=UDim2.fromOffset(10,10), BackgroundTransparency=1, Text="FECHAR O K R L L X?", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=15, TextWrapped=true, ZIndex=10001, TextXAlignment=Enum.TextXAlignment.Center}, cG2)
C("Frame", {Size=UDim2.fromOffset(2,30), Position=UDim2.new(.5,-1,.5,5), BackgroundColor3=W, ZIndex=10001}, cG2)
local yB = C("TextButton", {Size=UDim2.fromOffset(110,35), Position=UDim2.new(0,20,1,-50), BackgroundTransparency=1, Text="SIM", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=16, ZIndex=10001}, cG2)
local nB = C("TextButton", {Size=UDim2.fromOffset(110,35), Position=UDim2.new(1,-130,1,-50), BackgroundTransparency=1, Text="NÃO", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=16, ZIndex=10001}, cG2)

Conectar(cBtn.MouseButton1Click, function() cG2.Visible=true; cG2.Position = UDim2.new(0.5, -150, 1.2, 0); T:Create(cG2, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, -150, 0.5, -90)}):Play() end)
Conectar(nB.MouseButton1Click, function() local cT = T:Create(cG2, TweenInfo.new(0.2, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.new(0.5, -150, 1.2, 0)}); cT:Play(); cT.Completed:Connect(function() cG2.Visible=false end) end)
Conectar(yB.MouseButton1Click, function() LimparConexoes(); pcall(function() if lp.Character and lp.Character:FindFirstChild("Humanoid") then lp.Character.Humanoid.WalkSpeed=16; lp.Character.Humanoid.JumpPower=50 end end); sg:Destroy() end)
-- ==========================================
-- LÓGICA DE JOGO
-- ==========================================
Conectar(bTp.MouseButton1Click, function() 
    if sel and sel.Character and lp.Character then 
        local myHrp = lp.Character:FindFirstChild("HumanoidRootPart")
        local targetHrp = sel.Character:FindFirstChild("HumanoidRootPart")
        if myHrp and targetHrp then pcall(function() lp.Character:PivotTo(targetHrp.CFrame * CFrame.new(0, 3, 0)) end) end 
    else 
        local oldText = bTp.Text; bTp.Text = "SELECIONE ALGUÉM"; task.wait(1.5); bTp.Text = oldText 
    end 
end)

Conectar(bSp.MouseButton1Click, function() if sel and sel.Character and sel.Character:FindFirstChild("Humanoid") then isSpec=true; pcall(function() workspace.CurrentCamera.CameraSubject=sel.Character.Humanoid end) end end)
Conectar(bSt.MouseButton1Click, function() isSpec=false; local hum=lp.Character and lp.Character:FindFirstChildOfClass("Humanoid"); if hum then pcall(function() workspace.CurrentCamera.CameraSubject=hum end) end end)

Conectar(U.JumpRequest, function() if S.IJ and rodando then local c=lp.Character; local h=c and c:FindFirstChildOfClass("Humanoid"); if h and h.Health>0 then h.Jump=true; h:ChangeState(Enum.HumanoidStateType.Jumping) end end end)
Conectar(lp.Idled, function() if not rodando or not S.AFK then return end; pcall(function() VU:CaptureController(); VU:ClickButton2(Vector2.new(1, 1)) end) end)

local esp = {}
local function isAlly(p) if not p or not p.Team or not lp.Team then return false end; if p.Team ~= lp.Team then return false end; local tname = p.Team.Name; if tname == "Neutral" or tname == "Neutrals" or tname == "Spectators" then return false end; return true end
Conectar(P.PlayerRemoving, function(p) if esp[p.Name] then if esp[p.Name].hl then esp[p.Name].hl:Destroy() end; if esp[p.Name].bb then esp[p.Name].bb:Destroy() end; esp[p.Name]=nil end; if sel == p then sel = nil; isSpec = false; bDrw.Text = "VER JOGADORES ▼"; local hum = lp.Character and lp.Character:FindFirstChildOfClass("Humanoid"); if hum then pcall(function() workspace.CurrentCamera.CameraSubject = hum end) end end end)

Conectar(R.Stepped, function()
    if not rodando or not S.Noclip then
        if next(ncCache) then 
            for part, original in pairs(ncCache) do 
                if part and part.Parent then part.CanCollide = original end 
            end
            table.clear(ncCache) 
        end
        return
    end
    local char = lp.Character; local hum = char and char:FindFirstChild("Humanoid")
    if char and hum and hum.Health > 0 then
        if hum.MoveDirection.Magnitude > 0 then
            for _, v in pairs(char:GetDescendants()) do 
                if v:IsA("BasePart") then 
                    if ncCache[v] == nil then ncCache[v] = v.CanCollide end
                    v.CanCollide = false 
                end 
            end
        elseif next(ncCache) then
            for part, original in pairs(ncCache) do 
                if part and part.Parent then part.CanCollide = original end 
            end
            table.clear(ncCache)
        end
    end
end)

Conectar(R.Heartbeat, function()
    if not rodando then return end
    local c = lp.Character; local h = c and c:FindFirstChild("Humanoid")
    
    if h and h.Health > 0 then
        h.WalkSpeed = S.Speed; h.UseJumpPower = true; h.JumpPower = S.Jump
        if S.Sit and h.Sit then h.Sit=false; h:ChangeState(Enum.HumanoidStateType.GettingUp); h.Jump=true end
    end
    
    if S.Col then 
        for _,p in pairs(P:GetPlayers()) do 
            if p~=lp and p.Character then 
                for _,v in pairs(p.Character:GetDescendants()) do 
                    if v:IsA("BasePart") and v.CanCollide then 
                        acT[v]=v.CanCollide; v.CanCollide=false 
                    end 
                end 
            end 
        end 
    elseif next(acT)~=nil then 
        for p,o in pairs(acT) do if p and p.Parent then p.CanCollide=o end end; table.clear(acT) 
    end

    if S.KB and c then 
        local hrp = c:FindFirstChild("HumanoidRootPart")
        if hrp then 
            local v = hrp.AssemblyLinearVelocity
            if Vector2.new(v.X,v.Z).Magnitude > math.max(S.Speed+5, 55) then 
                hrp.AssemblyLinearVelocity = Vector3.new(0, v.Y, 0) 
            end 
        end 
    end
    
    if S.AntiFling and c then 
        local hrp = c:FindFirstChild("HumanoidRootPart")
        if hrp then 
            if hrp.AssemblyAngularVelocity.Magnitude > 5 then hrp.AssemblyAngularVelocity = Vector3.new(0,0,0) end
            local v = hrp.AssemblyLinearVelocity
            if v.Magnitude > 150 then hrp.AssemblyLinearVelocity = Vector3.new(0, math.min(v.Y, 50), 0) end 
        end 
    end

    if S.Aim and not isSpec then
        local cam = workspace.CurrentCamera
        if not cam or not cam.CFrame then return end
        local fovDeg = 14
        local cosFov = math.cos(math.rad(fovDeg))
        local camLook = cam.CFrame.LookVector
        
        local function isDowned(pl)
            local ch = pl and pl.Character
            local hm = ch and ch:FindFirstChildOfClass("Humanoid")
            if not hm or hm.Health <= 0 then return true end
            if hm.PlatformStand or hm.Sit then return true end
            local st = hm:GetState()
            if st == Enum.HumanoidStateType.Dead or st == Enum.HumanoidStateType.Physics or st == Enum.HumanoidStateType.FallingDown or st == Enum.HumanoidStateType.Ragdoll then return true end
            return false
        end
        
        local function stableHeadPos(pl)
            local ch = pl and pl.Character
            local hrp = ch and ch:FindFirstChild("HumanoidRootPart")
            local head = ch and ch:FindFirstChild("Head")
            if hrp and head then return Vector3.new(hrp.Position.X, head.Position.Y, hrp.Position.Z) end
            return head and head.Position or (hrp and hrp.Position)
        end
        
        local bestHead = nil; local bestPl = nil; local bestScore = -1
        
        for _, p in pairs(P:GetPlayers()) do
            if p ~= lp and p.Character and not isAlly(p) and not isDowned(p) then
                local head = p.Character:FindFirstChild("Head")
                local sp = stableHeadPos(p)
                if head and sp and cam.CFrame then
                    local dir = (sp - cam.CFrame.Position).Unit
                    local dot = camLook:Dot(dir)
                    if dot >= cosFov then
                        local raycastParams = RaycastParams.new()
                        raycastParams.FilterDescendantsInstances = {lp.Character, p.Character}
                        raycastParams.FilterType = Enum.RaycastFilterType.Exclude
                        local hit = workspace:Raycast(cam.CFrame.Position, sp - cam.CFrame.Position, raycastParams)
                        if not hit then 
                            if dot > bestScore then 
                                bestScore = dot
                                bestHead = head
                                bestPl = p 
                            end 
                        end
                    end
                end
            end
        end
        
        if bestHead and bestPl and bestPl.Character then
            local hrp = bestPl.Character:FindFirstChild("HumanoidRootPart")
            local vel = hrp and hrp.AssemblyLinearVelocity or Vector3.new()
            local targetPos = stableHeadPos(bestPl) + (vel * 0.1)
            local dist = (targetPos - cam.CFrame.Position).Magnitude
            local lerpFactor = math.clamp(0.65 - dist / 4000, 0.35, 0.65)
            pcall(function() 
                if cam.CFrame then
                    cam.CFrame = cam.CFrame:Lerp(CFrame.lookAt(cam.CFrame.Position, targetPos), lerpFactor) 
                end
            end)
        end
    end

    if S.Hit and c then
        for _,p in pairs(P:GetPlayers()) do
            if p ~= lp and p.Character then
                local hrp = p.Character:FindFirstChild("HumanoidRootPart")
                if hrp then 
                    if not hbT[hrp] then hbT[hrp] = {Size=hrp.Size, Transparency=hrp.Transparency} end
                    hrp.Size = Vector3.new(S.HitboxSize, S.HitboxSize, S.HitboxSize)
                    hrp.Transparency = 0.5 
                end
            end
        end
    elseif next(hbT) ~= nil then 
        for hrp, o in pairs(hbT) do 
            if hrp and hrp.Parent then 
                hrp.Size = o.Size
                hrp.Transparency = o.Transparency 
            end 
        end
        table.clear(hbT) 
    end

    local myChar = lp.Character; local myHrp = myChar and myChar:FindFirstChild("HumanoidRootPart")
    for _,p in pairs(P:GetPlayers()) do
        if p ~= lp and p.Character then
            local pChar = p.Character; local ally = isAlly(p)
            if ally then 
                if esp[p.Name] then if esp[p.Name].hl then esp[p.Name].hl:Destroy() end; if esp[p.Name].bb then esp[p.Name].bb:Destroy() end; esp[p.Name]=nil end
            elseif S.ESPp then
                local head = pChar:FindFirstChild("Head")
                if not esp[p.Name] or (esp[p.Name].bb and esp[p.Name].bb.Adornee ~= head) then
                    if esp[p.Name] then if esp[p.Name].hl then esp[p.Name].hl:Destroy() end; if esp[p.Name].bb then esp[p.Name].bb:Destroy() end end
                    local hl = Instance.new("Highlight", pChar); hl.FillColor=TC; hl.OutlineColor=Color3.new(1,1,1); hl.DepthMode=Enum.HighlightDepthMode.AlwaysOnTop
                    local bb, nameLabel, distLabel
                    if head then
                        bb = Instance.new("BillboardGui"); bb.Name="KRLLX_ESP"; bb.Adornee = head; bb.Size=UDim2.fromOffset(200, 50); bb.StudsOffset=Vector3.new(0, 2.5, 0); bb.AlwaysOnTop=true; bb.MaxDistance=1000; bb.Parent=head
                        nameLabel = Instance.new("TextLabel"); nameLabel.Size=UDim2.new(1,0,0.55,0); nameLabel.BackgroundTransparency=1; nameLabel.TextColor3=W; nameLabel.Font=Enum.Font.GothamBold; nameLabel.TextSize=14; nameLabel.TextStrokeTransparency=0; nameLabel.TextStrokeColor3=Color3.new(0,0,0); nameLabel.Text=p.Name; nameLabel.Parent=bb
                        distLabel = Instance.new("TextLabel"); distLabel.Size=UDim2.new(1,0,0.45,0); distLabel.Position=UDim2.new(0,0,0.55,0); distLabel.BackgroundTransparency=1; distLabel.TextColor3=TC; distLabel.Font=Enum.Font.GothamBold; distLabel.TextSize=12; distLabel.TextStrokeTransparency=0; distLabel.TextStrokeColor3=Color3.new(0,0,0); distLabel.Text="0 studs"; distLabel.Parent=bb
                    end
                    esp[p.Name] = {hl=hl, bb=bb, nameLabel=nameLabel, distLabel=distLabel}
                end
                if esp[p.Name] and esp[p.Name].distLabel then 
                    local theirHrp = pChar:FindFirstChild("HumanoidRootPart")
                    if myHrp and theirHrp then esp[p.Name].distLabel.Text = string.format("[%d studs]", math.floor((myHrp.Position-theirHrp.Position).Magnitude)) end 
                end
            else 
                if esp[p.Name] then if esp[p.Name].hl then esp[p.Name].hl:Destroy() end; if esp[p.Name].bb then esp[p.Name].bb:Destroy() end; esp[p.Name]=nil end 
            end
        end
    end
end)

-- LOOP DA LISTA DE JOGADORES
local lastList = ""
task.spawn(function()
    while rodando and task.wait(1) do
        if sel and not sel.Parent then sel=nil; isSpec=false; bDrw.Text="VER JOGADORES ▼"; local hum=lp.Character and lp.Character:FindFirstChildOfClass("Humanoid"); if hum then pcall(function() workspace.CurrentCamera.CameraSubject=hum end) end
        elseif isSpec and sel then local sh2=sel.Character and sel.Character:FindFirstChildOfClass("Humanoid"); if sh2 and workspace.CurrentCamera.CameraSubject~=sh2 then pcall(function() workspace.CurrentCamera.CameraSubject=sh2 end) end end
        if p1.Visible and pL.Visible then
            local names={}; for _,p in pairs(P:GetPlayers()) do if p~=lp then table.insert(names,p.Name) end end
            local key = table.concat(names,",").."|"..tostring(sel and sel.Name or "")
            if key ~= lastList then
                lastList = key
                for _,ch in pairs(pL:GetChildren()) do if ch:IsA("TextButton") then ch:Destroy() end end
                local ct = 0
                for _,p in pairs(P:GetPlayers()) do
                    if p~=lp then
                        ct = ct + 1
                        local btn = C("TextButton", {Size=UDim2.new(1,-10,0,30), BackgroundColor3=(sel==p) and TC or Color3.fromRGB(50,50,50), BackgroundTransparency=(sel==p) and 0 or 0.2, Text=p.Name, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, ZIndex=13, LayoutOrder=ct}, pL)
                        C("UICorner", {CornerRadius=UDim.new(0,6)}, btn)
                        Conectar(btn.MouseButton1Click, function() if p and p.Parent then sel=p; bDrw.Text="Alvo: "..p.Name end end)
                    end
                end
                pL.CanvasSize = UDim2.new(0,0,0,ct*34)
            end
        end
    end
end)

-- ANTI-CHEAT SCAN
local scanCount = 0
task.spawn(function()
    while rodando and task.wait(5) do
        if S.Warned then break end
        scanCount = scanCount + 1
        if scanCount > 12 then S.Warned=true; break end
        local tr = false
        pcall(function()
            for _,o in pairs(workspace:GetDescendants()) do
                if o:IsA("Script") or o:IsA("LocalScript") then
                    local n = o.Name:lower()
                    if n:find("adonis") or n:find("kohls") or n:find("hdadmin") then tr=true; break end
                end
            end
        end)
        if tr then
            S.Speed = 16; S.Jump = 50
            if lp.Character and lp.Character:FindFirstChild("Humanoid") then lp.Character.Humanoid.WalkSpeed = 16; lp.Character.Humanoid.JumpPower = 50 end
            local w = C("Frame", {Size=UDim2.fromOffset(400,200), Position=UDim2.new(0.5,-200,0.5,-100), BackgroundColor3=Color3.fromRGB(200,50,50), Visible=true, ZIndex=20000}, sg)
            C("UICorner", {CornerRadius=UDim.new(0,16)}, w)
            C("TextLabel", {Size=UDim2.new(1,-20,0,40), Position=UDim2.fromOffset(10,10), BackgroundTransparency=1, Text="⚠️ ANTI-CHEAT DETECTADO ⚠️", TextColor3=Color3.new(1,1,1), Font=Enum.Font.GothamBlack, TextSize=20, ZIndex=20001}, w)
            C("TextLabel", {Size=UDim2.new(1,-40,0,80), Position=UDim2.fromOffset(20,50), BackgroundTransparency=1, Text="Speed e Jump foram DESATIVADOS por segurança.\nUse com cautela.", TextColor3=Color3.new(1,1,1), Font=Enum.Font.GothamBold, TextSize=14, TextWrapped=true, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=20001}, w)
            local bk = C("TextButton", {Size=UDim2.fromOffset(120,35), Position=UDim2.new(0.5,-60,1,-45), BackgroundColor3=Color3.fromRGB(255,255,255), Text="ENTENDI", TextColor3=Color3.fromRGB(200,50,50), Font=Enum.Font.GothamBlack, TextSize=14, ZIndex=20001}, w)
            C("UICorner", {CornerRadius=UDim.new(0,8)}, bk)
            Conectar(bk.MouseButton1Click, function() w:Destroy() end)
            S.Warned = true
        end
    end
end)

-- ==========================================
-- ANIMAÇÃO FINAL DA SPLASH
-- ==========================================
task.spawn(function()
    local splashActive = true
    local sucesso = pcall(function()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency=0.3}):Play()
        task.wait(1.5) 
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

        local tw1 = T:Create(lc, TweenInfo.new(1, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)})
        tw1:Play(); tw1.Completed:Wait(); task.wait(1.0)

        local tw2 = T:Create(lc, TweenInfo.new(1.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position=UDim2.new(0.25, 0, 0.5, 0)})
        tw2:Play(); task.wait(1.0)

        local pokeUp = T:Create(pokemonImg, TweenInfo.new(1.2, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position=UDim2.new(0.75, 0, 0.5, 0)})
        pokeUp:Play(); pokeUp.Completed:Wait()
        task.wait(2.5)

        local pokeOut = T:Create(pokemonImg, TweenInfo.new(1.0, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {Position=UDim2.new(0.75, 0, -0.5, 0)})
        pokeOut:Play(); pokeOut.Completed:Wait()
        task.wait(0.5)

        local tw3 = T:Create(lc, TweenInfo.new(1.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)})
        tw3:Play(); task.wait(1.0)

        splashActive = false; task.wait(0.1)
        local fadeOutTime = 1.5
        T:Create(gTop, TweenInfo.new(fadeOutTime), {BackgroundTransparency=1}):Play()
        T:Create(gBot, TweenInfo.new(fadeOutTime), {BackgroundTransparency=1}):Play()
        T:Create(ig, TweenInfo.new(fadeOutTime), {BackgroundTransparency=1}):Play()
        local tw4 = T:Create(lc, TweenInfo.new(fadeOutTime, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.new(0.5, 0, -0.5, 0)})
        tw4:Play(); task.wait(fadeOutTime)
        ig:Destroy()
    end)
    if not sucesso then pcall(function() ig:Destroy() end) end
    TUI()
end)

print("✅ K R L L X V13.1 Executando 100%!")
