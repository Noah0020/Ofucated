print("[Plantsaken] loading...")

local Players          = game:GetService("Players")
local ReplicatedStorage= game:GetService("ReplicatedStorage")
local RunService       = game:GetService("RunService")
local Debris           = game:GetService("Debris")
local Lighting         = game:GetService("Lighting")
local TweenService     = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local HttpService      = game:GetService("HttpService")

local LocalPlayer = Players.LocalPlayer
if not LocalPlayer then return end
local PlayerGui   = LocalPlayer:WaitForChild("PlayerGui")
local Camera      = workspace.CurrentCamera

local PlayersFolder = workspace:WaitForChild("Players", 10)
if not PlayersFolder then return end
local killersFolder   = PlayersFolder:WaitForChild("Killers", 10)
local survivorsFolder = PlayersFolder:WaitForChild("Survivors", 10)
if not killersFolder or not survivorsFolder then return end

local Settings = {
    AutoBlock          = false,
    GS_Enabled         = false,
    GS_StartDelay      = 0.25,
    GS_FlowDelay       = 0.12,
    GS_ConnectDelay    = 0.12,
    GS_GearDelay       = 0.10,
    GS_LockDelay       = 0.15,
    HitboxLength       = 9,
    HitboxWidth        = 6,
    HitboxHeight       = 7,
    ShowHitboxVisual   = true,
    HitboxTransparency = 0.45,
    OutlineTransparency= 0.4,
    GlobalAimbotEnabled          = false,
    GlobalAimbotMode             = "Character Lock",
    AimbotGH_Chance_FreezeChar   = false,
    AimbotGH_Chance_Delay        = 0.3,
    AimbotGH_LockDuration_Chance = 1.5,
    AimbotGH_Prediction_Chance   = 3,
    DusekkarTargetMode = "Killer",
    DusekkarPredict    = 0.5,
}

_G.AutoBlockEnabled    = _G.AutoBlockEnabled    or false
_G.BlockMode           = _G.BlockMode           or "Guest 1337"
_G.AutoBlockFilterMode = _G.AutoBlockFilterMode or "Name filter"
_G.VortexBlockRange    = _G.VortexBlockRange    or 28

KillerState = KillerState or { isKiller = false }
local function updateKillerState()
    local c = LocalPlayer and LocalPlayer.Character
    KillerState.isKiller = (c and c.Parent and c.Parent.Name == "Killers") or false
end
updateKillerState()
LocalPlayer.CharacterAdded:Connect(updateKillerState)
task.spawn(function()
    while true do
        task.wait(2)
        updateKillerState()
    end
end)

local MISC = { Fullbright = false, InfStamina = false, FOV = 120 }
local staminaThread
local MIN_FOV, MAX_FOV = 30, 120
local FOVValue, FOV_Active = 120, true

function applyFullbright()
    if not MISC.Fullbright then return end
    pcall(function()
        Lighting.Brightness, Lighting.ClockTime = 1.5, 14
        Lighting.Ambient = Color3.fromRGB(128,128,128)
        Lighting.OutdoorAmbient = Color3.fromRGB(128,128,128)
        Lighting.EnvironmentDiffuseScale = 0.5
        Lighting.EnvironmentSpecularScale = 0.5
        Lighting.FogEnd, Lighting.FogStart = 1e100, 0
        Lighting.GlobalShadows = false
        for _,e in ipairs(Lighting:GetChildren()) do
            if e:IsA("Atmosphere") or e:IsA("BloomEffect")
            or e:IsA("ColorCorrectionEffect") or e:IsA("BlurEffect")
            or e:IsA("SunRaysEffect") or e:IsA("DepthOfFieldEffect") then
                e:Destroy()
            end
        end
        local mods = ReplicatedStorage:FindFirstChild("Modules")
        local net  = mods and mods:FindFirstChild("Network")
        local rf   = net and net:FindFirstChild("RemoteFunction")
        if rf then pcall(function() rf:InvokeServer("GetCurrentLighting") end) end
    end)
end

function setFullbright(on)
    MISC.Fullbright = on
    if on then applyFullbright() end
end

-- Debounced fullbright reapply (was firing per child add without cooldown)
local _fullbrightQueued = false
Lighting.ChildAdded:Connect(function()
    if not MISC.Fullbright or _fullbrightQueued then return end
    _fullbrightQueued = true
    task.delay(1.0, function()
        _fullbrightQueued = false
        if MISC.Fullbright then applyFullbright() end
    end)
end)

function applyInfStamina()
    pcall(function()
        local sys = ReplicatedStorage:FindFirstChild("Systems")
        local chr = sys and sys:FindFirstChild("Character")
        local gm  = chr and chr:FindFirstChild("Game")
        local sp  = gm and gm:FindFirstChild("Sprinting")
        if not sp then return end
        local m = require(sp)
        if not m then return end
        if not m.DefaultsSet and type(m.Init) == "function" then
            pcall(function() m.Init() end)
        end
        m.StaminaLoss, m.StaminaGain, m.MaxStamina = 0, 999, 999
        m.StaminaLossDisabled = true
        if m.Stamina and m.Stamina < 999 then m.Stamina = 999 end
        if type(m.StaminaCap) == "number" then m.StaminaCap = 999 end
        if m.__staminaChangedEvent then
            pcall(function() m.__staminaChangedEvent:Fire() end)
        end
    end)
end

function startInfStamina()
    if staminaThread then return end
    staminaThread = task.spawn(function()
        while MISC.InfStamina do
            applyInfStamina()
            task.wait(0.3)
        end
        staminaThread = nil
    end)
end

function stopInfStamina()
    if staminaThread then
        pcall(task.cancel, staminaThread)
        staminaThread = nil
    end
end

function setInfStamina(on)
    MISC.InfStamina = on
    if on then
        applyInfStamina()
        startInfStamina()
    else
        stopInfStamina()
    end
end
LocalPlayer.CharacterAdded:Connect(function()
    task.delay(1.5, function()
        if MISC.InfStamina then
            applyInfStamina()
            if not staminaThread then startInfStamina() end
        end
    end)
end)

function applyFOV()
    if not FOV_Active then return end
    local cam = workspace.CurrentCamera
    if cam and math.abs(cam.FieldOfView - FOVValue) > 0.01 then
        pcall(function() cam.FieldOfView = FOVValue end)
    end
end
pcall(function() RunService:UnbindFromRenderStep("NS_FOV_BIND") end)
pcall(function()
    RunService:BindToRenderStep("NS_FOV_BIND", Enum.RenderPriority.Camera.Value + 1000, applyFOV)
end)
-- OPT: removed duplicate Heartbeat + RenderStepped connections; BindToRenderStep is sufficient

function hookCameraFOV(cam)
    if not cam then return end
    pcall(function()
        cam:GetPropertyChangedSignal("FieldOfView"):Connect(function()
            if FOV_Active and math.abs(cam.FieldOfView - FOVValue) > 0.01 then
                pcall(function() cam.FieldOfView = FOVValue end)
            end
        end)
    end)
end
hookCameraFOV(workspace.CurrentCamera)
workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function()
    hookCameraFOV(workspace.CurrentCamera)
    applyFOV()
end)

function setFOV(v)
    FOVValue = math.clamp(tonumber(v) or 120, MIN_FOV, MAX_FOV)
    MISC.FOV = FOVValue
    FOV_Active = true
    applyFOV()
end

function resetFOV()
    setFOV(120)
end

task.defer(applyFOV)

local LG = { enabled=false, saved={}, destroyed={}, lightSaved={}, terrainSaved={}, conn=nil }
function lgSaveProp(o, p)
    if not LG.saved[o] then LG.saved[o] = {} end
    if LG.saved[o][p] == nil then
        local ok, v = pcall(function() return o[p] end)
        if ok then LG.saved[o][p] = v end
    end
end
function lgSaveDestroy(o)
    if LG.destroyed[o] then return end
    local parent = o.Parent
    if not parent then return end
    local ok, c = pcall(function() return o:Clone() end)
    if ok and c then LG.destroyed[o] = { Clone = c, Parent = parent } end
end
function lgOpt(v)
    if not LG.enabled then return end
    if v:IsA("BasePart") then
        for _,p in ipairs({"CastShadow","Material","Reflectance","BackSurface","BottomSurface","FrontSurface","LeftSurface","RightSurface","TopSurface"}) do
            lgSaveProp(v, p)
        end
        v.CastShadow, v.Material, v.Reflectance = false, Enum.Material.Plastic, 0
        v.BackSurface, v.BottomSurface = Enum.SurfaceType.SmoothNoOutlines, Enum.SurfaceType.SmoothNoOutlines
        v.FrontSurface, v.LeftSurface  = Enum.SurfaceType.SmoothNoOutlines, Enum.SurfaceType.SmoothNoOutlines
        v.RightSurface, v.TopSurface   = Enum.SurfaceType.SmoothNoOutlines, Enum.SurfaceType.SmoothNoOutlines
    elseif v:IsA("Decal") then
        lgSaveProp(v,"Transparency"); lgSaveProp(v,"Texture")
        v.Transparency, v.Texture = 1, ""
    elseif v:IsA("ParticleEmitter") or v:IsA("Trail") then
        lgSaveProp(v,"Lifetime"); v.Lifetime = NumberRange.new(0)
    elseif v:IsA("ForceField") or v:IsA("Sparkles") or v:IsA("Smoke") or v:IsA("Fire") or v:IsA("Beam") then
        lgSaveDestroy(v); v:Destroy()
    end
end
function EnableLG()
    if LG.enabled then return end
    LG.enabled = true
    local T = workspace:FindFirstChildWhichIsA("Terrain")
    if T then
        LG.terrainSaved = { WaterWaveSize=T.WaterWaveSize, WaterWaveSpeed=T.WaterWaveSpeed, WaterReflectance=T.WaterReflectance, WaterTransparency=T.WaterTransparency }
        T.WaterWaveSize, T.WaterWaveSpeed, T.WaterReflectance, T.WaterTransparency = 0, 0, 0, 1
    end
    LG.lightSaved = { GlobalShadows=Lighting.GlobalShadows, FogEnd=Lighting.FogEnd, FogStart=Lighting.FogStart }
    Lighting.GlobalShadows, Lighting.FogEnd, Lighting.FogStart = false, 9e9, 9e9
    pcall(function() settings().Rendering.QualityLevel = 1 end)
    for _,v in pairs(workspace:GetDescendants()) do pcall(lgOpt, v) end
    for _,v in pairs(Lighting:GetDescendants()) do
        if v:IsA("PostEffect") then lgSaveProp(v,"Enabled"); v.Enabled = false end
    end
    LG.conn = workspace.DescendantAdded:Connect(function(v)
        if not LG.enabled then return end
        task.defer(function() pcall(lgOpt, v) end)
    end)
end
function DisableLG()
    if not LG.enabled then return end
    LG.enabled = false
    if LG.conn then LG.conn:Disconnect(); LG.conn = nil end
    for o, props in pairs(LG.saved) do
        if o and o.Parent then
            for p, v in pairs(props) do pcall(function() o[p] = v end) end
        end
    end
    for _, d in pairs(LG.destroyed) do
        if d.Clone and d.Parent and d.Parent.Parent then
            pcall(function() d.Clone.Parent = d.Parent end)
        end
    end
    local T = workspace:FindFirstChildWhichIsA("Terrain")
    if T then for k, v in pairs(LG.terrainSaved) do pcall(function() T[k] = v end) end end
    for k, v in pairs(LG.lightSaved) do pcall(function() Lighting[k] = v end) end
    table.clear(LG.saved); table.clear(LG.destroyed)
    table.clear(LG.terrainSaved); table.clear(LG.lightSaved)
end

local cachedRemote
function getRemote()
    if cachedRemote and cachedRemote.Parent then return cachedRemote end
    local ok, r = pcall(function()
        return ReplicatedStorage:WaitForChild("Modules",10)
            :WaitForChild("Network",5)
            :WaitForChild("Network",5)
            :WaitForChild("RemoteEvent",5)
    end)
    if ok and r then cachedRemote = r; return r end
    local ok2, r2 = pcall(function() return ReplicatedStorage.Modules.Network.Network.RemoteEvent end)
    if ok2 and r2 then cachedRemote = r2; return r2 end
    return nil
end
task.spawn(function()
    pcall(getRemote)
end)

local LP = LocalPlayer
function IsPlayerKiller()
    local c = LP and LP.Character
    if c and c.Parent and c.Parent.Name == "Killers" then return true end
    return KillerState and KillerState.isKiller == true
end

_G.BlockAbilityNames = {
    "PERFORATING","LACERATE","EVISCERATE","CARVING SLASH",
    "STAB","TAG","SLASH","ENRAGED SLASH",
    "Slash","Tag","Stab","Carving Slash","Eviscerate","Lacerate",
    "M1","Basic","Swing","Attack",
}

function normalizeName(s)
    if type(s) ~= "string" then return "" end
    s = s:gsub("(%l)(%u)","%1 %2")
    s = s:gsub("(%u+)(%u%l)","%1 %2")
    s = s:lower()
    s = s:gsub("[^%w]+"," ")
    s = s:gsub("%s+"," "):gsub("^%s+",""):gsub("%s+$","")
    return s
end

local BLOCK_NAME_PATTERNS = {}
do
    local seen = {}
    for _, n in ipairs(_G.BlockAbilityNames) do
        local nn = normalizeName(n)
        if nn ~= "" and not seen[nn] then
            seen[nn] = true
            table.insert(BLOCK_NAME_PATTERNS, " " .. nn .. " ")
        end
    end
end

function nameMatchesBlock(raw)
    if type(raw) ~= "string" or raw == "" then return false end
    local l = " " .. normalizeName(raw) .. " "
    for _, pat in ipairs(BLOCK_NAME_PATTERNS) do
        if string.find(l, pat, 1, true) then return true end
    end
    return false
end

function idKey(v)
    if v == nil then return nil end
    return tostring(v):match("%d+")
end

local BLOCK_ANIM_IDS, BLOCK_SOUND_IDS = {}, {}

function extractIds(v, out)
    out = out or {}
    local function walk(x, depth)
        depth = depth or 0
        if depth > 8 or x == nil then return end
        local t = type(x)
        if t == "number" or t == "string" then
            local k = idKey(x); if k then out[k] = true end
        elseif t == "table" then
            if x.AnimationId ~= nil then local k = idKey(x.AnimationId); if k then out[k] = true end end
            if x.SoundId ~= nil then local k = idKey(x.SoundId); if k then out[k] = true end end
            if x.Id ~= nil then local k = idKey(x.Id); if k then out[k] = true end end
            for _,child in pairs(x) do walk(child, depth + 1) end
        elseif typeof(x) == "Instance" then
            if x:IsA("Animation") then local k = idKey(x.AnimationId); if k then out[k] = true end
            elseif x:IsA("Sound") then local k = idKey(x.SoundId); if k then out[k] = true end end
        end
    end
    walk(v, 0)
    return out
end

function collectNamedAssets(container, out)
    if type(container) ~= "table" then return end
    for key, value in pairs(container) do
        if type(key) == "string" and nameMatchesBlock(key) then
            extractIds(value, out)
        elseif type(value) == "table" then
            local entryName = value.Name or value.AnimationName or value.AbilityName or value.SoundName
            if type(entryName) == "string" and nameMatchesBlock(entryName) then
                extractIds(value, out)
            elseif type(key) == "number" then
                extractIds(value, out)
            end
        elseif type(key) == "number" then
            extractIds(value, out)
        end
    end
end

function collectBlockAssets(cfg)
    if type(cfg) ~= "table" then return end
    if type(cfg.Animations) == "table" then collectNamedAssets(cfg.Animations, BLOCK_ANIM_IDS) end
    for _,field in ipairs({"M1","M1s","BasicAttack","BasicAttacks","Melee"}) do
        if cfg[field] ~= nil then extractIds(cfg[field], BLOCK_ANIM_IDS) end
    end
    for _,field in ipairs({"Sounds","Sound","SFX","Sfx","SoundEffects","SoundIds"}) do
        if type(cfg[field]) == "table" then collectNamedAssets(cfg[field], BLOCK_SOUND_IDS) end
    end
end

-- OPT: cache required modules so 20s rescan is cheap
local _requiredCache = setmetatable({}, { __mode = "k" })
function loadModuleAssets(mod)
    if not mod or not mod:IsA("ModuleScript") then return end
    if _requiredCache[mod] then return end
    _requiredCache[mod] = true
    task.spawn(function()
        local ok, data = pcall(require, mod)
        if ok and type(data) == "table" then collectBlockAssets(data) end
    end)
end

function scanFolderDeep(folder)
    if not folder then return end
    for _, cfgName in ipairs({"Config","Behavior","Abilities","Stats"}) do
        local mod = folder:FindFirstChild(cfgName)
        if mod then loadModuleAssets(mod) end
    end
    for _, child in ipairs(folder:GetChildren()) do
        if child:IsA("Folder") or child:IsA("Model") then
            scanFolderDeep(child)
        elseif child:IsA("ModuleScript") then
            local n = child.Name
            if n == "Config" or n == "Behavior" or n == "Abilities" or n == "Stats" then
                loadModuleAssets(child)
            end
        end
    end
end

function scanAllKillerAssets()
    local assets = ReplicatedStorage:FindFirstChild("Assets"); if not assets then return end
    local killers = assets:FindFirstChild("Killers")
    if killers then
        for _, child in ipairs(killers:GetChildren()) do
            if child:IsA("ModuleScript") then loadModuleAssets(child)
            elseif child:IsA("Folder") or child:IsA("Model") then scanFolderDeep(child) end
        end
    end
    local skins = assets:FindFirstChild("Skins")
    local sk = skins and skins:FindFirstChild("Killers")
    if sk then
        for _, base in ipairs(sk:GetChildren()) do
            if base:IsA("Folder") or base:IsA("Model") then scanFolderDeep(base) end
        end
    end
end

scanAllKillerAssets()
task.spawn(function()
    while true do
        task.wait(20)
        if _G.AutoBlockEnabled then pcall(scanAllKillerAssets) end
    end
end)

function blockDistanceOK(killer)
    local char = LP and LP.Character
    local my = char and char:FindFirstChild("HumanoidRootPart")
    local kr = killer and killer:FindFirstChild("HumanoidRootPart")
    if not my or not kr then return false end
    return (kr.Position - my.Position).Magnitude <= (_G.VortexBlockRange or 28)
end

local lastGlobalBlock = 0
local GLOBAL_BLOCK_COOLDOWN = 0.45
function fireBlockOnce()
    local now = os.clock()
    if now - lastGlobalBlock < GLOBAL_BLOCK_COOLDOWN then return false end
    local rem = getRemote(); if not rem then return false end
    local payload
    if _G.BlockMode == "007n7" then
        payload = string.char(3, 5, 0, 0, 0) .. "Clone"
    else
        payload = string.char(3, 5, 0, 0, 0) .. "Block"
    end
    local ok = pcall(function()
        rem:FireServer("UseActorAbility", { buffer.fromstring(payload) })
    end)
    if ok then lastGlobalBlock = now end
    return ok
end

local NS_KILLER_HITBOX = {
    ["CoolKid"]   = { dura=0.35, life=0.12, width=6, length=8,  height=7 },
    ["Slasher"]   = { dura=0.45, life=0.12, width=6, length=9,  height=7 },
    ["1x1x1x1"]   = { dura=0.50, life=0.12, width=6, length=9,  height=7 },
    ["JohnDoe"]   = { dura=0.50, life=0.12, width=6, length=9,  height=7 },
    ["John Doe"]  = { dura=0.50, life=0.12, width=6, length=9,  height=7 },
    ["Nosferatu"] = { dura=0.48, life=0.12, width=6, length=9,  height=7 },
    ["Sixer"]     = { dura=0.48, life=0.12, width=6, length=10, height=7, offset=6.0 },
    ["Noli"]      = { dura=0.42, life=0.12, width=6, length=9,  height=7 },
    ["Azure"]     = { dura=0.40, life=0.12, width=6, length=9,  height=7 },
}
local NS_DEFAULT_HITBOX = { dura=0.40, life=0.12, width=6, length=9, height=7 }

function NS_getKillerHitbox(killerName)
    if not killerName then return NS_DEFAULT_HITBOX end
    for name, val in pairs(NS_KILLER_HITBOX) do
        if string.find(tostring(killerName), name, 1, true) then return val end
    end
    return NS_DEFAULT_HITBOX
end

function pointInBox(worldPos, boxCF, boxSize)
    local localPos = boxCF:PointToObjectSpace(worldPos)
    local half = boxSize * 0.5
    return math.abs(localPos.X) <= half.X
       and math.abs(localPos.Y) <= half.Y
       and math.abs(localPos.Z) <= half.Z
end

local visualPool = {}
function getOrCreateVisual(killer, size)
    local entry = visualPool[killer]
    if entry and entry.part and entry.part.Parent then return entry end
    local probe = Instance.new("Part")
    probe.Name = "AutoBlockHitbox_Frame"
    probe.Size = size
    probe.Anchored = true
    probe.CanCollide = false
    probe.CanTouch = false
    probe.CanQuery = false
    probe.CastShadow = false
    probe.Material = Enum.Material.ForceField
    probe.Transparency = 1
    probe.Parent = workspace
    local sb = Instance.new("SelectionBox")
    sb.Adornee = probe
    sb.LineThickness = 0.05
    sb.Transparency = 1
    sb.Parent = probe
    entry = { part = probe, sb = sb }
    visualPool[killer] = entry
    return entry
end

function destroyVisual(killer)
    local entry = visualPool[killer]
    if entry then
        if entry.part then pcall(function() entry.part:Destroy() end) end
        visualPool[killer] = nil
    end
end

-- OPT: hide visual after use instead of destroy; reuse same Part next trigger
function hideVisual(killer)
    local entry = visualPool[killer]
    if entry and entry.part then
        pcall(function()
            entry.part.Transparency = 1
            entry.sb.Transparency = 1
        end)
    end
end

function NS_makeHitboxAndCheck(killerModel)
    if IsPlayerKiller() then return end
    if not killerModel or not killerModel.Parent then return end

    local hbCfg = NS_getKillerHitbox(killerModel.Name)
    local length = Settings.HitboxLength or hbCfg.length or 9
    local width  = Settings.HitboxWidth  or hbCfg.width  or 6
    local height = Settings.HitboxHeight or hbCfg.height or 7
    local size   = Vector3.new(width, height, length)
    local dura   = hbCfg.dura or 0.40

    task.spawn(function()
        local startTime = tick()
        local blockedOnce = false
        while tick() - startTime < dura do
            if IsPlayerKiller() or not killerModel.Parent then break end
            local ckr = killerModel:FindFirstChild("HumanoidRootPart") or killerModel:FindFirstChild("RootPart")
            if not ckr then break end

            local myChar = LP and LP.Character
            local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
            if not myRoot then break end

            local boxCF = ckr.CFrame * CFrame.new(0, 0, -(length * 0.5))

            local playerInBox = pointInBox(myRoot.Position, boxCF, size)
            if not playerInBox and myChar then
                for _, partName in ipairs({"UpperTorso","Torso","Head","LowerTorso"}) do
                    local p = myChar:FindFirstChild(partName)
                    if p and p:IsA("BasePart") and pointInBox(p.Position, boxCF, size) then
                        playerInBox = true; break
                    end
                end
            end

            if Settings.ShowHitboxVisual then
                local vis = getOrCreateVisual(killerModel, size)
                vis.part.Size = size
                vis.part.CFrame = boxCF
                vis.part.Color = playerInBox
                    and Color3.fromRGB(40,255,80)
                    or  Color3.fromRGB(255,40,40)
                vis.part.Transparency = Settings.HitboxTransparency or 0.45
                vis.sb.Color3 = vis.part.Color
                vis.sb.Transparency = Settings.OutlineTransparency or 0.4
            end

            if playerInBox and not blockedOnce then
                if fireBlockOnce() then blockedOnce = true end
            end

            RunService.Heartbeat:Wait()
        end
        hideVisual(killerModel)
        local c = LP and LP.Character
        local h = c and c:FindFirstChildOfClass("Humanoid")
        if h and not (GH_Aimbot and GH_Aimbot.ActiveLock and GH_Aimbot.ActiveLock.IsActive) then
            pcall(function() h.AutoRotate = true end)
        end
    end)
end

local lastBoxFire = setmetatable({}, { __mode = "k" })
local activeBox   = setmetatable({}, { __mode = "k" })
function createBlockBox(killer)
    if not killer or not killer.Parent then return end
    if IsPlayerKiller() then return end
    if not _G.AutoBlockEnabled then return end
    if (_G.AutoBlockFilterMode or "Name filter") ~= "Name filter" then return end
    if activeBox[killer] then return end
    local now = os.clock()
    if now - (lastBoxFire[killer] or 0) < 0.35 then return end
    if now - lastGlobalBlock < GLOBAL_BLOCK_COOLDOWN then return end
    lastBoxFire[killer] = now
    activeBox[killer] = true
    task.spawn(function()
        NS_makeHitboxAndCheck(killer)
        task.wait(0.55)
        activeBox[killer] = nil
    end)
end

local blockHookedKillers = setmetatable({}, { __mode = "k" })
local killerConns        = setmetatable({}, { __mode = "k" })

function disconnectKiller(killer)
    local list = killerConns[killer]
    if list then
        for _, c in ipairs(list) do pcall(function() c:Disconnect() end) end
        killerConns[killer] = nil
    end
    blockHookedKillers[killer] = nil
    pcall(destroyVisual, killer)
end

function addConn(killer, conn)
    local list = killerConns[killer]
    if not list then list = {}; killerConns[killer] = list end
    list[#list + 1] = conn
end

function tryTrigger(killer, reason)
    if not _G.AutoBlockEnabled or IsPlayerKiller() then return end
    if not blockDistanceOK(killer) then return end
    createBlockBox(killer)
end

function tryHookAnimator(killer, animator)
    if not animator or not animator:IsA("Animator") then return end
    if animator:GetAttribute("DoeyAB_Hooked") then return end
    animator:SetAttribute("DoeyAB_Hooked", true)
    addConn(killer, animator.AnimationPlayed:Connect(function(track)
        if not _G.AutoBlockEnabled or IsPlayerKiller() then return end
        local anim = track and track.Animation
        local id = idKey(anim and anim.AnimationId)
        local matched = false
        if id and BLOCK_ANIM_IDS[id] then matched = true end
        if track and nameMatchesBlock(track.Name) then matched = true end
        if anim and nameMatchesBlock(anim.Name) then matched = true end
        if matched and id then BLOCK_ANIM_IDS[id] = true end
        if not matched then return end
        tryTrigger(killer, "anim:" .. tostring(track and track.Name))
    end))
end

function hookSound(killer, s)
    if not s:IsA("Sound") then return end
    if s:GetAttribute("DoeyAB_Hooked") then return end
    s:SetAttribute("DoeyAB_Hooked", true)
    local function check()
        if not _G.AutoBlockEnabled or IsPlayerKiller() then return end
        local sid = idKey(s.SoundId)
        local matched = false
        if sid and BLOCK_SOUND_IDS[sid] then matched = true end
        if nameMatchesBlock(s.Name) then
            matched = true
            if sid then BLOCK_SOUND_IDS[sid] = true end
        end
        if not matched then return end
        tryTrigger(killer, "sound:" .. tostring(s.Name))
    end
    addConn(killer, s.Played:Connect(check))
    addConn(killer, s:GetPropertyChangedSignal("Playing"):Connect(function()
        if s.Playing then check() end
    end))
    if s.IsPlaying or s.Playing then task.defer(check) end
end

function onAbilityAttrChanged(killer, attrName)
    if not _G.AutoBlockEnabled or IsPlayerKiller() then return end
    local ok, val = pcall(function() return killer:GetAttribute(attrName) end)
    if ok and type(val) == "string" and nameMatchesBlock(val) then
        tryTrigger(killer, "attr:" .. attrName .. "=" .. val); return
    end
    if attrName == "AbilityLastUsed" or type(val) == "number" then
        for _, a in ipairs({"AbilityName","LastAbility","CurrentAbility","LastAbilityName","Ability","CurrentAttack","AbilityUsed"}) do
            local ok2, v2 = pcall(function() return killer:GetAttribute(a) end)
            if ok2 and type(v2) == "string" and nameMatchesBlock(v2) then
                tryTrigger(killer, "attrScan:" .. a .. "=" .. v2); return
            end
        end
    end
end

function hookKillerFiltered(killer)
    if not killer or not killer:IsA("Model") then return end
    if killer == (LP and LP.Character) then return end
    if blockHookedKillers[killer] then return end
    blockHookedKillers[killer] = true

    local hum = killer:FindFirstChildOfClass("Humanoid")
    if hum then
        local animator = hum:FindFirstChildOfClass("Animator")
        if animator then tryHookAnimator(killer, animator) end
    end

    for _, d in ipairs(killer:GetDescendants()) do
        if d:IsA("Sound") then hookSound(killer, d)
        elseif d:IsA("Animator") then tryHookAnimator(killer, d) end
    end

    addConn(killer, killer.DescendantAdded:Connect(function(d)
        if d:IsA("Sound") then hookSound(killer, d)
        elseif d:IsA("Animator") then tryHookAnimator(killer, d)
        elseif d:IsA("Humanoid") then
            local a = d:FindFirstChildOfClass("Animator")
            if a then tryHookAnimator(killer, a) end
            addConn(killer, d.ChildAdded:Connect(function(c)
                if c:IsA("Animator") then tryHookAnimator(killer, c) end
            end))
        end
    end))

    local lastAbilityToken = killer:GetAttribute("AbilityLastUsed")
    addConn(killer, killer:GetAttributeChangedSignal("AbilityLastUsed"):Connect(function()
        local cur = killer:GetAttribute("AbilityLastUsed")
        if cur == lastAbilityToken then return end
        lastAbilityToken = cur
        onAbilityAttrChanged(killer, "AbilityLastUsed")
    end))

    for _, attr in ipairs({"AbilityName","LastAbility","CurrentAbility","LastAbilityName","AbilityUsed","Ability","CurrentAttack"}) do
        addConn(killer, killer:GetAttributeChangedSignal(attr):Connect(function()
            onAbilityAttrChanged(killer, attr)
        end))
    end

    addConn(killer, killer.Destroying:Connect(function() disconnectKiller(killer) end))
    addConn(killer, killer.AncestryChanged:Connect(function(_, parent)
        if not parent then disconnectKiller(killer) end
    end))
end

-- BUG FIX: killer-hooking loop can now restart when AutoBlock is re-enabled
local _killerHookRunning = false
local _killerHookLoop = nil
local function startKillerHookLoop()
    if _killerHookLoop then return end
    _killerHookRunning = true
    _killerHookLoop = task.spawn(function()
        while _killerHookRunning do
            task.wait(0.5)
            if _G.AutoBlockEnabled and (_G.AutoBlockFilterMode or "Name filter") == "Name filter" and not IsPlayerKiller() then
                local pf = workspace:FindFirstChild("Players")
                local kf = pf and pf:FindFirstChild("Killers")
                if not kf then kf = workspace:FindFirstChild("Killers") end
                if kf then
                    for _, k in ipairs(kf:GetChildren()) do
                        if k:IsA("Model") and k ~= (LP and LP.Character) then
                            pcall(hookKillerFiltered, k)
                        end
                    end
                end
            end
        end
        _killerHookLoop = nil
    end)
end

function StopABDetect()
    _killerHookRunning = false
    for k in pairs(blockHookedKillers) do disconnectKiller(k) end
    for k in pairs(visualPool) do pcall(destroyVisual, k) end
end

function SyncABDetect()
    if _G.AutoBlockEnabled then
        pcall(scanAllKillerAssets)
        startKillerHookLoop()
    end
end

function setAutoBlock(on)
    _G.AutoBlockEnabled = on
    Settings.AutoBlock = on
    if on then SyncABDetect() else StopABDetect() end
end

GH_Aimbot = {
    ActiveLock = { IsActive=false, Target=nil, StartTime=0, Mode="", Track=nil },
    AnimationData = {
        Guest1337 = {}, Shedlekey = {},
        TwoTime   = { ["100725497418533"]=true },
        Chance    = {},
        Pizza     = { ["114155003741146"]=true },
        JaneDoe   = {},
    },
    AimbotValues = {
        Guest1337 = { Enabled=false, Distance=50, LockDuration=1.3, Prediction=0 },
        Shedlekey = { Enabled=false, Distance=29, LockDuration=1.2, Prediction=0 },
        TwoTime   = { Enabled=false, Distance=29, LockDuration=0.9, Prediction=0 },
        Chance    = { Enabled=false, LockDuration=1.5, Prediction=3, FreezeChar=false, Delay=0.3 },
        Pizza     = { Enabled=false, Distance=50, LockDuration=1.2, Prediction=0, TargetMode="Nearest One" },
        JaneDoe   = { Enabled=false, Distance=50, LockDuration=1.1, Prediction=0 },
    },
    Selected = {}, ActiveAnimLookup = {}, LastFinishedTrack = nil,
    OriginalWalkSpeed = nil, GlobalMode = "Character Lock",
    _renderConn = nil, _built = false,
}

function GH_Aimbot_BuildAnimData()
    local Assets = ReplicatedStorage:FindFirstChild("Assets"); if not Assets then return end
    local folders = {}
    local survivors = Assets:FindFirstChild("Survivors")
    if survivors then table.insert(folders, survivors) end
    local skins = Assets:FindFirstChild("Skins")
    local skinSurv = skins and skins:FindFirstChild("Survivors")
    if skinSurv then table.insert(folders, skinSurv) end
    for _, folder in ipairs(folders) do
        for _, d in ipairs(folder:GetDescendants()) do
            if d:IsA("ModuleScript") and d.Name == "Config" then
                local ok, res = pcall(require, d)
                if ok and type(res) == "table" and type(res.Animations) == "table" then
                    local a = res.Animations
                    local function addTo(char, animId)
                        if animId then
                            local m = tostring(animId):match("%d+")
                            if m then GH_Aimbot.AnimationData[char][m] = true end
                        end
                    end
                    addTo("Guest1337", a.Punch); addTo("Guest1337", a.ParryPunch)
                    addTo("Shedlekey", a.Slash)
                    addTo("JaneDoe",   a.Axe)
                    addTo("Chance",    a.AimGun)
                end
            end
        end
    end
end

function GH_Aimbot_RebuildLookup()
    local lookup = {}
    if not GH_Aimbot.Selected or #GH_Aimbot.Selected == 0 then
        GH_Aimbot.ActiveAnimLookup = {}; return
    end
    for char, data in pairs(GH_Aimbot.AnimationData) do
        if GH_Aimbot.AimbotValues[char] and GH_Aimbot.AimbotValues[char].Enabled then
            for id in pairs(data) do lookup[id] = char end
        end
    end
    GH_Aimbot.ActiveAnimLookup = lookup
end

function GH_Aimbot_ApplySelection()
    for _, v in pairs(GH_Aimbot.AimbotValues) do v.Enabled = false end
    if Settings.GlobalAimbotEnabled and GH_Aimbot.Selected and #GH_Aimbot.Selected > 0 then
        for _, name in ipairs(GH_Aimbot.Selected) do
            if GH_Aimbot.AimbotValues[name] then GH_Aimbot.AimbotValues[name].Enabled = true end
        end
    end
    GH_Aimbot_RebuildLookup()
end

function GH_Aimbot_GetNearestKiller(maxDist)
    local p = workspace:FindFirstChild("Players")
    local folder = p and p:FindFirstChild("Killers")
    local char = LocalPlayer.Character
    local myRoot = char and char:FindFirstChild("HumanoidRootPart")
    if not folder or not myRoot then return nil end
    local best, bd = nil, maxDist
    for _, k in ipairs(folder:GetChildren()) do
        local kr = k:FindFirstChild("HumanoidRootPart")
        local kh = k:FindFirstChildOfClass("Humanoid")
        if kr and kh and kh.Health > 0 then
            local d = (kr.Position - myRoot.Position).Magnitude
            if d <= bd then bd = d; best = k end
        end
    end
    return best
end

function GH_Aimbot_GetNearestSurvivor(maxDist, mode)
    local p = workspace:FindFirstChild("Players")
    local folder = p and p:FindFirstChild("Survivors")
    local char = LocalPlayer.Character
    local myRoot = char and char:FindFirstChild("HumanoidRootPart")
    if not folder or not myRoot then return nil end
    local best, bd = nil, (mode == "Lowest HP") and math.huge or maxDist
    for _, s in ipairs(folder:GetChildren()) do
        if s ~= char then
            local sr = s:FindFirstChild("HumanoidRootPart")
            local sh = s:FindFirstChildOfClass("Humanoid")
            if sr and sh and sh.Health > 0 then
                local d = (sr.Position - myRoot.Position).Magnitude
                if d <= maxDist then
                    if mode == "Lowest HP" then
                        if sh.Health < bd then bd = sh.Health; best = s end
                    else
                        if d <= bd then bd = d; best = s end
                    end
                end
            end
        end
    end
    return best
end

function GH_Aimbot_FreezeChar(char, freeze)
    local hum = char and char:FindFirstChildOfClass("Humanoid"); if not hum then return end
    if freeze then
        GH_Aimbot.OriginalWalkSpeed = GH_Aimbot.OriginalWalkSpeed or hum.WalkSpeed
        hum.WalkSpeed = 0
    elseif GH_Aimbot.OriginalWalkSpeed then
        hum.WalkSpeed = GH_Aimbot.OriginalWalkSpeed
        GH_Aimbot.OriginalWalkSpeed = nil
    else
        hum.WalkSpeed = 16
    end
end

function GH_Aimbot_CheckAnimations()
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hum or next(GH_Aimbot.ActiveAnimLookup) == nil then return nil, nil end
    for _, track in ipairs(hum:GetPlayingAnimationTracks()) do
        if track ~= GH_Aimbot.LastFinishedTrack and track.IsPlaying then
            local id = tostring(track.Animation.AnimationId or ""):match("%d+")
            local cn = id and GH_Aimbot.ActiveAnimLookup[id]
            if cn then return cn, track end
        end
    end
    return nil, nil
end

function GH_Aimbot_Start()
    if GH_Aimbot._built then
        GH_Aimbot.AimbotValues.Chance.FreezeChar = Settings.AimbotGH_Chance_FreezeChar
        GH_Aimbot.AimbotValues.Chance.Delay        = Settings.AimbotGH_Chance_Delay or 0.3
        GH_Aimbot.AimbotValues.Chance.LockDuration = Settings.AimbotGH_LockDuration_Chance or 1.5
        GH_Aimbot.AimbotValues.Chance.Prediction   = Settings.AimbotGH_Prediction_Chance or 3
        GH_Aimbot_ApplySelection()
        return
    end
    GH_Aimbot._built = true
    GH_Aimbot_BuildAnimData()
    GH_Aimbot.AimbotValues.Chance.FreezeChar = Settings.AimbotGH_Chance_FreezeChar
    GH_Aimbot.AimbotValues.Chance.Delay      = Settings.AimbotGH_Chance_Delay or 0.3
    GH_Aimbot.AimbotValues.Chance.LockDuration = Settings.AimbotGH_LockDuration_Chance or 1.5
    GH_Aimbot.AimbotValues.Chance.Prediction = Settings.AimbotGH_Prediction_Chance or 3
    GH_Aimbot.GlobalMode = Settings.GlobalAimbotMode
    GH_Aimbot_ApplySelection()

    local _frame, _cachedChar, _cachedTrack, _chancePending = 0, nil, nil, false
    GH_Aimbot._renderConn = RunService.RenderStepped:Connect(function()
        if not GH_Aimbot.Selected or #GH_Aimbot.Selected == 0 then return end
        if GH_Aimbot.LastFinishedTrack and not GH_Aimbot.LastFinishedTrack.IsPlaying then
            GH_Aimbot.LastFinishedTrack = nil
        end
        if next(GH_Aimbot.ActiveAnimLookup) == nil
           and not GH_Aimbot.ActiveLock.IsActive and not _chancePending then return end
        local char = LocalPlayer.Character
        local myRoot = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if not myRoot then return end

        if not GH_Aimbot.ActiveLock.IsActive then
            if hum and hum.AutoRotate == false and not _chancePending then hum.AutoRotate = true end
            _frame = _frame + 1
            if _frame >= 3 then _frame = 0; _cachedChar, _cachedTrack = GH_Aimbot_CheckAnimations() end
            if _cachedChar and _cachedTrack and not _chancePending then
                local v = GH_Aimbot.AimbotValues[_cachedChar]
                local target = nil
                if _cachedChar == "Pizza" then
                    target = GH_Aimbot_GetNearestSurvivor(v.Distance, v.TargetMode or "Nearest One")
                elseif _cachedChar == "Chance" then
                    target = GH_Aimbot_GetNearestKiller(9999)
                else
                    local useMax = (_cachedChar == "Guest1337" or _cachedChar == "JaneDoe")
                    target = GH_Aimbot_GetNearestKiller(useMax and 9999 or v.Distance)
                end
                if target then
                    local modeName, trackRef = _cachedChar, _cachedTrack
                    _cachedChar, _cachedTrack = nil, nil
                    local function activateLock(tgt, mode, track)
                        if not GH_Aimbot._built then return end
                        if GH_Aimbot.ActiveLock.IsActive then return end
                        if not tgt or not tgt.Parent then return end
                        GH_Aimbot.ActiveLock.IsActive  = true
                        GH_Aimbot.ActiveLock.Target    = tgt
                        GH_Aimbot.ActiveLock.StartTime = tick()
                        GH_Aimbot.ActiveLock.Mode      = mode
                        GH_Aimbot.ActiveLock.Track     = track
                        local c = LocalPlayer.Character
                        local h = c and c:FindFirstChildOfClass("Humanoid")
                        if h then h.AutoRotate = false end
                        if mode == "Chance" and GH_Aimbot.AimbotValues.Chance.FreezeChar then
                            pcall(GH_Aimbot_FreezeChar, c, true)
                        end
                    end
                    if modeName == "Chance" then
                        local delay = tonumber(Settings.AimbotGH_Chance_Delay)
                                   or tonumber(v and v.Delay) or 0
                        GH_Aimbot.AimbotValues.Chance.Delay = delay
                        if delay > 0 then
                            _chancePending = true
                            task.delay(delay, function()
                                _chancePending = false
                                activateLock(target, modeName, trackRef)
                            end)
                        else
                            activateLock(target, modeName, trackRef)
                        end
                    else
                        activateLock(target, modeName, trackRef)
                    end
                end
            end
            return
        end

        local mode = GH_Aimbot.ActiveLock.Mode
        local v = GH_Aimbot.AimbotValues[mode]
        local elapsed = tick() - GH_Aimbot.ActiveLock.StartTime
        local tgt = GH_Aimbot.ActiveLock.Target
        local tgtRoot = tgt and tgt:FindFirstChild("HumanoidRootPart")
        local tgtHum  = tgt and tgt:FindFirstChildOfClass("Humanoid")
        if elapsed > v.LockDuration or not tgtRoot or (tgtHum and tgtHum.Health <= 0) then
            GH_Aimbot.LastFinishedTrack = GH_Aimbot.ActiveLock.Track
            GH_Aimbot.ActiveLock.IsActive = false
            GH_Aimbot.ActiveLock.Target   = nil
            GH_Aimbot.ActiveLock.Track    = nil
            if mode == "Chance" and v.FreezeChar then GH_Aimbot_FreezeChar(char, false) end
            if hum then hum.AutoRotate = true end
            return
        end
        local pos    = tgtRoot.Position
        local aimPos = pos
        local pred   = v.Prediction or 0
        if pred > 0 and tgtHum and tgtHum.MoveDirection.Magnitude > 0 then
            aimPos = pos + tgtHum.MoveDirection.Unit * pred
        end
        local gm = GH_Aimbot.GlobalMode
        local cf = CFrame.lookAt(myRoot.Position, Vector3.new(aimPos.X, myRoot.Position.Y, aimPos.Z))
        local function applyLock()
            if mode == "Chance" then
                myRoot.CFrame = cf
            elseif (pos - myRoot.Position).Magnitude < 6 then
                myRoot.CFrame = cf
            else
                myRoot.CFrame = myRoot.CFrame:Lerp(cf, 0.65)
            end
        end
        if gm == "Char + Cam Lock" then
            applyLock()
            local cam = workspace.CurrentCamera
            if cam then cam.CFrame = cam.CFrame:Lerp(CFrame.lookAt(cam.CFrame.Position, aimPos), 0.75) end
        else
            applyLock()
        end
    end)
end

function GH_Aimbot_Stop()
    GH_Aimbot.ActiveLock.IsActive = false
    if GH_Aimbot._renderConn then
        pcall(function() GH_Aimbot._renderConn:Disconnect() end)
        GH_Aimbot._renderConn = nil
    end
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hum then pcall(function() hum.AutoRotate = true; hum.WalkSpeed = 16 end) end
    GH_Aimbot._built = false
end

HDT = { enabled=false, speed=40, delay=0.05, duration=0.6, debounce=false, lastDamage=0 }
local HDT_BIND = "HDT_MoveBind"
local HDT_ANIMS = {
    ["72722244508749"]=true, ["96959123077498"]=true,
    ["95802026624883"]=true, ["140671644163156"]=true,
    ["100926346851492"]=true,
}
local HDT_WC, HDT_CH, HDT_RT, HDT_CA

function HDT_NearestKiller()
    local kf = workspace:FindFirstChild("Players") and workspace.Players:FindFirstChild("Killers")
    if not kf then return nil end
    local c = LocalPlayer.Character
    local mr = c and c:FindFirstChild("HumanoidRootPart"); if not mr then return nil end
    local best, bd = nil, math.huge
    for _, k in ipairs(kf:GetChildren()) do
        if k:IsA("Model") then
            local kr = k:FindFirstChild("HumanoidRootPart")
            if kr then
                local d = (kr.Position - mr.Position).Magnitude
                if d < bd then best, bd = k, d end
            end
        end
    end
    return best
end

function HDT_Dash(km)
    if HDT.debounce or not km or not km.Parent then return end
    local c = LocalPlayer.Character; if not c then return end
    local hrp = c:FindFirstChild("HumanoidRootPart")
    local h = c:FindFirstChildOfClass("Humanoid")
    if not hrp or not h then return end
    local kr = km:FindFirstChild("HumanoidRootPart") or km.PrimaryPart
    if not kr then return end
    if (kr.Position - hrp.Position).Magnitude < 2.5 then return end
    HDT.debounce = true
    local oWS, oAR = h.WalkSpeed, h.AutoRotate
    h.WalkSpeed, h.AutoRotate = 40, true
    local st = tick()
    pcall(function() RunService:UnbindFromRenderStep(HDT_BIND) end)
    RunService:BindToRenderStep(HDT_BIND, Enum.RenderPriority.Last.Value + 1, function()
        if not HDT.debounce then
            pcall(function() RunService:UnbindFromRenderStep(HDT_BIND) end); return
        end
        if not c.Parent or not km.Parent or not h.Parent then HDT.debounce = false; return end
        local t = km:FindFirstChild("HumanoidRootPart")
        if not t then HDT.debounce = false; return end
        local flat = Vector3.new(t.Position.X - hrp.Position.X, 0, t.Position.Z - hrp.Position.Z)
        if flat.Magnitude <= 2 then HDT.debounce = false; return end
        h.WalkSpeed = 40
        h:Move(flat.Unit, false)
        if tick() - st > HDT.duration then HDT.debounce = false end
    end)
    local hb
    hb = RunService.Heartbeat:Connect(function()
        if not HDT.debounce then if hb then hb:Disconnect() end; return end
        if h and h.Parent then h.WalkSpeed = 40 end
    end)
    task.delay(HDT.duration + 0.2, function()
        if HDT.debounce then HDT.debounce = false end
    end)
    task.spawn(function()
        while HDT.debounce do task.wait() end
        pcall(function() RunService:UnbindFromRenderStep(HDT_BIND) end)
        if hb and hb.Connected then hb:Disconnect() end
        if h and h.Parent then
            pcall(function()
                h:Move(Vector3.new(0,0,0), false)
                h.WalkSpeed = oWS
                h.AutoRotate = oAR
            end)
        end
    end)
end

function HDT_OnAnim(track)
    if not HDT.enabled or HDT.debounce
       or (KillerState and KillerState.isKiller)
       or tick() - HDT.lastDamage < 0.2 then return end
    local id
    pcall(function()
        id = tostring(track.Animation and track.Animation.AnimationId or ""):match("%d+")
    end)
    if not id or not HDT_ANIMS[id] then return end
    local k = HDT_NearestKiller(); if not k then return end
    if HDT.delay > 0 then
        task.delay(HDT.delay, function() if HDT.enabled and not HDT.debounce then HDT_Dash(k) end end)
    else
        HDT_Dash(k)
    end
end

function HDT_TryAttach()
    local c = LocalPlayer.Character; if not c then return end
    local h = c:FindFirstChildOfClass("Humanoid"); if not h then return end
    local an = h:FindFirstChildOfClass("Animator"); if not an then return end
    if HDT_CA == an and HDT_WC and HDT_WC.Connected then return end
    if HDT_WC then pcall(function() HDT_WC:Disconnect() end); HDT_WC = nil end
    HDT_CA = an
    HDT_WC = an.AnimationPlayed:Connect(function(track) pcall(HDT_OnAnim, track) end)
end

function HDT_StartWatcher()
    if not HDT.enabled then return end
    HDT_TryAttach()
    if not HDT_CH then
        HDT_CH = LocalPlayer.CharacterAdded:Connect(function()
            task.wait(0.3); if HDT.enabled then HDT_TryAttach() end
            task.wait(1);   if HDT.enabled then HDT_TryAttach() end
        end)
    end
    if not HDT_RT then
        HDT_RT = task.spawn(function()
            while HDT.enabled do
                if not HDT_WC or not HDT_WC.Connected then HDT_TryAttach() end
                task.wait(0.5)
            end
            HDT_RT = nil
        end)
    end
end

function HDT_StopWatcher()
    HDT.enabled = false
    if HDT_WC then pcall(function() HDT_WC:Disconnect() end); HDT_WC = nil end
    if HDT_CH then pcall(function() HDT_CH:Disconnect() end); HDT_CH = nil end
    if HDT_RT then pcall(task.cancel, HDT_RT); HDT_RT = nil end
    HDT_CA = nil; HDT.debounce = false
    pcall(function() RunService:UnbindFromRenderStep(HDT_BIND) end)
end

-- OPT: weak table so dead character refs don't leak
local HDT_DMG_TRACKED = setmetatable({}, { __mode = "k" })
function HDT_TrackDMG(c)
    if not c or HDT_DMG_TRACKED[c] then return end
    HDT_DMG_TRACKED[c] = true
    local h = c:FindFirstChildOfClass("Humanoid")
    if not h then
        task.spawn(function()
            local hh = c:WaitForChild("Humanoid", 5)
            if hh then
                local prev = hh.Health
                hh.HealthChanged:Connect(function(n)
                    if n < prev then HDT.lastDamage = tick() end
                    prev = n
                end)
            end
        end)
        return
    end
    local prev = h.Health
    h.HealthChanged:Connect(function(n)
        if n < prev then HDT.lastDamage = tick() end
        prev = n
    end)
end
if LocalPlayer.Character then HDT_TrackDMG(LocalPlayer.Character) end
LocalPlayer.CharacterAdded:Connect(function(c) task.wait(0.5); HDT_TrackDMG(c) end)

_SilentAimDusekkarEnabled = false
_DusekkarHookInstalled    = false
local DUSEKKAR_ANIM_IDS = {
    ["rbxassetid://121353303159875"]=true,
    ["rbxassetid://107120030929069"]=true,
    ["rbxassetid://118933622288262"]=true,
    ["rbxassetid://77894750279891"] =true,
}

function GetGHNetworkObjects()
    local M = ReplicatedStorage:FindFirstChild("Modules"); if not M then return nil, nil end
    local N = M:FindFirstChild("Network"); if not N then return nil, nil end
    local N2 = N:FindFirstChild("Network"); if not N2 then return nil, nil end
    return N2:FindFirstChild("RemoteEvent"), N2:FindFirstChild("RemoteFunction")
end

function IsDusekkarAnimPlaying()
    local char = LocalPlayer.Character; if not char then return false end
    local hum = char:FindFirstChildOfClass("Humanoid"); if not hum then return false end
    local an = hum:FindFirstChildOfClass("Animator"); if not an then return false end
    for _, track in ipairs(an:GetPlayingAnimationTracks()) do
        if track and track.Animation and DUSEKKAR_ANIM_IDS[track.Animation.AnimationId] then
            if track.TimePosition <= 1.7 then return true end
        end
    end
    return false
end

function EnsureDusekkarHook()
    if _DusekkarHookInstalled then return end
    local _, RF = GetGHNetworkObjects(); if not RF then return end
    if not getcallbackvalue or not hookfunction then return end
    _DusekkarHookInstalled = true
    local ok = pcall(function()
        local orig
        orig = hookfunction(getcallbackvalue(RF, "OnClientInvoke"), function(...)
            local args = table.pack(...)
            if args[1] == "GetMousePosition" and _SilentAimDusekkarEnabled then
                if IsDusekkarAnimPlaying() then
                    local char = LocalPlayer.Character
                    local myRoot = char and char:FindFirstChild("HumanoidRootPart")
                    local targetFolder
                    if Settings.DusekkarTargetMode == "Survivor" then
                        targetFolder = workspace:FindFirstChild("Players")
                            and workspace.Players:FindFirstChild("Survivors")
                    else
                        targetFolder = workspace:FindFirstChild("Players")
                            and workspace.Players:FindFirstChild("Killers")
                    end
                    if myRoot and targetFolder then
                        local nearest, nd = nil, math.huge
                        for _, k in ipairs(targetFolder:GetChildren()) do
                            if k:IsA("Model") and k ~= char then
                                local kr = k:FindFirstChild("HumanoidRootPart")
                                local kh = k:FindFirstChildOfClass("Humanoid")
                                if kr and kh and kh.Health > 0 then
                                    local d = (kr.Position - myRoot.Position).Magnitude
                                    if d < nd then nd = d; nearest = k end
                                end
                            end
                        end
                        if nearest then
                            local kh = nearest:FindFirstChildOfClass("Humanoid")
                            local kr = nearest:FindFirstChild("HumanoidRootPart")
                            if kr then
                                local pos = kr.Position
                                local predictVal = math.clamp(tonumber(Settings.DusekkarPredict) or 0.5, 0, 5)
                                if kh and kh.MoveDirection.Magnitude > 0.05 and predictVal > 0 then
                                    pos = pos + kh.MoveDirection.Unit * predictVal
                                end
                                return pos
                            end
                        end
                    end
                end
            end
            local unpackFn = table.unpack or unpack
            return orig(unpackFn(args, 1, args.n))
        end)
    end)
    if not ok then _DusekkarHookInstalled = false end
end

local VeerState = { atRunning=false, atMonitors={}, atConn=nil, atRetry=nil }
function VeerGetSprintBtn()
    local ui = LocalPlayer:FindFirstChild("PlayerGui"); if not ui then return nil end
    local m = ui:FindFirstChild("MainUI"); if not m then return nil end
    return m:FindFirstChild("SprintingButton", true)
end
function VeerTriggerSprint()
    pcall(function()
        local btn = VeerGetSprintBtn(); if not btn then return end
        if getconnections and btn.MouseButton1Down then
            for _, c in pairs(getconnections(btn.MouseButton1Down)) do
                pcall(function() c.Function() end); return
            end
        end
        pcall(function() btn:Activate() end)
    end)
end
function VeerATGetFolder()
    local a = ReplicatedStorage:FindFirstChild("Assets"); if not a then return nil end
    local s = a:FindFirstChild("Survivors"); if not s then return nil end
    local v = s:FindFirstChild("Veeronica"); if not v then return nil end
    return v:FindFirstChild("Behavior")
end
function VeerATMonitor(h)
    if not h or VeerState.atMonitors[h] then return end
    local conns, prev = {}, false
    local function check()
        if not VeerState.atRunning then return end
        if not h.Parent then
            for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
            VeerState.atMonitors[h] = nil; return
        end
        local ad = h.Adornee; local ch = LocalPlayer.Character
        local cur = (ad and ch and (ad == ch or ad:IsDescendantOf(ch))) and true or false
        if cur and not prev then pcall(VeerTriggerSprint) end
        prev = cur
    end
    pcall(function() table.insert(conns, h:GetPropertyChangedSignal("Adornee"):Connect(check)) end)
    pcall(function() table.insert(conns, h.AncestryChanged:Connect(check)) end)
    VeerState.atMonitors[h] = true
    task.spawn(check)
end
function VeerATAttach(f)
    if not f then return false end
    for _, o in ipairs(f:GetDescendants()) do
        if o:IsA("Highlight") then pcall(VeerATMonitor, o) end
    end
    VeerState.atConn = f.DescendantAdded:Connect(function(c)
        if c:IsA("Highlight") then pcall(VeerATMonitor, c) end
    end)
    return true
end
function VeerATStart()
    if VeerState.atRunning then return end
    VeerState.atRunning = true
    if VeerATAttach(VeerATGetFolder()) then return end
    VeerState.atRetry = task.spawn(function()
        while VeerState.atRunning do
            task.wait(3)
            if VeerATAttach(VeerATGetFolder()) then break end
        end
    end)
end
function VeerATStop()
    if not VeerState.atRunning then return end
    VeerState.atRunning = false
    if VeerState.atConn then VeerState.atConn:Disconnect(); VeerState.atConn = nil end
    if VeerState.atRetry then pcall(task.cancel, VeerState.atRetry); VeerState.atRetry = nil end
    VeerState.atMonitors = {}
end

local ShadAutoSlash = { Enabled=false, Delay=0.1, Distance=10, Thread=nil }
function ShadAutoSlash_FUNC()
    if ShadAutoSlash.Thread then task.cancel(ShadAutoSlash.Thread) end
    if not ShadAutoSlash.Enabled then return end
    ShadAutoSlash.Thread = task.spawn(function()
        while ShadAutoSlash.Enabled do
            task.wait(ShadAutoSlash.Delay)
            local char = LocalPlayer.Character
            local hum  = char and char:FindFirstChildOfClass("Humanoid")
            local root = char and char:FindFirstChild("HumanoidRootPart")
            if char and hum and hum.Health > 0 and root and char.Name == "Shedletsky" then
                local closest, minDist = nil, ShadAutoSlash.Distance
                for _, k in ipairs(killersFolder:GetChildren()) do
                    local kr = k:FindFirstChild("HumanoidRootPart")
                    local kh = k:FindFirstChildOfClass("Humanoid")
                    if kr and kh and kh.Health > 0 then
                        local d = (kr.Position - root.Position).Magnitude
                        if d < minDist then minDist = d; closest = k end
                    end
                end
                if closest then
                    local remote = getRemote()
                    if remote then
                        pcall(function() remote:FireServer("UseActorAbility", {"Slash"}) end)
                    end
                end
            end
        end
    end)
end

local ESP_CFG = {
    EspGen=false, EspKiller=false, EspSurv=false,
    EspItem=false, EspGear=false, EspCd=false,
    OutlineOnly=false, NoOutline=false,
    killerColor    = Color3.fromRGB(255, 0, 0),
    survivorColor  = Color3.fromRGB(0, 0, 255),
    generatorColor = Color3.fromRGB(221, 51, 255),
    itemColor      = Color3.fromRGB(0, 255, 255),
    gearColor      = Color3.fromRGB(255, 165, 0),
}
local ESP_LP, ESP_Cache, ESP_GearCache, ESP_GenRounds = LocalPlayer, {}, {}, {}

function ESP_Drop(m)
    local d = ESP_Cache[m]
    if d then
        pcall(function() if d.hl then d.hl:Destroy() end end)
        pcall(function() if d.bb then d.bb:Destroy() end end)
        ESP_Cache[m] = nil
    end
end

function ESP_Make(m, c, tf, root)
    if not m or not m.Parent then return nil end
    local cached = ESP_Cache[m]
    if cached then
        if cached.hl then cached.hl.FillColor = c; cached.hl.OutlineColor = c end
        return cached
    end
    local ok, d = pcall(function()
        local hl = Instance.new("Highlight")
        hl.Name = "Sys_ESP_HL"; hl.Adornee = m
        hl.FillColor, hl.OutlineColor = c, c
        hl.FillTransparency    = ESP_CFG.OutlineOnly and 1 or 0.7
        hl.OutlineTransparency = ESP_CFG.NoOutline  and 1 or 0
        hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop; hl.Parent = m
        local r = root or m:FindFirstChild("HumanoidRootPart")
            or m:FindFirstChild("ItemRoot")
            or m:FindFirstChild("Main")
            or m.PrimaryPart
            or (m:IsA("BasePart") and m)
            or m:FindFirstChildWhichIsA("BasePart", true)
        local bb, lbl
        if r then
            bb = Instance.new("BillboardGui")
            bb.Name = "Sys_ESP_BB"; bb.Adornee = r
            bb.Size = UDim2.new(0, 220, 0, 30); bb.StudsOffset = Vector3.new(0, 3, 0)
            bb.AlwaysOnTop = true; bb.Parent = r
            lbl = Instance.new("TextLabel", bb)
            lbl.Size = UDim2.new(1,0,1,0); lbl.BackgroundTransparency = 1
            lbl.TextColor3 = c; lbl.TextStrokeTransparency = 0
            lbl.TextStrokeColor3 = Color3.fromRGB(0,0,0); lbl.TextSize = 12
            lbl.Font = Enum.Font.GothamBold
        end
        return { hl=hl, bb=bb, lbl=lbl, textFunc=tf, color=c, root=r }
    end)
    if ok and d then ESP_Cache[m] = d; return d end
    return nil
end

-- OPT: cache Map reference; re-resolve only if invalid
local _cachedMap
function ESP_GetMap()
    if _cachedMap and _cachedMap.Parent then return _cachedMap end
    local _m = workspace:FindFirstChild("Map")
    local _ig = _m and _m:FindFirstChild("Ingame")
    _cachedMap = _ig and _ig:FindFirstChild("Map")
    return _cachedMap
end
function ESP_UpdateGens()
    local _gm = ESP_GetMap()
    if not _gm then ESP_GenRounds = {}; return end
    local _g = {}
    for _, _o in ipairs(_gm:GetChildren()) do
        if _o.Name == "Generator" then table.insert(_g, _o) end
    end
    ESP_GenRounds = _g
end
-- OPT: only scan generators when EspGen is on
task.spawn(function()
    while true do
        task.wait(1.0)
        if ESP_CFG.EspGen then pcall(ESP_UpdateGens) end
    end
end)

function ESP_CheckGear(prompt)
    if not prompt:IsA("ProximityPrompt") then return false end
    local action = (prompt.ActionText or ""):lower()
    local obj    = (prompt.ObjectText or ""):lower()
    return action:find("gear") or obj:find("gear") or action:find("齿轮") or obj:find("齿轮")
end
function ESP_RegisterGear(prompt)
    if not ESP_CheckGear(prompt) then return end
    local part = prompt.Parent
    if part and part:IsA("Attachment") then part = part.Parent end
    if part and part:IsA("BasePart") then
        local model = part:FindFirstAncestorOfClass("Model") or part
        ESP_GearCache[model] = { part=part, prompt=prompt }
    end
end

-- OPT: single DescendantAdded listener; only register gear when EspGear is on
local espItemModels = setmetatable({}, { __mode = "k" })
local function isEspItem(o)
    if not (o:IsA("Model") or o:IsA("Tool")) then return false end
    local n = o.Name:lower()
    return n:find("medkit") or n:find("bloxy") or n:find("cola")
end

workspace.DescendantAdded:Connect(function(inst)
    if inst:IsA("ProximityPrompt") then
        if ESP_CFG.EspGear then task.defer(ESP_RegisterGear, inst) end
    elseif isEspItem(inst) then
        espItemModels[inst] = true
    end
end)

-- OPT: one-time scan for gear + items at startup (replaces per-loop GetDescendants)
task.spawn(function()
    task.wait(2)
    pcall(function()
        for _, inst in ipairs(workspace:GetDescendants()) do
            if inst:IsA("ProximityPrompt") then pcall(ESP_RegisterGear, inst) end
        end
    end)
    pcall(function()
        local map = workspace:FindFirstChild("Map")
        if map then
            for _, o in ipairs(map:GetDescendants()) do
                if isEspItem(o) then espItemModels[o] = true end
            end
        end
        for _, o in ipairs(workspace:GetChildren()) do
            if isEspItem(o) then espItemModels[o] = true end
        end
    end)
end)

-- OPT: 1.0s loop, item ESP uses tracked set (no more map:GetDescendants every tick)
task.spawn(function()
    while true do
        task.wait(1.0)
        pcall(function()
            for m in pairs(ESP_Cache) do if not m or not m.Parent then ESP_Drop(m) end end
        end)
        local am = {}
        if ESP_CFG.EspGen then
            pcall(function()
                for _, g in ipairs(ESP_GenRounds) do
                    if g and g.Parent and g:FindFirstChild("Main") then
                        am[g] = { color=ESP_CFG.generatorColor, text=function()
                            local p = g:FindFirstChild("Progress") and g.Progress.Value or 0
                            return string.format("Generator %d%%", p)
                        end }
                    end
                end
            end)
        end
        local pf = workspace:FindFirstChild("Players")
        if pf then
            local kf = pf:FindFirstChild("Killers")
            local sf = pf:FindFirstChild("Survivors")
            if kf and ESP_CFG.EspKiller then
                pcall(function()
                    for _, m in ipairs(kf:GetChildren()) do
                        if m:IsA("Model") and m ~= ESP_LP.Character then
                            am[m] = { color=ESP_CFG.killerColor, text=function()
                                local h = m:FindFirstChildOfClass("Humanoid")
                                return m.Name .. (h and string.format(" HP:%d", math.floor(h.Health)) or "")
                            end }
                        end
                    end
                end)
            end
            if sf and ESP_CFG.EspSurv then
                pcall(function()
                    for _, m in ipairs(sf:GetChildren()) do
                        if m:IsA("Model") and m ~= ESP_LP.Character then
                            am[m] = { color=ESP_CFG.survivorColor, text=function()
                                local h = m:FindFirstChildOfClass("Humanoid")
                                return m.Name .. (h and string.format(" HP:%d", math.floor(h.Health)) or "")
                            end }
                        end
                    end
                end)
            end
        end
        if ESP_CFG.EspItem then
            pcall(function()
                for o in pairs(espItemModels) do
                    if not o.Parent then
                        espItemModels[o] = nil
                    else
                        am[o] = { color=ESP_CFG.itemColor, text=function()
                            local nn = o.Name:lower()
                            if nn:find("medkit") then return "Medkit"
                            elseif nn:find("bloxy") or nn:find("cola") then return "Cola"
                            else return o.Name end
                        end }
                    end
                end
            end)
        end
        if ESP_CFG.EspGear then
            pcall(function()
                for model, data in pairs(ESP_GearCache) do
                    if not model.Parent or not data.part.Parent then
                        ESP_GearCache[model] = nil
                        ESP_Drop(model)
                    else
                        am[model] = { color=ESP_CFG.gearColor, text=function() return "Gear" end, customRoot=data.part }
                    end
                end
            end)
        end
        pcall(function()
            for m, i in pairs(am) do
                local d = ESP_Make(m, i.color, i.text, i.customRoot)
                if d then
                    if d.hl then
                        d.hl.FillColor, d.hl.OutlineColor = i.color, i.color
                        d.hl.FillTransparency    = ESP_CFG.OutlineOnly and 1 or 0.7
                        d.hl.OutlineTransparency = ESP_CFG.NoOutline  and 1 or 0
                    end
                    if d.lbl then
                        d.lbl.TextColor3 = i.color
                        pcall(function() d.lbl.Text = i.text() end)
                    end
                end
            end
            for m in pairs(ESP_Cache) do if not am[m] then ESP_Drop(m) end end
        end)
    end
end)

local CONFIG = {
    AutoPunch = false, AutoPunchAccuracy = 80,
    PunchAimbot = false, Prediction = 0.3, AimbotRange = 100, DepthOffset = 0,
    VoidRushControl = false, NoliTurnMult = 1000, NoliTurnSpeed = 10000,
    DEBUG = true, AutoCoinFlip = false,
    Shoot_Aim_helper = false,
    Shoot_Aim_helper_method = "HumanoidRoot Lock",
    Shoot_Aim_helper_look_loock = 1.6,
    Shoot_360_Spin = false,
}

function log(msg)
    if CONFIG.DEBUG then
        warn("[PS] " .. tostring(msg))
    end
end

local LocalCharacter, LocalHumanoid, LocalRoot, SpeedMultipliers, FOVMultipliers
local isPunching = false
local _punchAnimIds = {
    ["87259391926321"]=true,["99100240941590"]=true,["72685103823181"]=true,["81905101227053"]=true,
    ["113936304594883"]=true,["140703210927645"]=true,["136007065400978"]=true,["129843313690921"]=true,
    ["86709774283672"]=true,["108807732150251"]=true,["138040001965654"]=true,["86096387000557"]=true,
    ["119850211147676"]=true,["131696603025265"]=true,["119462383658044"]=true,["116618003477002"]=true,
    ["133491532453922"]=true,["76649505662612"]=true,["71190646367497"]=true,["72182155407310"]=true,
    ["82605295530067"]=true,["138407964761603"]=true,["133292581373127"]=true,["116427323741607"]=true,
    ["90970641235403"]=true,["87716278630738"]=true,["82036084568393"]=true,["138936949998619"]=true,
    ["78440860685556"]=true,["123825742002486"]=true,["125854302746190"]=true,["132298811847315"]=true,
    ["135209101640984"]=true,["18568553101"]=true,["423041300"]=true,["423041325"]=true,["423041356"]=true,
    ["81114852524420"]=true,["82772022662025"]=true,["108911997126897"]=true,["117216912143451"]=true,
    ["82137285150006"]=true,["102808968188291"]=true,["116616310968045"]=true,["117828699507982"]=true,
}

function GetClosestKiller(Distance)
    Distance = Distance or 55
    local SK, SD
    for _, v in ipairs(killersFolder:GetChildren()) do
        local kh = v:FindFirstChildOfClass("Humanoid")
        if Players:GetPlayerFromCharacter(v) and LocalRoot
        and v:FindFirstChild("HumanoidRootPart")
        and kh and kh.Health > 0 then
            local d = (v.HumanoidRootPart.Position - LocalRoot.Position).Magnitude
            if d < Distance then Distance = d; SK = v; SD = d end
        end
    end
    return SK, SD
end

function FirePunch()
    local re = getRemote()
    if re then
        pcall(function()
            re:FireServer("UseActorAbility", { buffer.fromstring(string.char(3,5,0,0,0) .. "Punch") })
        end)
    end
end

function setupPunchAimbot(character)
    if not character then return end
    local hum = character:WaitForChild("Humanoid", 5); if not hum then return end
    local animator = hum:FindFirstChildOfClass("Animator"); if not animator then return end
    animator.AnimationPlayed:Connect(function(track)
        if not CONFIG.PunchAimbot then return end
        local animId = track.Animation and track.Animation.AnimationId:match("%d+")
        if animId and _punchAnimIds[animId] then
            local killer = GetClosestKiller(50)
            if killer and killer:FindFirstChild("HumanoidRootPart") and LocalRoot then
                local krp = killer.HumanoidRootPart.Position
                local myPos = LocalRoot.Position
                LocalRoot.CFrame = CFrame.new(myPos, Vector3.new(krp.X, myPos.Y, krp.Z))
                if LocalHumanoid then LocalHumanoid.AutoRotate = true end
            end
        end
    end)
end

function SetupGodsakenPunch(character)
    LocalCharacter = character
    LocalHumanoid = character:WaitForChild("Humanoid", 5)
    LocalRoot = character:WaitForChild("HumanoidRootPart", 5)
    SpeedMultipliers = character:WaitForChild("SpeedMultipliers", 5)
    FOVMultipliers   = character:WaitForChild("FOVMultipliers", 5)
    if not LocalHumanoid then return end
    setupPunchAimbot(character)
    LocalCharacter:GetAttributeChangedSignal("TimesHit"):Connect(function()
        if not CONFIG.AutoPunch or isPunching then return end
        if SpeedMultipliers and SpeedMultipliers:FindFirstChild("GuestBlocking")
        and LocalHumanoid:GetAttribute("Overheal") ~= nil
        and LocalHumanoid:GetAttribute("Overheal") >= 10 then
            local TK = GetClosestKiller()
            if not TK or not TK:FindFirstChild("HumanoidRootPart") then return end
            isPunching = true
            task.spawn(function()
                task.wait(0.08)
                LocalCharacter:SetAttribute("DisableShiftLockMovement", true)
                FirePunch()
                local Timeout = workspace.DistributedGameTime + 1.25
                local CT, SV
                CT = RunService.RenderStepped:Connect(function()
                    local CK = GetClosestKiller()
                    if not CK or not CK:FindFirstChild("HumanoidRootPart") then return end
                    local KRP = CK.HumanoidRootPart.Position
                    local SP = Vector3.new(KRP.X, LocalRoot.Position.Y, KRP.Z)
                    local TCF = CFrame.new(LocalRoot.Position, SP)
                    LocalRoot.CFrame = LocalRoot.CFrame:Lerp(TCF, 0.5)
                    if not SV then
                        LocalRoot.Velocity = TCF.LookVector * 32
                        SV = LocalRoot.Velocity
                    else
                        SV = LocalRoot.Velocity:Lerp(SV or LocalRoot.Velocity, CONFIG.AutoPunchAccuracy/100)
                        LocalRoot.Velocity = SV
                    end
                end)
                repeat task.wait(0.1)
                until (FOVMultipliers and FOVMultipliers:FindFirstChild("HitRegistered"))
                   or (SpeedMultipliers and not SpeedMultipliers:FindFirstChild("PunchAbility"))
                   or workspace.DistributedGameTime > Timeout
                CT:Disconnect()
                task.wait(0.2)
                LocalCharacter:SetAttribute("DisableShiftLockMovement", false)
                isPunching = false
            end)
        end
    end)
end
if LocalPlayer.Character then SetupGodsakenPunch(LocalPlayer.Character) end
LocalPlayer.CharacterAdded:Connect(SetupGodsakenPunch)

function ApplyVoidRushControl()
    if not CONFIG.VoidRushControl then return end
    pcall(function()
        local Assets = ReplicatedStorage:FindFirstChild("Assets"); if not Assets then return end
        local K = Assets:FindFirstChild("Killers"); if not K then return end
        local N = K:FindFirstChild("Noli"); if not N then return end
        local cfg = N:FindFirstChild("Config"); if not cfg then return end
        local NC = require(cfg)
        if NC then
            for k in pairs(NC) do
                if type(k) == "string" then
                    if k:find("InitialTurnMult") then NC[k] = CONFIG.NoliTurnMult end
                    if k:find("TurnSpeed") then NC[k] = CONFIG.NoliTurnSpeed end
                end
            end
            log("VoidRush Noli applied")
        end
    end)
end
function setVoidRushControl(on)
    CONFIG.VoidRushControl = on
    if on then ApplyVoidRushControl() end
end
LocalPlayer.CharacterAdded:Connect(function()
    task.delay(1.5, function() if CONFIG.VoidRushControl then ApplyVoidRushControl() end end)
end)
task.spawn(function() while true do task.wait(2); if CONFIG.VoidRushControl then ApplyVoidRushControl() end end end)

local TARGET_ANIMATION_ID = "100725497418533"
local DASHSTAB_ANIM_ID     = "89448354637442"
local bsEnabled, bsAutoStuds, bsDetectPing, bsMoreDirect = false, false, false, false
local bsMoreDirectRN, bsMoreDirectEnd, bsDistCheck = false, false, false
local bsDistCheckStuds, bsStartDelay, bsDuration = 7, 0.05, 0.2
local bsBehindStuds, bsAutoStandStuds, bsAutoRunStuds = 4, 5.5, 3.4
local bsDashstabEnabled, bsDsStartDelay = false, 0.1
local bsRunning, bsDoitmate, bsSpeed = false, false, nil

function refreshBsSpeed()
    if LocalPlayer.Character then
        local sm = LocalPlayer.Character:FindFirstChild("SpeedMultipliers")
        if sm then bsSpeed = sm:FindFirstChild("Sprinting") end
    end
end
refreshBsSpeed()
LocalPlayer.CharacterAdded:Connect(function() task.wait(0.5); refreshBsSpeed() end)

function getFirstValidKillerAB()
    local pf = workspace:FindFirstChild("Players"); if not pf then return nil end
    local kf = pf:FindFirstChild("Killers"); if not kf then return nil end
    for _, inst in ipairs(kf:GetDescendants()) do
        if inst:IsA("Model") then
            local hum = inst:FindFirstChildOfClass("Humanoid")
            local hrp = inst:FindFirstChild("HumanoidRootPart")
            if hum and hrp and hum.Health > 0 then return inst end
        end
    end
    return nil
end

function getPingAB()
    local ok, val = pcall(function()
        return game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()
    end)
    if ok and val then return val end
    local ok2, val2 = pcall(function() return LocalPlayer:GetNetworkPing() * 1000 end)
    if ok2 and val2 then return val2 end
    return 20
end

function runPlaceSequence()
    if not bsEnabled or bsRunning then return end
    bsRunning = true
    local char = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
    task.wait(bsStartDelay)
    if not char.Parent then bsRunning = false; return end
    local place = Instance.new("Part")
    place.Name, place.Size, place.Transparency = "place", Vector3.new(2,2,2), 0
    place.CanCollide, place.Anchored = false, true
    place.Parent = char
    local oldPP = char.PrimaryPart
    local oldSpeed = bsSpeed and bsSpeed.Value or 16
    if bsMoreDirect then bsMoreDirectRN = true; task.wait(0.01); bsMoreDirectRN = false end
    local st = os.clock()
    while os.clock() - st < bsDuration do
        if not char.Parent or not place.Parent or not bsEnabled then break end
        if bsSpeed then bsSpeed.Value = 0 end
        bsDoitmate = true
        RunService.PreRender:Wait()
    end
    if place and place.Parent then place:Destroy() end
    if char and char.Parent then char.PrimaryPart = oldPP end
    if bsSpeed then bsSpeed.Value = oldSpeed end
    bsDoitmate = false
    if bsMoreDirect then
        bsMoreDirectRN = true; task.wait(0.01); bsMoreDirectEnd = true
        bsMoreDirectRN = false; task.wait(0.01); bsMoreDirectEnd = false
    end
    bsRunning = false
end

function runDashstabSequence()
    if not bsDashstabEnabled or bsRunning then return end
    bsRunning = true
    local char = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
    task.wait(bsDsStartDelay)
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not char.Parent or not hrp then bsRunning = false; return end
    local place = Instance.new("Part")
    place.Name, place.Size, place.Transparency = "place", Vector3.new(2,2,2), 0
    place.CanCollide, place.Anchored = false, true
    place.Parent = char
    local oldPP = char.PrimaryPart
    local oldSpeed = bsSpeed and bsSpeed.Value or 16
    if bsMoreDirect then bsMoreDirectRN = true; task.wait(0.01); bsMoreDirectRN = false end
    local st = os.clock()
    while os.clock() - st < bsDuration do
        if not char.Parent or not place.Parent or not bsDashstabEnabled then break end
        if bsSpeed then bsSpeed.Value = 0 end
        bsDoitmate = true
        RunService.PreRender:Wait()
    end
    if bsSpeed then bsSpeed.Value = oldSpeed end
    bsDoitmate = false
    if bsMoreDirect then
        bsMoreDirectRN = true; task.wait(0.001); bsMoreDirectEnd = true
        bsMoreDirectRN = false; task.wait(0.001); bsMoreDirectEnd = false
    end
    if place and place.Parent then place:Destroy() end
    if char and char.Parent then char.PrimaryPart = oldPP end
    bsRunning = false
end

pcall(function()
    local NetworkModuleAB = require(ReplicatedStorage:WaitForChild("Modules"):WaitForChild("Network"):WaitForChild("Network"))
    local CharReplicationAB = require(ReplicatedStorage:WaitForChild("Systems"):WaitForChild("Player"):WaitForChild("Game"):WaitForChild("CharacterReplication"))
    if hookfunction then
        local oldFire
        local unpackFn = table.unpack or unpack
        oldFire = hookfunction(NetworkModuleAB.FireServerConnection, function(self, connectionName, eventType, ...)
            local args = { ... }
            if connectionName == "UpdateCharacterPosition" then
                local char = LocalPlayer.Character
                local hrp = char and char:FindFirstChild("HumanoidRootPart")
                local killer = getFirstValidKillerAB()
                if killer and hrp then
                    local kHrp = killer:FindFirstChild("HumanoidRootPart")
                    if kHrp then
                        local tCF  = kHrp.CFrame * CFrame.new(0, 0, bsBehindStuds)
                        local tDir = hrp.CFrame * CFrame.new(0, -90000, 0)
                        local tEnd = hrp.CFrame * CFrame.new(0, 0, 0)
                        if bsMoreDirectRN then
                            args[1] = CharReplicationAB.Serialize(tDir, hrp.AssemblyLinearVelocity)
                        elseif bsMoreDirectEnd then
                            args[1] = CharReplicationAB.Serialize(tEnd, hrp.AssemblyLinearVelocity)
                        elseif bsDoitmate then
                            args[1] = CharReplicationAB.Serialize(tCF, hrp.AssemblyLinearVelocity)
                        end
                    end
                end
            end
            return oldFire(self, connectionName, eventType, unpackFn(args))
        end)
    end
end)

function checkDistAB(h1, h2, range)
    if not h1 or not h2 then return false end
    return (h1.Position - h2.Position).Magnitude <= range
end
function hookCharAB(character)
    local hum = character:WaitForChild("Humanoid")
    local animator = hum:FindFirstChild("Animator"); if not animator then return end
    animator.AnimationPlayed:Connect(function(track)
        if not track or not track.Animation then return end
        local killer = getFirstValidKillerAB(); if not killer then return end
        local id = tostring(track.Animation.AnimationId or ""):gsub("%D", "")
        if (id == TARGET_ANIMATION_ID or id == "106086955212611") and bsEnabled then
            if bsDistCheck and not checkDistAB(character.HumanoidRootPart, killer.HumanoidRootPart, bsDistCheckStuds) then return end
            task.spawn(runPlaceSequence)
        elseif (id == DASHSTAB_ANIM_ID or id == "107640065977686") and bsDashstabEnabled then
            if bsDistCheck and not checkDistAB(character.HumanoidRootPart, killer.HumanoidRootPart, bsDistCheckStuds) then return end
            task.spawn(runDashstabSequence)
        end
    end)
end
if LocalPlayer.Character then hookCharAB(LocalPlayer.Character) end
LocalPlayer.CharacterAdded:Connect(hookCharAB)

local lastK, lastKPos, smoothSpd = nil, nil, 0
RunService.Heartbeat:Connect(function(dt)
    if not bsAutoStuds then lastK = nil; smoothSpd = 0; return end
    local killer = getFirstValidKillerAB()
    if killer then
        local kHrp = killer:FindFirstChild("HumanoidRootPart")
        if kHrp then
            local curPos = kHrp.Position
            local rawSpd = 0
            if lastK == killer and lastKPos then
                local hd = Vector3.new(curPos.X,0,curPos.Z) - Vector3.new(lastKPos.X,0,lastKPos.Z)
                rawSpd = hd.Magnitude / dt
            end
            lastK, lastKPos = killer, curPos
            smoothSpd = smoothSpd + (rawSpd - smoothSpd) * math.min(dt*15, 1)
            local fs = math.clamp(smoothSpd, 0, 30)
            local sRun = bsAutoRunStuds
            if bsDetectPing then
                local ping = math.max(getPingAB(), 20)
                sRun = math.max(bsAutoRunStuds - ((ping - 20) / 100) * 1.5, 1.0)
            end
            local slope = (bsAutoStandStuds - sRun) / 26.0
            bsBehindStuds = bsAutoStandStuds - (fs * slope)
        else lastK = nil end
    else lastK = nil; smoothSpd = 0 end
end)

local autoCoinFlipThread
function SetupAutoCoinFlip()
    if autoCoinFlipThread then task.cancel(autoCoinFlipThread); autoCoinFlipThread = nil end
    if not CONFIG.AutoCoinFlip then return end
    local isChance, charges = false, nil
    local function startLoop()
        if autoCoinFlipThread then task.cancel(autoCoinFlipThread) end
        autoCoinFlipThread = task.spawn(function()
            while task.wait(1.85) do
                if CONFIG.AutoCoinFlip and isChance and charges and charges.Text ~= "3" then
                    pcall(function()
                        local re = getRemote()
                        if not re then return end
                        local coinPayload = string.char(3, 8, 0, 0, 0) .. "CoinFlip"
                        re:FireServer("UseActorAbility", { buffer.fromstring(coinPayload) })
                    end)
                end
            end
        end)
    end
    if LocalPlayer.Character and LocalPlayer.Character.Name == "Chance" then
        isChance = true
        pcall(function()
            charges = LocalPlayer.PlayerGui.MainUI.AbilityContainer.Shoot.Charges
        end)
        startLoop()
    end
    LocalPlayer.CharacterAdded:Connect(function(character)
        isChance = false
        if autoCoinFlipThread then task.cancel(autoCoinFlipThread); autoCoinFlipThread = nil end
        if character.Name == "Chance" then
            isChance = true
            task.wait(2)
            pcall(function()
                charges = Players:GetPlayerFromCharacter(character).PlayerGui.MainUI.AbilityContainer.Shoot.Charges
            end)
            startLoop()
        end
    end)
end

local shootConn1, shootConn2, shootConn3
function SetupShootAimHelper()
    local animIds = {}
    pcall(function()
        local assets = ReplicatedStorage:FindFirstChild("Assets")
        if assets then
            local config = require(assets.Survivors.Chance.Config)
            if config and config.Animations then table.insert(animIds, config.Animations.AimGun) end
            local chanceSkins = assets.Skins.Survivors:FindFirstChild("Chance")
            if chanceSkins then
                for _, child in pairs(chanceSkins:GetChildren()) do
                    if child:FindFirstChild("Config") then
                        local skinConfig = require(child.Config)
                        if skinConfig and skinConfig.Animations then table.insert(animIds, skinConfig.Animations.AimGun) end
                    end
                end
            end
        end
    end)
    if shootConn1 then shootConn1:Disconnect(); shootConn1 = nil end
    if shootConn2 then shootConn2:Disconnect(); shootConn2 = nil end
    if shootConn3 then shootConn3:Disconnect(); shootConn3 = nil end
    if not CONFIG.Shoot_Aim_helper then return end

    local function hookCharacter()
        local humanoid = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid")
        if humanoid then
            shootConn1 = humanoid.AnimationPlayed:Connect(function(track)
                if track.Animation and table.find(animIds, track.Animation.AnimationId) then
                    task.spawn(function()
                        local char = LocalPlayer.Character
                        local hrp = char and char:FindFirstChild("HumanoidRootPart"); if not hrp then return end
                        local target, closest = nil, math.huge
                        for _, model in ipairs(killersFolder:GetChildren()) do
                            if model ~= char and model:IsA("Model") and model:FindFirstChild("HumanoidRootPart") then
                                local hum = model:FindFirstChildOfClass("Humanoid")
                                if hum and hum.Health > 0 then
                                    local d = (model.HumanoidRootPart.Position - hrp.Position).Magnitude
                                    if d < closest then closest = d; target = model end
                                end
                            end
                        end
                        if target then
                            local startTime = tick()
                            local originalAutoRotate = humanoid.AutoRotate
                            humanoid.AutoRotate = false
                            if CONFIG.Shoot_360_Spin then
                                local spinThread = task.spawn(function()
                                    while tick() - startTime < CONFIG.Shoot_Aim_helper_look_loock do
                                        hrp.CFrame = hrp.CFrame * CFrame.Angles(0, math.rad(45), 0)
                                        RunService.RenderStepped:Wait()
                                    end
                                end)
                                task.wait(CONFIG.Shoot_Aim_helper_look_loock)
                                if spinThread then task.cancel(spinThread) end
                            end
                            local aimThread = task.spawn(function()
                                while tick() - startTime < CONFIG.Shoot_Aim_helper_look_loock do
                                    if target and target.Parent and target:FindFirstChild("HumanoidRootPart") then
                                        local tHrp = target.HumanoidRootPart
                                        local dir = (tHrp.Position - hrp.Position).Unit
                                        hrp.CFrame = CFrame.lookAt(hrp.Position, hrp.Position + Vector3.new(dir.X, 0, dir.Z))
                                        if CONFIG.Shoot_Aim_helper_method == "HumanoidRoot Lock + Camera Lock" then
                                            Camera.CFrame = CFrame.lookAt(Camera.CFrame.Position, tHrp.Position)
                                        end
                                    end
                                    RunService.RenderStepped:Wait()
                                end
                            end)
                            task.wait(CONFIG.Shoot_Aim_helper_look_loock)
                            if aimThread then task.cancel(aimThread) end
                            humanoid.AutoRotate = originalAutoRotate
                        end
                    end)
                end
            end)
        end
    end
    hookCharacter()
    shootConn2 = LocalPlayer.CharacterAdded:Connect(function() task.wait(1); hookCharacter() end)
    shootConn3 = LocalPlayer.CharacterRemoving:Connect(function()
        if shootConn1 then shootConn1:Disconnect(); shootConn1 = nil end
    end)
end

-- ============================================================
-- ROSE UI (Updated with sections + Emerald default + bigger)
-- ============================================================
local W, H = 720, 440
local CENTER = UDim2.fromScale(0.5, 0.5)
local THEMES = {}
local function theme(name, accent, row, deep, bg)
    THEMES[name] = {accent = accent, row = row, deep = deep, bg = bg}
end
local rgb = Color3.fromRGB
theme("Rose", rgb(215, 35, 80), rgb(42, 26, 36), rgb(12, 8, 12), rgb(20, 11, 17))
theme("Ocean", rgb(30, 135, 220), rgb(22, 34, 50), rgb(7, 11, 18), rgb(11, 18, 29))
theme("Emerald", rgb(25, 165, 105), rgb(21, 42, 34), rgb(7, 14, 11), rgb(10, 23, 18))
theme("Violet", rgb(140, 80, 230), rgb(35, 27, 54), rgb(11, 8, 19), rgb(19, 13, 31))
theme("Gold", rgb(200, 145, 25), rgb(48, 39, 21), rgb(15, 12, 6), rgb(25, 20, 10))
local T = THEMES.Emerald
local WHITE = rgb(245, 232, 236)

local effects, busy, fit = true, true, 1
local panel, panelScale, stroke, rose, roseScale, tabList, popup
local panelPos, roseDragged = CENTER, false
local spins, controls, tabs, logs = {}, {}, {}, {}
local consoleBox

local painted, gradients = {}, {}
local function make(class, props, parent)
    local o = Instance.new(class)
    for k, v in pairs(props) do o[k] = v end
    o.Parent = parent
    return o
end

local function round(o, r)
    make("UICorner", {CornerRadius = UDim.new(0, r or 4)}, o)
end

local function anim(o, time, goal, style, dir)
    if not effects then
        for k, v in pairs(goal) do o[k] = v end
        return
    end
    local t = TweenService:Create(o, TweenInfo.new(time, style or Enum.EasingStyle.Quint, dir or Enum.EasingDirection.Out), goal)
    t:Play()
    return t
end

local function paint(o, prop, get)
    painted[o] = painted[o] or {}
    painted[o][prop] = get
    o[prop] = get()
end

local function key(name)
    return function() return T[name] end
end

local function glowColors()
    return ColorSequence.new({
        ColorSequenceKeypoint.new(0, T.accent),
        ColorSequenceKeypoint.new(0.5, T.accent:Lerp(Color3.new(), 0.75)),
        ColorSequenceKeypoint.new(1, T.accent),
    })
end

local function applyTheme(name)
    T = THEMES[name] or T
    for o, props in pairs(painted) do
        if not o.Parent then
            painted[o] = nil
        else
            for prop, get in pairs(props) do anim(o, 0.4, {[prop] = get()}) end
        end
    end
    for _, g in ipairs(gradients) do g.Color = glowColors() end
end

local function logUi(text)
    table.insert(logs, os.date("[%H:%M:%S] ") .. text)
    if #logs > 100 then table.remove(logs, 1) end
    if consoleBox then consoleBox.Text = table.concat(logs, "\n") end
end

local function label(parent, text, props)
    local l = make("TextLabel", {
        BackgroundTransparency = 1, Font = Enum.Font.GothamMedium, TextSize = 14,
        TextColor3 = WHITE, Text = text, TextXAlignment = Enum.TextXAlignment.Left,
    }, parent)
    for k, v in pairs(props) do l[k] = v end
    return l
end

local function button(parent, text, size)
    local b = make("TextButton", {
        Size = size, BorderSizePixel = 0, AutoButtonColor = false,
        Font = Enum.Font.GothamMedium, TextSize = 14, TextColor3 = WHITE, Text = text,
    }, parent)
    round(b)
    paint(b, "BackgroundColor3", key("row"))
    return b
end

local function list(parent, gap)
    make("UIListLayout", {Padding = UDim.new(0, gap or 12), SortOrder = Enum.SortOrder.LayoutOrder}, parent)
end

local function scroller(parent, props)
    local s = make("ScrollingFrame", {
        BackgroundTransparency = 1, BorderSizePixel = 0, CanvasSize = UDim2.new(),
        AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollBarThickness = 3,
        ScrollingDirection = Enum.ScrollingDirection.Y,
    }, parent)
    for k, v in pairs(props) do s[k] = v end
    list(s)
    make("UIPadding", {PaddingTop = UDim.new(0, 3), PaddingBottom = UDim.new(0, 8), PaddingLeft = UDim.new(0, 3)}, s)
    return s
end

local function glow(target)
    local g = make("UIGradient", {Color = glowColors()}, target)
    table.insert(gradients, g)
    local t = TweenService:Create(g, TweenInfo.new(3, Enum.EasingStyle.Linear, Enum.EasingDirection.Out, -1), {Rotation = 360})
    t:Play()
    table.insert(spins, t)
end

local function setEffects(on)
    effects = on
    for _, t in ipairs(spins) do
        if on then t:Play() else t:Pause() end
    end
end

local function isPress(input)
    return input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch
end

local function track(input, onMove, onEnd)
    local mouse = input.UserInputType == Enum.UserInputType.MouseButton1
    local moving, ending
    moving = UserInputService.InputChanged:Connect(function(c)
        if c == input or (mouse and c.UserInputType == Enum.UserInputType.MouseMovement) then onMove(c.Position) end
    end)
    ending = input.Changed:Connect(function()
        if input.UserInputState == Enum.UserInputState.End then
            moving:Disconnect()
            ending:Disconnect()
            if onEnd then onEnd() end
        end
    end)
end

local function draggable(handle, target, onMove)
    handle.InputBegan:Connect(function(input)
        if not isPress(input) then return end
        if target == rose then roseDragged = false end
        if busy then return end
        local start, startPos = input.Position, target.Position
        track(input, function(p)
            local d = p - start
            if d.Magnitude < 6 or busy then return end
            target.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
            onMove(target.Position)
        end)
    end)
end

local gui = make("ScreenGui", {Name = "PlantsakenUI", ResetOnSpawn = false, ZIndexBehavior = Enum.ZIndexBehavior.Sibling}, PlayerGui)

local camera = workspace.CurrentCamera
local function getFit()
    local v = camera.ViewportSize
    return math.min(1, v.X * 0.9 / W, v.Y * 0.8 / H)
end
fit = getFit()

local function tap(b, fn)
    local start, scroll, last = nil, nil, 0
    local page = b:FindFirstAncestorOfClass("ScrollingFrame")
    local scale = make("UIScale", {}, b)
    b.InputBegan:Connect(function(input)
        if not isPress(input) then return end
        start, scroll = input.Position, page and page.CanvasPosition
        anim(scale, 0.1, {Scale = 0.96})
    end)
    local function release() anim(scale, 0.25, {Scale = 1}, Enum.EasingStyle.Back) end
    b.InputEnded:Connect(release)
    b.MouseLeave:Connect(release)
    b.Activated:Connect(function(input)
        if start and input and isPress(input) and (input.Position - start).Magnitude > 10 then return end
        if page and scroll and (page.CanvasPosition - scroll).Magnitude > 4 then return end
        if os.clock() - last < 0.25 then return end
        last = os.clock()
        fn()
    end)
end

local function border(o)
    local st = make("UIStroke", {Thickness = 1.5, Transparency = 0.45, ApplyStrokeMode = Enum.ApplyStrokeMode.Border}, o)
    paint(st, "Color", key("accent"))
end

local function addSection(page, text)
    local l = make("TextLabel", {
        Size = UDim2.new(1, -16, 0, 30), BackgroundTransparency = 1,
        Font = Enum.Font.GothamBold, TextSize = 13,
        Text = "  " .. text, TextXAlignment = Enum.TextXAlignment.Left,
    }, page)
    paint(l, "TextColor3", key("accent"))
    return l
end

local function closeUI()
    if busy then return end
    busy = true
    if popup then popup:Destroy() popup = nil end
    local q, i = Enum.EasingStyle.Quad, Enum.EasingDirection.In
    anim(panelScale, 0.25, {Scale = 0.85 * fit}, q, i)
    anim(stroke, 0.25, {Transparency = 1}, q, i)
    local t = anim(panel, 0.25, {GroupTransparency = 1, Position = panelPos + UDim2.fromOffset(0, 30)}, q, i)
    if t then t.Completed:Wait() end
    panel.Visible = false
    rose.Visible = true
    rose.Rotation = effects and -90 or 0
    anim(rose, 0.4, {Rotation = 0}, Enum.EasingStyle.Back)
    local r = anim(roseScale, 0.4, {Scale = 1}, Enum.EasingStyle.Back)
    if r then r.Completed:Wait() end
    busy = false
    logUi("Window closed")
end

local function openUI()
    busy = true
    if rose.Visible then
        anim(rose, 0.2, {Rotation = 90})
        local r = anim(roseScale, 0.2, {Scale = 0}, Enum.EasingStyle.Back, Enum.EasingDirection.In)
        if r then r.Completed:Wait() end
        rose.Visible = false
    end
    panel.Visible = true
    anim(panel, 0.35, {GroupTransparency = 0, Position = panelPos})
    anim(stroke, 0.35, {Transparency = 0})
    local t = anim(panelScale, 0.35, {Scale = fit}, Enum.EasingStyle.Back)
    if t then t.Completed:Wait() end
    busy = false
    logUi("Window opened")
end

local function showTab(chosen)
    for _, t in ipairs(tabs) do
        t.on = t == chosen
        t.page.Visible = t.on
        anim(t.button, 0.25, {BackgroundColor3 = t.on and T.accent or T.row})
        anim(t.mark, 0.3, {Size = UDim2.new(0, 4, t.on and 0.7 or 0, 0)}, Enum.EasingStyle.Back)
    end
    chosen.page.Position = UDim2.fromOffset(186, 54)
    anim(chosen.page, 0.3, {Position = UDim2.fromOffset(150, 54)})
    logUi("Tab: " .. chosen.name)
end

local function addTab(name)
    local tab = {name = name, on = false, button = button(tabList, name, UDim2.new(1, -8, 0, 40))}
    paint(tab.button, "BackgroundColor3", function() return tab.on and T.accent or T.row end)
    tab.mark = make("Frame", {
        AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 3, 0.5, 0),
        Size = UDim2.fromOffset(4, 0), BorderSizePixel = 0, BackgroundColor3 = WHITE,
    }, tab.button)
    round(tab.mark, 2)
    tab.page = scroller(panel, {Visible = false, Position = UDim2.fromOffset(150, 54), Size = UDim2.new(1, -156, 1, -60)})
    table.insert(tabs, tab)
    tap(tab.button, function() showTab(tab) end)
    return tab.page
end

local function toCode(data)
    local json = HttpService:JSONEncode(data)
    return (json:gsub(".", function(c) return string.format("%02X", string.byte(c)) end))
end

local function fromCode(code)
    code = code:gsub("%s", "")
    if #code == 0 or #code % 2 ~= 0 or code:find("%X") then return nil end
    local json = code:gsub("%x%x", function(h) return string.char(tonumber(h, 16)) end)
    local ok, data = pcall(HttpService.JSONDecode, HttpService, json)
    if ok and type(data) == "table" then return data end
    return nil
end

local function addToggle(page, id, text, callback)
    local row = button(page, "", UDim2.new(1, -16, 0, 50))
    border(row)
    label(row, text, {Position = UDim2.fromOffset(12, 0), Size = UDim2.new(1, -70, 1, 0)})
    local slot = make("Frame", {
        AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0),
        Size = UDim2.fromOffset(44, 22), BorderSizePixel = 0,
    }, row)
    round(slot)
    local knob = make("Frame", {Position = UDim2.fromOffset(3, 3), Size = UDim2.fromOffset(16, 16), BorderSizePixel = 0, BackgroundColor3 = WHITE}, slot)
    round(knob, 2)
    local on = false
    paint(slot, "BackgroundColor3", function() return on and T.accent or T.deep end)
    local function set(v)
        if type(v) ~= "boolean" or v == on then return end
        on = v
        callback(on)
        anim(knob, 0.2, {Position = UDim2.fromOffset(on and 25 or 3, 3)})
        anim(slot, 0.2, {BackgroundColor3 = on and T.accent or T.deep})
        logUi(text .. ": " .. (on and "on" or "off"))
    end
    tap(row, function() set(not on) end)
    controls[id] = {get = function() return on end, set = set}
end

local function addSlider(page, id, text, min, max, default, callback)
    local row = make("Frame", {Size = UDim2.new(1, -16, 0, 72), BorderSizePixel = 0}, page)
    round(row)
    paint(row, "BackgroundColor3", key("row"))
    border(row)
    local title = label(row, text .. ": " .. default, {Position = UDim2.fromOffset(12, 6), Size = UDim2.new(1, -24, 0, 22)})
    local bar = make("Frame", {Position = UDim2.fromOffset(22, 46), Size = UDim2.new(1, -44, 0, 6), BorderSizePixel = 0}, row)
    round(bar, 3)
    paint(bar, "BackgroundColor3", key("deep"))
    local a0 = (default - min) / (max - min)
    local fill = make("Frame", {Size = UDim2.fromScale(a0, 1), BorderSizePixel = 0}, bar)
    round(fill, 3)
    paint(fill, "BackgroundColor3", key("accent"))
    local grab = make("TextButton", {AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(a0, 0.5), Size = UDim2.fromOffset(38, 38), BackgroundTransparency = 1, Text = ""}, bar)
    local dot = make("Frame", {AnchorPoint = Vector2.new(0.5, 0.5), Position = CENTER, Size = UDim2.fromOffset(22, 22), BackgroundColor3 = WHITE, BorderSizePixel = 0}, grab)
    round(dot, 11)
    local ring = make("UIStroke", {Thickness = 3}, dot)
    paint(ring, "Color", key("accent"))
    local value = default

    local function set(v)
        if type(v) ~= "number" then return end
        value = math.clamp(math.floor(v + 0.5), min, max)
        local a = (value - min) / (max - min)
        anim(fill, 0.08, {Size = UDim2.fromScale(a, 1)})
        anim(grab, 0.08, {Position = UDim2.fromScale(a, 0.5)})
        title.Text = text .. ": " .. value
        callback(value)
    end

    local held = false
    grab.InputBegan:Connect(function(input)
        if held or not isPress(input) then return end
        held = true
        page.ScrollingEnabled = false
        anim(dot, 0.2, {Size = UDim2.fromOffset(30, 30)}, Enum.EasingStyle.Back)
        anim(dot.UICorner, 0.2, {CornerRadius = UDim.new(0, 15)})
        local startX, startValue = input.Position.X, value
        track(input, function(p)
            set(startValue + (p.X - startX) / bar.AbsoluteSize.X * (max - min))
        end, function()
            held = false
            page.ScrollingEnabled = true
            anim(dot, 0.2, {Size = UDim2.fromOffset(22, 22)})
            anim(dot.UICorner, 0.2, {CornerRadius = UDim.new(0, 11)})
            logUi(text .. ": " .. value)
        end)
    end)
    controls[id] = {get = function() return value end, set = set}
end

local function addSelector(page, id, text, options, multi, callback)
    local row = button(page, "", UDim2.new(1, -16, 0, 50))
    border(row)
    local caption = label(row, "", {Position = UDim2.fromOffset(12, 0), Size = UDim2.new(1, -24, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd})
    local selected = {}
    local function get()
        local result = {}
        for _, o in ipairs(options) do
            if selected[o] then table.insert(result, o) end
        end
        return result
    end
    local function changed()
        local count = #get()
        caption.Text = text .. ": " .. (id == "theme" and (get()[1] or "Emerald") or count .. " selected")
        callback(get())
        logUi(text .. ": " .. (count > 0 and table.concat(get(), ", ") or "None"))
    end
    local function set(v)
        if type(v) ~= "table" then return end
        table.clear(selected)
        for _, o in ipairs(options) do
            if table.find(v, o) then
                selected[o] = true
                if not multi then break end
            end
        end
        changed()
    end
    caption.Text = text .. ": 0 selected"

    tap(row, function()
        if popup then return end
        popup = make("TextButton", {
            Size = UDim2.fromScale(1, 1), ZIndex = 10, Text = "", AutoButtonColor = false,
            BackgroundColor3 = Color3.new(0, 0, 0), BackgroundTransparency = 1,
        }, panel)
        anim(popup, 0.2, {BackgroundTransparency = 0.35})
        local box = make("Frame", {AnchorPoint = Vector2.new(0.5, 0.5), Position = CENTER, Size = UDim2.fromOffset(330, 280), Active = true}, popup)
        paint(box, "BackgroundColor3", key("deep"))
        round(box)
        paint(make("UIStroke", {Thickness = 2}, box), "Color", key("accent"))
        local scale = make("UIScale", {Scale = 0.7}, box)
        anim(scale, 0.25, {Scale = 1}, Enum.EasingStyle.Back)
        label(box, text, {Position = UDim2.fromOffset(12, 6), Size = UDim2.new(1, -50, 0, 30), Font = Enum.Font.GothamBold})
        local x = button(box, "×", UDim2.fromOffset(28, 28))
        x.Position = UDim2.new(1, -36, 0, 7)
        x.TextSize = 22
        local function shut()
            if popup then popup:Destroy() popup = nil end
        end
        x.Activated:Connect(shut)
        local items = scroller(box, {Position = UDim2.fromOffset(10, 42), Size = UDim2.new(1, -20, 1, multi and -90 or -50)})
        for _, o in ipairs(options) do
            local b = button(items, o, UDim2.new(1, -8, 0, 34))
            paint(b, "BackgroundColor3", function() return selected[o] and T.accent or T.row end)
            tap(b, function()
                if multi then
                    selected[o] = (not selected[o]) or nil
                    anim(b, 0.15, {BackgroundColor3 = selected[o] and T.accent or T.row})
                    changed()
                else
                    set({o})
                    shut()
                end
            end)
        end
        if multi then
            local done = button(box, "Done", UDim2.new(1, -20, 0, 34))
            done.Position = UDim2.new(0, 10, 1, -42)
            done.Activated:Connect(shut)
        end
    end)
    controls[id] = {get = get, set = set}
end

local espPage, autoBlockPage, survivalPage, aimbotPage, killerPage, backstabPage, configPage, consolePage

local steps = {
    {"window", function()
        panel = make("CanvasGroup", {AnchorPoint = Vector2.new(0.5, 0.5), Position = CENTER, Size = UDim2.fromOffset(W, H), BorderSizePixel = 0, Visible = false, GroupTransparency = 1}, gui)
        round(panel)
        paint(panel, "BackgroundColor3", key("bg"))
        stroke = make("UIStroke", {Color = Color3.new(1, 1, 1), Thickness = 3, Transparency = 1}, panel)
        glow(stroke)
        panelScale = make("UIScale", {Scale = 0.85 * fit}, panel)
        local bar = make("Frame", {Size = UDim2.new(1, 0, 0, 44), BorderSizePixel = 0}, panel)
        paint(bar, "BackgroundColor3", key("deep"))
        label(bar, "🌱 Plantsaken", {Position = UDim2.fromOffset(16, 0), Size = UDim2.new(1, -70, 1, 0), Font = Enum.Font.GothamBold, TextSize = 18})
        local close = button(bar, "×", UDim2.fromOffset(30, 30))
        close.Position = UDim2.new(1, -38, 0, 7)
        close.TextSize = 24
        close.Activated:Connect(closeUI)
        close.MouseEnter:Connect(function() anim(close, 0.15, {BackgroundColor3 = T.accent}) end)
        close.MouseLeave:Connect(function() anim(close, 0.15, {BackgroundColor3 = T.row}) end)
        local accent = make("Frame", {Position = UDim2.fromOffset(0, 44), Size = UDim2.new(1, 0, 0, 2), BorderSizePixel = 0, BackgroundColor3 = Color3.new(1, 1, 1)}, panel)
        glow(accent)
        draggable(bar, panel, function(p) panelPos = p end)
    end},
    {"open button", function()
        rose = make("TextButton", {AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0, 60, 0.5, 0), Size = UDim2.fromOffset(84, 48), BackgroundColor3 = Color3.new(0, 0, 0), AutoButtonColor = false, Text = "🌱", TextSize = 30, Visible = false}, gui)
        round(rose)
        glow(make("UIStroke", {Color = Color3.new(1, 1, 1), Thickness = 3, ApplyStrokeMode = Enum.ApplyStrokeMode.Border}, rose))
        roseScale = make("UIScale", {Scale = 0}, rose)
        draggable(rose, rose, function() roseDragged = true end)
        rose.MouseEnter:Connect(function() anim(roseScale, 0.15, {Scale = 1.12}) end)
        rose.MouseLeave:Connect(function() if not busy then anim(roseScale, 0.15, {Scale = 1}) end end)
        rose.Activated:Connect(function()
            if not roseDragged and not busy then openUI() end
        end)
    end},
    {"tabs", function()
        tabList = scroller(panel, {Position = UDim2.fromOffset(8, 54), Size = UDim2.new(0, 134, 1, -60)})
        espPage       = addTab("👁")
        autoBlockPage = addTab("🛡")
        survivalPage  = addTab("👤")
        aimbotPage    = addTab("🔫")
        killerPage    = addTab("🪓")
        backstabPage  = addTab("🗡")
        configPage    = addTab("🔧")
        consolePage   = addTab("⚙️")
    end},
    {"esp controls", function()
        addSection(espPage, "Player ESP")
        addToggle(espPage, "EspKiller", "Killer ESP", function(v) ESP_CFG.EspKiller = v end)
        addToggle(espPage, "EspSurv",   "Survivor ESP", function(v) ESP_CFG.EspSurv = v end)
        addSection(espPage, "Object ESP")
        addToggle(espPage, "EspGen",    "Generator ESP", function(v)
            ESP_CFG.EspGen = v
            if v then pcall(ESP_UpdateGens) end
        end)
        addToggle(espPage, "EspItem",   "Item ESP", function(v) ESP_CFG.EspItem = v end)
        addToggle(espPage, "EspGear",   "Gear ESP", function(v)
            ESP_CFG.EspGear = v
            if v then
                task.spawn(function()
                    for _, inst in ipairs(workspace:GetDescendants()) do
                        if inst:IsA("ProximityPrompt") then pcall(ESP_RegisterGear, inst) end
                    end
                end)
            end
        end)
        addSection(espPage, "ESP Style")
        addToggle(espPage, "OutlineOnly", "Outline Only", function(v) ESP_CFG.OutlineOnly = v end)
        addToggle(espPage, "NoOutline",   "Fill Only (No Outline)", function(v) ESP_CFG.NoOutline = v end)
        addSection(espPage, "Actions")
        addToggle(espPage, "ClearESP", "Clear All ESP (click to clear)", function(v)
            if v then
                for m in pairs(ESP_Cache) do ESP_Drop(m) end
                ESP_Cache = {}; ESP_GearCache = {}
            end
        end)
    end},
    {"auto block controls", function()
        addSection(autoBlockPage, "Auto Block")
        addToggle(autoBlockPage, "AutoBlock", "Auto Block", setAutoBlock)
        addSelector(autoBlockPage, "BlockMode", "Block Ability", { "Guest 1337", "007n7" }, false, function(c)
            if #c > 0 then _G.BlockMode = c[1] end
        end)
        addSection(autoBlockPage, "Hitbox Visual")
        addToggle(autoBlockPage, "ShowHitboxVisual", "Show Hitbox Visual", function(v) Settings.ShowHitboxVisual = v end)
        addSlider(autoBlockPage, "HitboxLength", "Hitbox Length", 6, 20, 9, function(v) Settings.HitboxLength = v end)
        addSlider(autoBlockPage, "HitboxWidth",  "Hitbox Width",  4, 20, 6, function(v) Settings.HitboxWidth  = v end)
        addSlider(autoBlockPage, "HitboxHeight", "Hitbox Height", 4, 20, 7, function(v) Settings.HitboxHeight = v end)
        addSlider(autoBlockPage, "HitboxTransparency",  "Hitbox Transparency",  0, 1, 0.45, function(v) Settings.HitboxTransparency  = v end)
        addSlider(autoBlockPage, "OutlineTransparency", "Outline Transparency", 0, 1, 0.4,  function(v) Settings.OutlineTransparency = v end)
    end},
    {"survival controls", function()
        addSection(survivalPage, "Veeronica")
        addToggle(survivalPage, "VeerAutoTrick", "Auto Trick (Veeronica)", function(v)
            if v then VeerATStart() else VeerATStop() end
        end)
        addSection(survivalPage, "Shedletsky")
        addToggle(survivalPage, "ShadAutoSlash", "Auto Slash (Shedletsky)", function(v)
            ShadAutoSlash.Enabled = v; ShadAutoSlash_FUNC()
        end)
        addSlider(survivalPage, "ShadSlashDelay", "Slash Delay", 0.05, 1, 0.1, function(v)
            ShadAutoSlash.Delay = v
            if ShadAutoSlash.Enabled then ShadAutoSlash_FUNC() end
        end)
        addSlider(survivalPage, "ShadSlashDist", "Slash Distance", 3, 30, 10, function(v) ShadAutoSlash.Distance = v end)
        addSection(survivalPage, "HDT")
        addToggle(survivalPage, "HDTEnabled", "HDT Enabled", function(v)
            HDT.enabled = v
            if v then HDT_StartWatcher() else HDT_StopWatcher() end
        end)
        addSlider(survivalPage, "HDTSpeed",    "HDT Speed",    20, 100, 40, function(v) HDT.speed = v end)
        addSlider(survivalPage, "HDTDelay",    "HDT Delay",     0, 0.5, 0.05, function(v) HDT.delay = v end)
        addSlider(survivalPage, "HDTDuration", "HDT Duration", 0.2, 2, 0.6, function(v) HDT.duration = v end)
    end},
    {"aimbot controls", function()
        addSection(aimbotPage, "Godsaken Punch")
        addToggle(aimbotPage, "AutoPunch", "Auto Punch", function(v) CONFIG.AutoPunch = v end)
        addSlider(aimbotPage, "PunchSmooth", "Punch Tracking Smoothness", 1, 100, 80, function(v) CONFIG.AutoPunchAccuracy = v end)
        addToggle(aimbotPage, "PunchAimbot", "Enable Punch Aimbot", function(v) CONFIG.PunchAimbot = v end)
        addSlider(aimbotPage, "Prediction",   "Prediction",   0, 1, 0.3, function(v) CONFIG.Prediction = v end)
        addSlider(aimbotPage, "AimbotRange",  "Aimbot Range", 10, 200, 100, function(v) CONFIG.AimbotRange = v end)
        addSlider(aimbotPage, "DepthOffset",  "Depth Offset", -5, 5, 0, function(v) CONFIG.DepthOffset = v end)
        addSection(aimbotPage, "GH Aimbot")
        addToggle(aimbotPage, "GHAimbotEnabled", "Enable GH Aimbot", function(v)
            Settings.GlobalAimbotEnabled = v
            if v then GH_Aimbot_Start() else GH_Aimbot_Stop() end
        end)
        addSelector(aimbotPage, "GHAimbotChars", "Aimbot Characters",
            { "Guest1337", "Shedlekey", "TwoTime", "Chance", "Pizza", "JaneDoe" }, true,
            function(chosen)
                GH_Aimbot.Selected = chosen
                GH_Aimbot_ApplySelection()
            end)
        addSelector(aimbotPage, "GHAimbotMode", "Aimbot Mode",
            { "Character Lock", "Char + Cam Lock" }, false,
            function(c) if #c > 0 then Settings.GlobalAimbotMode = c[1]; GH_Aimbot.GlobalMode = c[1] end end)
        addSlider(aimbotPage, "GHAimbotChanceDelay", "Chance Delay", 0, 2, 0.3, function(v) Settings.AimbotGH_Chance_Delay = v end)
        addToggle(aimbotPage, "GHAimbotChanceFreeze", "Chance Freeze Char", function(v) Settings.AimbotGH_Chance_FreezeChar = v end)
        addSection(aimbotPage, "Silent Aim Dusekkar")
        addToggle(aimbotPage, "SilentAimDusekkar", "Silent Aim Dusekkar", function(v)
            _SilentAimDusekkarEnabled = v
            if v then pcall(EnsureDusekkarHook) end
        end)
        addSelector(aimbotPage, "DusekkarTarget", "Dusekkar Target",
            { "Killer", "Survivor" }, false,
            function(c) if #c > 0 then Settings.DusekkarTargetMode = c[1] end end)
        addSlider(aimbotPage, "DusekkarPredict", "Dusekkar Predict", 0, 5, 0.5, function(v) Settings.DusekkarPredict = v end)
        addSection(aimbotPage, "Chance Aim")
        addSelector(aimbotPage, "AimMethod", "Aim Method",
            { "HumanoidRoot Lock", "HumanoidRoot Lock + Camera Lock" }, false,
            function(c) if #c > 0 then CONFIG.Shoot_Aim_helper_method = c[1] end end)
        addToggle(aimbotPage, "ShootAimHelper", "Shoot Aim Helper", function(v) CONFIG.Shoot_Aim_helper = v; SetupShootAimHelper() end)
        addSlider(aimbotPage, "AimLockTime", "Lock Aim (seconds)", 1, 2, 1.6, function(v) CONFIG.Shoot_Aim_helper_look_loock = v end)
        addToggle(aimbotPage, "Shoot360Spin", "Shoot 360 Spin", function(v) CONFIG.Shoot_360_Spin = v end)
        addToggle(aimbotPage, "AutoCoinFlip", "Auto Coin Flip", function(v) CONFIG.AutoCoinFlip = v; SetupAutoCoinFlip() end)
    end},
    {"killer controls", function()
        addSection(killerPage, "Void Rush (Noli)")
        addToggle(killerPage, "VoidRushControl", "Void Rush Control", setVoidRushControl)
        addSlider(killerPage, "NoliTurnMult", "Noli Turn Mult", 100, 5000, 1000, function(v)
            CONFIG.NoliTurnMult = v; if CONFIG.VoidRushControl then ApplyVoidRushControl() end
        end)
        addSlider(killerPage, "NoliTurnSpeed", "Noli Turn Speed", 1000, 50000, 10000, function(v)
            CONFIG.NoliTurnSpeed = v; if CONFIG.VoidRushControl then ApplyVoidRushControl() end
        end)
    end},
    {"backstab controls", function()
        addSection(backstabPage, "Backstab")
        addToggle(backstabPage, "BsEnabled",  "Enable Auto Backstab", function(v) bsEnabled = v end)
        addToggle(backstabPage, "BsDashstab", "Enable Dashstab",     function(v) bsDashstabEnabled = v end)
        addSection(backstabPage, "Auto Studs")
        addToggle(backstabPage, "BsAutoStuds", "Auto Studs",          function(v) bsAutoStuds = v end)
        addToggle(backstabPage, "BsDetectPing", "Detect Ping",        function(v) bsDetectPing = v end)
        addToggle(backstabPage, "BsMoreDirect", "More Direct",        function(v) bsMoreDirect = v end)
        addToggle(backstabPage, "BsDistCheck",  "Distance Check",     function(v) bsDistCheck = v end)
        addSection(backstabPage, "Settings")
        addSlider(backstabPage, "BsDistStuds",  "Distance Check Studs", 1, 20, 7, function(v) bsDistCheckStuds = v end)
        addSlider(backstabPage, "BsStartDelay", "Start Delay", 0, 1, 0.05, function(v) bsStartDelay = v end)
        addSlider(backstabPage, "BsDuration",   "Duration", 0.05, 1, 0.2, function(v) bsDuration = v end)
        addSlider(backstabPage, "BsBehindStuds", "Behind Studs", 1, 10, 4, function(v) bsBehindStuds = v end)
        addSlider(backstabPage, "BsAutoStand", "Auto Stand Studs", 1, 10, 5.5, function(v) bsAutoStandStuds = v end)
        addSlider(backstabPage, "BsAutoRun",   "Auto Run Studs",   1, 10, 3.4, function(v) bsAutoRunStuds = v end)
    end},
    {"config controls", function()
        addSection(configPage, "Appearance")
        addSelector(configPage, "theme", "Theme", {"Rose", "Ocean", "Emerald", "Violet", "Gold"}, false, function(c)
            if c[1] then applyTheme(c[1]) end
        end)
        controls.theme.set({"Emerald"})
        addToggle(configPage, "noEffects", "Disable effects and animations", function(on) setEffects(not on) end)
        addSection(configPage, "Debug")
        addToggle(configPage, "DebugLog", "Debug Log", function(v) CONFIG.DEBUG = v end)
        addSection(configPage, "Config")
        local save = button(configPage, "Save config (make code)", UDim2.new(1, -16, 0, 40))
        local code = make("TextBox", {Size = UDim2.new(1, -16, 0, 90), BorderSizePixel = 0, Font = Enum.Font.Code, TextSize = 13, TextColor3 = WHITE, TextWrapped = true, MultiLine = true, ClearTextOnFocus = false, Text = "", PlaceholderText = "Your code goes here"}, configPage)
        paint(code, "BackgroundColor3", key("deep"))
        local loadBtn = button(configPage, "Load config", UDim2.new(1, -16, 0, 40))
        tap(save, function()
            local data = {}
            for id, c in pairs(controls) do data[id] = c.get() end
            code.Text = toCode(data)
            code:CaptureFocus()
            code.SelectionStart = 1
            code.CursorPosition = #code.Text + 1
            logUi("Config saved. Copy the code to keep it")
        end)
        tap(loadBtn, function()
            local data = fromCode(code.Text)
            if not data then
                logUi("Load failed: that code is not valid")
                loadBtn.Text = "Invalid code"
            else
                for id, v in pairs(data) do
                    if controls[id] then controls[id].set(v) end
                end
                logUi("Config loaded")
                loadBtn.Text = "Loaded!"
            end
            task.wait(1.5)
            loadBtn.Text = "Load config"
        end)
        camera:GetPropertyChangedSignal("ViewportSize"):Connect(function()
            fit = getFit()
            if panel.Visible and not busy then panelScale.Scale = fit end
        end)
    end},
    {"console controls", function()
        local row = make("Frame", {Size = UDim2.new(1, -16, 0, 36), BackgroundTransparency = 1}, consolePage)
        local clear = button(row, "Clear", UDim2.new(0.5, -3, 1, 0))
        local copy = button(row, "Copy", UDim2.new(0.5, -3, 1, 0))
        copy.Position = UDim2.new(0.5, 3, 0, 0)
        consoleBox = make("TextBox", {Size = UDim2.new(1, -16, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BorderSizePixel = 0, Font = Enum.Font.Code, TextSize = 13, TextColor3 = WHITE, TextWrapped = true, MultiLine = true, ClearTextOnFocus = false, TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top, Text = table.concat(logs, "\n")}, consolePage)
        paint(consoleBox, "BackgroundColor3", key("deep"))
        tap(clear, function()
            table.clear(logs)
            consoleBox.Text = ""
        end)
        tap(copy, function()
            consoleBox:CaptureFocus()
            consoleBox.SelectionStart = 1
            consoleBox.CursorPosition = #consoleBox.Text + 1
        end)
        consoleBox.FocusLost:Connect(function() consoleBox.Text = table.concat(logs, "\n") end)
    end},
}

-- Loading screen
local loader = make("CanvasGroup", {AnchorPoint = Vector2.new(0.5, 0.5), Position = CENTER, Size = UDim2.fromOffset(320, 200), BackgroundColor3 = T.deep, GroupTransparency = 1}, gui)
round(loader, 6)
local loaderScale = make("UIScale", {Scale = 0.7 * fit}, loader)

local function centered(parent, text, y, size)
    return label(parent, text, {Position = UDim2.fromOffset(0, y), Size = UDim2.new(1, 0, 0, size + 14), TextSize = size, Font = Enum.Font.GothamBold, TextXAlignment = Enum.TextXAlignment.Center})
end

local flower = centered(loader, "🌱", 40, 60)
local name = centered(loader, "Plantsaken", 125, 28)

anim(loader, 0.5, {GroupTransparency = 0})
anim(loaderScale, 0.5, {Scale = fit}, Enum.EasingStyle.Back)
task.wait(1.4)

anim(flower, 0.5, {Position = UDim2.fromOffset(0, 12)}, Enum.EasingStyle.Back)
anim(name, 0.4, {Position = UDim2.fromOffset(0, -40), TextTransparency = 1}, Enum.EasingStyle.Quint, Enum.EasingDirection.In)
task.wait(0.4)

local status = centered(loader, "Loading features", 220, 18)
local back = make("Frame", {Position = UDim2.fromOffset(30, 250), Size = UDim2.new(1, -60, 0, 10), BackgroundColor3 = T.row, BorderSizePixel = 0}, loader)
round(back)
local fill = make("Frame", {Size = UDim2.fromScale(0, 1), BackgroundColor3 = T.accent, BorderSizePixel = 0}, back)
round(fill)
anim(status, 0.4, {Position = UDim2.fromOffset(0, 100)})
anim(back, 0.5, {Position = UDim2.fromOffset(30, 145)})
task.wait(0.5)

local failed = 0
for i, step in ipairs(steps) do
    status.Text = "Loading " .. step[1] .. "..."
    local ok, err = pcall(step[2])
    if ok then
        logUi("Loaded " .. step[1])
    else
        failed += 1
        logUi("Failed to load " .. step[1] .. ": " .. tostring(err))
        warn(err)
    end
    anim(fill, 0.2, {Size = UDim2.fromScale(i / #steps, 1)})
    task.wait(0.25)
end

status.Text = failed == 0 and "Ready!" or "Loaded with errors (see output)"
task.wait(0.6)
anim(loaderScale, 0.3, {Scale = 1.15 * fit})
anim(loader, 0.3, {GroupTransparency = 1})
task.wait(0.3)
loader:Destroy()

showTab(tabs[1])
openUI()

log("PLANTSAKEN 1.2.5 loaded (optimized)")
print("[Plantsaken] loaded OK")
