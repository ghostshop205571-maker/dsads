-- MAKIMA v13 -- botoes Lagger do Cenarios (Normal/Carry Lagger + Carry SPD); titulo "MAKIMA.exe"
local _S = {}
repeat task.wait() until game:IsLoaded()
local Players,RunService,UIS,TS,Lighting,HS = game:GetService("Players"),game:GetService("RunService"),game:GetService("UserInputService"),game:GetService("TweenService"),game:GetService("Lighting"),game:GetService("HttpService")
local LP = Players.LocalPlayer
local SoundService = game:GetService("SoundService")
local CoreGui = game:GetService("CoreGui")

-- =============== INICIO SCRIPT PRINCIPAL ===============
local NS,CS = 60,23

-- =============== SONS DO HUB ===============
local SOUND_TAB_CLICK = ""

local soundTabClick = Instance.new("Sound")
soundTabClick.SoundId = SOUND_TAB_CLICK
soundTabClick.Volume = 0.5
soundTabClick.Parent = SoundService


local function playSound(snd)
    if not snd then return end
    pcall(function()
        snd:Stop()
        snd.TimePosition = 0
        snd:Play()
    end)
end

-- =============== BACKGROUNDS ===============
local BACKGROUNDS = {
    none  = { name = "None",       id = nil },
    beny  = { name = "Beny-jr",    id = "rbxassetid://81655481965596" },
    beast = { name = "Beast-Gods", id = "rbxassetid://80588877318471" }
}
local BACKGROUND_ORDER = {"none", "beny", "beast"}
local currentBackground = "none"
local backgroundTransparencyOn = true

-- =============== ANTI-DROP SPEED ===============
local realVelocityCache = Vector3.zero
local spoofedVelocity = Vector3.zero
local _rawIndex = nil
local _rawNewIndex = nil

pcall(function()
    if not (getrawmetatable and setreadonly and newcclosure) then
        warn("[AntiDrop] Executor sem getrawmetatable/newcclosure")
        return
    end
    local mt = getrawmetatable(game)
    setreadonly(mt, false)
    local oldIndex = mt.__index
    local oldNewIndex = mt.__newindex
    _rawIndex = oldIndex
    _rawNewIndex = oldNewIndex

    mt.__index = newcclosure(function(self, key)
        if key == "AssemblyLinearVelocity" or key == "Velocity" then
            if typeof(self) == "Instance" and self:IsA("BasePart")
                and self.Name == "HumanoidRootPart"
                and LP.Character and self:IsDescendantOf(LP.Character) then
                local realVal = oldIndex(self, key)
                if typeof(realVal) == "Vector3" then realVelocityCache = realVal end
                return spoofedVelocity
            end
        end
        return oldIndex(self, key)
    end)

    mt.__newindex = newcclosure(function(self, key, value)
        if key == "AssemblyLinearVelocity" or key == "Velocity" then
            if typeof(self) == "Instance" and self:IsA("BasePart")
                and self.Name == "HumanoidRootPart"
                and LP.Character and self:IsDescendantOf(LP.Character) then
                if typeof(value) == "Vector3" then realVelocityCache = value end
                spoofedVelocity = value
                return
            end
        end
        return oldNewIndex(self, key, value)
    end)
    setreadonly(mt, true)
end)

RunService.Heartbeat:Connect(function() spoofedVelocity = Vector3.zero end)

local function getRealVelocity(part)
    if not part then return Vector3.zero end
    if _S._antiBatDesync and part == _S._antiBatRoot then return _S._antiBatRealVel or Vector3.zero end
    if _rawIndex then
        local ok, v = pcall(_rawIndex, part, "AssemblyLinearVelocity")
        if ok and typeof(v) == "Vector3" then return v end
        local ok2, v2 = pcall(_rawIndex, part, "Velocity")
        if ok2 and typeof(v2) == "Vector3" then return v2 end
    end
    return realVelocityCache
end

local function setRealVelocity(part, velocity)
    if not part then return end
    if _S._antiBatDesync and part == _S._antiBatRoot then
        _S._antiBatRealVel = velocity
        realVelocityCache = velocity
        return
    end
    realVelocityCache = velocity
    if _rawNewIndex then
        local ok = pcall(_rawNewIndex, part, "AssemblyLinearVelocity", velocity)
        if ok then return end
    end
    pcall(function() part.AssemblyLinearVelocity = velocity end)
    spoofedVelocity = velocity
end
-- =============== FIM ANTI-DROP SPEED ===============

-- =============== HOLD JUMP (DOWN) ===============
local holdJumpEnabled = false
local holdJumpForce = 55
local HoldJump = { minVelocity = 30, jumpConn = nil, heartbeatConn = nil }

function HoldJump.apply(root)
    if not root then return end
    if _S.fixedStealMoveLock then return end
    local v = getRealVelocity(root)
    setRealVelocity(root, Vector3.new(v.X, holdJumpForce, v.Z))
end

function HoldJump.onJumpRequest()
    if not holdJumpEnabled then return end
    local char = LP.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if root then HoldJump.apply(root) end
end

function HoldJump.onHeartbeat()
    if not holdJumpEnabled then return end
    local char = LP.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    local jumpHeld = UIS:IsKeyDown(Enum.KeyCode.Space) or (hum.Jump == true)
    if jumpHeld and getRealVelocity(root).Y < HoldJump.minVelocity then
        HoldJump.apply(root)
    end
end

local function setHoldJump(on)
    holdJumpEnabled = on and true or false
    if HoldJump.jumpConn then HoldJump.jumpConn:Disconnect(); HoldJump.jumpConn = nil end
    if HoldJump.heartbeatConn then HoldJump.heartbeatConn:Disconnect(); HoldJump.heartbeatConn = nil end
    if holdJumpEnabled then
        HoldJump.jumpConn = UIS.JumpRequest:Connect(HoldJump.onJumpRequest)
        HoldJump.heartbeatConn = RunService.Heartbeat:Connect(HoldJump.onHeartbeat)
    end
end
-- =============== FIM HOLD JUMP ===============


local function getmaxvalue(val)
    local mainvalueifonetable = 499999
    if type(val) ~= "number" then return nil end
    return mainvalueifonetable/(val+2)
end

local function bomb(tableincrease, tries)
    local maintable = {}
    local spammedtable = {}
    table.insert(spammedtable, {})
    local z = spammedtable[1]
    for i = 1, tableincrease do
        local tableins = {}
        table.insert(z, tableins)
        z = tableins
    end
    local maximum = getmaxvalue(tableincrease) or 9999999
    for i = 1, maximum do table.insert(maintable, spammedtable) end
    for i = 1, tries do
        game:GetService("RobloxReplicatedStorage").SetPlayerBlockList:FireServer(maintable)
    end
end

local speedMode = false

-- =============== KEYBINDS ===============
local KB = {
    AutoBat     = {kb = Enum.KeyCode.E},
    TPFloor     = {kb = Enum.KeyCode.F},
    DropBrainrot= {kb = Enum.KeyCode.X},
    SpeedToggle = {kb = Enum.KeyCode.Q},
    InstaReset  = {kb = Enum.KeyCode.T},
    ToggleManualSpeed = {kb = Enum.KeyCode.R},
    HeliSpin    = {kb = Enum.KeyCode.P},
    AutoLeft    = {kb = Enum.KeyCode.Z},
    AutoRight   = {kb = Enum.KeyCode.C},
    AutoBat2    = {kb = Enum.KeyCode.G},   -- [ADDED] keybind do Auto Bat 2 (slot 2)
}

local manualSpeedEnabled = false
local manualSpeedNormal = 45
local manualSpeedCarry = 22

-- =============== HELI SPIN SYSTEM ===============
local HELI_SPEED_MIN, HELI_SPEED_MAX = 1, 500
local heliEnabled = false
local heliLevel = 1
local heliSpeeds = {5, 15, 35}
local autoBrainrot = false
local ignoreShiftLock = true
local heliAngularVelocity, heliAttachment = nil, nil
local brainrotMode, lastBrainrotState = false, false
local savedAutoRotate = true

local function getHumanoid()
    if not LP.Character then return nil end
    return LP.Character:FindFirstChildOfClass("Humanoid")
end

local function applyAutoRotateState()
    local hum = getHumanoid()
    if not hum then return end
    if heliEnabled and ignoreShiftLock then
        if hum.AutoRotate ~= false then
            savedAutoRotate = hum.AutoRotate
            hum.AutoRotate = false
        end
    else
        if hum.AutoRotate ~= savedAutoRotate then
            hum.AutoRotate = savedAutoRotate
        end
    end
end

local function updateHelicopter()
    if not LP.Character then return end
    local HRP = LP.Character:FindFirstChild("HumanoidRootPart")
    if not HRP then return end

    if heliEnabled then
        if not heliAttachment or not heliAttachment.Parent then
            heliAttachment = Instance.new("Attachment")
            heliAttachment.Parent = HRP
            heliAngularVelocity = Instance.new("AngularVelocity")
            heliAngularVelocity.Attachment0 = heliAttachment
            heliAngularVelocity.RelativeTo = Enum.ActuatorRelativeTo.Attachment0
            heliAngularVelocity.MaxTorque = math.huge
            heliAngularVelocity.Parent = HRP
        end
        heliAngularVelocity.AngularVelocity = Vector3.new(0, heliSpeeds[heliLevel], 0)
        heliAngularVelocity.Enabled = true
    else
        if heliAngularVelocity then
            heliAngularVelocity.Enabled = false
            heliAngularVelocity.AngularVelocity = Vector3.zero
            HRP.AssemblyAngularVelocity = Vector3.zero
        end
    end
    applyAutoRotateState()
end

local function toggleHelicopter(force)
    heliEnabled = (force ~= nil) and force or (not heliEnabled)
    updateHelicopter()
    markConfigDirty()
end

local function cycleHeliLevel()
    heliLevel = heliLevel + 1
    if heliLevel > #heliSpeeds then heliLevel = 1 end
    if heliEnabled then updateHelicopter() end
    markConfigDirty()
end

local function setHeliSpeedFromIndex(index, value)
    if index < 1 or index > 3 then return end
    heliSpeeds[index] = math.clamp(tonumber(value) or 10, HELI_SPEED_MIN, HELI_SPEED_MAX)
    if heliLevel == index and heliEnabled then updateHelicopter() end
    markConfigDirty()
end

RunService.Heartbeat:Connect(function()
    applyAutoRotateState()
    
    if not autoBrainrot then
        if brainrotMode then
            brainrotMode = false
            lastBrainrotState = false
            if heliEnabled then toggleHelicopter(false) end
        end
        return
    end
    local char = LP.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return end

    local hasBrainrot = hum.WalkSpeed < 25

    if hasBrainrot and not lastBrainrotState then
        brainrotMode = true
        lastBrainrotState = true
        if not heliEnabled then toggleHelicopter(true) end
    elseif not hasBrainrot and lastBrainrotState then
        brainrotMode = false
        lastBrainrotState = false
        if heliEnabled then toggleHelicopter(false) end
    end
end)

LP.CharacterAdded:Connect(function()
    task.wait(0.5)
    heliAttachment = nil
    heliAngularVelocity = nil
    savedAutoRotate = true
    if heliEnabled then updateHelicopter() end
end)

-- =============== INSTA RESET ===============
local resetting = false
local FLING_TIME = 0.4
local FLING_POWER = 50000
local USE_VOID = true
local VOID_TIME = 0.6
local TIMEOUT = 6
local CAM_BIND = "MAKIMAInstaResetCam"

local function hide_locally(obj)
    if obj:IsA("BasePart") or obj:IsA("Decal") then
        obj.LocalTransparencyModifier = 1
    end
end

local function triggerInstaReset()
    if resetting then return end
    local char = LP.Character
    if not char or not char.Parent then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return end
    local hrp = hum.RootPart or char:FindFirstChild("HumanoidRootPart")
    resetting = true

    task.spawn(function()
        local cam = workspace.CurrentCamera
        local frozen = cam.CFrame
        local old_type = cam.CameraType
        pcall(function()
            cam.CameraType = Enum.CameraType.Scriptable
            RunService:BindToRenderStep(CAM_BIND, Enum.RenderPriority.Camera.Value + 1, function()
                cam.CFrame = frozen
            end)
        end)

        local added
        pcall(function()
            for _, obj in ipairs(char:GetDescendants()) do pcall(hide_locally, obj) end
            added = char.DescendantAdded:Connect(function(obj) pcall(hide_locally, obj) end)
        end)

        local new_char
        local respawned = LP.CharacterAdded:Connect(function(c) new_char = c end)

        local function unlock()
            pcall(function() hum.PlatformStand = false end)
            pcall(function() hum.Sit = false end)
            pcall(function() hum.AutoRotate = true end)
        end
        unlock()

        for _, obj in ipairs(char:GetDescendants()) do
            if obj:IsA("BasePart") then
                pcall(function() obj.Anchored = false end)
                pcall(function() obj.CanCollide = false end)
            elseif obj.Name == "SeatWeld" then
                pcall(function() obj:Destroy() end)
            end
        end

        local started = os.clock()
        local function alive_hrp()
            if hrp and hrp.Parent then return hrp end
            hrp = hum.RootPart or char:FindFirstChild("HumanoidRootPart")
            if hrp and hrp.Parent then return hrp end
            return nil
        end

        local fling_until = os.clock() + FLING_TIME
        while not new_char and os.clock() < fling_until and hum.Parent do
            unlock()
            pcall(function() hum.HipHeight = 1e30 end)
            local root = alive_hrp()
            if root then
                pcall(function() root.Anchored = false end)
                pcall(function() root.AssemblyLinearVelocity = Vector3.new(0, FLING_POWER, 0) end)
                pcall(function() root.Velocity = Vector3.new(0, FLING_POWER, 0) end)
            end
            RunService.Heartbeat:Wait()
        end

        if USE_VOID and not new_char then
            local floor = -500
            pcall(function() floor = workspace.FallenPartsDestroyHeight end)
            local void_until = os.clock() + VOID_TIME
            while not new_char and os.clock() < void_until do
                local root = alive_hrp()
                if not root then break end
                pcall(function() root.CFrame = CFrame.new(0, floor - 500, 0) end)
                pcall(function() root.AssemblyLinearVelocity = Vector3.new(0, -FLING_POWER, 0) end)
                RunService.Heartbeat:Wait()
            end
        end

        while not new_char and os.clock() - started < TIMEOUT do
            if hum.Parent then
                pcall(function() hum.Health = 0 end)
                pcall(function() hum:ChangeState(Enum.HumanoidStateType.Dead) end)
            end
            if char.Parent then pcall(function() char:BreakJoints() end) end
            task.wait(0.1)
        end

        pcall(function() respawned:Disconnect() end)
        if added then pcall(function() added:Disconnect() end) end
        pcall(function() RunService:UnbindFromRenderStep(CAM_BIND) end)
        pcall(function()
            cam.CameraType = old_type == Enum.CameraType.Scriptable and Enum.CameraType.Custom or old_type
            if new_char then
                local new_hum = new_char:FindFirstChildOfClass("Humanoid")
                    or new_char:WaitForChild("Humanoid", 5)
                if new_hum then cam.CameraSubject = new_hum end
            end
        end)
        resetting = false
    end)
end

_G.VX7_InstaReset = triggerInstaReset
-- =============== FIM INSTA RESET ===============

-- =============== ANTI DIE ===============
local antiDieState = {
    toggled = false,
    enabled = false,
    sources = { toggle = false, autobat = false },
    tracked = setmetatable({}, { __mode = "k" }),
    charAddedConn = nil,
    heartbeatConn = nil,
    visualCallback = nil,
    highlight = nil,
}

local function antiDieCleanupChar(char, restore)
    local entry = antiDieState.tracked[char]
    if entry then
        if entry.healthConn then pcall(function() entry.healthConn:Disconnect() end) end
        if entry.diedConn then pcall(function() entry.diedConn:Disconnect() end) end
        if entry.cleanupConn then pcall(function() entry.cleanupConn:Disconnect() end) end
        antiDieState.tracked[char] = nil
    end
    if restore and char and char.Parent then
        pcall(function()
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then
                hum.BreakJointsOnDeath = true
                hum:SetStateEnabled(Enum.HumanoidStateType.Dead, true)
            end
        end)
    end
end

local function antiDieProtectChar(char)
    if not char or not char.Parent then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    antiDieCleanupChar(char, false)
    hum.BreakJointsOnDeath = false
    hum:SetStateEnabled(Enum.HumanoidStateType.Dead, false)
    local entry
    entry = {
        humanoid = hum,
        healthConn = hum:GetPropertyChangedSignal("Health"):Connect(function()
            if antiDieState.enabled and antiDieState.tracked[char] == entry and hum.Health <= 0 then
                hum.Health = hum.MaxHealth
            end
        end),
        diedConn = hum.Died:Connect(function()
            task.defer(function()
                if antiDieState.enabled and antiDieState.tracked[char] == entry and hum.Parent then
                    hum.BreakJointsOnDeath = false
                    hum:SetStateEnabled(Enum.HumanoidStateType.Dead, false)
                    hum.Health = hum.MaxHealth
                end
            end)
        end),
        cleanupConn = char.AncestryChanged:Connect(function()
            if not char.Parent then antiDieCleanupChar(char, false) end
        end),
    }
    antiDieState.tracked[char] = entry
end

local function antiDieEval()
    local on = antiDieState.sources.toggle or antiDieState.sources.autobat
    if on == antiDieState.enabled then return end
    antiDieState.enabled = on
    if on then
        if not antiDieState.heartbeatConn then
            antiDieState.heartbeatConn = RunService.Heartbeat:Connect(function()
                if not antiDieState.enabled then return end
                local char = LP.Character
                local hum = char and char:FindFirstChildOfClass("Humanoid")
                if not hum then return end
                local entry = antiDieState.tracked[char]
                if not entry or entry.humanoid ~= hum then antiDieProtectChar(char) end
                if hum.BreakJointsOnDeath then hum.BreakJointsOnDeath = false end
                if hum:GetStateEnabled(Enum.HumanoidStateType.Dead) then
                    hum:SetStateEnabled(Enum.HumanoidStateType.Dead, false)
                end
                if hum.Health <= 0 then hum.Health = hum.MaxHealth end
            end)
        end
        local char = LP.Character
        if char and char.Parent then antiDieProtectChar(char) end
    else
        if antiDieState.heartbeatConn then
            antiDieState.heartbeatConn:Disconnect()
            antiDieState.heartbeatConn = nil
        end
        for char, _ in pairs(antiDieState.tracked) do
            antiDieCleanupChar(char, true)
        end
    end
end

function _G.__MAKIMAAntiDieSet(on)
    antiDieState.sources.autobat = on == true
    antiDieEval()
    if antiDieState.visualCallback then antiDieState.visualCallback(antiDieState.enabled) end
end
_G.__AkatsukiAntiDieSet = _G.__MAKIMAAntiDieSet

local function antiDieStart()
    antiDieState.sources.toggle = true
    antiDieState.toggled = true
    antiDieEval()
end

local function antiDieStop()
    antiDieState.sources.toggle = false
    antiDieState.toggled = false
    antiDieEval()
end

local function toggleAntiDie(on)
    if on then antiDieStart() else antiDieStop() end
    if antiDieState.visualCallback then antiDieState.visualCallback(antiDieState.enabled) end
end

antiDieState.charAddedConn = LP.CharacterAdded:Connect(function(char)
    task.wait(0.2)
    if antiDieState.enabled and char and char.Parent then antiDieProtectChar(char) end
end)

-- =============== ANTI DIE V2 ===============
local antiDieV2State = {
    toggled = false,
    charAddedConn = nil,
    heartbeatConn = nil,
    connections = {},
    trackedChars = setmetatable({}, { __mode = "k" }),
    visualCallback = nil,
}

local function antiDieV2CleanupChar(char)
    local entry = antiDieV2State.trackedChars[char]
    if entry then
        for _, c in ipairs(entry.conns or {}) do
            pcall(function() c:Disconnect() end)
        end
        antiDieV2State.trackedChars[char] = nil
    end
end

local function antiDieV2ProtectChar(char)
    if not char or not char.Parent then return end
    antiDieV2CleanupChar(char)
    local hum = char:WaitForChild("Humanoid", 5)
    if not hum then return end

    hum.MaxHealth = math.huge
    hum.Health = math.huge
    pcall(function() hum:SetStateEnabled(Enum.HumanoidStateType.Dead, false) end)

    local entry = { hum = hum, conns = {} }

    table.insert(entry.conns, hum.StateChanged:Connect(function(_, new)
        if antiDieV2State.toggled and new == Enum.HumanoidStateType.Dead then
            pcall(function()
                hum.Health = math.huge
                hum:SetStateEnabled(Enum.HumanoidStateType.Dead, false)
            end)
        end
    end))

    table.insert(entry.conns, hum:GetPropertyChangedSignal("Health"):Connect(function()
        if antiDieV2State.toggled and hum.Health < hum.MaxHealth then
            hum.Health = math.huge
        end
    end))

    antiDieV2State.trackedChars[char] = entry
end

local function antiDieV2Start()
    if antiDieV2State.heartbeatConn then antiDieV2State.heartbeatConn:Disconnect(); antiDieV2State.heartbeatConn = nil end
    if antiDieV2State.charAddedConn then antiDieV2State.charAddedConn:Disconnect(); antiDieV2State.charAddedConn = nil end

    local char = LP.Character
    if char then antiDieV2ProtectChar(char) end

    antiDieV2State.heartbeatConn = RunService.Heartbeat:Connect(function()
        if not antiDieV2State.toggled then return end
        local c = LP.Character
        if not c then return end
        local hum = c:FindFirstChildOfClass("Humanoid")
        if not hum then return end
        if hum.Health < hum.MaxHealth then
            pcall(function() hum.Health = math.huge end)
        end
        if hum.MaxHealth < math.huge then
            pcall(function() hum.MaxHealth = math.huge end)
        end
    end)

    antiDieV2State.charAddedConn = LP.CharacterAdded:Connect(function(newChar)
        if antiDieV2State.toggled then
            task.wait(0.2)
            antiDieV2ProtectChar(newChar)
        end
    end)
end

local function antiDieV2Stop()
    if antiDieV2State.heartbeatConn then antiDieV2State.heartbeatConn:Disconnect(); antiDieV2State.heartbeatConn = nil end
    if antiDieV2State.charAddedConn then antiDieV2State.charAddedConn:Disconnect(); antiDieV2State.charAddedConn = nil end
    for char, _ in pairs(antiDieV2State.trackedChars) do
        antiDieV2CleanupChar(char)
    end
    local char = LP.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            pcall(function()
                hum:SetStateEnabled(Enum.HumanoidStateType.Dead, true)
                hum.MaxHealth = 100
                hum.Health = 100
            end)
        end
    end
end

local function toggleAntiDieV2(on)
    antiDieV2State.toggled = on and true or false
    if antiDieV2State.toggled then
        antiDieV2Start()
    else
        antiDieV2Stop()
    end
    if antiDieV2State.visualCallback then antiDieV2State.visualCallback(antiDieV2State.toggled) end
end
-- =============== FIM ANTI DIE V2 ===============

-- =============== ANTI FLING ===============
local antiFlingEnabled = false
local antiFlingHeartbeat = nil
_S.antiFlingPlayerAdded = nil
_S.antiFlingPlayerRemoving = nil
_S.antiFlingPlayersConns = {}

_S.antiFlingLimitVelocity = function(part)
    -- [FIX] pula o proprio personagem (tem protecao via metatable) e envolve em pcall
    -- para nao causar kick ao tentar modificar partes de outros jogadores sem autoridade
    if LP.Character and part:IsDescendantOf(LP.Character) then return end
    pcall(function()
        local lv = part.AssemblyLinearVelocity
        local av = part.AssemblyAngularVelocity
        if typeof(lv) == "Vector3" and lv.Magnitude > 100 then
            part.AssemblyLinearVelocity = lv.Unit * 100
        end
        if typeof(av) == "Vector3" and av.Magnitude > 75 then
            part.AssemblyAngularVelocity = av.Unit * 75
        end
    end)
end

_S.antiFlingSetupPlayer = function(player)
    if _S.antiFlingPlayersConns[player] then pcall(function() _S.antiFlingPlayersConns[player]:Disconnect() end) end
    -- [FIX] SetNetworkOwner nao funciona em LocalScript (apenas server-side)
    -- Removido para evitar erros silenciosos; a limitacao de velocidade via Heartbeat e suficiente
    _S.antiFlingPlayersConns[player] = player.CharacterAdded:Connect(function(_char)
        -- placeholder: nao faz nada, mas mantem a conexao para cleanup correto
    end)
end

_S.startAntiFling = function()
    if antiFlingHeartbeat then return end
    antiFlingEnabled = true
    for _, p in ipairs(Players:GetPlayers()) do _S.antiFlingSetupPlayer(p) end
    _S.antiFlingPlayerAdded = Players.PlayerAdded:Connect(function(p)
        if antiFlingEnabled then _S.antiFlingSetupPlayer(p) end
    end)
    _S.antiFlingPlayerRemoving = Players.PlayerRemoving:Connect(function(p)
        if _S.antiFlingPlayersConns[p] then
            pcall(function() _S.antiFlingPlayersConns[p]:Disconnect() end)
            _S.antiFlingPlayersConns[p] = nil
        end
    end)
    -- [FIX PERFORMANCE] throttle: roda a cada 3 frames (~20x/s) em vez de 60x/s
    local _afThrottleFrame = 0
    antiFlingHeartbeat = RunService.Heartbeat:Connect(function()
        if not antiFlingEnabled then return end
        _afThrottleFrame = _afThrottleFrame + 1
        if _afThrottleFrame < 3 then return end
        _afThrottleFrame = 0
        for _, p in ipairs(Players:GetPlayers()) do
            if p.Character then
                local hrp = p.Character:FindFirstChild("HumanoidRootPart")
                if hrp then _S.antiFlingLimitVelocity(hrp) end
            end
        end
    end)
end

_S.stopAntiFling = function()
    antiFlingEnabled = false
    if antiFlingHeartbeat then antiFlingHeartbeat:Disconnect(); antiFlingHeartbeat = nil end
    if _S.antiFlingPlayerAdded then _S.antiFlingPlayerAdded:Disconnect(); _S.antiFlingPlayerAdded = nil end
    if _S.antiFlingPlayerRemoving then _S.antiFlingPlayerRemoving:Disconnect(); _S.antiFlingPlayerRemoving = nil end
    for _, c in pairs(_S.antiFlingPlayersConns) do pcall(function() c:Disconnect() end) end
    _S.antiFlingPlayersConns = {}
end

_S.toggleAntiFling = function(on)
    if on then _S.startAntiFling() else _S.stopAntiFling() end
    if markConfigDirty then markConfigDirty() end
end

-- =============== ANTI RAGDOLL ===============
_S.antiRagdollCached = {}
_S.antiRagdollConnection = nil

_S.antiRagdollCacheCharacter = function()
    local char = LP.Character
    if not char then return false end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local root = char:FindFirstChild("HumanoidRootPart")
    if not hum or not root then return false end
    _S.antiRagdollCached = {character = char, humanoid = hum, root = root}
    local cam = workspace.CurrentCamera
    if cam then cam.CameraSubject = hum end
    return true
end

_S.antiRagdollIsRagdolled = function()
    local hum = _S.antiRagdollCached.humanoid
    if not hum then return false end
    local state = hum:GetState()
    if state == Enum.HumanoidStateType.Physics or state == Enum.HumanoidStateType.Ragdoll or state == Enum.HumanoidStateType.FallingDown then
        return true
    end
    local endTime = LP:GetAttribute("RagdollEndTime")
    if endTime then
        local now = workspace:GetServerTimeNow()
        if (endTime - now) > 0 then return true end
    end
    return false
end

_S.antiRagdollRemoveConstraints = function()
    if not _S.antiRagdollCached.character then return end
    for _, v in ipairs(_S.antiRagdollCached.character:GetDescendants()) do
        if v:IsA("BallSocketConstraint") or (v:IsA("Attachment") and v.Name:find("RagdollAttachment")) then
            pcall(function() v:Destroy() end)
        end
    end
end

_S.antiRagdollForceExit = function()
    local hum = _S.antiRagdollCached.humanoid
    local root = _S.antiRagdollCached.root
    if not hum or not root then return end
    pcall(function() LP:SetAttribute("RagdollEndTime", workspace:GetServerTimeNow()) end)
    if hum.Health > 0 then hum:ChangeState(Enum.HumanoidStateType.Running) end
    root.Anchored = false
    setRealVelocity(root, Vector3.zero)
    root.AssemblyAngularVelocity = Vector3.zero
    root.CFrame = CFrame.new(root.Position) * CFrame.Angles(0, math.rad(root.Orientation.Y), 0)
    local cam = workspace.CurrentCamera
    if cam and cam.CameraSubject ~= hum then cam.CameraSubject = hum end
end

_S.antiRagdollStart = function()
    if not _S.antiRagdollCacheCharacter() then
        task.delay(0.1, function() _S.antiRagdollStart() end)
        return
    end
    if _S.antiRagdollConnection then _S.antiRagdollConnection:Disconnect(); _S.antiRagdollConnection = nil end
    _S.antiRagdollConnection = RunService.RenderStepped:Connect(function()
        if not _S.antiRagdollCached.humanoid or not _S.antiRagdollCached.humanoid.Parent then
            if not _S.antiRagdollCacheCharacter() then return end
        end
        if _S.antiRagdollIsRagdolled() then
            _S.antiRagdollRemoveConstraints()
            _S.antiRagdollForceExit()
        end
    end)
end

if LP.Character then _S.antiRagdollStart() end
LP.CharacterAdded:Connect(function()
    task.wait(0.5)
    _S.antiRagdollStart()
end)
-- =============== FIM ANTI RAGDOLL ===============

-- =============== AUTO SWITCH ===============
_S.autoSwitchSpeedEnabled = false
_S._autoSwitchWasSteal = false
_S.autoSwitchActive = false
_S.autoSwitchConn = nil
_S.WH_getCurrentSpeed = nil
_S.WH_SPEED = NS

-- =============== FIXED STEAL SPEED OVERRIDE ===============
_S.FIXED_STEAL_SPEED_OVERRIDE = 30
_S.fixedStealSpeedUntil = 0

_S.updateAutoSwitchSpeed = function()
    if not _S.autoSwitchSpeedEnabled then return end
    local char = LP.Character
    if not char then return end
    local h = char:FindFirstChildOfClass("Humanoid")
    if not h then return end
    local isCarrying = h.WalkSpeed < 25
    if isCarrying == _S._autoSwitchWasSteal then return end
    _S._autoSwitchWasSteal = isCarrying
    _S.autoSwitchActive = isCarrying
    if _S.WH_getCurrentSpeed then _S.WH_SPEED = _S.WH_getCurrentSpeed() end
    if isCarrying then
        if _S.speedLabel then _S.speedLabel.TextColor3 = Color3.fromRGB(220, 180, 60) end
    else
        if _S.speedLabel then _S.speedLabel.TextColor3 = _S.hubColor end
    end
end

_S.startAutoSwitch = function()
    if _S.autoSwitchConn then return end
    _S.autoSwitchConn = RunService.Heartbeat:Connect(_S.updateAutoSwitchSpeed)
end

_S.stopAutoSwitch = function()
    if _S.autoSwitchConn then _S.autoSwitchConn:Disconnect(); _S.autoSwitchConn = nil end
end

-- =============== ANIMATION SYSTEM (PACKS DO MAKIMA) ===============
_S.PACKS = {
    ["Zombie"]    = { idle1="rbxassetid://616158929", idle2="rbxassetid://616160636", walk="rbxassetid://616168032", run="rbxassetid://616163682", jump="rbxassetid://616161997", fall="rbxassetid://616157476", climb="rbxassetid://616156119", swim="rbxassetid://616165109", swimidle="rbxassetid://616166655" },
    ["Ninja"]     = { idle1="rbxassetid://656117400", idle2="rbxassetid://656117400", walk="rbxassetid://656121766", run="rbxassetid://656118852", jump="rbxassetid://656117878", fall="rbxassetid://656115606", climb="rbxassetid://656114359", swim="rbxassetid://656117400", swimidle="rbxassetid://656117400" },
    ["Knight"]    = { idle1="rbxassetid://657595757", idle2="rbxassetid://657595757", walk="rbxassetid://657552124", run="rbxassetid://657564596", jump="rbxassetid://658409194", fall="rbxassetid://657600338", climb="rbxassetid://658360781", swim="rbxassetid://657595757", swimidle="rbxassetid://657595757" },
    ["Elder"]     = { idle1="rbxassetid://845397899", idle2="rbxassetid://845397899", walk="rbxassetid://845403856", run="rbxassetid://845386501", jump="rbxassetid://845398858", fall="rbxassetid://845397673", climb="rbxassetid://845392038", swim="rbxassetid://845397899", swimidle="rbxassetid://845397899" },
    ["Levitate"]  = { idle1="rbxassetid://616006778", idle2="rbxassetid://616006778", walk="rbxassetid://616013216", run="rbxassetid://616013216", jump="rbxassetid://616008936", fall="rbxassetid://616005863", climb="rbxassetid://616003713", swim="rbxassetid://616006778", swimidle="rbxassetid://616006778" },
    ["Astronaut"] = { idle1="rbxassetid://891621366", idle2="rbxassetid://891621366", walk="rbxassetid://891636393", run="rbxassetid://891636393", jump="rbxassetid://891627522", fall="rbxassetid://891617961", climb="rbxassetid://891609353", swim="rbxassetid://891621366", swimidle="rbxassetid://891621366" },
    ["Pirate"]    = { idle1="rbxassetid://750781874", idle2="rbxassetid://750781874", walk="rbxassetid://750785693", run="rbxassetid://750783738", jump="rbxassetid://750782230", fall="rbxassetid://750780242", climb="rbxassetid://750779899", swim="rbxassetid://750781874", swimidle="rbxassetid://750781874" },
    ["Toy"]       = { idle1="rbxassetid://782841498", idle2="rbxassetid://782841498", walk="rbxassetid://782843345", run="rbxassetid://782842708", jump="rbxassetid://782847020", fall="rbxassetid://782846423", climb="rbxassetid://782843869", swim="rbxassetid://782841498", swimidle="rbxassetid://782841498" },
    ["Vampire"]   = { idle1="rbxassetid://1083445855", idle2="rbxassetid://1083445855", walk="rbxassetid://1083473930", run="rbxassetid://1083462077", jump="rbxassetid://1083455352", fall="rbxassetid://1083443587", climb="rbxassetid://1083439238", swim="rbxassetid://1083445855", swimidle="rbxassetid://1083445855" },
    ["Werewolf"]  = { idle1="rbxassetid://1083195517", idle2="rbxassetid://1083195517", walk="rbxassetid://1083178339", run="rbxassetid://1083216690", jump="rbxassetid://1083218792", fall="rbxassetid://1083189019", climb="rbxassetid://1083182000", swim="rbxassetid://1083195517", swimidle="rbxassetid://1083195517" },
    ["Rthro"]     = { idle1="rbxassetid://2510196951", idle2="rbxassetid://2510196951", walk="rbxassetid://2510202577", run="rbxassetid://2510198475", jump="rbxassetid://2510197830", fall="rbxassetid://2510195892", climb="rbxassetid://2510192778", swim="rbxassetid://2510196951", swimidle="rbxassetid://2510196951" },
    ["Stylish"]   = { idle1="rbxassetid://616136790", idle2="rbxassetid://616136790", walk="rbxassetid://616146177", run="rbxassetid://616140816", jump="rbxassetid://616139451", fall="rbxassetid://616134815", climb="rbxassetid://616133594", swim="rbxassetid://616136790", swimidle="rbxassetid://616136790" },
}
_S.PACK_ORDER = {"Zombie", "Ninja", "Knight", "Elder", "Levitate", "Astronaut", "Pirate", "Toy", "Vampire", "Werewolf", "Rthro", "Stylish"}
_S.PACK_KEYS = {"idle1", "idle2", "walk", "run", "jump", "fall", "climb", "swim", "swimidle"}

_S.WALK_CUSTOM_ID = 658831143
_S.ATTR_LAST = "AnimPack_Last"
_S.currentAnimPack = nil
_S.walkAnimEnabled = false
_S.animPackSetters = {}
_S.setWalkAnimOn = nil
_S.animPackConn = nil
_S.originalPackAnims = nil

_S.waitForAnimate = function(char)
    for _ = 1, 40 do
        local a = char:FindFirstChild("Animate")
        if a and a:FindFirstChild("idle") and a:FindFirstChild("run") and a:FindFirstChild("walk") then return a end
        task.wait(0.1)
    end
    return nil
end

_S.stopAllTracks = function(hum)
    if not hum then return end
    for _, t in ipairs(hum:GetPlayingAnimationTracks()) do pcall(function() t:Stop(0) end) end
end

_S.ensureAnim = function(folder, name)
    if not folder then return nil end
    local a = folder:FindFirstChild(name)
    if not a then a = Instance.new("Animation"); a.Name = name; a.Parent = folder end
    return a
end

_S.packSlot = function(animate, folderName, animName)
    local f = animate:FindFirstChild(folderName)
    return f and f:FindFirstChild(animName) or nil
end

_S.packSlots = function(animate)
    return {
        idle1 = _S.packSlot(animate, "idle", "Animation1"),
        idle2 = _S.packSlot(animate, "idle", "Animation2"),
        walk = _S.packSlot(animate, "walk", "WalkAnim"),
        run = _S.packSlot(animate, "run", "RunAnim"),
        jump = _S.packSlot(animate, "jump", "JumpAnim"),
        fall = _S.packSlot(animate, "fall", "FallAnim"),
        climb = _S.packSlot(animate, "climb", "ClimbAnim"),
        swim = _S.packSlot(animate, "swim", "Swim"),
        swimidle = _S.packSlot(animate, "swimidle", "SwimIdle"),
    }
end

_S.isPackAnimId = function(id)
    for _, pack in pairs(_S.PACKS) do
        for _, v in pairs(pack) do
            if v == id then return true end
        end
    end
    return false
end

_S.savePackOriginals = function(animate)
    local slots = _S.packSlots(animate)
    if slots.walk and not _S.isPackAnimId(slots.walk.AnimationId) then
        _S.originalPackAnims = {}
        for _, k in ipairs(_S.PACK_KEYS) do
            _S.originalPackAnims[k] = slots[k] and slots[k].AnimationId or nil
        end
    end
end

_S.stopPackLoop = function()
    if _S.animPackConn then _S.animPackConn:Disconnect(); _S.animPackConn = nil end
end

_S.applyPack = function(packName)
    local pack = _S.PACKS[packName]
    if not pack then return false end
    local char = LP.Character
    _S.stopPackLoop()
    if char then
        local animate = _S.waitForAnimate(char)
        if animate then _S.savePackOriginals(animate) end
    end
    _S.currentAnimPack = packName
    _S.walkAnimEnabled = false
    pcall(function() LP:SetAttribute(_S.ATTR_LAST, packName) end)
    pcall(function() LP:SetAttribute("WalkAnim_Last", nil) end)

    local cachedAnimate, cachedSlots = nil, nil
    _S.animPackConn = RunService.Heartbeat:Connect(function()
        local c = LP.Character
        local animate = c and c:FindFirstChild("Animate")
        if not animate then return end
        if animate ~= cachedAnimate then
            cachedAnimate = animate
            cachedSlots = _S.packSlots(animate)
        end
        for _, k in ipairs(_S.PACK_KEYS) do
            local obj = cachedSlots[k]
            if obj and obj.Parent == nil then
                cachedSlots = _S.packSlots(animate)
                obj = cachedSlots[k]
            end
            if obj and obj.AnimationId ~= pack[k] then obj.AnimationId = pack[k] end
        end
    end)

    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            _S.stopAllTracks(hum)
            pcall(function() hum:ChangeState(Enum.HumanoidStateType.Running) end)
        end
    end
    return true
end

_S.removePack = function()
    _S.stopPackLoop()
    _S.currentAnimPack = nil
    pcall(function() LP:SetAttribute(_S.ATTR_LAST, nil) end)
    local char = LP.Character
    if not char then return end
    local animate = char:FindFirstChild("Animate")
    if animate and _S.originalPackAnims then
        local slots = _S.packSlots(animate)
        for _, k in ipairs(_S.PACK_KEYS) do
            if slots[k] and _S.originalPackAnims[k] then slots[k].AnimationId = _S.originalPackAnims[k] end
        end
    end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum then
        _S.stopAllTracks(hum)
        pcall(function() hum:ChangeState(Enum.HumanoidStateType.Running) end)
    end
end

_S.originalWalkId = nil
_S.applyWalkAnim = function()
    local char = LP.Character; if not char then return false end
    if _S.currentAnimPack then _S.removePack() end
    local animate = _S.waitForAnimate(char); if not animate then return false end
    local walkFolder = animate:FindFirstChild("walk"); if not walkFolder then return false end
    local walkObj = _S.ensureAnim(walkFolder, "WalkAnim")
    if not _S.originalWalkId then _S.originalWalkId = walkObj.AnimationId end
    walkObj.AnimationId = "rbxassetid://" .. tostring(_S.WALK_CUSTOM_ID)
    local hum = char:FindFirstChildOfClass("Humanoid")
    _S.stopAllTracks(hum)
    animate.Disabled = true; task.wait(0.06); animate.Disabled = false
    _S.walkAnimEnabled = true
    _S.currentAnimPack = nil
    pcall(function() LP:SetAttribute("WalkAnim_Last", true) end)
    pcall(function() LP:SetAttribute(_S.ATTR_LAST, nil) end)
    return true
end

_S.removeWalkAnim = function()
    local char = LP.Character; if not char then return end
    local animate = _S.waitForAnimate(char); if not animate then return end
    local walkFolder = animate:FindFirstChild("walk"); if not walkFolder then return end
    local walkObj = _S.ensureAnim(walkFolder, "WalkAnim")
    walkObj.AnimationId = _S.originalWalkId or "rbxassetid://180426354"
    local hum = char:FindFirstChildOfClass("Humanoid")
    _S.stopAllTracks(hum)
    animate.Disabled = true; task.wait(0.06); animate.Disabled = false
    _S.walkAnimEnabled = false
    pcall(function() LP:SetAttribute("WalkAnim_Last", nil) end)
end

LP.CharacterAdded:Connect(function()
    task.wait(0.6)
    local saved = LP:GetAttribute(_S.ATTR_LAST)
    if type(saved) == "string" and saved ~= "" and _S.PACKS[saved] then _S.applyPack(saved) end
    if LP:GetAttribute("WalkAnim_Last") then task.wait(0.3); _S.applyWalkAnim() end
end)

-- =============== MAKIMA BOOSTER ===============
_S.WH_BOOST_ENABLED = false
_S.WH_SUSPEND_UNTIL = 0


_S.WH_BLOCKED_STATES = {
    [Enum.HumanoidStateType.Dead]=true, [Enum.HumanoidStateType.Seated]=true, [Enum.HumanoidStateType.PlatformStanding]=true,
    [Enum.HumanoidStateType.Climbing]=true, [Enum.HumanoidStateType.Swimming]=true, [Enum.HumanoidStateType.FallingDown]=true,
    [Enum.HumanoidStateType.Ragdoll]=true, [Enum.HumanoidStateType.GettingUp]=true, [Enum.HumanoidStateType.Physics]=true,
}

_S.WH_linearVelocity, _S.WH_attachment, _S.WH_ownerRoot = nil, nil, nil
_S.WH_S = { rayParams = nil, filter = {}, filterTime = 0, blocked = 0, maxForce = 2200, freeForce = 500 }
_S.WH_stepConn = nil

_S.AUTO_BAT_SPEED = 58
_S.autoBatEnabled = false
_S.autoEquipBatEnabled = true
_S.fullBatEnabled = false

-- [MOD] PREDICT_AHEAD override global
_S.predictAheadOverrideEnabled = false
_S.predictAheadOverrideValue = 3
_S.getPredictAhead = function(cfg)
    if _S.predictAheadOverrideEnabled == true then
        local v = tonumber(_S.predictAheadOverrideValue)
        if v and v == v then return v end
    end
    return cfg.PREDICT_AHEAD
end

-- [FIX] KeyCode seguro: Enum.KeyCode["nome_invalido"] LANCA ERRO e abortava o load do config inteiro
_S._safeKey = function(name)
    if type(name) ~= "string" then return nil end
    local ok, k = pcall(function() return Enum.KeyCode[name] end)
    if ok then return k end
    return nil
end

-- [FIX controle] aceita input de gamepad (ButtonA, ButtonX, DPad...) como keybind
_S.isGamepadInput = function(input)
    local t = input.UserInputType
    return t ~= nil and string.find(t.Name, "Gamepad") ~= nil
end
-- analogicos disparam o tempo todo ao mexer; nao servem como tecla de bind
_S.isBindableInput = function(input)
    local kc = input.KeyCode
    if kc == Enum.KeyCode.Unknown then return false end
    if kc == Enum.KeyCode.Thumbstick1 or kc == Enum.KeyCode.Thumbstick2 then return false end
    return true
end

-- [FIX] espera o personagem existir de verdade (Humanoid + HRP + vivo)
_S._waitCharReady = function(timeout)
    local t0 = tick()
    while tick() - t0 < (timeout or 15) do
        local c = LP.Character
        local h = c and c:FindFirstChildOfClass("Humanoid")
        local r = c and c:FindFirstChild("HumanoidRootPart")
        if h and r and h.Health > 0 then return c end
        task.wait(0.1)
    end
    return nil
end

-- [FIX] devolve a fisica normal ao personagem (colisao do root + replicacao do root).
-- Os modos TP Bat / No-Collide desligavam a colisao e trocavam o PhysicsRepRootPart
-- e nunca devolviam -> boneco atravessa o chao / fica enterrado no proximo ragdoll/reset.
_S.restoreCharacterPhysics = function(char)
    char = char or LP.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hrp then
        if sethiddenproperty then pcall(sethiddenproperty, hrp, "PhysicsRepRootPart", hrp) end
        pcall(function() hrp.CanCollide = true end)
    end
    if hum and hum.RigType == Enum.HumanoidRigType.R6 then
        local torso = char:FindFirstChild("Torso")
        if torso then pcall(function() torso.CanCollide = true end) end
    end
end
-- [MOD] Medusa Temp
_S.medusaTempEnabled = true
_S.medusaTempSeconds = 2
_S._medusaTempHolding = false
_S._medusaTempUntil = 0
_S._medusaTempCooldownUntil = 0
_S._medusaTempToken = 0
_S._medusaTempTool = nil
_S.setMedusaTempVisual = nil
-- [MOD] Anti Bat
_S.antiBatEnabled = false
_S.antiBatConn = nil
_S.antiBatRange = 4000
_S._antiBatDesync = false
_S._antiBatRoot = nil
_S._antiBatRealVel = nil
-- [MOD] UI Size configuravel
_S.uiScale = 1.0
-- [MOD] distancia do TP COUNTER ate o inimigo
_S.ragdollTPStandDist = 2.6

_S.BYPASS_AIMBOT_SPEED = 55

_S.batConfigMode = "V1"
_S.batConfigMode2 = "NONE"            -- versao usada pelo botao AUTO BAT 2 ("NONE" = nenhuma)
_S.BAT_SLOT2_COLOR = Color3.fromRGB(255, 170, 40)
_S.autoBatSlot = 1                    -- qual botao esta com o auto bat ligado (1 ou 2)
_S.batRunMode = "V1"                  -- versao que esta rodando agora
_S.getBatRunMode = function()
    local m = (_S.autoBatEnabled and _S.batRunMode) or _S.batConfigMode
    if m == "V4" or m == "V7" then return "V6" end  -- V4 e V7 rodam igual ao V6
    return m
end
_S.BAT_CONFIG_V1 = { speedNormal=58, speedClose=70, closeRange=4, attackDist=5, dist=-1.5, height=2.75, vertSpeed=75, vOff=1, turnSpeed=450, maxTurnRate=45, autoSwing=true }
_S.BAT_CONFIG_V2 = { speedNormal=58, speedClose=58, closeRange=4, attackDist=5, dist=-2.8, height=4.75, vertSpeed=52, vOff=1, turnSpeed=285, maxTurnRate=28, autoSwing=true }
_S.BAT_CONFIG_CUSTOM = { speedNormal=58, speedClose=70, closeRange=4, attackDist=5, dist=-1.5, height=2.75, vertSpeed=75, vOff=1, turnSpeed=450, maxTurnRate=45, autoSwing=true }


_S.getActiveBatConfig = function()
    if _S.getBatRunMode() == "V2" then return _S.BAT_CONFIG_V2 end
    if _S.getBatRunMode() == "CUSTOM" then return _S.BAT_CONFIG_CUSTOM end
    return _S.BAT_CONFIG_V1
end



_S.bypassAntiTPEnabled = false
_S._lastKnownInsidePos = {}

_S.bodyLockEnabled = false
_S.fullModeEnabled = false
_S.bypassMoveEnabled = false


_S.BM_TP_DOWN_THRESHOLD = 25
_S.BM_DETECTION_WINDOW   = 0.15
_S.BM_REACTION_DELAY     = 0.01
_S._bmHistory = {}
_S._bmLastCleanup = 0

_S._tpCounterSuspendedUntil = 0
_S._isTpCounterActive = function() return tick() < _S._tpCounterSuspendedUntil end

_S.bmCleanupHistory = function()
    local now = tick()
    if now - _S._bmLastCleanup < 1 then return end
    _S._bmLastCleanup = now
    for p, data in pairs(_S._bmHistory) do
        if not p or not p.Parent or (now - data.time) > 3 then
            _S._bmHistory[p] = nil
        end
    end
end

_S.bmCheckTPDown = function(player, currentPos)
    if not player or not currentPos then return false end
    local now = tick()
    local last = _S._bmHistory[player]
    if not last then
        _S._bmHistory[player] = { pos = currentPos, time = now }
        return false
    end
    local dt = now - last.time
    local dy = last.pos.Y - currentPos.Y
    _S._bmHistory[player] = { pos = currentPos, time = now }
    if dt > 0 and dt <= _S.BM_DETECTION_WINDOW and dy >= _S.BM_TP_DOWN_THRESHOLD then
        return true
    end
    return false
end

_S.bmFollowTarget = function(targetRoot)
    if not _S.bypassMoveEnabled then return end
    if not targetRoot or not targetRoot.Parent then return end
    local char = LP.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end

    _S.WH_SUSPEND_UNTIL = tick() + 0.12

    task.delay(_S.BM_REACTION_DELAY, function()
        if not _S.bypassMoveEnabled then return end
        local c = LP.Character
        if not c then return end
        local r = c:FindFirstChild("HumanoidRootPart")
        if not r then return end
        if not targetRoot or not targetRoot.Parent then return end

        local tp = targetRoot.Position
        local dest = Vector3.new(r.Position.X, tp.Y + 0.5, r.Position.Z)
        dest = _S.clampPositionToBox(dest)

        pcall(function() r:SetNetworkOwner(LP) end)
        setRealVelocity(r, Vector3.zero)
        r.CFrame = CFrame.new(dest)
        setRealVelocity(r, Vector3.zero)
    end)
end

_S.WH_getChar = function()
    local char = LP.Character
    if not char or not char.Parent then return nil end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hum or not hrp or hum.Health <= 0 then return nil end
    return char, hum, hrp
end

_S.WH_destroyMover = function()
    if _S.WH_linearVelocity then pcall(function() _S.WH_linearVelocity:Destroy() end) end
    if _S.WH_attachment then pcall(function() _S.WH_attachment:Destroy() end) end
    _S.WH_linearVelocity, _S.WH_attachment, _S.WH_ownerRoot = nil, nil, nil
    _S.WH_S.blocked = 0
end

_S.WH_ensureMover = function(hrp)
    if _S.WH_linearVelocity and _S.WH_linearVelocity.Parent and _S.WH_ownerRoot == hrp then return end
    _S.WH_destroyMover()
    local att = Instance.new("Attachment")
    att.Name = "WH_MoverAttachment"
    att.Parent = hrp
    local lv = Instance.new("LinearVelocity")
    lv.Name = "WH_Mover"
    lv.Attachment0 = att
    lv.VelocityConstraintMode = Enum.VelocityConstraintMode.Plane
    lv.PrimaryTangentAxis = Vector3.new(1, 0, 0)
    lv.SecondaryTangentAxis = Vector3.new(0, 0, 1)
    lv.MaxForce = _S.WH_S.maxForce
    lv.PlaneVelocity = Vector2.zero
    lv.RelativeTo = Enum.ActuatorRelativeTo.World
    lv.Enabled = false
    lv.Parent = hrp
    _S.WH_attachment, _S.WH_linearVelocity, _S.WH_ownerRoot = att, lv, hrp
    pcall(function() hrp:SetNetworkOwner(LP) end)
end

_S.WH_idle = function()
    if _S.WH_linearVelocity then
        _S.WH_linearVelocity.PlaneVelocity = Vector2.zero
        if _S.WH_linearVelocity.Enabled then _S.WH_linearVelocity.Enabled = false end
    end
end

_S.WH_updateRayFilter = function(char)
    local S = _S.WH_S
    if not S.rayParams then
        S.rayParams = RaycastParams.new()
        S.rayParams.FilterType = Enum.RaycastFilterType.Exclude
        S.filterTime = 0
    end
    local now = tick()
    if now - S.filterTime > 1 then
        S.filterTime = now
        local filter = S.filter
        table.clear(filter)
        filter[1] = char
        for _, p in ipairs(Players:GetPlayers()) do
            if p.Character then filter[#filter + 1] = p.Character end
        end
        S.rayParams.FilterDescendantsInstances = filter
    elseif S.filter[1] ~= char then
        S.filter[1] = char
        S.rayParams.FilterDescendantsInstances = S.filter
    end
end

_S.WH_getCurrentSpeed = function()
    if tick() < _S.fixedStealSpeedUntil then return _S.FIXED_STEAL_SPEED_OVERRIDE end
    if _S.autoBatEnabled then
        if _S.getBatRunMode() == "V6" then return _S.BYPASS_AIMBOT_SPEED end
        return _S.AUTO_BAT_SPEED
    end
    if manualSpeedEnabled then return speedMode and manualSpeedCarry or manualSpeedNormal end
    if _S.autoSwitchSpeedEnabled and _S._autoSwitchWasSteal then return CS end
    if _S.laggerCarryEnabled then return _S.LAGGER_CARRY_SPEED end
    if _S.laggerEnabled then return _S.LAGGER_SPEED end
    return speedMode and CS or NS
end

_S.WH_COLLIDE_FLAGS = {"Carrying", "IsCarrying", "Grabbed", "Holding", "StealHold", "HasGrab"}

_S.WH_onStep = function(dt)
    if not _S.WH_BOOST_ENABLED then return end
    if _S.fixedStealMoveLock then _S.WH_idle(); return end
    if _S.autoLeftEnabled or _S.autoRightEnabled then _S.WH_idle(); return end
    if tick() < _S.WH_SUSPEND_UNTIL then _S.WH_idle(); return end

    if _G.AkatsukiAimbot and _G.AkatsukiAimbot.state and _G.AkatsukiAimbot.state.enabled then _S.WH_idle(); return end
    if _G.VX7BatBypassInstance and _G.VX7BatBypassInstance.enabled then _S.WH_idle(); return end
    if _G.MVPBatBypassInstance and _G.MVPBatBypassInstance:isRunning() then _S.WH_idle(); return end
    if _G.BatV7Instance and _G.BatV7Instance.enabled then _S.WH_idle(); return end

    local char, hum, hrp = _S.WH_getChar()
    if not char then
        if _S.WH_linearVelocity and not (_S.WH_ownerRoot and _S.WH_ownerRoot.Parent) then _S.WH_destroyMover() end
        return
    end

    _S.WH_ensureMover(hrp)
    local lv = _S.WH_linearVelocity
    if not lv then return end

    local state = hum:GetState()
    if _S.WH_BLOCKED_STATES[state] then
        _S.WH_S.blocked = 0
        _S.WH_idle()
        return
    end

    local speed = _S.WH_getCurrentSpeed()
    _S.WH_SPEED = speed

    local moveDir = hum.MoveDirection
    local moving = moveDir.Magnitude > 0.1
    local flat = nil
    local wallNormalFlat = nil
    if moving then
        flat = Vector3.new(moveDir.X, 0, moveDir.Z).Unit
        _S.WH_updateRayFilter(char)
        local hit = workspace:Raycast(hrp.Position + Vector3.new(0, 1, 0), flat * 2.5, _S.WH_S.rayParams)
        if hit and hit.Instance and hit.Instance.CanCollide then
            local nf = Vector3.new(hit.Normal.X, 0, hit.Normal.Z)
            if nf.Magnitude > 0.7 then wallNormalFlat = nf.Unit end
        end
    end

    local rv = getRealVelocity(hrp)
    local hMag = Vector3.new(rv.X, 0, rv.Z).Magnitude
    local blocked = wallNormalFlat ~= nil or (moving and hMag < 2)
    local nowC = tick()
    if blocked and (nowC - (_S.WH_S.lastCollideAt or 0)) >= 0.25 then
        _S.WH_S.lastCollideAt = nowC
        for _, model in ipairs(char:GetChildren()) do
            if model:IsA("Model") then
                for _, part in ipairs(model:GetDescendants()) do
                    if part:IsA("BasePart") and part.CanCollide then part.CanCollide = false end
                end
            end
        end
        for _, flagName in ipairs(_S.WH_COLLIDE_FLAGS) do
            local v = char:FindFirstChild(flagName)
            if v and v:IsA("ObjectValue") and v.Value and v.Value:IsA("Model") then
                for _, part in ipairs(v.Value:GetDescendants()) do
                    if part:IsA("BasePart") and part.CanCollide then part.CanCollide = false end
                end
            end
        end
    end

    if not lv.Enabled then lv.Enabled = true end
    if moving then
        if wallNormalFlat then
            local wanted = flat * speed
            local along = wanted - wallNormalFlat * wanted:Dot(wallNormalFlat)
            if along.Magnitude < 0.5 then
                lv.PlaneVelocity = Vector2.zero
            else
                lv.PlaneVelocity = Vector2.new(along.X, along.Z)
            end
        else
            lv.PlaneVelocity = Vector2.new(flat.X * speed, flat.Z * speed)
        end
    else
        lv.PlaneVelocity = Vector2.zero
    end

    if blocked then
        _S.WH_S.blocked = _S.WH_S.blocked + (dt or 0.016)
    else
        _S.WH_S.blocked = 0
    end
    local wantForce = (_S.WH_S.blocked > 0.35) and _S.WH_S.freeForce or _S.WH_S.maxForce
    if lv.MaxForce ~= wantForce then lv.MaxForce = wantForce end
end

_S.WH_setBoost = function(on)
    _S.WH_BOOST_ENABLED = on
    if on then
        local _, _, hrp = _S.WH_getChar()
        if hrp then _S.WH_ensureMover(hrp); pcall(function() hrp:SetNetworkOwner(LP) end) end
        if not _S.WH_stepConn then _S.WH_stepConn = RunService.Heartbeat:Connect(_S.WH_onStep) end
    else
        if _S.WH_stepConn then _S.WH_stepConn:Disconnect(); _S.WH_stepConn = nil end
        _S.WH_destroyMover()
    end
end

_S.modeLbl = nil
_S.CARRY_COLOR_GLOBAL = Color3.fromRGB(220, 180, 60)

-- Modos de velocidade do Cenarios: Carry SPD, Normal Lagger (15) e
-- Carry Lagger (24.5). Os tres sao exclusivos entre si, igual no Cenarios.
_S.LAGGER_SPEED = 15
_S.LAGGER_CARRY_SPEED = 24.5
_S.laggerEnabled = false
_S.laggerCarryEnabled = false

_S.refreshSpeedModeLabels = function()
    local mode, col = "NORMAL", _S.hubColor
    if _S.laggerCarryEnabled then mode = "LAGGER CARRY"
    elseif _S.laggerEnabled then mode = "LAGGER"
    elseif speedMode then mode = "CARRY"; col = _S.CARRY_COLOR_GLOBAL end
    if _S.modeLbl then _S.modeLbl.Text = mode; _S.modeLbl.TextColor3 = col end
    if _S.speedLabel then _S.speedLabel.TextColor3 = speedMode and _S.CARRY_COLOR_GLOBAL or _S.hubColor end
end

_S.toggleCarryMode = function()
    if _S.laggerEnabled or _S.laggerCarryEnabled then
        _S.laggerEnabled = false; _S.laggerCarryEnabled = false; speedMode = true
    else
        speedMode = not speedMode
    end
    _S.WH_SPEED = _S.WH_getCurrentSpeed()
    _S.refreshSpeedModeLabels()
    if markConfigDirty then markConfigDirty() end
end

_S.toggleLaggerMode = function()
    if _S.laggerCarryEnabled then _S.laggerCarryEnabled = false end
    speedMode = false
    _S.laggerEnabled = not _S.laggerEnabled
    _S.WH_SPEED = _S.WH_getCurrentSpeed()
    _S.refreshSpeedModeLabels()
    if markConfigDirty then markConfigDirty() end
end

_S.toggleLaggerCarryMode = function()
    if _S.laggerEnabled then _S.laggerEnabled = false end
    speedMode = false
    _S.laggerCarryEnabled = not _S.laggerCarryEnabled
    _S.WH_SPEED = _S.WH_getCurrentSpeed()
    _S.refreshSpeedModeLabels()
    if markConfigDirty then markConfigDirty() end
end

task.spawn(function()
    task.wait(0.5)
    _S.WH_SPEED = _S.WH_getCurrentSpeed()
    _S.WH_setBoost(true)
end)

LP.CharacterAdded:Connect(function()
    task.wait(0.5)
    if _S.WH_BOOST_ENABLED then
        local _, _, hrp = _S.WH_getChar()
        if hrp then _S.WH_ensureMover(hrp); pcall(function() hrp:SetNetworkOwner(LP) end) end
    end
end)

-- =============== FULL BAT SYSTEM ===============
_S.fullBatConn = nil
_S.fullBatLastSwing = 0
_S.FULL_BAT_INTERVAL = 0.01

_S.fullBatSwing = function()
    if _S._medusaTempHolding then return end
    local char = LP.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    local bat = char:FindFirstChild("Bat")
    if not bat or not bat:IsA("Tool") then
        local bp = LP:FindFirstChildOfClass("Backpack") or LP:FindFirstChild("Backpack")
        if bp then
            bat = bp:FindFirstChild("Bat")
            if bat and bat:IsA("Tool") then
                pcall(function() hum:EquipTool(bat) end)
            end
        end
    end
    if bat and bat:IsA("Tool") then
        pcall(function() bat:Activate() end)
        for _, child in ipairs(bat:GetChildren()) do
            if child:IsA("RemoteEvent") then pcall(function() child:FireServer() end) end
        end
    end
end

_S.startFullBat = function()
    if _S.fullBatConn then return end
    _S.fullBatLastSwing = 0
    _S.fullBatConn = RunService.Heartbeat:Connect(function()
        if not _S.fullBatEnabled then return end
        if not _S.autoBatEnabled then return end
        local now = tick()
        local interval = math.max(_S.FULL_BAT_INTERVAL, 0.005)
        local due = math.floor((now - _S.fullBatLastSwing) / interval)
        if due >= 1 then
            _S.fullBatLastSwing = now
            for _ = 1, math.min(due, 3) do _S.fullBatSwing() end
        end
    end)
end

_S.stopFullBat = function()
    if _S.fullBatConn then _S.fullBatConn:Disconnect(); _S.fullBatConn = nil end
    _S.fullBatLastSwing = 0
end

_S.setFullBat = function(on)
    _S.fullBatEnabled = on and true or false
    if _S.fullBatEnabled then
        _S.startFullBat()
    else
        _S.stopFullBat()
    end
    markConfigDirty()
end

-- =============== VARIAVEIS ===============
_S.unwalkEnabled = false
_S.espEnabled = false
_S.espObjects = {}
_S.espLines = {}
_S.espConn = nil
_S.setEspVisual = nil

_S.espLineEnabled = false
_S.espLineConn = nil
_S.setEspLineVisual = nil
_S.espLineObjects = {}

_S.medusaCounterEnabled = false
_S.autoMeduseEnabled = false
_S.autoMeduseRadius = 5
_S.autoMeduseCooldown = 0.35
_S.autoMeduseConn = nil
_S.autoMeduseDebounce = false
_S.setAutoMeduseVisual = nil
_S.fov120Enabled = false
_S.fov120Conn = nil
_S.defaultFOV = 70
_S.FOV_TARGET = 120
_S.setFOV120Visual = nil
_S.activeSky = nil
_S.activeColorCorr = nil
_S.mapWallsHidden = false
_S._wallOrigTransp = {}  -- [part] = originalTransparency
_S.floorHidden = false
_S.floorTranspPct = 70   -- 0-100 (%), configuravel
_S.floorColor = nil        -- nil = cor original; Color3 = cor customizada
_S.floorColorHex = nil     -- string hex salva no config
_S.floorColorEnabled = false -- toggle: aplica cor customizada ao chao
_S._floorOrigTransp = {} -- [part] = {transp, color}
_S.floorTextureActive = false   -- textura do chao ligada?
_S.floorTextureKey = nil        -- key da textura selecionada
_S._floorTexObjs = {}           -- [part] = Texture instance
_S.customToolsEnabled = false
_S.rainbowToolsEnabled = false
_S.transparentToolsEnabled = false
_S.customSoundsEnabled = false
_S.attackAnimEnabled = false
_S.setBatCounterVisual = nil
_S.startBatCounter, _S.stopBatCounter = nil, nil
_S.autoGrabSetDelayRadius = 8
_S.autoGrabStopTime = 1.29
_S.autoGrabStopEnabled = false
_S.autoGrabStopPercent = 79
_S.delayRadiusBox, _S.stopTimeBox, _S.stopPercentBox = nil, nil, nil
_S.setStopTime = nil

-- =============== RESET BUG ===============
_S.resetBugEnabled = false
_S.resetBugConn = nil
_S.resetBugLastReset = 0
_S.RESET_BUG_INTERVAL = 5

_S.hasBatInBackpack = function()
    local bp = LP:FindFirstChildOfClass("Backpack") or LP:FindFirstChild("Backpack")
    if not bp then return false end
    for _, item in ipairs(bp:GetChildren()) do
        if item:IsA("Tool") then
            local n = item.Name:lower()
            if n:find("bat") or n:find("slap") then return true end
        end
    end
    return false
end

_S.startResetBug = function()
    if _S.resetBugConn then return end
    _S.resetBugEnabled = true
    _S.resetBugLastReset = tick()
    _S.resetBugConn = RunService.Heartbeat:Connect(function()
        if not _S.resetBugEnabled then return end
        if _S.hasBatInBackpack() then
            _S.resetBugEnabled = false
            if _S.resetBugConn then _S.resetBugConn:Disconnect(); _S.resetBugConn = nil end
            return
        end
        local now = tick()
        if now - _S.resetBugLastReset >= _S.RESET_BUG_INTERVAL then
            _S.resetBugLastReset = now
            triggerInstaReset()
        end
    end)
end

_S.stopResetBug = function()
    _S.resetBugEnabled = false
    if _S.resetBugConn then _S.resetBugConn:Disconnect(); _S.resetBugConn = nil end
end

-- =============== ANTI-LAG ===============
_S.antiLagEnabled = false
_S.antiLagDescConn = nil
_S.setAntiLagVisual = nil
_S.setRemoveAccessoriesVisual = nil

_S.removeAccessoriesOptionEnabled = false

_S.applyAntiLagDerender = function(obj)
    pcall(function()
        if obj:IsA("BasePart") then
            obj.Material = Enum.Material.Plastic
            obj.Reflectance = 0
            obj.CastShadow = false
        elseif obj:IsA("Decal") or obj:IsA("Texture") then obj.Transparency = 1
        elseif obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam") or obj:IsA("Fire") or obj:IsA("Smoke") or obj:IsA("Sparkles") then
            obj.Enabled = false
        elseif obj:IsA("AnimationController") or obj:IsA("Animator") then
            for _, t in ipairs(obj:GetPlayingAnimationTracks()) do pcall(function() t:Stop(0) end) end
        end
    end)
end

_S.enableAntiLag = function()
    _S.antiLagEnabled = true
    task.spawn(function()
        local descs = workspace:GetDescendants()
        local i = 0
        local total = #descs
        while i < total and _S.antiLagEnabled do
            for _ = 1, 200 do
                i = i + 1
                if i > total then break end
                _S.applyAntiLagDerender(descs[i])
            end
            task.wait()
        end
    end)
    if _S.antiLagDescConn then _S.antiLagDescConn:Disconnect() end
    _S.antiLagDescConn = workspace.DescendantAdded:Connect(function(obj)
        if _S.antiLagEnabled then _S.applyAntiLagDerender(obj) end
    end)
end

_S.disableAntiLag = function()
    _S.antiLagEnabled = false
    if _S.antiLagDescConn then _S.antiLagDescConn:Disconnect(); _S.antiLagDescConn = nil end
end

_S.enableRemoveAccessories = function()
    _S.removeAccessoriesOptionEnabled = true
    local char = LP.Character
    if not char then return end
    for _, d in ipairs(char:GetDescendants()) do
        if d:IsA("Accessory") or d:IsA("Hat") then
            pcall(function() d:Destroy() end)
        end
    end
end

_S.disableRemoveAccessories = function()
    _S.removeAccessoriesOptionEnabled = false
end

-- =============== TEXT TEMA (FONTE DO HUB MAKIMA) ===============
_S.TextTema = {
    enabled = false,
    font = nil,
    orig = setmetatable({}, {__mode = "k"}),
    guiConns = setmetatable({}, {__mode = "k"}),
    childConn = nil,
    setVisual = nil,
}

function _S.TextTema.load()
    if _S.TextTema.font then return true end
    local getAsset = getcustomasset or getsynasset
    if type(writefile) ~= "function" or type(getAsset) ~= "function" then return false end
    local fontPath, jsonPath = "Monter_Duels_Starborn.ttf", "Monter_Duels_Starborn.json"
    local fontReady = false
    if type(isfile) == "function" then pcall(function() fontReady = isfile(fontPath) end) end
    if not fontReady then
        local okDownload, data = pcall(function() return game:HttpGet("https://files.catbox.moe/pwgdui.ttf") end)
        if not okDownload or type(data) ~= "string" or #data < 1000 then return false end
        if not pcall(writefile, fontPath, data) then return false end
    end
    local okAsset, fontAsset = pcall(getAsset, fontPath)
    if not okAsset or not fontAsset then return false end
    local okJson = pcall(function()
        writefile(jsonPath, HS:JSONEncode({name = "Starborn", faces = {{name = "Regular", weight = 400, style = "normal", assetId = fontAsset}}}))
    end)
    if not okJson then return false end
    local okJsonAsset, jsonAsset = pcall(getAsset, jsonPath)
    if not okJsonAsset or not jsonAsset then return false end
    local okFont, customFont = pcall(function() return Font.new(jsonAsset) end)
    if not okFont or not customFont then return false end
    _S.TextTema.font = customFont
    return true
end

function _S.TextTema.isMakimaGui(g)
    if not g or not g:IsA("ScreenGui") then return false end
    local n = g.Name
    return n:sub(1, 6) == "MAKIMA"
end

function _S.TextTema.applyObj(obj)
    if not _S.TextTema.font then return end
    if obj:IsA("TextLabel") or obj:IsA("TextButton") or obj:IsA("TextBox") then
        pcall(function()
            if _S.TextTema.orig[obj] == nil then _S.TextTema.orig[obj] = obj.FontFace end
            obj.FontFace = _S.TextTema.font
        end)
    end
end

function _S.TextTema.hookRoot(root)
    if not root or _S.TextTema.guiConns[root] then return end
    _S.TextTema.applyObj(root)
    for _, d in ipairs(root:GetDescendants()) do _S.TextTema.applyObj(d) end
    _S.TextTema.guiConns[root] = root.DescendantAdded:Connect(function(d)
        if _S.TextTema.enabled and _S.TextTema.font then task.defer(_S.TextTema.applyObj, d) end
    end)
end

function _S.TextTema.set(on)
    if on then
        if not _S.TextTema.load() then
            _S.TextTema.enabled = false
            warn("[MAKIMA] Text Tema: nao foi possivel carregar a fonte (executor sem writefile/getcustomasset ou download falhou).")
            if _S.TextTema.setVisual then pcall(_S.TextTema.setVisual, false) end
            return false
        end
        _S.TextTema.enabled = true
        for _, g in ipairs(CoreGui:GetChildren()) do
            if _S.TextTema.isMakimaGui(g) then _S.TextTema.hookRoot(g) end
        end
        if not _S.TextTema.childConn then
            _S.TextTema.childConn = CoreGui.ChildAdded:Connect(function(g)
                if _S.TextTema.enabled and _S.TextTema.isMakimaGui(g) then task.defer(_S.TextTema.hookRoot, g) end
            end)
        end
        return true
    end
    _S.TextTema.enabled = false
    if _S.TextTema.childConn then _S.TextTema.childConn:Disconnect(); _S.TextTema.childConn = nil end
    for _, c in pairs(_S.TextTema.guiConns) do pcall(function() c:Disconnect() end) end
    _S.TextTema.guiConns = setmetatable({}, {__mode = "k"})
    for obj, f in pairs(_S.TextTema.orig) do
        pcall(function() if obj.Parent then obj.FontFace = f end end)
    end
    _S.TextTema.orig = setmetatable({}, {__mode = "k"})
    return true
end
-- =============== FIM TEXT TEMA ===============

-- =============== HUB COLOR ===============
_S.reloadHubGui = function()
    _S.hubRebuildState = {pos = mainFrame and mainFrame.Position or nil, tab = _S.hubActiveTab}
    local oldG = CoreGui:FindFirstChild("MAKIMAHub")
    if oldG then oldG:Destroy() end
    _S.buildGui()
    if _S.rebuildButtons then _S.rebuildButtons() end
end
_S.HUB_COLORS = {
    {name="Vermelho", color=Color3.fromRGB(220,20,20), bg=Color3.fromRGB(100,20,20), dim=Color3.fromRGB(90,40,40), border=Color3.fromRGB(45,20,20), border2=Color3.fromRGB(60,30,30)},
    {name="Rosa Shock", color=Color3.fromRGB(255,20,147), bg=Color3.fromRGB(120,20,70), dim=Color3.fromRGB(100,30,70), border=Color3.fromRGB(80,20,60), border2=Color3.fromRGB(90,30,70)},
    {name="Verde", color=Color3.fromRGB(60,220,60), bg=Color3.fromRGB(30,100,30), dim=Color3.fromRGB(30,80,30), border=Color3.fromRGB(20,60,20), border2=Color3.fromRGB(30,80,30)},
    {name="Ciano", color=Color3.fromRGB(0,200,255), bg=Color3.fromRGB(0,80,120), dim=Color3.fromRGB(0,60,100), border=Color3.fromRGB(0,40,70), border2=Color3.fromRGB(0,60,90)},
    {name="Branco", color=Color3.fromRGB(255,255,255), bg=Color3.fromRGB(120,120,120), dim=Color3.fromRGB(100,100,100), border=Color3.fromRGB(80,80,80), border2=Color3.fromRGB(90,90,90)},
    {name="Amarelo", color=Color3.fromRGB(220,220,60), bg=Color3.fromRGB(100,100,30), dim=Color3.fromRGB(80,80,30), border=Color3.fromRGB(60,60,20), border2=Color3.fromRGB(80,80,30)}
}
_S.currentColorIndex = 1
_S.hubColor = _S.HUB_COLORS[1].color
_S.hubColorName = _S.HUB_COLORS[1].name
_S.hubBgColor = _S.HUB_COLORS[1].bg
_S.hubDimColor = _S.HUB_COLORS[1].dim
_S.hubBorderColor = _S.HUB_COLORS[1].border
_S.hubBorder2Color = _S.HUB_COLORS[1].border2
_S.colorChangeCallback = nil
_S.hubBgWhite = false

_S.cycleHubColor = function()
    _S.currentColorIndex = _S.currentColorIndex % #_S.HUB_COLORS + 1
    _S.hubColor = _S.HUB_COLORS[_S.currentColorIndex].color
    _S.hubColorName = _S.HUB_COLORS[_S.currentColorIndex].name
    _S.hubBgColor = _S.HUB_COLORS[_S.currentColorIndex].bg
    _S.hubDimColor = _S.HUB_COLORS[_S.currentColorIndex].dim
    _S.hubBorderColor = _S.HUB_COLORS[_S.currentColorIndex].border
    _S.hubBorder2Color = _S.HUB_COLORS[_S.currentColorIndex].border2
    if _S.colorChangeCallback then _S.colorChangeCallback(_S.hubColor, _S.hubBgColor, _S.hubDimColor, _S.hubBorderColor, _S.hubBorder2Color) end
    if markConfigDirty then markConfigDirty() end
    return _S.hubColor
end

_S.BOX_COORDINATES = { minX=-535.86, maxX=-421.90, minZ=-72.27, maxZ=192.96, minY=-10.00, maxY=113.00 }

_S.clampPositionToBox = function(position)
    return Vector3.new(
        math.clamp(position.X, _S.BOX_COORDINATES.minX, _S.BOX_COORDINATES.maxX),
        math.clamp(position.Y, _S.BOX_COORDINATES.minY, _S.BOX_COORDINATES.maxY),
        math.clamp(position.Z, _S.BOX_COORDINATES.minZ, _S.BOX_COORDINATES.maxZ)
    )
end

_S.isPositionInsideBox = function(pos)
    return pos.X >= _S.BOX_COORDINATES.minX and pos.X <= _S.BOX_COORDINATES.maxX
       and pos.Y >= _S.BOX_COORDINATES.minY and pos.Y <= _S.BOX_COORDINATES.maxY
       and pos.Z >= _S.BOX_COORDINATES.minZ and pos.Z <= _S.BOX_COORDINATES.maxZ
end

-- =============== HEAD LABEL ===============
_S.speedLabel, _S.speedLabelUpdateConn, _S.tagLabel = nil, nil, nil

-- TEXTS HEAD: o que aparece acima da cabeca do personagem
-- TEXTS HEAD: so Velocimetro e .gg/makima (Speed Mode, dice, helix e NO HTTPS removidos)
_S.headTxt = { speedometer = true, speedModeText = false, tag = "makima", noHttps = false }
_S.HEAD_TAG_TEXTS = {
    makima = ".gg/makima",
}
_S.headTagText = function()
    local t = _S.HEAD_TAG_TEXTS[_S.headTxt.tag]
    if not t then return nil end
    if _S.headTxt.noHttps then t = t:gsub("^https?://", "") end
    return t
end
_S.headTxtApply = function()
    local lbl = _S.tagLabel
    if not lbl or not lbl.Parent then return end
    local txt = _S.headTagText()
    lbl.Visible = txt ~= nil
    if txt and lbl.Text ~= txt then lbl.Text = txt end
end

_S.setupHeadLabel = function(player, char)
    if not char or not char.Parent then return end
    local isLocal = (player == LP)
    local head = char:FindFirstChild("Head")
    if not head then
        task.spawn(function()
            local h = char:WaitForChild("Head", 10)
            if h and char.Parent then _S.setupHeadLabel(player, char) end
        end)
        return
    end
    for _,v in ipairs(head:GetChildren()) do
        if v:IsA("BillboardGui") and v.Name == "MAKIMABB" then v:Destroy() end
    end
    local bb = Instance.new("BillboardGui", head)
    bb.Name = "MAKIMABB"
    bb.Size = UDim2.new(0, isLocal and 260 or 200, 0, isLocal and 56 or 28)
    bb.StudsOffset = Vector3.new(0, isLocal and 2.8 or 3.5, 0)
    bb.AlwaysOnTop = true
    bb.ResetOnSpawn = false
    bb.LightInfluence = 0
    bb.MaxDistance = 1000
    if isLocal then
        _S.speedLabel = Instance.new("TextLabel", bb)
        _S.speedLabel.Size = UDim2.new(1, 0, 0.5, 0)
        _S.speedLabel.BackgroundTransparency = 1
        _S.speedLabel.Text = "0.0"
        _S.speedLabel.TextColor3 = _S.hubColor
        _S.speedLabel.Font = Enum.Font.GothamBlack
        _S.speedLabel.TextScaled = true
        _S.speedLabel.TextStrokeTransparency = 0.4
        _S.speedLabel.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
        _S.tagLabel = Instance.new("TextLabel", bb)
        _S.tagLabel.Size = UDim2.new(1, 0, 0.45, 0)
        _S.tagLabel.Position = UDim2.new(0, 0, 0.52, 0)
        _S.tagLabel.BackgroundTransparency = 1
        _S.tagLabel.Text = _S.headTagText() or ""
        _S.tagLabel.TextColor3 = _S.hubColor
        _S.tagLabel.Font = Enum.Font.GothamBlack
        _S.tagLabel.TextScaled = true
        _S.tagLabel.TextStrokeTransparency = 0.3
        _S.tagLabel.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
        if _S.speedLabelUpdateConn then _S.speedLabelUpdateConn:Disconnect() end
        local displayedSpeed = 0
        _S.speedLabelUpdateConn = RunService.RenderStepped:Connect(function(dt)
            if not _S.speedLabel or not _S.speedLabel.Parent then
                if _S.speedLabelUpdateConn then _S.speedLabelUpdateConn:Disconnect(); _S.speedLabelUpdateConn = nil end
                return
            end
            _S.headTxtApply()
            local ht = _S.headTxt
            if _S.tagLabel then _S.tagLabel.TextColor3 = _S.hubColor end
            if ht.speedModeText then
                _S.speedLabel.Visible = true
                _S.speedLabel.Text = speedMode and "CARRY" or "NORMAL"
                _S.speedLabel.TextColor3 = speedMode and _S.CARRY_COLOR_GLOBAL or _S.hubColor
                return
            elseif not ht.speedometer then
                _S.speedLabel.Visible = false
                return
            end
            _S.speedLabel.Visible = true
            local c = LP.Character
            local hum = c and c:FindFirstChildOfClass("Humanoid")
            local hrp = c and c:FindFirstChild("HumanoidRootPart")
            if not hum or not hrp then displayedSpeed = 0; _S.speedLabel.Text = "0.0"; return end
            local hasInput = hum.MoveDirection.Magnitude > 0.05
            local vel = getRealVelocity(hrp)
            local hSpeed = Vector3.new(vel.X, 0, vel.Z).Magnitude
            local isMoving = hasInput or hSpeed > 2
            local target = isMoving and (_S.WH_getCurrentSpeed() or 0) or 0
            local rate = isMoving and 8 or 12
            local alpha = math.min(1, dt * rate)
            displayedSpeed = displayedSpeed + (target - displayedSpeed) * alpha
            if math.abs(displayedSpeed - target) < 0.05 then displayedSpeed = target end
            _S.speedLabel.Text = string.format("%.1f", displayedSpeed)
            if _S.tagLabel then _S.tagLabel.TextColor3 = _S.hubColor end
            if _S.speedLabel then _S.speedLabel.TextColor3 = speedMode and _S.CARRY_COLOR_GLOBAL or _S.hubColor end
        end)
    else
        local spdLbl = Instance.new("TextLabel", bb)
        spdLbl.Name = "SpeedLabel"
        spdLbl.Size = UDim2.new(1, 0, 1, 0)
        spdLbl.BackgroundTransparency = 1
        spdLbl.Text = "0"
        spdLbl.TextColor3 = _S.hubColor
        spdLbl.Font = Enum.Font.GothamBlack
        spdLbl.TextScaled = true
        spdLbl.TextStrokeTransparency = 0.5
        spdLbl.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
        task.spawn(function()
            while spdLbl and spdLbl.Parent do
                task.wait(0.1)
                local c = player.Character
                local hrp = c and c:FindFirstChild("HumanoidRootPart")
                if hrp then
                    local speed = Vector3.new(hrp.Velocity.X, 0, hrp.Velocity.Z).Magnitude
                    spdLbl.Text = string.format("%.1f", speed)
                else spdLbl.Text = "0" end
            end
        end)
    end
end

_S.setupAllHeadLabels = function()
    for _, p in ipairs(Players:GetPlayers()) do
        if p.Character then task.spawn(_S.setupHeadLabel, p, p.Character) end
        p.CharacterAdded:Connect(function(char)
            task.wait(0.3)
            _S.setupHeadLabel(p, char)
        end)
    end
end

Players.PlayerAdded:Connect(function(p)
    p.CharacterAdded:Connect(function(char)
        task.wait(0.3)
        _S.setupHeadLabel(p, char)
    end)
end)

-- =============== BAT HELPER ===============
_S.getBat = function()
    local char = LP.Character
    if not char then return nil end
    local tool = char:FindFirstChild("Bat")
    if tool then return tool end
    local bp = LP:FindFirstChild("Backpack")
    if bp then
        tool = bp:FindFirstChild("Bat")
        if tool then tool.Parent = char; return tool end
    end
    return nil
end

-- =============== ESP LINE ===============
_S.removeEspLineForPlayer = function(p)
    local data = _S.espLineObjects[p]
    if data then
        pcall(function() if data.beam and data.beam.Parent then data.beam:Destroy() end end)
        pcall(function() if data.att0 and data.att0.Parent then data.att0:Destroy() end end)
        pcall(function() if data.att1 and data.att1.Parent then data.att1:Destroy() end end)
        pcall(function() if data.holder and data.holder.Parent then data.holder:Destroy() end end)
        _S.espLineObjects[p] = nil
    end
end

_S.createEspLineForPlayer = function(p)
    if p == LP then return end
    _S.removeEspLineForPlayer(p)
    local char = p.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end

    local holder = Instance.new("Part")
    holder.Name = "MAKIMA_ESPLINE_HOLDER_" .. p.UserId
    holder.Size = Vector3.new(0.1, 0.1, 0.1)
    holder.Transparency = 1
    holder.Anchored = true
    holder.CanCollide = false
    holder.CanQuery = false
    holder.CanTouch = false
    holder.Parent = workspace

    local att0 = Instance.new("Attachment")
    att0.Name = "MAKIMA_ESPLINE_ATT0_" .. p.UserId
    att0.Parent = holder

    local att1 = Instance.new("Attachment")
    att1.Name = "MAKIMA_ESPLINE_ATT1_" .. p.UserId
    att1.Parent = holder

    local beam = Instance.new("Beam")
    beam.Name = "MAKIMA_ESPLINE_BEAM_" .. p.UserId
    beam.Color = ColorSequence.new(_S.hubColor)
    beam.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0.35),
        NumberSequenceKeypoint.new(1, 0.35)
    })
    beam.Width0 = 0.06
    beam.Width1 = 0.06
    beam.FaceCamera = true
    beam.Enabled = true
    beam.LightEmission = 0.4
    beam.Segments = 1
    beam.Attachment0 = att0
    beam.Attachment1 = att1
    beam.Parent = holder

    _S.espLineObjects[p] = {
        beam = beam, att0 = att0, att1 = att1, char = char, holder = holder
    }
end

_S.updateEspLines = function()
    if not _S.espLineEnabled then return end
    local myChar = LP.Character
    if not myChar then return end
    local myHRP = myChar:FindFirstChild("HumanoidRootPart")
    if not myHRP then return end
    local myPos = myHRP.Position

    for p, data in pairs(_S.espLineObjects) do
        if data.char and data.char.Parent and data.beam and data.beam.Parent then
            local enemyHRP = data.char:FindFirstChild("HumanoidRootPart")
            if enemyHRP then
                data.att0.WorldPosition = myPos
                data.att1.WorldPosition = enemyHRP.Position
                data.beam.Color = ColorSequence.new(_S.hubColor)
                data.beam.Enabled = true
            else
                data.beam.Enabled = false
            end
        end
    end
end

_S.startEspLine = function()
    if _S.espLineConn then return end
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LP then _S.createEspLineForPlayer(p) end
    end
    _S.espLineConn = RunService.Heartbeat:Connect(function()
        if not _S.espLineEnabled then return end
        for p, data in pairs(_S.espLineObjects) do
            if not p or not p.Parent then _S.removeEspLineForPlayer(p); continue end
            if p.Character ~= data.char then _S.removeEspLineForPlayer(p); _S.createEspLineForPlayer(p); continue end
        end
        _S.updateEspLines()
    end)
end

_S.stopEspLine = function()
    if _S.espLineConn then _S.espLineConn:Disconnect(); _S.espLineConn = nil end
    for p in pairs(_S.espLineObjects) do _S.removeEspLineForPlayer(p) end
    _S.espLineObjects = {}
end

Players.PlayerAdded:Connect(function(p)
    if _S.espLineEnabled then
        p.CharacterAdded:Connect(function() task.wait(0.5); if _S.espLineEnabled then _S.createEspLineForPlayer(p) end end)
    end
end)
Players.PlayerRemoving:Connect(function(p) _S.removeEspLineForPlayer(p) end)
-- =============== FIM ESP LINE ===============

-- =============== AUTO BAT V4/V5/V6 ===============
_S.autoBatV4Active = false
_S.autoBatV5Active = false
_S.autoBatV6Active = false

_S.applyExtraBatConfigs = function(char, root, hum, targetRoot)
    if not char or not root or not hum then return end
    
    if _S.autoEquipBatEnabled and not char:FindFirstChildOfClass("Tool") then
        local bp = LP:FindFirstChildOfClass("Backpack") or LP:FindFirstChild("Backpack")
        local bat = bp and bp:FindFirstChild("Bat")
        if bat and bat:IsA("Tool") then
            pcall(function() hum:EquipTool(bat) end)
        end
    end
    
    if _S.bodyLockEnabled and targetRoot then
        local distToTarget = (targetRoot.Position - root.Position).Magnitude
        local closeRange = 4
        if distToTarget <= (closeRange + 1) then
            local currentV = getRealVelocity(root)
            setRealVelocity(root, Vector3.new(0, currentV.Y, 0))
        end
    end
    
end

-- ---------- MAKIMA AIMBOT (V4) ----------
_S.AkatsukiAimbot = {}
_S.AkatsukiAimbot.state = {
    enabled = false,
    connection = nil,
    targetPlayer = nil,
    lastTargetPos = nil,
    targetVelocity = Vector3.zero,
    smoothedVelocity = Vector3.zero,
    velocityHistory = {},
    accelerationHistory = {},
    aerialVelocityHistory = {},
    verticalVelocityHistory = {},
    previousDirection = nil,
    lastDirectionChangeTime = 0,
    airborneTime = 0,
    lastYVelocity = 0,
    lastActivationTime = 0,
    currentPing = 0.1,
    realPingMs = 0,
    nextSwingAt = 0,
}
_S.AkatsukiAimbot.cfg = {
    BAT_AIMBOT_SPEED = 58,
    LAGGER_AIMBOT_SPEED = 34,
    ACTIVATE_DISTANCE = 18,
    MIN_FOLLOW_DISTANCE = 1,
    PREDICTION_TIME = 0.15,
    PREDICT_AHEAD = 1.5,
    MAX_VELOCITY_CHANGE = 150,
    VELOCITY_SMOOTHING = 0.2,
    MAX_HORIZONTAL_VELOCITY = 80,
    SERVER_TICKRATE = 0.016666,
    MIN_PING_COMPENSATION = 0.03,
    MAX_PING_COMPENSATION = 0.25,
    ACCELERATION_PREDICTION_WEIGHT = 0.3,
    DIRECTION_CHANGE_DETECTION_TIME = 0.12,
    QUICK_DIRECTION_CHANGE_MULTIPLIER = 1.5,
    GRAVITY = 196.2,
    AIR_CONTROL_FACTOR = 0.8,
    AERIAL_VELOCITY_DECAY = 0.95,
    MIN_AIRBORNE_TIME = 0.08,
    FALLING_SPEED_THRESHOLD = -15,
    HIT_COOLDOWN = 0.73,
}

function _S.AkatsukiAimbot.findBat()
    local character = LP.Character
    if not character then return nil end
    local tool = character:FindFirstChildOfClass("Tool")
    if tool then
        local name = tool.Name:lower()
        if name:find("bat") or name:find("slap") then return tool end
    end
    local backpack = LP:FindFirstChildOfClass("Backpack")
    if backpack then
        for _, child in ipairs(backpack:GetChildren()) do
            if child:IsA("Tool") then
                local name = child.Name:lower()
                if name:find("bat") or name:find("slap") then return child end
            end
        end
    end
    return nil
end

function _S.AkatsukiAimbot.findClosestTarget(rootPart)
    local closestDistance = math.huge
    local closestPlayer = nil
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LP and player.Character then
            local hrp = player.Character:FindFirstChild("HumanoidRootPart")
            local hum = player.Character:FindFirstChildOfClass("Humanoid")
            if hrp and hum and hum.Health > 0 then
                local dist = (rootPart.Position - hrp.Position).Magnitude
                if dist < closestDistance then
                    closestDistance = dist
                    closestPlayer = player
                end
            end
        end
    end
    return closestPlayer
end

function _S.AkatsukiAimbot.applyAngularAim(rootPart, direction)
    if direction.Magnitude < 0.01 then return end
    local cross = rootPart.CFrame.LookVector:Cross(direction.Unit)
    local angle = math.asin(math.clamp(cross.Magnitude, -1, 1))
    rootPart.AssemblyAngularVelocity = cross.Magnitude > 0.1 and cross.Unit * angle * 80 or Vector3.zero
end

function _S.AkatsukiAimbot.updatePing()
    local ok, result = pcall(function()
        return game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()
    end)
    if ok and type(result) == "number" then
        _S.AkatsukiAimbot.state.realPingMs = math.floor(result)
    end
    _S.AkatsukiAimbot.state.currentPing = math.clamp(
        _S.AkatsukiAimbot.state.realPingMs / 1000,
        _S.AkatsukiAimbot.cfg.MIN_PING_COMPENSATION,
        _S.AkatsukiAimbot.cfg.MAX_PING_COMPENSATION
    )
end

function _S.AkatsukiAimbot.averageVectors(vectors)
    if #vectors == 0 then return Vector3.zero end
    local sum = Vector3.zero
    for _, v in ipairs(vectors) do sum += v end
    return sum / #vectors
end

function _S.AkatsukiAimbot.pushBounded(history, entry, maxEntries)
    table.insert(history, entry)
    if #history > maxEntries then table.remove(history, 1) end
end

function _S.AkatsukiAimbot.resetPredictionState()
    local s = _S.AkatsukiAimbot.state
    s.targetPlayer = nil
    s.lastTargetPos = nil
    s.targetVelocity = Vector3.zero
    s.smoothedVelocity = Vector3.zero
    s.velocityHistory = {}
    s.accelerationHistory = {}
    s.aerialVelocityHistory = {}
    s.verticalVelocityHistory = {}
    s.previousDirection = nil
    s.airborneTime = 0
    s.lastYVelocity = 0
end

function _S.AkatsukiAimbot.start()
    if _S.AkatsukiAimbot.state.connection then return end
    if not _S.autoBatEnabled then return end
    local character = LP.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    local rootPart = character and character:FindFirstChild("HumanoidRootPart")
    if not humanoid or not rootPart then return end

    _S.AkatsukiAimbot.state.enabled = true
    humanoid.AutoRotate = false

    local tool = _S.AkatsukiAimbot.findBat()
    if tool and tool.Parent ~= character then
        pcall(function() humanoid:EquipTool(tool) end)
    end

    _S.AkatsukiAimbot.state.connection = RunService.RenderStepped:Connect(function(deltaTime)
        if not _S.AkatsukiAimbot.state.enabled then
            _S.AkatsukiAimbot.stop()
            return
        end
        if not _S.autoBatEnabled or _S.getBatRunMode() ~= "V4" then
            _S.AkatsukiAimbot.stop()
            return
        end
        local s = _S.AkatsukiAimbot.state
        local cfg = _S.AkatsukiAimbot.cfg
        local char = LP.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if not root or not hum or hum.Health <= 0 then return end
        hum.AutoRotate = false
        if tick() - (_S._ownLast or 0) >= 0.4 then _S._ownLast = tick(); pcall(function() root:SetNetworkOwner(LP) end) end

        local bat = char:FindFirstChildOfClass("Tool") or _S.AkatsukiAimbot.findBat()
        if bat and bat.Parent ~= char then pcall(hum.EquipTool, hum, bat) end

        s.targetPlayer = _S.AkatsukiAimbot.findClosestTarget(root)
        local targetChar = s.targetPlayer and s.targetPlayer.Character
        local targetRoot = targetChar and targetChar:FindFirstChild("HumanoidRootPart")
        local targetHum = targetChar and targetChar:FindFirstChildOfClass("Humanoid")

        if not targetRoot or not targetHum or targetHum.Health <= 0 then
            _S.AkatsukiAimbot.resetPredictionState()
            return
        end

        _S.applyExtraBatConfigs(char, root, hum, targetRoot)

        local targetPos = targetRoot.Position
        local sampleDT = math.max(deltaTime, 0.0041666666666666666)

        if s.lastTargetPos then
            local rawVelocity = (targetPos - s.lastTargetPos) / sampleDT
            local velocityChange = rawVelocity - s.targetVelocity
            if velocityChange.Magnitude > cfg.MAX_VELOCITY_CHANGE then
                rawVelocity = s.targetVelocity + velocityChange.Unit * cfg.MAX_VELOCITY_CHANGE
            end
            local horizontal = Vector3.new(rawVelocity.X, 0, rawVelocity.Z)
            if horizontal.Magnitude > cfg.MAX_HORIZONTAL_VELOCITY then
                local limited = horizontal.Unit * cfg.MAX_HORIZONTAL_VELOCITY
                rawVelocity = Vector3.new(limited.X, rawVelocity.Y, limited.Z)
            end
            _S.AkatsukiAimbot.pushBounded(s.accelerationHistory, (rawVelocity - s.targetVelocity) / sampleDT, 4)
            _S.AkatsukiAimbot.pushBounded(s.velocityHistory, rawVelocity, 8)
            _S.AkatsukiAimbot.pushBounded(s.verticalVelocityHistory, rawVelocity.Y, 5)
            s.targetVelocity = rawVelocity
            s.smoothedVelocity = s.smoothedVelocity:Lerp(rawVelocity, cfg.VELOCITY_SMOOTHING)
        end
        s.lastTargetPos = targetPos

        local isAirborne = targetHum.FloorMaterial == Enum.Material.Air
        s.airborneTime = isAirborne and (s.airborneTime + sampleDT) or 0
        if isAirborne and s.airborneTime >= cfg.MIN_AIRBORNE_TIME then
            _S.AkatsukiAimbot.pushBounded(s.aerialVelocityHistory, s.targetVelocity, 6)
        elseif not isAirborne then
            s.aerialVelocityHistory = {}
        end

        local smoothedVel = s.smoothedVelocity
        if isAirborne and #s.aerialVelocityHistory > 0 then
            local avg = _S.AkatsukiAimbot.averageVectors(s.aerialVelocityHistory)
            smoothedVel = Vector3.new(avg.X, s.targetVelocity.Y, avg.Z) * cfg.AIR_CONTROL_FACTOR
        end

        local changedDirectionQuickly = false
        local horizontalVel = Vector3.new(s.targetVelocity.X, 0, s.targetVelocity.Z)
        if horizontalVel.Magnitude > 5 then
            local dir = horizontalVel.Unit
            if s.previousDirection and s.previousDirection:Dot(dir) < 0.5 then
                changedDirectionQuickly = tick() - s.lastDirectionChangeTime < cfg.DIRECTION_CHANGE_DETECTION_TIME
                s.lastDirectionChangeTime = tick()
            end
            s.previousDirection = dir
        end

        local predictionTime = s.currentPing + cfg.SERVER_TICKRATE
        if changedDirectionQuickly then predictionTime *= cfg.QUICK_DIRECTION_CHANGE_MULTIPLIER end

        local predictedPos = targetPos
            + smoothedVel * predictionTime
            + _S.AkatsukiAimbot.averageVectors(s.accelerationHistory) * cfg.ACCELERATION_PREDICTION_WEIGHT * predictionTime * predictionTime * 0.5

        local leadTime = cfg.PREDICTION_TIME * 1.1
        local leadPosition
        if isAirborne then
            leadPosition = predictedPos + smoothedVel * leadTime + Vector3.new(0, -0.5 * cfg.GRAVITY * leadTime * leadTime, 0)
        else
            leadPosition = predictedPos + smoothedVel * leadTime
        end
        local horizVel = Vector3.new(smoothedVel.X, 0, smoothedVel.Z)
        if horizVel.Magnitude > 1 then leadPosition += horizVel.Unit * _S.getPredictAhead(cfg) end

        local aimDirection = leadPosition - root.Position
        local moveDirection = targetPos - root.Position
        _S.AkatsukiAimbot.applyAngularAim(root, aimDirection)

        local withinRange = (targetPos - root.Position).Magnitude <= cfg.ACTIVATE_DISTANCE
        if withinRange and bat then
            if tick() - s.lastActivationTime >= 0.3 then
                pcall(bat.Activate, bat)
                s.lastActivationTime = tick()
            end
        end

        local myVel = getRealVelocity(root)
        if moveDirection.Magnitude > cfg.MIN_FOLLOW_DISTANCE then
            setRealVelocity(root, moveDirection.Unit * cfg.BAT_AIMBOT_SPEED)
        else
            setRealVelocity(root, Vector3.new(0, myVel.Y * 0.5, 0))
        end
    end)

    _S.AkatsukiAimbot.pingLoop = task.spawn(function()
        while _S.AkatsukiAimbot.state.enabled do
            pcall(_S.AkatsukiAimbot.updatePing)
            task.wait(0.5)
        end
    end)
end

function _S.AkatsukiAimbot.stop()
    _S.AkatsukiAimbot.state.enabled = false
    if _S.AkatsukiAimbot.state.connection then
        _S.AkatsukiAimbot.state.connection:Disconnect()
        _S.AkatsukiAimbot.state.connection = nil
    end
    local character = LP.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")
    local hum = character and character:FindFirstChildOfClass("Humanoid")
    if hum then hum.AutoRotate = true end
    if root then root.AssemblyAngularVelocity = Vector3.zero end
    _S.AkatsukiAimbot.resetPredictionState()
    _S.AkatsukiAimbot.state.lastActivationTime = 0
end

_G.AkatsukiAimbot = _S.AkatsukiAimbot
_G.AutoBatAimbot = {
    Start = _S.AkatsukiAimbot.start,
    Stop = _S.AkatsukiAimbot.stop,
    Toggle = function() if _S.AkatsukiAimbot.state.enabled then _S.AkatsukiAimbot.stop() else _S.AkatsukiAimbot.start() end end,
    IsEnabled = function() return _S.AkatsukiAimbot.state.enabled end,
    SetSpeed = function(v) _S.AkatsukiAimbot.cfg.BAT_AIMBOT_SPEED = v end,
    SetRange = function(v) _S.AkatsukiAimbot.cfg.ACTIVATE_DISTANCE = v end,
}

-- ---------- VX7 BAT BYPASS (V5) ----------
_S.VX7BatBypass = {}
_S.VX7BatBypass.__index = _S.VX7BatBypass

function _S.VX7BatBypass.new()
    local self = setmetatable({}, _S.VX7BatBypass)
    self.enabled = false
    self.connection = nil
    self.z = {
        targetPlayer = nil, lastTargetPos = nil,
        targetVelocity = Vector3.zero, smoothedVelocity = Vector3.zero,
        velocityHistory = {}, accelerationHistory = {}, aerialVelocityHistory = {},
        previousDirection = nil, lastDirectionChangeTime = 0, airborneTime = 0,
        lastActivationTime = 0, currentPing = 0.1, realPingMs = 0,
    }
    self.cfg = {
        FOLLOW_SPEED = 55, ACTIVATE_DISTANCE = 13, MIN_FOLLOW_DISTANCE = 1,
        PREDICTION_TIME = 0.22, PREDICT_AHEAD = 3, MAX_VELOCITY_CHANGE = 150,
        VELOCITY_SMOOTHING = 0.2, MAX_HORIZONTAL_VELOCITY = 80,
        SERVER_TICKRATE = 0.016666666666666666,
        MIN_PING_COMPENSATION = 0.03, MAX_PING_COMPENSATION = 0.25,
        ACCELERATION_PREDICTION_WEIGHT = 0.3,
        DIRECTION_CHANGE_DETECTION_TIME = 0.12,
        QUICK_DIRECTION_CHANGE_MULTIPLIER = 1.5,
        GRAVITY = 196.2, AIR_CONTROL_FACTOR = 0.8, MIN_AIRBORNE_TIME = 0.08,
    }
    self.lastSwing = 0
    self.swingCooldown = 0.06
    return self
end

function _S.VX7BatBypass:findBat()
    local char = LP.Character
    if not char then return nil end
    local tool = char:FindFirstChildOfClass("Tool")
    if tool then
        local n = tool.Name:lower()
        if n:find("bat") or n:find("slap") then return tool end
    end
    local bp = LP:FindFirstChildOfClass("Backpack")
    if bp then
        for _, child in ipairs(bp:GetChildren()) do
            if child:IsA("Tool") then
                local n = child.Name:lower()
                if n:find("bat") or n:find("slap") then return child end
            end
        end
    end
    return nil
end

function _S.VX7BatBypass:findClosest(rootPart)
    local closest, closestDist = nil, math.huge
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LP and player.Character then
            local hrp = player.Character:FindFirstChild("HumanoidRootPart")
            local hum = player.Character:FindFirstChildOfClass("Humanoid")
            if hrp and hum and hum.Health > 0 then
                local d = (rootPart.Position - hrp.Position).Magnitude
                if d < closestDist then
                    closestDist, closest = d, player
                end
            end
        end
    end
    return closest
end

function _S.VX7BatBypass:applyAim(rootPart, direction)
    if direction.Magnitude < 0.01 then return end
    local cross = rootPart.CFrame.LookVector:Cross(direction.Unit)
    local angle = math.asin(math.clamp(cross.Magnitude, -1, 1))
    rootPart.AssemblyAngularVelocity = cross.Magnitude > 0.01 and cross.Unit * angle * 80 or Vector3.zero
end

function _S.VX7BatBypass:updatePing()
    local ok, result = pcall(function()
        return game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()
    end)
    local z = self.z
    if ok and type(result) == "number" then z.realPingMs = math.floor(result) end
    z.currentPing = math.clamp(z.realPingMs / 1000, self.cfg.MIN_PING_COMPENSATION, self.cfg.MAX_PING_COMPENSATION)
end

function _S.VX7BatBypass:resetState()
    local z = self.z
    z.targetPlayer = nil; z.lastTargetPos = nil
    z.targetVelocity = Vector3.zero; z.smoothedVelocity = Vector3.zero
    z.velocityHistory = {}; z.accelerationHistory = {}; z.aerialVelocityHistory = {}
    z.previousDirection = nil; z.airborneTime = 0
end

function _S.VX7BatBypass:start()
    if self.connection then return end
    if not _S.autoBatEnabled then return end
    local char = LP.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not hum or not root then return end
    self.enabled = true
    hum.AutoRotate = false
    local bat = self:findBat()
    if bat and bat.Parent ~= char then pcall(hum.EquipTool, hum, bat) end

    self.connection = RunService.RenderStepped:Connect(function(deltaTime)
        if not self.enabled then self:stop(); return end
        if not _S.autoBatEnabled or _S.getBatRunMode() ~= "V5" then
            self:stop()
            return
        end
        local z = self.z
        local cfg = self.cfg

        if _G.AceGetAntiBypassAimbotSpeed then
            cfg.FOLLOW_SPEED = _G.AceGetAntiBypassAimbotSpeed()
        end

        local char = LP.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if not root or not hum or hum.Health <= 0 then return end
        hum.AutoRotate = false
        if tick() - (_S._ownLast or 0) >= 0.4 then _S._ownLast = tick(); pcall(function() root:SetNetworkOwner(LP) end) end

        local bat = char:FindFirstChildOfClass("Tool") or self:findBat()
        if bat and bat.Parent ~= char then pcall(hum.EquipTool, hum, bat) end

        z.targetPlayer = self:findClosest(root)
        local targetChar = z.targetPlayer and z.targetPlayer.Character
        local targetRoot = targetChar and targetChar:FindFirstChild("HumanoidRootPart")
        local targetHum = targetChar and targetChar:FindFirstChildOfClass("Humanoid")
        if not targetRoot or not targetHum or targetHum.Health <= 0 then
            self:resetState(); return
        end

        _S.applyExtraBatConfigs(char, root, hum, targetRoot)

        local targetPos = targetRoot.Position
        local sampleDT = math.max(deltaTime, 0.0041666666666666666)

        if z.lastTargetPos then
            local rawVel = (targetPos - z.lastTargetPos) / sampleDT
            local change = rawVel - z.targetVelocity
            if cfg.MAX_VELOCITY_CHANGE < change.Magnitude then
                rawVel = z.targetVelocity + change.Unit * cfg.MAX_VELOCITY_CHANGE
            end
            local horiz = Vector3.new(rawVel.X, 0, rawVel.Z)
            if horiz.Magnitude > cfg.MAX_HORIZONTAL_VELOCITY then
                local lim = horiz.Unit * cfg.MAX_HORIZONTAL_VELOCITY
                rawVel = Vector3.new(lim.X, rawVel.Y, lim.Z)
            end
            local accHist = z.accelerationHistory
            table.insert(accHist, (rawVel - z.targetVelocity) / sampleDT)
            if #accHist > 4 then table.remove(accHist, 1) end
            local velHist = z.velocityHistory
            table.insert(velHist, rawVel)
            if #velHist > 8 then table.remove(velHist, 1) end
            z.targetVelocity = rawVel
            z.smoothedVelocity = z.smoothedVelocity:Lerp(rawVel, cfg.VELOCITY_SMOOTHING)
        end
        z.lastTargetPos = targetPos

        local isAirborne = targetHum.FloorMaterial == Enum.Material.Air
        z.airborneTime = isAirborne and (z.airborneTime + sampleDT) or 0
        local aerialHist = z.aerialVelocityHistory
        if isAirborne and z.airborneTime >= cfg.MIN_AIRBORNE_TIME then
            table.insert(aerialHist, z.targetVelocity)
            if #aerialHist > 6 then table.remove(aerialHist, 1) end
        elseif not isAirborne then
            z.aerialVelocityHistory = {}
        end

        local smoothedVel = z.smoothedVelocity
        if isAirborne and #aerialHist > 0 then
            local sum = Vector3.zero
            for _, v in ipairs(aerialHist) do sum += v end
            local avg = sum / #aerialHist
            smoothedVel = Vector3.new(avg.X, z.targetVelocity.Y, avg.Z) * cfg.AIR_CONTROL_FACTOR
        end

        local changedQuickly = false
        local horizVel = Vector3.new(z.targetVelocity.X, 0, z.targetVelocity.Z)
        if horizVel.Magnitude > 5 then
            local dir = horizVel.Unit
            if z.previousDirection and z.previousDirection:Dot(dir) < 0.5 then
                changedQuickly = tick() - z.lastDirectionChangeTime < cfg.DIRECTION_CHANGE_DETECTION_TIME
                z.lastDirectionChangeTime = tick()
            end
            z.previousDirection = dir
        end

        local predTime = z.currentPing + cfg.SERVER_TICKRATE
        if changedQuickly then predTime *= cfg.QUICK_DIRECTION_CHANGE_MULTIPLIER end

        local accSum = Vector3.zero
        for _, v in ipairs(z.accelerationHistory) do accSum += v end
        local avgAcc = #z.accelerationHistory > 0 and accSum / #z.accelerationHistory or Vector3.zero

        local predictedPos = targetPos + smoothedVel * predTime
            + avgAcc * cfg.ACCELERATION_PREDICTION_WEIGHT * predTime * predTime * 0.5

        local leadTime = cfg.PREDICTION_TIME * 1.1
        local leadPos
        if isAirborne then
            leadPos = predictedPos + smoothedVel * leadTime
                + Vector3.new(0, -0.5 * cfg.GRAVITY * leadTime * leadTime, 0)
        else
            leadPos = predictedPos + smoothedVel * leadTime
        end
        local hVel = Vector3.new(smoothedVel.X, 0, smoothedVel.Z)
        if hVel.Magnitude > 1 then leadPos += hVel.Unit * _S.getPredictAhead(cfg) end

        local aimDir = leadPos - root.Position
        local moveDir = targetPos - root.Position
        self:applyAim(root, aimDir)

        local inRange = (targetPos - root.Position).Magnitude <= cfg.ACTIVATE_DISTANCE
        if inRange and bat then
            if tick() - z.lastActivationTime >= 0.3 then
                pcall(bat.Activate, bat)
                z.lastActivationTime = tick()
            end
        end

        local myVel = getRealVelocity(root)
        if cfg.MIN_FOLLOW_DISTANCE < moveDir.Magnitude then
            setRealVelocity(root, moveDir.Unit * cfg.FOLLOW_SPEED)
        else
            setRealVelocity(root, Vector3.new(0, myVel.Y * 0.5, 0))
        end
    end)

    self.pingLoop = task.spawn(function()
        while self.enabled do
            pcall(function() self:updatePing() end)
            task.wait(0.5)
        end
    end)
end

function _S.VX7BatBypass:stop()
    self.enabled = false
    if self.connection then
        self.connection:Disconnect()
        self.connection = nil
    end
    local char = LP.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if hum then hum.AutoRotate = true end
    if root then root.AssemblyAngularVelocity = Vector3.zero end
    self:resetState()
    self.z.lastActivationTime = 0
end

function _S.VX7BatBypass:toggle()
    if self.enabled then self:stop() else self:start() end
end

_G.VX7BatBypass = _S.VX7BatBypass
_S._vx7Instance = _S.VX7BatBypass.new()
_G.VX7BatBypassInstance = _S._vx7Instance

-- ---------- MVP BAT BYPASS (V6) ----------
_S.MVPBatBypass = {}
_S.MVPBatBypass.__index = _S.MVPBatBypass

function _S.MVPBatBypass.new()
    local self = setmetatable({}, _S.MVPBatBypass)
    self.enabled = false
    self.conn = nil
    self.cfg = {
        FOLLOW_SPEED = 55,
        ACTIVATE_DISTANCE = 13,
        MIN_FOLLOW_DISTANCE = 1,
        PREDICTION_TIME = 0.22,
        PREDICT_AHEAD = 3,
        MAX_VELOCITY_CHANGE = 150,
        VELOCITY_SMOOTHING = 0.2,
        MAX_HORIZONTAL_VELOCITY = 80,
        SERVER_TICKRATE = 1/60,
        MIN_PING_COMPENSATION = 0.03,
        MAX_PING_COMPENSATION = 0.25,
        ACCELERATION_PREDICTION_WEIGHT = 0.3,
        DIRECTION_CHANGE_DETECTION_TIME = 0.12,
        QUICK_DIRECTION_CHANGE_MULTIPLIER = 1.5,
        GRAVITY = 196.2,
        AIR_CONTROL_FACTOR = 0.8,
        AERIAL_VELOCITY_DECAY = 0.95,
        MIN_AIRBORNE_TIME = 0.08,
        FALLING_SPEED_THRESHOLD = -15,
        SWING_COOLDOWN = 0.08,
    }
    self.state = {
        targetPlayer = nil,
        lastTargetPos = nil,
        targetVelocity = Vector3.zero,
        smoothedVelocity = Vector3.zero,
        velocityHistory = {},
        accelerationHistory = {},
        aerialVelocityHistory = {},
        verticalVelocityHistory = {},
        previousDirection = nil,
        lastDirectionChangeTime = 0,
        airborneTime = 0,
        lastYVelocity = 0,
        lastActivationTime = 0,
        currentPing = 0.1,
        realPingMs = 0,
        previousAutoRotate = nil,
        swingLocked = false,
        nextSwingAt = 0,
    }
    self.tpBatMode = false
    self.tpBatPreDelay = 0.01
    self.tpBatDuration = 0.11
    self.tpBatBurstUntil = 0
    return self
end

function _S.MVPBatBypass:getAverage(list)
    if #list == 0 then return Vector3.zero end
    local sum = Vector3.zero
    for _, v in ipairs(list) do sum = sum + v end
    return sum / #list
end

function _S.MVPBatBypass:addToHistory(list, value, maxSize)
    table.insert(list, value)
    if #list > maxSize then table.remove(list, 1) end
end

function _S.MVPBatBypass:resetState()
    local s = self.state
    s.targetPlayer = nil
    s.lastTargetPos = nil
    s.targetVelocity = Vector3.zero
    s.smoothedVelocity = Vector3.zero
    s.velocityHistory = {}
    s.accelerationHistory = {}
    s.aerialVelocityHistory = {}
    s.verticalVelocityHistory = {}
    s.previousDirection = nil
    s.airborneTime = 0
    s.lastYVelocity = 0
end

function _S.MVPBatBypass:findBat()
    local char = LP.Character
    if not char then return nil end
    local equipped = char:FindFirstChildOfClass("Tool")
    if equipped then
        local name = equipped.Name:lower()
        if name:find("bat") or name:find("slap") then
            return equipped
        end
    end
    local backpack = LP:FindFirstChildOfClass("Backpack")
    if backpack then
        for _, tool in ipairs(backpack:GetChildren()) do
            if tool:IsA("Tool") then
                local name = tool.Name:lower()
                if name:find("bat") or name:find("slap") then
                    return tool
                end
            end
        end
    end
    return nil
end

function _S.MVPBatBypass:findNearestEnemy(myRoot)
    local nearest, nearestDist = nil, math.huge
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LP and player.Character then
            local targetRoot = player.Character:FindFirstChild("HumanoidRootPart")
            local targetHum = player.Character:FindFirstChildOfClass("Humanoid")
            if targetRoot and targetHum and targetHum.Health > 0 then
                local dist = (targetRoot.Position - myRoot.Position).Magnitude
                if dist < nearestDist then
                    nearestDist = dist
                    nearest = player
                end
            end
        end
    end
    return nearest, nearestDist
end

function _S.MVPBatBypass:faceTarget(myRoot, direction)
    if direction.Magnitude < 0.01 then return end
    local cross = myRoot.CFrame.LookVector:Cross(direction.Unit)
    local angle = math.asin(math.clamp(cross.Magnitude, -1, 1))
    myRoot.AssemblyAngularVelocity = cross.Magnitude > 0.01
        and cross.Unit * angle * 80
        or Vector3.zero
end

function _S.MVPBatBypass:updatePing()
    local s = self.state
    local cfg = self.cfg
    local ok, ping = pcall(function()
        return game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()
    end)
    if ok and type(ping) == "number" then
        s.realPingMs = math.floor(ping)
    end
    s.currentPing = math.clamp(
        s.realPingMs / 1000,
        cfg.MIN_PING_COMPENSATION,
        cfg.MAX_PING_COMPENSATION
    )
end

function _S.MVPBatBypass:swingBat()
    local s = self.state
    local cfg = self.cfg
    local now = tick()
    if s.swingLocked or now < s.nextSwingAt then return end
    s.swingLocked = true
    s.nextSwingAt = now + cfg.SWING_COOLDOWN

    pcall(function()
        local char = LP.Character
        if not char then return end
        local bat = self:findBat()
        if not bat then return end
        if bat.Parent ~= char then
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then hum:EquipTool(bat) end
        end
        if self.tpBatMode then
            local target, dist = self:findNearestEnemy(char:FindFirstChild("HumanoidRootPart"))
            if target and target.Character then
                local targetRoot = target.Character:FindFirstChild("HumanoidRootPart")
                local myRoot = char:FindFirstChild("HumanoidRootPart")
                if targetRoot and myRoot then
                    local offset
                    offset = Vector3.new(0, 0.9, 0)
                    pcall(function() myRoot:SetNetworkOwner(nil) end)
                    myRoot.CFrame = CFrame.new(targetRoot.Position + offset)
                    myRoot.AssemblyLinearVelocity = targetRoot.AssemblyLinearVelocity
                    pcall(function() myRoot:SetNetworkOwner(LP) end)
                    pcall(function()
                        local cam = workspace.CurrentCamera
                        if cam then cam.CFrame = CFrame.new(cam.CFrame.Position, targetRoot.Position) end
                    end)
                    self.tpBatBurstUntil = tick() + self.tpBatDuration
                end
            end
        end
        bat:Activate()
        local remote = bat:FindFirstChildWhichIsA("RemoteEvent")
        if remote then remote:FireServer() end
    end)

    task.delay(cfg.SWING_COOLDOWN, function()
        s.swingLocked = false
    end)
end

function _S.MVPBatBypass:tpBatBurstTick()
    if not self.tpBatMode then return end
    if tick() >= self.tpBatBurstUntil then return end
    local char = LP.Character
    if not char then return end
    local myRoot = char:FindFirstChild("HumanoidRootPart")
    if not myRoot then return end
    local target, dist = self:findNearestEnemy(myRoot)
    if not target or not target.Character then return end
    local targetRoot = target.Character:FindFirstChild("HumanoidRootPart")
    if not targetRoot then return end

    local offset
    offset = Vector3.new(0, 0.9, 0)

    pcall(function() myRoot:SetNetworkOwner(nil) end)
    myRoot.CFrame = CFrame.new(targetRoot.Position + offset)
    myRoot.AssemblyLinearVelocity = targetRoot.AssemblyLinearVelocity
    pcall(function() myRoot:SetNetworkOwner(LP) end)

    pcall(function()
        local cam = workspace.CurrentCamera
        if cam then cam.CFrame = CFrame.new(cam.CFrame.Position, targetRoot.Position) end
    end)
end

function _S.MVPBatBypass:aimbotLoop(dt)
    if not self.enabled then return end
    if not _S.autoBatEnabled or _S.getBatRunMode() ~= "V6" then
        self:stop()
        return
    end
    local s = self.state
    local cfg = self.cfg
    cfg.FOLLOW_SPEED = tonumber(_S.BYPASS_AIMBOT_SPEED) or 55

    local char = LP.Character
    if not char then return end

    local myRoot = char:FindFirstChild("HumanoidRootPart")
    local myHum = char:FindFirstChildOfClass("Humanoid")
    if not myRoot or not myHum or myHum.Health <= 0 then return end

    myHum.AutoRotate = false

    local equippedTool = char:FindFirstChildOfClass("Tool")
    if not equippedTool then
        local bat = self:findBat()
        if bat and bat.Parent ~= char then
            pcall(function() myHum:EquipTool(bat) end)
        end
    end

    local target, dist = self:findNearestEnemy(myRoot)
    if not target or not target.Character then
        self:resetState()
        return
    end

    local targetRoot = target.Character:FindFirstChild("HumanoidRootPart")
    local targetHum = target.Character:FindFirstChildOfClass("Humanoid")
    if not targetRoot or not targetHum or targetHum.Health <= 0 then
        self:resetState()
        return
    end

    _S.applyExtraBatConfigs(char, myRoot, myHum, targetRoot)

    if s.targetPlayer ~= target then self:resetState() end
    s.targetPlayer = target

    self:updatePing()

    local targetPos = targetRoot.Position
    local dt_clamped = math.max(dt, 1/240)

    if s.lastTargetPos then
        local instantVel = (targetPos - s.lastTargetPos) / dt_clamped
        local accel = instantVel - s.targetVelocity

        if accel.Magnitude > cfg.MAX_VELOCITY_CHANGE then
            instantVel = s.targetVelocity + accel.Unit * cfg.MAX_VELOCITY_CHANGE
        end

        local horizontalVel = Vector3.new(instantVel.X, 0, instantVel.Z)
        if horizontalVel.Magnitude > cfg.MAX_HORIZONTAL_VELOCITY then
            horizontalVel = horizontalVel.Unit * cfg.MAX_HORIZONTAL_VELOCITY
            instantVel = Vector3.new(horizontalVel.X, instantVel.Y, horizontalVel.Z)
        end

        self:addToHistory(s.accelerationHistory, (instantVel - s.targetVelocity) / dt_clamped, 4)
        self:addToHistory(s.velocityHistory, instantVel, 8)
        self:addToHistory(s.verticalVelocityHistory, instantVel.Y, 5)

        s.targetVelocity = instantVel
        s.smoothedVelocity = s.smoothedVelocity:Lerp(instantVel, cfg.VELOCITY_SMOOTHING)
    end
    s.lastTargetPos = targetPos

    local isAirborne = targetHum.FloorMaterial == Enum.Material.Air
    s.airborneTime = isAirborne and (s.airborneTime + dt_clamped) or 0

    if isAirborne and s.airborneTime >= cfg.MIN_AIRBORNE_TIME then
        self:addToHistory(s.aerialVelocityHistory, s.targetVelocity, 6)
    elseif not isAirborne then
        s.aerialVelocityHistory = {}
    end

    local smoothedVel = s.smoothedVelocity
    if isAirborne and #s.aerialVelocityHistory > 0 then
        local avgAerial = self:getAverage(s.aerialVelocityHistory)
        smoothedVel = Vector3.new(avgAerial.X, s.targetVelocity.Y, avgAerial.Z) * cfg.AIR_CONTROL_FACTOR
    end

    local isQuickTurn = false
    local horizontalTargetVel = Vector3.new(s.targetVelocity.X, 0, s.targetVelocity.Z)
    if horizontalTargetVel.Magnitude > 5 then
        local newDir = horizontalTargetVel.Unit
        if s.previousDirection and s.previousDirection:Dot(newDir) < 0.5 then
            isQuickTurn = (tick() - s.lastDirectionChangeTime) < cfg.DIRECTION_CHANGE_DETECTION_TIME
            s.lastDirectionChangeTime = tick()
        end
        s.previousDirection = newDir
    end

    local serverDelay = s.currentPing + cfg.SERVER_TICKRATE
    local adjustedDelay = isQuickTurn
        and (serverDelay * cfg.QUICK_DIRECTION_CHANGE_MULTIPLIER)
        or serverDelay

    local avgAccel = self:getAverage(s.accelerationHistory)
    local accelContribution = avgAccel * cfg.ACCELERATION_PREDICTION_WEIGHT
        * (adjustedDelay * adjustedDelay * 0.5)

    local predictedPos = targetPos + smoothedVel * adjustedDelay + accelContribution

    local predictionTime = cfg.PREDICTION_TIME * 1.1
    if isAirborne then
        predictedPos = predictedPos + smoothedVel * predictionTime
            + Vector3.new(0, -0.5 * cfg.GRAVITY * predictionTime * predictionTime, 0)
    else
        predictedPos = predictedPos + smoothedVel * predictionTime
    end

    local horizSmoothed = Vector3.new(smoothedVel.X, 0, smoothedVel.Z)
    if horizSmoothed.Magnitude > 1 then
        predictedPos = predictedPos + horizSmoothed.Unit * _S.getPredictAhead(cfg)
    end

    local aimDirection = predictedPos - myRoot.Position
    local moveDirection = targetPos - myRoot.Position
    self:faceTarget(myRoot, aimDirection)

    if (targetPos - myRoot.Position).Magnitude <= cfg.ACTIVATE_DISTANCE then
        if tick() - s.lastActivationTime >= 0.3 then
            if self.tpBatMode then
                task.delay(self.tpBatPreDelay, function()
                    if not self.enabled or not self.tpBatMode then return end
                    if not _S.autoBatEnabled or _S.getBatRunMode() ~= "V6" then return end
                    local c = LP.Character
                    if not c then return end
                    local r = c:FindFirstChild("HumanoidRootPart")
                    if not r then return end
                    local t, _ = self:findNearestEnemy(r)
                    if t and t.Character then
                        local tR = t.Character:FindFirstChild("HumanoidRootPart")
                        if tR then
                            local offset
                            offset = Vector3.new(0, 0.9, 0)
                            pcall(function() r:SetNetworkOwner(nil) end)
                            r.CFrame = CFrame.new(tR.Position + offset)
                            r.AssemblyLinearVelocity = tR.AssemblyLinearVelocity
                            pcall(function() r:SetNetworkOwner(LP) end)
                            self.tpBatBurstUntil = tick() + self.tpBatDuration
                        end
                    end
                end)
            end
            self:swingBat()
            s.lastActivationTime = tick()
        end
    end

    if moveDirection.Magnitude > cfg.MIN_FOLLOW_DISTANCE then
        local speed = cfg.FOLLOW_SPEED
        setRealVelocity(myRoot, moveDirection.Unit * speed)
    else
        local currentVel = getRealVelocity(myRoot)
        setRealVelocity(myRoot, Vector3.new(0, currentVel.Y * 0.5, 0))
    end
end

function _S.MVPBatBypass:start()
    if self.enabled then return end
    if not _S.autoBatEnabled then return end
    self.enabled = true

    local char = LP.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            self.state.previousHumanoid = hum
            self.state.previousAutoRotate = hum.AutoRotate
            hum.AutoRotate = false
        end
    end

    self:resetState()
    self.state.lastActivationTime = 0

    self.conn = RunService.RenderStepped:Connect(function(dt)
        if not self.enabled then self:stop(); return end
        pcall(function() self:aimbotLoop(dt) end)
        pcall(function() self:tpBatBurstTick() end)
    end)

end

function _S.MVPBatBypass:stop()
    if not self.enabled then return end
    self.enabled = false

    if self.conn then
        self.conn:Disconnect()
        self.conn = nil
    end

    local char = LP.Character
    if char then
        local myRoot = char:FindFirstChild("HumanoidRootPart")
        local hum = char:FindFirstChildOfClass("Humanoid")
        if myRoot then
            setRealVelocity(myRoot, Vector3.zero)
            myRoot.AssemblyAngularVelocity = Vector3.zero
        end
        local previous = self.state.previousHumanoid
        if previous and previous.Parent then
            previous.AutoRotate = self.state.previousAutoRotate == nil and true or self.state.previousAutoRotate
        elseif hum then hum.AutoRotate = true end
    end

    self.state.previousHumanoid = nil
    self.state.previousAutoRotate = nil
    self:resetState()
end

function _S.MVPBatBypass:isRunning() return self.enabled == true end

function _S.MVPBatBypass:toggle()
    if self.enabled then self:stop() else self:start() end
    return self.enabled
end

function _S.MVPBatBypass:setTPBatMode(on)
    self.tpBatMode = on and true or false
    self.tpBatBurstUntil = 0
    markConfigDirty()
end

_G.MVPBatBypass = _S.MVPBatBypass
_S._mvpInstance = _S.MVPBatBypass.new()
_G.MVPBatBypassInstance = _S._mvpInstance

-- =============== AUTO BAT V7 (nucleo do toggle flutuante BAT) ===============
_S.autoBatV7Active = false
_S.BAT_V7_SPEED = 62
_S.BAT_V7_ACTIVATE_DIST = 11.5

_S.BatV7 = (function()
    local V7 = { enabled = false, connection = nil }

    local CFG = {
        FOLLOW_SPEED = 62, ACTIVATE_DISTANCE = 10.5, MIN_FOLLOW_DISTANCE = 0.55,
        PREDICTION_TIME = 0.18, PREDICT_AHEAD = 0.9, MAX_VELOCITY_CHANGE = 200,
        VELOCITY_SMOOTHING = 0.38, MAX_HORIZONTAL_VELOCITY = 105, SERVER_TICKRATE = 1 / 60,
        MIN_PING_COMPENSATION = 0.035, MAX_PING_COMPENSATION = 0.35,
        ACCELERATION_PREDICTION_WEIGHT = 0.4, DIRECTION_CHANGE_DETECTION_TIME = 0.12,
        QUICK_DIRECTION_CHANGE_MULTIPLIER = 1.6, GRAVITY = 196.2, AIR_CONTROL_FACTOR = 0.88,
        MIN_AIRBORNE_TIME = 0.05, SWING_COOLDOWN = 0.06, ORBIT_RADIUS = 0.9, ORBIT_HEIGHT = 0.4,
        TURN_RATE = 52, STICKY_TIME = 0.6, RETARGET_RATIO = 0.7, CLOSE_SLOW = 0.72, FAR_BOOST = 1.12,
    }

    local A = {
        stickyRoot = nil, stickyUntil = 0, lastTargetPos = nil,
        targetVelocity = Vector3.zero, smoothedVelocity = Vector3.zero,
        velocityHistory = {}, accelerationHistory = {}, aerialVelocityHistory = {},
        previousDirection = nil, lastDirectionChangeTime = 0, airborneTime = 0,
        lastActivationTime = 0, currentPing = 0.08, realPingMs = 60, lastPingCheck = 0,
    }
    local prevAutoRotate = nil

    local function avg(list)
        if #list == 0 then return Vector3.zero end
        local s = Vector3.zero
        for _, v in ipairs(list) do s = s + v end
        return s / #list
    end

    local function push(list, value, maxn)
        table.insert(list, value)
        if #list > maxn then table.remove(list, 1) end
    end

    local function samplePing()
        local now = tick()
        if now - (A.lastPingCheck or 0) < 0.35 then return end
        A.lastPingCheck = now
        local ok, v = pcall(function()
            return game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()
        end)
        if ok and type(v) == "number" then
            A.realPingMs = math.floor(v)
        else
            pcall(function() A.realPingMs = math.floor((LP:GetNetworkPing() or 0.06) * 1000) end)
        end
        A.currentPing = math.clamp((A.realPingMs or 60) / 1000, CFG.MIN_PING_COMPENSATION, CFG.MAX_PING_COMPENSATION)
    end

    local function resetTrack()
        A.lastTargetPos = nil
        A.targetVelocity = Vector3.zero
        A.smoothedVelocity = Vector3.zero
        A.velocityHistory = {}
        A.accelerationHistory = {}
        A.aerialVelocityHistory = {}
        A.previousDirection = nil
        A.airborneTime = 0
    end

    local function getClosestTarget()
        local char = LP.Character
        if not char then return nil end
        local root = char:FindFirstChild("HumanoidRootPart")
        if not root then return nil end
        local rpos = root.Position
        local now = tick()

        if A.stickyRoot and now < A.stickyUntil then
            local st = A.stickyRoot
            if st.Parent then
                local hum = st.Parent:FindFirstChildOfClass("Humanoid")
                if hum and hum.Health > 0 then
                    local d = (st.Position - rpos).Magnitude
                    if d < 30 then return st end
                end
            end
        end

        local closest, minDist = nil, math.huge
        local plist = Players:GetPlayers()
        for i = 1, #plist do
            local plr = plist[i]
            if plr ~= LP then
                local c = plr.Character
                if c then
                    local tRoot = c:FindFirstChild("HumanoidRootPart")
                    local hum = c:FindFirstChildOfClass("Humanoid")
                    if tRoot and hum and hum.Health > 0 then
                        local d = (tRoot.Position - rpos).Magnitude
                        if d < minDist then
                            minDist = d
                            closest = tRoot
                        end
                    end
                end
            end
        end

        if A.stickyRoot and closest and A.stickyRoot ~= closest and now < A.stickyUntil then
            local oldD = (A.stickyRoot.Position - rpos).Magnitude
            if minDist > oldD * CFG.RETARGET_RATIO then
                return A.stickyRoot
            end
        end

        if closest then
            if A.stickyRoot ~= closest then resetTrack() end
            A.stickyRoot = closest
            A.stickyUntil = now + CFG.STICKY_TIME
        end
        return closest
    end

    local function findBat()
        local char = LP.Character
        if not char then return nil end
        local list = _S.BAT_COUNTER_SLAP_LIST or {"Bat", "Slap"}
        for _, name in ipairs(list) do
            local t = char:FindFirstChild(name)
            if t and t:IsA("Tool") then return t end
        end
        local bp = LP:FindFirstChildOfClass("Backpack")
        if bp then
            for _, name in ipairs(list) do
                local t = bp:FindFirstChild(name)
                if t and t:IsA("Tool") then
                    local hum = char:FindFirstChildOfClass("Humanoid")
                    if hum then pcall(function() hum:EquipTool(t) end) end
                    return t
                end
            end
        end
        for _, ch in ipairs(char:GetChildren()) do
            if ch:IsA("Tool") and (ch.Name:lower():find("bat") or ch.Name:lower():find("slap")) then
                return ch
            end
        end
        return nil
    end

    local function aimFindBat(char)
        if not char then return nil end
        local b = findBat()
        if b then return b end
        for _, container in ipairs({char, LP:FindFirstChildOfClass("Backpack")}) do
            if container then
                for _, tool in ipairs(container:GetChildren()) do
                    if tool:IsA("Tool") then
                        local n = tool.Name:lower()
                        if n:find("bat", 1, true) or n:find("slap", 1, true)
                            or n:find("sword", 1, true) or n:find("knife", 1, true) then
                            return tool
                        end
                    end
                end
            end
        end
        return nil
    end

    local function fireBat(bat)
        if not bat then return end
        pcall(function() bat:Activate() end)
        pcall(function()
            for _, d in ipairs(bat:GetDescendants()) do
                if d:IsA("RemoteEvent") then
                    d:FireServer()
                    break
                end
            end
        end)
    end

    local function lookAt(root, direction)
        if direction.Magnitude < 0.05 then return end
        local flat = Vector3.new(direction.X, 0, direction.Z)
        if flat.Magnitude < 0.05 then return end
        local look = root.CFrame.LookVector
        local flatLook = Vector3.new(look.X, 0, look.Z)
        if flatLook.Magnitude < 0.01 then flatLook = Vector3.new(0, 0, -1) end
        flatLook = flatLook.Unit
        local axis = flatLook:Cross(flat.Unit)
        local dot = math.clamp(flatLook:Dot(flat.Unit), -1, 1)
        local angle = math.acos(dot)
        if axis.Magnitude > 0.01 and angle > 0.02 then
            root.AssemblyAngularVelocity = axis.Unit * math.clamp(angle * CFG.TURN_RATE, -26, 26)
        else
            root.AssemblyAngularVelocity = Vector3.zero
        end
    end

    local function coreStep(dt, speedValue, activateDist)
        samplePing()
        local char = LP.Character
        if not char then return end
        local root = char:FindFirstChild("HumanoidRootPart")
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not root or not hum or hum.Health <= 0 then return end
        hum.AutoRotate = false

        local bat = char:FindFirstChildOfClass("Tool") or aimFindBat(char)
        if bat and bat.Parent ~= char then
            pcall(function() hum:EquipTool(bat) end)
        end

        local targetRoot = getClosestTarget()
        if not targetRoot then
            resetTrack()
            return
        end
        local targetHum = targetRoot.Parent and targetRoot.Parent:FindFirstChildOfClass("Humanoid")
        if not targetHum or targetHum.Health <= 0 then
            resetTrack()
            return
        end

        local targetPos = targetRoot.Position
        local myPos = root.Position
        local distNow = (targetPos - myPos).Magnitude
        local safeDt = math.max(dt, 1 / 240)

        if A.lastTargetPos then
            local raw = (targetPos - A.lastTargetPos) / safeDt
            local delta = raw - A.targetVelocity
            if delta.Magnitude > CFG.MAX_VELOCITY_CHANGE then
                raw = A.targetVelocity + delta.Unit * CFG.MAX_VELOCITY_CHANGE
            end
            local horiz = Vector3.new(raw.X, 0, raw.Z)
            if horiz.Magnitude > CFG.MAX_HORIZONTAL_VELOCITY then
                horiz = horiz.Unit * CFG.MAX_HORIZONTAL_VELOCITY
                raw = Vector3.new(horiz.X, raw.Y, horiz.Z)
            end
            push(A.accelerationHistory, (raw - A.targetVelocity) / safeDt, 5)
            push(A.velocityHistory, raw, 8)
            A.targetVelocity = raw
            A.smoothedVelocity = A.smoothedVelocity:Lerp(raw, CFG.VELOCITY_SMOOTHING)
        end
        A.lastTargetPos = targetPos

        local airborne = targetHum.FloorMaterial == Enum.Material.Air
        A.airborneTime = airborne and (A.airborneTime + safeDt) or 0
        if airborne and A.airborneTime >= CFG.MIN_AIRBORNE_TIME then
            push(A.aerialVelocityHistory, A.targetVelocity, 6)
        elseif not airborne then
            A.aerialVelocityHistory = {}
        end

        local predVel = A.smoothedVelocity
        if airborne and #A.aerialVelocityHistory > 0 then
            local avgAir = avg(A.aerialVelocityHistory)
            predVel = Vector3.new(avgAir.X, A.targetVelocity.Y, avgAir.Z) * CFG.AIR_CONTROL_FACTOR
        end

        local quickTurn = false
        local hVel = Vector3.new(A.targetVelocity.X, 0, A.targetVelocity.Z)
        if hVel.Magnitude > 5 then
            local dir = hVel.Unit
            if A.previousDirection and A.previousDirection:Dot(dir) < 0.45 then
                quickTurn = tick() - (A.lastDirectionChangeTime or 0) < CFG.DIRECTION_CHANGE_DETECTION_TIME
                A.lastDirectionChangeTime = tick()
            end
            A.previousDirection = dir
        end

        local lead = (A.currentPing or 0.08) + CFG.SERVER_TICKRATE + CFG.PREDICTION_TIME * 0.35
        if quickTurn then lead = lead * CFG.QUICK_DIRECTION_CHANGE_MULTIPLIER end

        local predicted = targetPos + predVel * lead
        local accel = avg(A.accelerationHistory)
        predicted = predicted + accel * CFG.ACCELERATION_PREDICTION_WEIGHT * (lead * lead * 0.5)
        if airborne then
            predicted = predicted + Vector3.new(0, -0.5 * CFG.GRAVITY * lead * lead, 0)
        end
        local horizPred = Vector3.new(predVel.X, 0, predVel.Z)
        if horizPred.Magnitude > 1 then
            predicted = predicted + horizPred.Unit * CFG.PREDICT_AHEAD
        end

        local toMe = myPos - targetPos
        local flatToMe = Vector3.new(toMe.X, 0, toMe.Z)
        local orbitR = CFG.ORBIT_RADIUS
        local orbitH = CFG.ORBIT_HEIGHT
        if flatToMe.Magnitude > 0.15 then
            predicted = predicted + flatToMe.Unit * orbitR
        end
        predicted = Vector3.new(predicted.X, targetPos.Y + orbitH, predicted.Z)

        local goal = predicted - myPos
        lookAt(root, goal)

        local actDist = activateDist or CFG.ACTIVATE_DISTANCE
        if distNow <= actDist and tick() - (A.lastActivationTime or 0) >= CFG.SWING_COOLDOWN then
            fireBat(bat)
            A.lastActivationTime = tick()
            if distNow <= 4.5 then
                task.delay(0.035, function()
                    if V7.enabled then
                        local c2 = LP.Character
                        local b2 = c2 and (c2:FindFirstChildOfClass("Tool") or aimFindBat(c2))
                        fireBat(b2)
                    end
                end)
            end
        end

        local followSpeed = math.clamp(tonumber(speedValue) or CFG.FOLLOW_SPEED, 1, 130)
        local speedMul = 1
        if distNow > 18 then
            speedMul = CFG.FAR_BOOST
        elseif distNow < orbitR + 1.8 then
            speedMul = CFG.CLOSE_SLOW
        end
        local speed = followSpeed * speedMul
        local flatGoal = Vector3.new(goal.X, 0, goal.Z)
        local vy = getRealVelocity(root).Y
        if math.abs(goal.Y) > 1.5 then
            vy = math.clamp(goal.Y * 5.8, -speed, speed)
        end

        if flatGoal.Magnitude > CFG.MIN_FOLLOW_DISTANCE then
            local moveDir = flatGoal.Unit
            setRealVelocity(root, Vector3.new(moveDir.X * speed, vy, moveDir.Z * speed))
        else
            setRealVelocity(root, Vector3.new(0, vy * 0.35, 0))
        end
    end

    function V7:isRunning()
        return self.enabled and self.connection ~= nil
    end

    function V7:start()
        if self.connection then return end
        self.enabled = true
        resetTrack()
        A.lastActivationTime = 0
        local hum0 = LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
        if hum0 then
            if prevAutoRotate == nil then prevAutoRotate = hum0.AutoRotate end
            hum0.AutoRotate = false
            local bat = aimFindBat(LP.Character)
            if bat and bat.Parent ~= LP.Character then
                pcall(function() hum0:EquipTool(bat) end)
            end
        end
        self.connection = RunService.RenderStepped:Connect(function(dt)
            if not self.enabled then return end
            coreStep(dt, _S.BAT_V7_SPEED, _S.BAT_V7_ACTIVATE_DIST)
        end)
    end

    function V7:stop()
        self.enabled = false
        if self.connection then
            self.connection:Disconnect()
            self.connection = nil
        end
        resetTrack()
        A.lastActivationTime = 0
        local c = LP.Character
        local root = c and c:FindFirstChild("HumanoidRootPart")
        local hum = c and c:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.AutoRotate = (prevAutoRotate == nil) and true or prevAutoRotate
            hum.PlatformStand = false
            pcall(function() hum:ChangeState(Enum.HumanoidStateType.Running) end)
        end
        if root then
            setRealVelocity(root, Vector3.zero)
            root.AssemblyAngularVelocity = Vector3.zero
        end
        prevAutoRotate = nil
    end

    return V7
end)()
_G.BatV7Instance = _S.BatV7

-- =============== FUNCOES DE TOGGLE V4/V5/V6/V7 DO AUTO BAT ===============
_S.activateAutoBatMode = function(mode)
    if mode == "V4" or mode == "V7" then mode = "V6" end
    if not _S.autoBatEnabled then
        if _G.AkatsukiAimbot and _G.AkatsukiAimbot.state.enabled then _G.AkatsukiAimbot.stop() end
        if _G.VX7BatBypassInstance and _G.VX7BatBypassInstance.enabled then _G.VX7BatBypassInstance:stop() end
        if _G.MVPBatBypassInstance and _G.MVPBatBypassInstance:isRunning() then _G.MVPBatBypassInstance:stop() end
        if _G.BatV7Instance and _G.BatV7Instance.enabled then _G.BatV7Instance:stop() end
        _S.autoBatV4Active = false
        _S.autoBatV5Active = false
        _S.autoBatV6Active = false
        _S.autoBatV7Active = false
        return
    end

    if mode ~= "V4" and _G.AkatsukiAimbot and _G.AkatsukiAimbot.state.enabled then
        _G.AkatsukiAimbot.stop()
        _S.autoBatV4Active = false
    end
    if mode ~= "V5" and _G.VX7BatBypassInstance and _G.VX7BatBypassInstance.enabled then
        _G.VX7BatBypassInstance:stop()
        _S.autoBatV5Active = false
    end
    if mode ~= "V6" and _G.MVPBatBypassInstance and _G.MVPBatBypassInstance:isRunning() then
        _G.MVPBatBypassInstance:stop()
        _S.autoBatV6Active = false
    end
    if mode ~= "V7" and _G.BatV7Instance and _G.BatV7Instance.enabled then
        _G.BatV7Instance:stop()
        _S.autoBatV7Active = false
    end

    if mode == "V4" then
        if _G.AkatsukiAimbot and not _G.AkatsukiAimbot.state.enabled then
            task.spawn(function()
                task.wait(0.05)
                if not _S.autoBatEnabled or _S.getBatRunMode() ~= "V4" then return end
                local char = LP.Character
                local hrp = char and char:FindFirstChild("HumanoidRootPart")
                if hrp then pcall(function() hrp:SetNetworkOwner(LP) end) end
                if _G.AkatsukiAimbot then _G.AkatsukiAimbot.start() end
                _S.autoBatV4Active = true
            end)
        end
    elseif mode == "V5" then
        if _G.VX7BatBypassInstance and not _G.VX7BatBypassInstance.enabled then
            task.spawn(function()
                task.wait(0.05)
                if not _S.autoBatEnabled or _S.getBatRunMode() ~= "V5" then return end
                local char = LP.Character
                local hrp = char and char:FindFirstChild("HumanoidRootPart")
                if hrp then pcall(function() hrp:SetNetworkOwner(LP) end) end
                if _G.VX7BatBypassInstance then _G.VX7BatBypassInstance:start() end
                _S.autoBatV5Active = true
            end)
        end
    elseif mode == "V6" then
        if _G.MVPBatBypassInstance and not _G.MVPBatBypassInstance:isRunning() then
            task.spawn(function()
                task.wait(0.05)
                if not _S.autoBatEnabled or _S.getBatRunMode() ~= "V6" then return end
                local char = LP.Character
                local hrp = char and char:FindFirstChild("HumanoidRootPart")
                if hrp then pcall(function() hrp:SetNetworkOwner(LP) end) end
                if _G.MVPBatBypassInstance then _G.MVPBatBypassInstance:start() end
                _S.autoBatV6Active = true
            end)
        end
    elseif mode == "V7" then
        if _G.BatV7Instance and not _G.BatV7Instance.enabled then
            task.spawn(function()
                task.wait(0.05)
                if not _S.autoBatEnabled or _S.getBatRunMode() ~= "V7" then return end
                local char = LP.Character
                local hrp = char and char:FindFirstChild("HumanoidRootPart")
                if hrp then pcall(function() hrp:SetNetworkOwner(LP) end) end
                if _G.BatV7Instance then _G.BatV7Instance:start() end
                _S.autoBatV7Active = true
            end)
        end
    end
end

-- =============== RAGDOLL TIMER ===============
_S._rtTimerActive = false
_S._rtMedusaDetected = false
_S._rtMedusaBlock = false
_S._rtTimerConnection = nil
_S._rtMedusaDelayConnection = nil
_S.MEDUSA_DELAY_BEFORE_TIMER = 2.5
_S.RAGDOLL_COUNTDOWN = 1.5
_S.MEDUSA_COUNTDOWN = 3.0

_S._medusaRagdollUntil = 0

_S.getRagTimerLbl = function(player)
    local char = player and player.Character
    if not char then return nil end
    local head = char:FindFirstChild("Head")
    if not head then return nil end
    local bb = head:FindFirstChild("MAKIMARagdollBB")
    if not bb then return nil end
    return bb:FindFirstChild("RagdollTimerLbl")
end

_S.startRagTimerGui = function(duration, isMedusa, player)
    if _S._rtTimerActive then return end
    if _S._rtMedusaBlock and not isMedusa then return end
    if isMedusa then _S._rtMedusaBlock = true; _S._rtMedusaDetected = true; _S._rtMedusaAt = tick() end
    _S._rtTimerActive = true
    if _S._rtTimerConnection then _S._rtTimerConnection:Disconnect() end
    local startTime = tick()
    _S._rtTimerConnection = RunService.Heartbeat:Connect(function()
        local elapsed = tick() - startTime
        local remaining = math.max(0, duration - elapsed)
        local lbl = _S.getRagTimerLbl(player)
        if lbl then
            if remaining > 0 then lbl.Text = string.format("%.1f", remaining); lbl.TextColor3 = Color3.fromRGB(80,255,80); lbl.Visible = true
            elseif not isMedusa then lbl.Text = "!S!"; lbl.TextColor3 = Color3.fromRGB(0,255,80); lbl.Visible = true end
        end
        if remaining <= 0 then
            _S._rtTimerConnection:Disconnect(); _S._rtTimerConnection = nil; _S._rtTimerActive = false
            task.delay(2.0, function() local lbl2 = _S.getRagTimerLbl(player); if lbl2 then lbl2.Text = ""; lbl2.Visible = false end end)
            if isMedusa then task.delay(0.5, function() _S._rtMedusaBlock = false end) end
        end
    end)
end

_S.onRagdollDetected = function(player)
    local char = player.Character; if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid"); if not hum then return end
    local st = hum:GetState()
    local isRagdoll = st == Enum.HumanoidStateType.Physics or st == Enum.HumanoidStateType.Ragdoll or st == Enum.HumanoidStateType.FallingDown
    if isRagdoll then
        if _S._rtMedusaDetected and not _S._rtMedusaBlock then _S._rtMedusaDetected = false; _S.startRagTimerGui(_S.MEDUSA_COUNTDOWN, false, player)
        elseif not _S._rtMedusaBlock and not _S._rtTimerActive then _S.startRagTimerGui(_S.RAGDOLL_COUNTDOWN, false, player) end
    end
end

_S.lastMedusaCheck = 0
_S.checkMedusaUsage = function()
    local now = tick()
    if now - _S.lastMedusaCheck < 0.5 then return end
    _S.lastMedusaCheck = now
    local char = LP.Character; if not char then return end
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") and part.Anchored
            and (part.Transparency >= 0.9 or part.LocalTransparencyModifier >= 0.9) then
            _S._medusaRagdollUntil = tick() + 6.0
            _S._rtMedusaAt = tick()
            if not _S._rtMedusaDetected then
                _S._rtMedusaDetected = true
                if _S._rtMedusaDelayConnection then _S._rtMedusaDelayConnection:Disconnect() end
                _S._rtMedusaDelayConnection = task.delay(_S.MEDUSA_DELAY_BEFORE_TIMER, function() _S._rtMedusaBlock = false; _S._rtMedusaDelayConnection = nil end)
            end
            break
        end
    end
end

_S.setupRagdollTimer = function(char, player)
    if not char then return end
    local head = char:FindFirstChild("Head"); if not head then return end
    local bbName = "MAKIMARagdollBB"
    local oldBB = head:FindFirstChild(bbName); if oldBB then oldBB:Destroy() end
    local bb = Instance.new("BillboardGui")
    bb.Name = bbName; bb.Parent = head
    bb.Size = UDim2.new(0, 140, 0, 26); bb.StudsOffset = Vector3.new(0, 5.0, 0); bb.AlwaysOnTop = true; bb.ResetOnSpawn = false
    local ragTimerLbl = Instance.new("TextLabel")
    ragTimerLbl.Name = "RagdollTimerLbl"; ragTimerLbl.Parent = bb
    ragTimerLbl.Size = UDim2.new(1, 0, 1, 0); ragTimerLbl.BackgroundTransparency = 1
    ragTimerLbl.Text = ""; ragTimerLbl.Visible = false; ragTimerLbl.TextColor3 = Color3.fromRGB(80, 255, 80)
    ragTimerLbl.Font = Enum.Font.GothamBlack; ragTimerLbl.TextScaled = true
    ragTimerLbl.TextStrokeTransparency = 0.3; ragTimerLbl.TextStrokeColor3 = Color3.new(0, 0, 0)
    if _S._rtSetupConn then _S._rtSetupConn:Disconnect(); _S._rtSetupConn = nil end
    _S._rtSetupConn = RunService.Heartbeat:Connect(function()
        if not char or not char.Parent then return end
        _S.checkMedusaUsage(); _S.onRagdollDetected(player)
    end)
end

-- =============== STRETCH REZ (CONFIGURÁVEL) ===============
_S.stretchRezEnabled = false
_S.stretchRezConn = nil
_S.setStretchRezVisual = nil
_S.stretchRezFactor = 0.7
_S.STRETCH_REZ_MIN, _S.STRETCH_REZ_MAX = 0.3, 1.0

_S.enableStretchRez = function()
    _S.stretchRezEnabled = true
    local cam = workspace.CurrentCamera
    if not cam then return end
    if _S.stretchRezConn then _S.stretchRezConn:Disconnect() end
    _S.stretchRezConn = RunService.RenderStepped:Connect(function()
        if not _S.stretchRezEnabled then _S.stretchRezConn:Disconnect(); _S.stretchRezConn = nil; return end
        if cam then
            local f = math.clamp(_S.stretchRezFactor, _S.STRETCH_REZ_MIN, _S.STRETCH_REZ_MAX)
            cam.CFrame = cam.CFrame * CFrame.new(0, 0, 0, 1, 0, 0, 0, f, 0, 0, 0, 1)
        end
    end)
end

_S.disableStretchRez = function()
    _S.stretchRezEnabled = false
    if _S.stretchRezConn then _S.stretchRezConn:Disconnect(); _S.stretchRezConn = nil end
end

_S.updateStretchRezFactor = function(v)
    _S.stretchRezFactor = math.clamp(tonumber(v) or 0.7, _S.STRETCH_REZ_MIN, _S.STRETCH_REZ_MAX)
    markConfigDirty()
end

-- =============== JUMP DROP ===============
_S.DROP_ASCEND_DURATION = 0.22
_S.DROP_ASCEND_SPEED = 240
_S._dropConn = nil
_S.dropActive = false
_S.dropCooldown = false
_S.DROP_COOLDOWN_TIME = 1.0

_S.runJumpDrop = function()
    if _S.dropActive then return end
    if _S.dropCooldown then return end
    local char = LP.Character; if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart"); if not root then return end
    _S.dropCooldown = true
    task.delay(_S.DROP_COOLDOWN_TIME, function() _S.dropCooldown = false end)
    _S.dropActive = true
    local t0 = tick()
    _S.WH_SUSPEND_UNTIL = tick() + _S.DROP_ASCEND_DURATION + 0.2
    if _S._dropConn then _S._dropConn:Disconnect() end
    _S._dropConn = RunService.Heartbeat:Connect(function()
        local c = LP.Character
        local r = c and c:FindFirstChild("HumanoidRootPart")
        if not r then if _S._dropConn then _S._dropConn:Disconnect(); _S._dropConn = nil end _S.dropActive = false return end
        if not _S.dropActive then if _S._dropConn then _S._dropConn:Disconnect(); _S._dropConn = nil end return end
        if tick() - t0 >= _S.DROP_ASCEND_DURATION then
            if _S._dropConn then _S._dropConn:Disconnect(); _S._dropConn = nil end
            pcall(function()
                local rp = RaycastParams.new()
                rp.FilterDescendantsInstances = {c}
                rp.FilterType = Enum.RaycastFilterType.Exclude
                local rr = workspace:Raycast(r.Position, Vector3.new(0, -3000, 0), rp)
                if rr then
                    local hum = c:FindFirstChildOfClass("Humanoid")
                    local off = ((hum and hum.HipHeight) or 2) + (r.Size.Y / 2)
                    r.CFrame = CFrame.new(r.Position.X, rr.Position.Y + off, r.Position.Z)
                    setRealVelocity(r, Vector3.zero)
                end
            end)
            _S.dropActive = false
            return
        end
        local lv = getRealVelocity(r)
        setRealVelocity(r, Vector3.new(lv.X, _S.DROP_ASCEND_SPEED, lv.Z))
    end)
end

_S.runTPFloor = function()
    local char=LP.Character;if not char then return end
    local hrp=char:FindFirstChild("HumanoidRootPart");if not hrp then return end
    pcall(function()
        local lv = getRealVelocity(hrp)
        hrp.CFrame=CFrame.new(hrp.Position.X,-7.00,hrp.Position.Z)
        setRealVelocity(hrp, Vector3.new(lv.X, 0, 0)) -- mantem a velocidade X
    end)
end

-- =============== AUTO TP DOWN (do outro script) ===============
-- So quando estiver carregando (roubando): se estiver mais alto que o
-- Trigger Height acima do chao, desce direto para o chao.
_S.autoTpDownEnabled = false
_S.autoTpDownHeight = 20
_S.autoTpDownConn = nil

_S._autoTpDownIsCarrying = function(char)
    if _S.isStealing == true then return true end
    local ok1, v1 = pcall(function() return LP:GetAttribute("Stealing") end)
    if ok1 and v1 == true then return true end
    if char then
        local ok2, v2 = pcall(function() return char:GetAttribute("Stealing") end)
        if ok2 and v2 == true then return true end
    end
    return false
end

_S._autoTpDownToGround = function()
    local char = LP.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.IgnoreWater = true
    params.FilterDescendantsInstances = {char}
    local hit = workspace:Raycast(root.Position, Vector3.new(0, -2000, 0), params)
    if not hit then return end
    local targetY = hit.Position.Y + (hum and hum.HipHeight or 2) + root.Size.Y / 2 + 0.1
    local _, yaw, _ = root.CFrame:ToEulerAnglesYXZ()
    pcall(function()
        root.CFrame = CFrame.new(root.Position.X, targetY, root.Position.Z) * CFrame.Angles(0, yaw, 0)
    end)
    setRealVelocity(root, Vector3.zero)
    pcall(function() root.AssemblyAngularVelocity = Vector3.zero end)
end

_S.setAutoTpDown = function(on)
    _S.autoTpDownEnabled = on == true
    if _S.autoTpDownConn then _S.autoTpDownConn:Disconnect(); _S.autoTpDownConn = nil end
    if not _S.autoTpDownEnabled then return end
    local acc = 0
    _S.autoTpDownConn = RunService.Heartbeat:Connect(function(dt)
        if _S.autoTpDownEnabled ~= true then return end
        acc = acc + (dt or 0)
        if acc < 0.15 then return end
        acc = 0
        local char = LP.Character
        if not char or not _S._autoTpDownIsCarrying(char) then return end
        local root = char:FindFirstChild("HumanoidRootPart")
        if not root then return end
        local params = RaycastParams.new()
        params.FilterType = Enum.RaycastFilterType.Exclude
        params.IgnoreWater = true
        params.FilterDescendantsInstances = {char}
        local hit = workspace:Raycast(root.Position, Vector3.new(0, -2000, 0), params)
        if not hit then return end
        local trigger = tonumber(_S.autoTpDownHeight) or 20
        if trigger <= 0 then trigger = 20 end
        if root.Position.Y - hit.Position.Y > trigger then
            _S._autoTpDownToGround()
        end
    end)
end

-- =============== BAT COUNTER ===============
_S.batCounterEnabled = false
_S.batCounterDebounce = false
_S.batCounterConn = nil
_S.BAT_COUNTER_SLAP_LIST = {"Bat","Slap","Iron Slap","Gold Slap","Diamond Slap","Emerald Slap","Ruby Slap","Dark Matter Slap","Flame Slap","Nuclear Slap","Galaxy Slap","Glitched Slap"}

_S.findBatForCounter = function()
    local c = LP.Character; if not c then return nil end
    local bp = LP:FindFirstChildOfClass("Backpack") or LP:FindFirstChild("Backpack")
    for _, ch in ipairs(c:GetChildren()) do
        if ch:IsA("Tool") then
            local name = ch.Name
            for _, batName in ipairs(_S.BAT_COUNTER_SLAP_LIST) do if name == batName then return ch end end
            if name:lower():find("bat") then return ch end
        end
    end
    if bp then
        for _, ch in ipairs(bp:GetChildren()) do
            if ch:IsA("Tool") then
                local name = ch.Name
                for _, batName in ipairs(_S.BAT_COUNTER_SLAP_LIST) do if name == batName then return ch end end
                if name:lower():find("bat") then return ch end
            end
        end
    end
    return nil
end

_S.swingBatForCounter = function(bat, char)
    if not bat or not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid"); if not hum then return end
    if bat.Parent ~= char then pcall(function() hum:EquipTool(bat); task.wait(0.05) end) end
    local success = false
    local remote = bat:FindFirstChildWhichIsA("RemoteEvent")
    if remote then pcall(function() remote:FireServer() success = true end) end
    if not success then
        local remoteFunc = bat:FindFirstChildWhichIsA("RemoteFunction")
        if remoteFunc then pcall(function() remoteFunc:InvokeServer() success = true end) end
    end
    if not success then pcall(function() bat:Activate() success = true end) end
    task.wait(0.1)
    if success then pcall(function() bat:Activate() end) end
end

_S.startBatCounter = function()
    if _S.batCounterConn then return end
    _S.batCounterConn = RunService.Heartbeat:Connect(function()
        if not _S.batCounterEnabled then return end
        if _S.batCounterDebounce then return end
        local char = LP.Character; if not char then return end
        local hum = char:FindFirstChildOfClass("Humanoid"); if not hum then return end
        local state = hum:GetState()
        local isRagdolled = (state == Enum.HumanoidStateType.Physics or state == Enum.HumanoidStateType.Ragdoll or state == Enum.HumanoidStateType.FallingDown)
        if isRagdolled then
            _S.batCounterDebounce = true
            task.spawn(function()
                local bat = _S.findBatForCounter()
                if bat then _S.swingBatForCounter(bat, char) end
                task.wait(0.6)
                _S.batCounterDebounce = false
            end)
        end
    end)
end

_S.stopBatCounter = function()
    if _S.batCounterConn then _S.batCounterConn:Disconnect(); _S.batCounterConn = nil end
    _S.batCounterDebounce = false
end

-- =============== AUTO BAT ===============
_S._autoBatTarget = nil
_S._autoBatLastScan = 0
_S.resetAutoBatMotion = nil

_S.getAutoBatTarget = function()
    local char = LP.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not root then return nil, nil end

    local now = tick()

    if _S._autoBatTarget and _S._autoBatTarget.Parent then
        local tHum = _S._autoBatTarget.Parent:FindFirstChildOfClass("Humanoid")
        if tHum and tHum.Health > 0 then
            local tPlayer = Players:GetPlayerFromCharacter(_S._autoBatTarget.Parent)
            if _S.bypassAntiTPEnabled then
                local aimPos = _S._autoBatTarget.Position
                if tPlayer then
                    if _S.isPositionInsideBox(aimPos) then
                        _S._lastKnownInsidePos[tPlayer] = aimPos
                    else
                        aimPos = _S._lastKnownInsidePos[tPlayer] or _S.clampPositionToBox(aimPos)
                    end
                end
                return _S._autoBatTarget, aimPos
            else
                if now - _S._autoBatLastScan <= 0.08 then
                    return _S._autoBatTarget, _S._autoBatTarget.Position
                end
            end
        end
    end

    _S._autoBatLastScan = now
    local closest, closestPlayer, minDist = nil, nil, math.huge

    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP and plr.Character then
            local tRoot = plr.Character:FindFirstChild("HumanoidRootPart")
            local tHum = plr.Character:FindFirstChildOfClass("Humanoid")
            if tRoot and tHum and tHum.Health > 0 then
                if not _S.bypassAntiTPEnabled or _S.isPositionInsideBox(tRoot.Position) then
                    local dist = (tRoot.Position - root.Position).Magnitude
                    if dist < minDist then
                        minDist = dist
                        closest = tRoot
                        closestPlayer = plr
                    end
                end
            end
        end
    end

    _S._autoBatTarget = closest
    if closest and closestPlayer then
        if _S.isPositionInsideBox(closest.Position) then
            _S._lastKnownInsidePos[closestPlayer] = closest.Position
        end
        return closest, _S._lastKnownInsidePos[closestPlayer] or closest.Position
    end
    return nil, nil
end

_S.resetAutoBatMotion = function()
    local char = LP.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hrp then setRealVelocity(hrp, getRealVelocity(hrp) * 0.3); hrp.AssemblyAngularVelocity = Vector3.zero end
    if hum then hum.AutoRotate = true end
end

_S.autoBatEquippedThisRun = false
_S.autoBatSetVisual = nil
_S.autoSwingEnabled = true

_S.equipBatOnce = function()
    if not _S.autoEquipBatEnabled then return false end
    local char = LP.Character
    if not char then return false end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return false end
    if char:FindFirstChild("Bat") then return true end
    local bp = LP:FindFirstChildOfClass("Backpack") or LP:FindFirstChild("Backpack")
    local bat = bp and bp:FindFirstChild("Bat")
    if bat and bat:IsA("Tool") then
        local ok = pcall(function() hum:EquipTool(bat) end)
        return ok
    end
    return false
end

_S.afterBatSlotChange = function(slot)
    if _S.refreshBatModeVisuals then _S.refreshBatModeVisuals() end
    if _S.autoBatEnabled and (_S.autoBatSlot or 1) == slot then
        local newMode = (slot == 2) and _S.batConfigMode2 or _S.batConfigMode
        if newMode == "NONE" then
            _S.disableAutoBat()
        elseif newMode ~= _S.batRunMode then
            _S.batRunMode = newMode
            task.spawn(function()
                task.wait(0.05)
                if _S.autoBatEnabled and (_S.autoBatSlot or 1) == slot then
                    _S.activateAutoBatMode(_S.batRunMode)
                end
            end)
        end
    end
    markConfigDirty()
    pcall(_S.doSaveConfig)
end

_S.toggleAutoBatSlot = function(slot)
    slot = (slot == 2) and 2 or 1
    if slot == 2 and _S.batConfigMode2 == "NONE" then return end
    if _S.autoBatEnabled and (_S.autoBatSlot or 1) == slot then
        _S.disableAutoBat()
    else
        if _S.autoBatEnabled then _S.disableAutoBat() end
        _S.enableAutoBat(slot)
    end
    markConfigDirty()
end

_S.enableAutoBat = function(slot)
    slot = (slot == 2) and 2 or 1
    local mode = (slot == 2) and _S.batConfigMode2 or _S.batConfigMode
    if mode == nil or mode == "NONE" then return end
    _S.autoBatSlot = slot
    _S.batRunMode = mode
    _S.autoBatEquippedThisRun = false
    _S.autoBatEnabled = true
    _S.WH_SPEED = _S.WH_getCurrentSpeed()
    if _S.autoBatSetVisual then _S.autoBatSetVisual(true) end
    _G.__MAKIMAAntiDieSet(true)
    local char = LP.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if hrp then pcall(function() hrp:SetNetworkOwner(LP) end) end

    if _S.getBatRunMode() == "V4" then
        task.spawn(function()
            task.wait(0.05)
            _S._waitCharReady(15)
            if not _S.autoBatEnabled or _S.getBatRunMode() ~= "V4" then return end
            if _G.AkatsukiAimbot and not _G.AkatsukiAimbot.state.enabled then
                _G.AkatsukiAimbot.start()
                _S.autoBatV4Active = true
            end
        end)
        return
    elseif _S.getBatRunMode() == "V5" then
        task.spawn(function()
            task.wait(0.05)
            _S._waitCharReady(15)
            if not _S.autoBatEnabled or _S.getBatRunMode() ~= "V5" then return end
            if _G.VX7BatBypassInstance and not _G.VX7BatBypassInstance.enabled then
                _G.VX7BatBypassInstance:start()
                _S.autoBatV5Active = true
            end
        end)
        return
    elseif _S.getBatRunMode() == "V6" then
        task.spawn(function()
            task.wait(0.05)
            _S._waitCharReady(15)
            if not _S.autoBatEnabled or _S.getBatRunMode() ~= "V6" then return end
            if _G.MVPBatBypassInstance and not _G.MVPBatBypassInstance:isRunning() then
                _G.MVPBatBypassInstance:start()
                _S.autoBatV6Active = true
            end
        end)
        return
    end

    if _S.getBatRunMode() == "V7" then
        task.spawn(function()
            task.wait(0.05)
            _S._waitCharReady(15)
            if not _S.autoBatEnabled or _S.getBatRunMode() ~= "V7" then return end
            if _G.BatV7Instance and not _G.BatV7Instance.enabled then
                _G.BatV7Instance:start()
                _S.autoBatV7Active = true
            end
        end)
        return
    end

    if _S.equipBatOnce() then
        _S.autoBatEquippedThisRun = true
    end
end

_S.disableAutoBat = function()
    _S.autoBatEnabled = false
    _S.autoBatEquippedThisRun = false
    _S._autoBatTarget = nil
    _S._lastKnownInsidePos = {}
    _S._bmHistory = {}

    if _G.AkatsukiAimbot and _G.AkatsukiAimbot.state.enabled then _G.AkatsukiAimbot.stop() end
    if _G.VX7BatBypassInstance and _G.VX7BatBypassInstance.enabled then _G.VX7BatBypassInstance:stop() end
    if _G.MVPBatBypassInstance and _G.MVPBatBypassInstance:isRunning() then _G.MVPBatBypassInstance:stop() end
    if _G.BatV7Instance and _G.BatV7Instance.enabled then _G.BatV7Instance:stop() end
    _S.autoBatV4Active = false
    _S.autoBatV5Active = false
    _S.autoBatV6Active = false
    _S.autoBatV7Active = false

    local char = LP.Character
    if char then
        local hum2 = char:FindFirstChildOfClass("Humanoid")
        if hum2 then hum2.AutoRotate = true end
    end
    if _S.resetAutoBatMotion then _S.resetAutoBatMotion() end
    if _S.autoBatSetVisual then _S.autoBatSetVisual(false) end
    _S.WH_SPEED = _S.WH_getCurrentSpeed()
    _G.__MAKIMAAntiDieSet(false)

    local char2 = LP.Character
    local hrp2 = char2 and char2:FindFirstChild("HumanoidRootPart")
    if hrp2 then
        setRealVelocity(hrp2, Vector3.zero)
        pcall(function() hrp2:SetNetworkOwner(nil) end)
    end
end

RunService.Heartbeat:Connect(function()
    if not _S.autoBatEnabled then return end
    if _S._isTpCounterActive() then return end
    if LP:GetAttribute("Stealing") then return end
    if _S.getBatRunMode() == "V4" or _S.getBatRunMode() == "V5" or _S.getBatRunMode() == "V6" or _S.getBatRunMode() == "V7" then return end

    local char = LP.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not root or not hum or hum.Health <= 0 then return end

    if not _S.autoBatEquippedThisRun and _S.autoEquipBatEnabled then
        _S.autoBatEquippedThisRun = true
        if not char:FindFirstChildOfClass("Tool") then
            _S.equipBatOnce()
        end
    end

    local cfg = _S.getActiveBatConfig()
    local speedNormal = cfg.speedNormal
    local speedClose  = cfg.speedClose
    local closeRange  = cfg.closeRange
    local attackDist  = cfg.attackDist
    local distCfg     = cfg.dist
    local heightCfg   = cfg.height
    local vertSpeed   = cfg.vertSpeed
    local vOff        = cfg.vOff
    local turnSpeed   = cfg.turnSpeed
    local maxTurnRate = cfg.maxTurnRate
    local swingEnabled = cfg.autoSwing ~= false

    local target, aimPos = _S.getAutoBatTarget()
    if target and target.Parent then
        _S.WH_SUSPEND_UNTIL = tick() + 0.1

        local aimBasePos = aimPos or target.Position
        local aimTargetPos = _S.clampPositionToBox(aimBasePos + Vector3.new(0, vOff, 0))
        local look = aimTargetPos - root.Position
        local flatLook = Vector3.new(look.X, 0, look.Z)
        local distToTarget = look.Magnitude

        if _S.bypassMoveEnabled then
            _S.bmCleanupHistory()
            local targetPlayer = Players:GetPlayerFromCharacter(target.Parent)
            if targetPlayer then
                if _S.bmCheckTPDown(targetPlayer, target.Position) then
                    _S.bmFollowTarget(target)
                end
            end
        end

        local autoBatCurrentSpeed = distToTarget <= closeRange and speedClose or speedNormal

        hum.AutoRotate = false

        if look.Magnitude > 0.01 and flatLook.Magnitude > 0.01 then
            local targetYaw = math.deg(math.atan2(-flatLook.X, -flatLook.Z))
            local yawDelta = (targetYaw - root.Orientation.Y + 180) % 360 - 180
            local targetPitch = math.deg(math.atan2(look.Y, flatLook.Magnitude))
            local pitchDelta = (targetPitch - root.Orientation.X + 180) % 360 - 180
            local yawRate = math.clamp(math.rad(yawDelta) * turnSpeed, -maxTurnRate, maxTurnRate)
            local pitchRate = math.clamp(math.rad(pitchDelta) * turnSpeed, -maxTurnRate, maxTurnRate)
            local yawRad = math.rad(root.Orientation.Y)
            local rightAxis = Vector3.new(math.cos(yawRad), 0, -math.sin(yawRad))
            root.AssemblyAngularVelocity = Vector3.new(0, yawRate, 0) + (rightAxis * pitchRate)
        else
            root.AssemblyAngularVelocity = Vector3.zero
        end

        if _S.fullModeEnabled then
            local standPos = aimTargetPos
            standPos = _S.clampPositionToBox(standPos)

            local moveDir = standPos - root.Position
            local hDir = Vector3.new(moveDir.X, 0, moveDir.Z)
            local hVel = hDir.Magnitude > 0.05 and hDir.Unit * speedClose or Vector3.zero
            local vVel = Vector3.new(0, math.clamp(moveDir.Y * 12, -vertSpeed, vertSpeed), 0)

            setRealVelocity(root, hVel + vVel)
            if hDir.Magnitude > 0.3 then hum:Move(hDir.Unit, false) end

        elseif _S.bodyLockEnabled and distToTarget <= (closeRange + 1) then
            local currentV = getRealVelocity(root)
            setRealVelocity(root, Vector3.new(0, currentV.Y, 0))
        else
            local dir = look.Magnitude > 0.01 and look.Unit or Vector3.zero
            local standPos = aimTargetPos - (dir * distCfg) + Vector3.new(0, heightCfg, 0)
            standPos = _S.clampPositionToBox(standPos)

            local moveDir = standPos - root.Position
            local hDir = Vector3.new(moveDir.X, 0, moveDir.Z)
            local hVel = hDir.Magnitude > 0.1 and hDir.Unit * autoBatCurrentSpeed or Vector3.zero
            local vVel
            if math.abs(moveDir.Y) > 0.5 then vVel = Vector3.new(0, math.sign(moveDir.Y) * vertSpeed, 0)
            else vVel = Vector3.new(0, -2, 0) end

            setRealVelocity(root, hVel + vVel)

            if hDir.Magnitude > 0.5 then hum:Move(hDir.Unit, false) end
        end

        if swingEnabled and distToTarget <= attackDist then
            local bat = char:FindFirstChild("Bat")
            if bat and bat:IsA("Tool") then pcall(function() bat:Activate() end) end
        end
    else
        hum.AutoRotate = true
        root.AssemblyAngularVelocity = Vector3.zero
    end
end)

-- =============== RAGDOLL TP ===============
_S.isCurrentlyMedusaRagdoll = function()
    if _S._medusaRagdollUntil and tick() < _S._medusaRagdollUntil then return true end
    if _S._rtMedusaDetected or _S._rtMedusaBlock then
        if tick() - (_S._rtMedusaAt or 0) < 8 then return true end
        _S._rtMedusaDetected = false
        _S._rtMedusaBlock = false
    end
    local char = LP.Character
    if not char then return false end
    local anchoredTransparent = 0
    for _, part in ipairs(char:GetChildren()) do
        if part:IsA("BasePart") and part.Anchored then
            if part.Transparency >= 0.9 or part.LocalTransparencyModifier >= 0.9 then
                anchoredTransparent = anchoredTransparent + 1
            end
        end
    end
    if anchoredTransparent >= 2 then return true end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if hrp and hrp.Anchored
        and (hrp.Transparency >= 0.9 or hrp.LocalTransparencyModifier >= 0.9) then
        return true
    end
    return false
end

_S.isCurrentlyInFixedSteal = function()
    if not _S.fixedStealEnabled then return false end
    if not _S.isStealing then return false end
    return true
end

_S.ragdollTPEnabled = false
_S.ragdollTPDuration = 0.4
_S.ragdollTPMaxRange = 300
_S.ragdollTPActive = false
_S.ragdollTPDebounce = false
_S.ragdollTPConn = nil
_S.ragdollTPSigConn = nil
_S.ragdollTPAttackConn = nil
_S.ragdollTPTarget = nil
_S.setRagdollTPVisual = nil
_S._ragdollTPLastHit = 0

-- ragdoll do proprio player: estado do humanoid ou atributo RagdollEndTime (setado pelo servidor)
_S.isPlayerRagdolled = function()
    local char = LP.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return false end
    local st = hum:GetState()
    if st == Enum.HumanoidStateType.Physics or st == Enum.HumanoidStateType.Ragdoll or st == Enum.HumanoidStateType.FallingDown then
        return true
    end
    local endTime = LP:GetAttribute("RagdollEndTime")
    if type(endTime) == "number" and (endTime - workspace:GetServerTimeNow()) > 0 then return true end
    return false
end

_S.ragdollTPTryHit = function(forceSwing)
    if not forceSwing then return end
    local now = tick()
    if now - _S._ragdollTPLastHit < 0.05 then return end
    _S._ragdollTPLastHit = now
    local char = LP.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local bat = nil
    if _S.findBatForCounter then bat = _S.findBatForCounter() end
    if not bat then bat = _S.getBat() end
    if not bat then return end
    if bat.Parent ~= char then
        if hum then pcall(function() hum:EquipTool(bat) end) end
        if bat.Parent ~= char then pcall(function() bat.Parent = char end) end
    end
    pcall(function() bat:Activate() end)
    for _, child in ipairs(bat:GetChildren()) do
        if child:IsA("RemoteEvent") then
            pcall(function() child:FireServer() end)
        elseif child:IsA("RemoteFunction") then
            task.spawn(function() pcall(function() child:InvokeServer() end) end)
        end
    end
end

_S.ragdollTPFindNearest = function(fromPos)
    local nearest, nearestDist = nil, _S.ragdollTPMaxRange or math.huge
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP and plr.Character then
            local tHRP = plr.Character:FindFirstChild("HumanoidRootPart")
            local tHum = plr.Character:FindFirstChildOfClass("Humanoid")
            if tHRP and tHum and tHum.Health > 0 then
                local d = (tHRP.Position - fromPos).Magnitude
                if d < nearestDist then
                    nearestDist = d
                    nearest = tHRP
                end
            end
        end
    end
    return nearest
end

-- limpeza unica: sempre libera ativo/alvo/AutoRotate e o debounce (corrige o TP travar apos saida antecipada)
_S._ragdollTPFinishRun = function(restoreState)
    if _S.ragdollTPAttackConn then _S.ragdollTPAttackConn:Disconnect(); _S.ragdollTPAttackConn = nil end
    _S.ragdollTPActive = false
    _S.ragdollTPTarget = nil
    local c = LP.Character
    local h = c and c:FindFirstChildOfClass("Humanoid")
    local r = c and c:FindFirstChild("HumanoidRootPart")
    if h then h.AutoRotate = true end
    if restoreState then
        if h and h.Health > 0 then
            pcall(function() h:ChangeState(Enum.HumanoidStateType.GettingUp) end)
            task.delay(0.03, function()
                pcall(function() if h.Parent and h.Health > 0 then h:ChangeState(Enum.HumanoidStateType.Running) end end)
            end)
        end
        if r then
            pcall(function()
                r.Anchored = false
                r.AssemblyAngularVelocity = Vector3.zero
                setRealVelocity(r, Vector3.zero)
            end)
        end
    end
    task.delay(0.5, function() _S.ragdollTPDebounce = false end)
end

_S.ragdollTPExecute = function()
    if _S.ragdollTPActive then return end
    if _S.ragdollTPDebounce then return end
    if _S.isCurrentlyMedusaRagdoll() then return end
    if _S.isCurrentlyInFixedSteal() then return end

    local char = LP.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum or hum.Health <= 0 then return end

    local target = _S.ragdollTPFindNearest(hrp.Position)
    if not target then return end

    -- o counter tem prioridade sobre o medusa temp
    if _S._medusaTempHolding then _S._medusaTempFinish(false) end

    _S.ragdollTPActive = true
    _S.ragdollTPDebounce = true
    _S.ragdollTPTarget = target
    _S._ragdollTPLastHit = 0

    local suspendFor = _S.ragdollTPDuration + 0.15
    _S._tpCounterSuspendedUntil = tick() + suspendFor
    _S.WH_SUSPEND_UNTIL = tick() + suspendFor

    pcall(function() hrp:SetNetworkOwner(LP) end)
    -- sai do ragdoll no cliente para conseguir bater
    pcall(function()
        hrp.Anchored = false
        LP:SetAttribute("RagdollEndTime", workspace:GetServerTimeNow())
        hum:ChangeState(Enum.HumanoidStateType.GettingUp)
    end)
    -- [MOD] pausa os aimbots do auto bat durante o TP COUNTER (evita brigar pelo CFrame)
    local _pausedAim = _S._tpcPauseAimbots()
    task.delay(suspendFor + 0.05, function() _S._tpcResumeAimbots(_pausedAim) end)

    if _S.ragdollTPAttackConn then _S.ragdollTPAttackConn:Disconnect() end
    local startTime = tick()
    _S.ragdollTPAttackConn = RunService.Heartbeat:Connect(function()
        if not _S.ragdollTPEnabled or _S.isCurrentlyMedusaRagdoll() or _S.isCurrentlyInFixedSteal() then
            _S._ragdollTPFinishRun(false)
            return
        end

        if tick() - startTime >= _S.ragdollTPDuration then
            _S._ragdollTPFinishRun(true)
            return
        end

        local c = LP.Character
        if not c then return end
        local r = c:FindFirstChild("HumanoidRootPart")
        local h = c:FindFirstChildOfClass("Humanoid")
        if not r or not h then return end

        local t = _S.ragdollTPTarget
        if not t or not t.Parent then
            t = _S.ragdollTPFindNearest(r.Position)
            _S.ragdollTPTarget = t
        else
            local tHum = t.Parent:FindFirstChildOfClass("Humanoid")
            if not tHum or tHum.Health <= 0 then
                t = _S.ragdollTPFindNearest(r.Position)
                _S.ragdollTPTarget = t
            end
        end

        if t then
            -- [MOD] TP ate o inimigo -> mira nele -> bate
            pcall(function()
                h.AutoRotate = false
                local myPos = r.Position
                local tPos = t.Position
                local tVel = Vector3.zero
                pcall(function() tVel = t.AssemblyLinearVelocity end)
                local lead = tPos + Vector3.new(tVel.X, 0, tVel.Z) * 0.06
                local away = Vector3.new(myPos.X - lead.X, 0, myPos.Z - lead.Z)
                if away.Magnitude < 0.1 then
                    local lv = t.CFrame.LookVector
                    away = Vector3.new(-lv.X, 0, -lv.Z)
                end
                if away.Magnitude < 0.1 then away = Vector3.new(0, 0, 1) end
                local stand = Vector3.new(lead.X, tPos.Y, lead.Z) + away.Unit * _S.ragdollTPStandDist
                r.CFrame = CFrame.lookAt(stand, Vector3.new(tPos.X, stand.Y, tPos.Z))
                setRealVelocity(r, Vector3.zero)
                r.AssemblyAngularVelocity = Vector3.zero
                local cam = workspace.CurrentCamera
                if cam then cam.CFrame = CFrame.lookAt(cam.CFrame.Position, tPos) end
            end)
            _S.ragdollTPTryHit(true)
        end
    end)
end

_S.startRagdollTP = function()
    if _S.ragdollTPConn then return end
    _S.ragdollTPEnabled = true
    local function tryTrigger()
        if not _S.ragdollTPEnabled or _S.ragdollTPActive or _S.ragdollTPDebounce then return end
        if not _S.isPlayerRagdolled() then return end
        _S.ragdollTPExecute()
    end
    _S.ragdollTPConn = RunService.Heartbeat:Connect(tryTrigger)
    -- o servidor seta RagdollEndTime: reage na hora, mesmo que o anti ragdoll limpe o estado no mesmo frame
    _S.ragdollTPSigConn = LP:GetAttributeChangedSignal("RagdollEndTime"):Connect(tryTrigger)
end

_S.stopRagdollTP = function()
    _S.ragdollTPEnabled = false
    if _S.ragdollTPConn then _S.ragdollTPConn:Disconnect(); _S.ragdollTPConn = nil end
    if _S.ragdollTPSigConn then _S.ragdollTPSigConn:Disconnect(); _S.ragdollTPSigConn = nil end
    if _S.ragdollTPAttackConn then _S.ragdollTPAttackConn:Disconnect(); _S.ragdollTPAttackConn = nil end
    local wasActive = _S.ragdollTPActive
    _S.ragdollTPActive = false
    _S.ragdollTPDebounce = false
    _S.ragdollTPTarget = nil
    if wasActive then
        local c = LP.Character
        local h = c and c:FindFirstChildOfClass("Humanoid")
        if h then h.AutoRotate = true end
    end
end

-- =============== [MOD] HELPERS: TP COUNTER / MEDUSA TEMP / ANTI BAT ===============
_S._tpcPauseAimbots = function()
    local p = {}
    pcall(function()
        if _G.AkatsukiAimbot and _G.AkatsukiAimbot.state and _G.AkatsukiAimbot.state.enabled then
            _G.AkatsukiAimbot.stop(); p.V4 = true
        end
    end)
    pcall(function()
        if _G.VX7BatBypassInstance and _G.VX7BatBypassInstance.enabled then
            _G.VX7BatBypassInstance:stop(); p.V5 = true
        end
    end)
    pcall(function()
        if _G.MVPBatBypassInstance and _G.MVPBatBypassInstance:isRunning() then
            _G.MVPBatBypassInstance:stop(); p.V6 = true
        end
    end)
    pcall(function()
        if _G.BatV7Instance and _G.BatV7Instance.enabled then
            _G.BatV7Instance:stop(); p.V7 = true
        end
    end)
    return p
end

_S._tpcResumeAimbots = function(p)
    if not p or not _S.autoBatEnabled then return end
    pcall(function()
        if p.V4 and _S.getBatRunMode() == "V4" and _G.AkatsukiAimbot and not _G.AkatsukiAimbot.state.enabled then
            _G.AkatsukiAimbot.start()
        end
    end)
    pcall(function()
        if p.V5 and _S.getBatRunMode() == "V5" and _G.VX7BatBypassInstance and not _G.VX7BatBypassInstance.enabled then
            _G.VX7BatBypassInstance:start()
        end
    end)
    pcall(function()
        if p.V6 and _S.getBatRunMode() == "V6" and _G.MVPBatBypassInstance and not _G.MVPBatBypassInstance:isRunning() then
            _G.MVPBatBypassInstance:start()
        end
    end)
    pcall(function()
        if p.V7 and _S.getBatRunMode() == "V7" and _G.BatV7Instance and not _G.BatV7Instance.enabled then
            _G.BatV7Instance:start()
        end
    end)
end

-- MEDUSA TEMP: com o auto bat ligado, ao equipar a medusa o auto bat continua seguindo o inimigo
-- com a medusa na mao (sem ativar) pelo tempo configurado; depois volta a bater com o bat.
_S._medusaTempIsMedusa = function(tool)
    if not tool or not tool:IsA("Tool") then return false end
    local n = tool.Name:lower()
    if n:find("bat", 1, true) or n:find("slap", 1, true) then return false end
    return n:find("medusa", 1, true) ~= nil or n:find("head", 1, true) ~= nil or n:find("stone", 1, true) ~= nil
end

_S._medusaTempFindInHand = function()
    local char = LP.Character
    if not char then return nil end
    for _, tool in ipairs(char:GetChildren()) do
        if _S._medusaTempIsMedusa(tool) then return tool end
    end
    return nil
end

_S._medusaTempEquipBat = function()
    local char = LP.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return end
    local bat = char:FindFirstChild("Bat")
    if not (bat and bat:IsA("Tool")) then
        bat = nil
        local bp = LP:FindFirstChildOfClass("Backpack") or LP:FindFirstChild("Backpack")
        local cand = bp and bp:FindFirstChild("Bat")
        if cand and cand:IsA("Tool") then bat = cand end
    end
    if bat and bat.Parent ~= char then pcall(function() hum:EquipTool(bat) end) end
end

_S._medusaTempFinish = function(equipBat)
    if not _S._medusaTempHolding then return end
    _S._medusaTempHolding = false
    _S._medusaTempTool = nil
    _S._medusaTempToken = _S._medusaTempToken + 1
    _S._medusaTempCooldownUntil = tick() + 0.6
    if equipBat ~= false and _S.autoBatEnabled then _S._medusaTempEquipBat() end
end

_S._medusaTempStart = function(tool)
    if _S._medusaTempHolding then return end
    if not _S.medusaTempEnabled or not _S.autoBatEnabled then return end
    local secs = tonumber(_S.medusaTempSeconds) or 0
    if secs <= 0 then return end
    if tick() < _S._medusaTempCooldownUntil then return end
    _S._medusaTempToken = _S._medusaTempToken + 1
    local myToken = _S._medusaTempToken
    _S._medusaTempHolding = true
    _S._medusaTempTool = tool
    _S._medusaTempUntil = tick() + secs
    task.delay(secs, function()
        if _S._medusaTempHolding and _S._medusaTempToken == myToken then
            _S._medusaTempFinish(true)
        end
    end)
end

_S._medusaTempConns = {}
_S._medusaTempHook = function(char)
    for _, c in ipairs(_S._medusaTempConns) do pcall(function() c:Disconnect() end) end
    _S._medusaTempConns = {}
    if _S._medusaTempHolding then _S._medusaTempFinish(false) end
    if not char then return end
    table.insert(_S._medusaTempConns, char.ChildAdded:Connect(function(child)
        if _S._medusaTempIsMedusa(child) then _S._medusaTempStart(child) end
    end))
    table.insert(_S._medusaTempConns, char.ChildRemoved:Connect(function(child)
        if _S._medusaTempHolding and child == _S._medusaTempTool then
            _S._medusaTempFinish(true)
        end
    end))
    local tool = _S._medusaTempFindInHand()
    if tool then _S._medusaTempStart(tool) end
end
if LP.Character then _S._medusaTempHook(LP.Character) end
LP.CharacterAdded:Connect(function(char) _S._medusaTempHook(char) end)

-- ANTI BAT (portado do makima): dessincroniza a velocidade do root por frame
_S._antiBatRestore = function()
    local root = _S._antiBatRoot
    if _S._antiBatDesync then _S._antiBatDesync = false end
    if root and root.Parent then setRealVelocity(root, _S._antiBatRealVel or Vector3.zero) end
    _S._antiBatRoot = nil
end

_S.stopAntiBat = function()
    if _S.antiBatConn then _S.antiBatConn:Disconnect(); _S.antiBatConn = nil end
    _S._antiBatRestore()
end

_S.startAntiBat = function()
    _S.stopAntiBat()
    _S.antiBatConn = RunService.Heartbeat:Connect(function()
        if not _S.antiBatEnabled then return end
        if _S._antiBatDesync then return end
        local char = LP.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        if not root then return end
        local original = getRealVelocity(root)
        _S._antiBatRoot = root
        _S._antiBatRealVel = original
        local R = _S.antiBatRange
        setRealVelocity(root, Vector3.new(math.random(-R, R), original.Y, math.random(-R, R)))
        _S._antiBatDesync = true
        RunService.RenderStepped:Wait()
        _S._antiBatDesync = false
        if root and root.Parent then setRealVelocity(root, _S._antiBatRealVel or original) end
        _S._antiBatRoot = nil
    end)
end

_S.setAntiBat = function(on)
    _S.antiBatEnabled = on and true or false
    if _S.antiBatEnabled then _S.startAntiBat() else _S.stopAntiBat() end
    markConfigDirty()
end

LP.CharacterAdded:Connect(function()
    _S._antiBatDesync = false
    _S._antiBatRoot = nil
end)

-- =============== STEAL SYSTEM ===============
_S.Steal = { AutoStealEnabled = false, StealRadius = 20, StealDuration = 1.3, StealDelay = 0.25, Data = {} }
_S.Conns = {autoSteal=nil, medusaReset=nil}
_S.progressRadLbl, _S.progressFill, _S.progressPct = nil, nil, nil
_S.barResetTween = nil
_S.setInstaGrab = nil
_S.isStealing = false
_S.currentStealToken = 0

-- =============== LOCK STEAL BAR ===============
_S.lockStealBarEnabled = false
_S.setLockStealBarVisual = nil

_S.applyLockStealBar = function()
    if pbFrame then
        if _S.lockStealBarEnabled then
            pbFrame.Active = false
            pbFrame.BackgroundTransparency = 0.1
        else
            pbFrame.Active = true
        end
    end
end

_S.setLockStealBar = function(on)
    _S.lockStealBarEnabled = on and true or false
    _S.applyLockStealBar()
    markConfigDirty()
end

-- =============== COOLDOWN STEAL SYSTEM (CORRIGIDO) ===============
-- Funcionamento exato conforme solicitado:
-- 1. Quando o jogador sofrer ragdoll, o steal em andamento é CANCELADO (barra vai a 0%)
-- 2. O raio de steal é zerado (impede novos steals de começarem)
-- 3. Durante 1.41s após o ragdoll acabar, o steal fica BLOQUEADO (não inicia novos)
-- 4. Após 1.41s, o raio é restaurado e o steal pode começar do zero novamente

_S.cooldownStealEnabled = false
_S.cooldownStealConn = nil
_S.cooldownRagdollWasDetected = false
_S.cooldownRagdollStartAt = 0
_S.cooldownRagdollEndAt = nil
_S.COOLDOWN_STEAL_DURATION = 1.41
-- true  = a janela de 1.41s conta a partir do INICIO do ragdoll (o tempo do ragdoll ja faz parte do cooldown)
-- false = a janela de 1.41s conta somente a partir do FIM do ragdoll
_S.COOLDOWN_STEAL_FROM_START = true
_S.cooldownRadiusZeroed = false -- legado (o raio NAO e mais alterado)
_S.cooldownBlockingSteal = false

_S.forceStopCurrentSteal = function(reason)
    if _S.isStealing then
        _S.isStealing = false
        _S.currentStealToken = _S.currentStealToken + 1
        for _, d in pairs(_S.Steal.Data) do d.ready = true end
        if _S.progressFill then
            if _S.barResetTween then _S.barResetTween:Cancel(); _S.barResetTween = nil end
            _S.progressFill.Size = UDim2.new(0, 0, 1, 0)
            _S.progressFill.BackgroundColor3 = _S.hubColor
        end
        if _S.progressPct then
            _S.progressPct.Text = "0%"
            _S.progressPct.TextColor3 = _S.hubColor
        end
    end
end

_S._cooldownUpdateRadiusLabel = function(suffix)
    if _S.progressRadLbl then
        _S.progressRadLbl.Text = string.format("Radius: %.2g", _S.Steal.StealRadius) .. (suffix or "")
    end
end

-- O cooldown agora so liga/desliga uma FLAG de bloqueio. O StealRadius NUNCA e alterado,
-- entao ele nao pode mais ficar preso em 0.
_S.cooldownStealBlock = function()
    if _S.cooldownBlockingSteal then return end
    _S.cooldownBlockingSteal = true
    _S.forceStopCurrentSteal("cooldown_block")
    _S._cooldownUpdateRadiusLabel(" (cooldown)")
end

_S.cooldownStealUnblock = function()
    _S.cooldownBlockingSteal = false
    _S.cooldownRadiusZeroed = false
    _S._cooldownUpdateRadiusLabel("")
end

-- aliases de compatibilidade
_S.cooldownStealZeroRadius = _S.cooldownStealBlock
_S.cooldownStealRestoreRadius = _S.cooldownStealUnblock

_S.startCooldownStealSystem = function()
    if _S.cooldownStealConn then _S.cooldownStealConn:Disconnect(); _S.cooldownStealConn = nil end
    _S.cooldownStealUnblock()
    _S.cooldownRagdollWasDetected = false
    _S.cooldownRagdollStartAt = 0
    _S.cooldownRagdollEndAt = nil

    _S.cooldownStealConn = RunService.Heartbeat:Connect(function()
        if not _S.cooldownStealEnabled then return end
        local char = LP.Character
        if not char then return end
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not hum then return end
        local state = hum:GetState()
        local isRagdolled = state == Enum.HumanoidStateType.Physics
            or state == Enum.HumanoidStateType.Ragdoll
            or state == Enum.HumanoidStateType.FallingDown
        local now = tick()

        if isRagdolled then
            -- novo ragdoll (ou ragdoll de novo depois de ter saido): reinicia a janela
            if not _S.cooldownRagdollWasDetected or _S.cooldownRagdollEndAt then
                _S.cooldownRagdollWasDetected = true
                _S.cooldownRagdollStartAt = now
            end
            _S.cooldownRagdollEndAt = nil
            _S.cooldownStealBlock()
        elseif _S.cooldownRagdollWasDetected then
            if not _S.cooldownRagdollEndAt then _S.cooldownRagdollEndAt = now end
            local base = _S.COOLDOWN_STEAL_FROM_START and _S.cooldownRagdollStartAt or _S.cooldownRagdollEndAt
            local releaseAt = math.max(base + _S.COOLDOWN_STEAL_DURATION, _S.cooldownRagdollEndAt)
            if now >= releaseAt then
                _S.cooldownRagdollWasDetected = false
                _S.cooldownRagdollEndAt = nil
                _S.cooldownStealUnblock()
            end
        end
    end)
end

_S.stopCooldownStealSystem = function()
    if _S.cooldownStealConn then _S.cooldownStealConn:Disconnect(); _S.cooldownStealConn = nil end
    _S.cooldownRagdollWasDetected = false
    _S.cooldownRagdollEndAt = nil
    _S.cooldownStealUnblock()
end

_S.isMyPlotByName = function(plotName)
    local plots=workspace:FindFirstChild("Plots"); if not plots then return false end
    local plot=plots:FindFirstChild(plotName); if not plot then return false end
    local sign=plot:FindFirstChild("PlotSign")
    if sign then
        local yb=sign:FindFirstChild("YourBase")
        if yb and yb:IsA("BillboardGui") then return yb.Enabled==true end
    end
    return false
end

_S.findNearestPrompt = function()
    local char = LP.Character; if not char then return nil, nil, nil end
    local root = char:FindFirstChild("HumanoidRootPart"); if not root then return nil, nil, nil end
    if _S.Steal.StealRadius <= 0 then return nil, nil, nil end
    local plots = workspace:FindFirstChild("Plots"); if not plots then return nil, nil, nil end
    local nearestPrompt, nearestDist, nearestName = nil, math.huge, nil
    for _, plot in ipairs(plots:GetChildren()) do
        if _S.isMyPlotByName(plot.Name) then continue end
        local pods = plot:FindFirstChild("AnimalPodiums"); if not pods then continue end
        for _, pod in ipairs(pods:GetChildren()) do
            pcall(function()
                local base = pod:FindFirstChild("Base")
                local spawn = base and base:FindFirstChild("Spawn")
                if spawn then
                    local dist = (spawn.Position - root.Position).Magnitude
                    if dist < nearestDist and dist <= _S.Steal.StealRadius then
                        local att = spawn:FindFirstChild("PromptAttachment")
                        if att then
                            for _, child in ipairs(att:GetChildren()) do
                                if child:IsA("ProximityPrompt") and child.ActionText and child.ActionText:find("Steal") then
                                    nearestPrompt, nearestDist, nearestName = child, dist, pod.Name
                                    break
                                end
                            end
                        end
                    end
                end
            end)
        end
    end
    return nearestPrompt, nearestDist, nearestName
end

_S.resetBarVisual = function()
    if _S.barResetTween then _S.barResetTween:Cancel(); _S.barResetTween = nil end
    if _S.progressFill then
        _S.barResetTween = TS:Create(_S.progressFill, TweenInfo.new(0.25, Enum.EasingStyle.Quint), { Size = UDim2.new(0, 0, 1, 0) })
        _S.barResetTween:Play()
    end
    if _S.progressPct then _S.progressPct.Text = "0%" end
end

_S.safeFinishSteal = function(data, prompt)
    if data then data.ready = true end
    _S.isStealing = false
    if prompt and prompt.Parent and prompt.Parent.Parent then
        pcall(function()
            for _, f in ipairs(data.trigger) do task.spawn(f) end
        end)
    end
end

_S.executeSteal = function(prompt, podName)
    if not prompt or not prompt.Parent then return end
    if _S.isStealing then return end
    if _S.Steal.StealRadius <= 0 then return end
    if _S.cooldownBlockingSteal then return end  -- BLOQUEIO DURANTE COOLDOWN

    if not _S.Steal.Data[prompt] then
        _S.Steal.Data[prompt] = {hold = {}, trigger = {}, ready = true}
        pcall(function()
            if getconnections then
                for _, c in ipairs(getconnections(prompt.PromptButtonHoldBegan)) do
                    if c.Function then table.insert(_S.Steal.Data[prompt].hold, c.Function) end
                end
                for _, c in ipairs(getconnections(prompt.Triggered)) do
                    if c.Function then table.insert(_S.Steal.Data[prompt].trigger, c.Function) end
                end
            end
        end)
    end

    local data = _S.Steal.Data[prompt]
    if not data.ready then return end
    data.ready = false
    _S.isStealing = true
    _S.currentStealToken = _S.currentStealToken + 1
    local myToken = _S.currentStealToken

    if _S.barResetTween then _S.barResetTween:Cancel(); _S.barResetTween = nil end
    if _S.progressFill then _S.progressFill.Size = UDim2.new(0, 0, 1, 0); _S.progressFill.BackgroundColor3 = _S.hubColor end
    if _S.progressPct then _S.progressPct.Text = "0%"; _S.progressPct.TextColor3 = _S.hubColor end

    local targetPod = prompt.Parent and prompt.Parent.Parent
    local targetPosition = targetPod and targetPod.Position or nil

    task.spawn(function()
        pcall(function()
            for _, f in ipairs(data.hold) do task.spawn(f) end
        end)

        local duration = _S.Steal.StealDuration
        local startTime = tick()

        local stopPct = 1.0
        if _S.autoGrabStopEnabled then
            stopPct = math.clamp(_S.autoGrabStopPercent, 1, 99) / 100
        end

        local paused = false
        local pauseStart = nil
        local resumeProgress = 0

        while _S.isStealing and _S.Steal.AutoStealEnabled and myToken == _S.currentStealToken do
            if _S.cooldownBlockingSteal then
                data.ready = true
                _S.isStealing = false
                _S.resetBarVisual()
                return
            end
            if not prompt or not prompt.Parent or not prompt.Parent.Parent then
                data.ready = true
                _S.isStealing = false
                _S.resetBarVisual()
                return
            end
            if _S.Steal.StealRadius <= 0 then
                data.ready = true
                _S.isStealing = false
                _S.resetBarVisual()
                return
            end
            local char = LP.Character
            local hrp = char and char:FindFirstChild("HumanoidRootPart")
            if hrp and targetPosition then
                local dist = (hrp.Position - targetPosition).Magnitude
                if dist > _S.Steal.StealRadius then
                    data.ready = true
                    _S.isStealing = false
                    _S.resetBarVisual()
                    return
                end
            end

            local elapsed = tick() - startTime
            local progress
            if _S.autoGrabStopEnabled then
                progress = math.clamp((elapsed / duration) * stopPct, 0, stopPct)
            else
                progress = math.clamp(elapsed / duration, 0, 1)
            end

            if _S.progressFill then _S.progressFill.Size = UDim2.new(progress, 0, 1, 0) end
            if _S.progressPct then _S.progressPct.Text = math.floor(progress * 100) .. "%" end

            if not _S.autoGrabStopEnabled then
                if progress >= 1 then
                    _S.safeFinishSteal(data, prompt)
                    _S.resetBarVisual()
                    if _S.Steal.AutoStealEnabled and not _S.cooldownBlockingSteal then
                        task.wait(0.05)
                        if _S.Steal.AutoStealEnabled and not _S.isStealing and not _S.cooldownBlockingSteal then
                            local p2 = _S.findNearestPrompt()
                            if p2 then _S.executeSteal(p2, nil) end
                        end
                    end
                    return
                end
            else
                if progress >= stopPct then
                    paused = true
                    pauseStart = tick()
                    resumeProgress = progress
                    break
                end
            end
            task.wait()
        end

        if myToken ~= _S.currentStealToken or not _S.isStealing then
            data.ready = true
            _S.resetBarVisual()
            return
        end

        if paused and _S.isStealing and _S.Steal.AutoStealEnabled then
            local delayR = _S.autoGrabSetDelayRadius or 8
            local pauseTime = math.clamp(_S.autoGrabStopTime, 0.05, 10)

            while _S.isStealing and _S.Steal.AutoStealEnabled and myToken == _S.currentStealToken do
                if _S.cooldownBlockingSteal then
                    data.ready = true
                    _S.isStealing = false
                    _S.resetBarVisual()
                    return
                end
                if not prompt or not prompt.Parent or not prompt.Parent.Parent then
                    data.ready = true
                    _S.isStealing = false
                    _S.resetBarVisual()
                    return
                end
                if _S.Steal.StealRadius <= 0 then
                    data.ready = true
                    _S.isStealing = false
                    _S.resetBarVisual()
                    return
                end

                local char = LP.Character
                local hrp = char and char:FindFirstChild("HumanoidRootPart")
                local shouldFinish = false

                if hrp and targetPosition then
                    local dist = (hrp.Position - targetPosition).Magnitude
                    if dist > _S.Steal.StealRadius then
                        data.ready = true
                        _S.isStealing = false
                        _S.resetBarVisual()
                        return
                    end
                    if dist <= delayR then
                        shouldFinish = true
                    end
                end

                if not shouldFinish then
                    local elapsedPause = tick() - pauseStart
                    if elapsedPause >= pauseTime then
                        shouldFinish = true
                    end
                end

                if shouldFinish then
                    local resumeTime = tick()
                    local remainingPct = 1.0 - resumeProgress
                    local remainingDuration = duration * remainingPct
                    if remainingDuration <= 0.01 then remainingDuration = 0.01 end

                    while _S.isStealing and _S.Steal.AutoStealEnabled and myToken == _S.currentStealToken do
                        if _S.cooldownBlockingSteal then
                            data.ready = true
                            _S.isStealing = false
                            _S.resetBarVisual()
                            return
                        end
                        if not prompt or not prompt.Parent or not prompt.Parent.Parent then
                            data.ready = true
                            _S.isStealing = false
                            _S.resetBarVisual()
                            return
                        end
                        if _S.Steal.StealRadius <= 0 then
                            data.ready = true
                            _S.isStealing = false
                            _S.resetBarVisual()
                            return
                        end

                        local char2 = LP.Character
                        local hrp2 = char2 and char2:FindFirstChild("HumanoidRootPart")
                        if hrp2 and targetPosition then
                            local dist2 = (hrp2.Position - targetPosition).Magnitude
                            if dist2 > _S.Steal.StealRadius then
                                data.ready = true
                                _S.isStealing = false
                                _S.resetBarVisual()
                                return
                            end
                        end

                        local elapsedResume = tick() - resumeTime
                        local progressResume = resumeProgress + (elapsedResume / remainingDuration) * remainingPct
                        progressResume = math.clamp(progressResume, resumeProgress, 1)

                        if _S.progressFill then _S.progressFill.Size = UDim2.new(progressResume, 0, 1, 0) end
                        if _S.progressPct then _S.progressPct.Text = math.floor(progressResume * 100) .. "%" end

                        if progressResume >= 1 then
                            _S.safeFinishSteal(data, prompt)
                            _S.resetBarVisual()
                            if _S.Steal.AutoStealEnabled and not _S.cooldownBlockingSteal then
                                task.wait(0.05)
                                if _S.Steal.AutoStealEnabled and not _S.isStealing and not _S.cooldownBlockingSteal then
                                    local p2 = _S.findNearestPrompt()
                                    if p2 then _S.executeSteal(p2, nil) end
                                end
                            end
                            return
                        end
                        task.wait()
                    end
                    return
                end
                task.wait()
            end
        end

        if _S.isStealing and myToken == _S.currentStealToken then
            data.ready = true
            _S.isStealing = false
            _S.resetBarVisual()
        end
    end)
end

_S.startAutoSteal = function()
    if _S.Conns.autoSteal then return end
    _S.Conns.autoSteal = RunService.Heartbeat:Connect(function()
        if not _S.Steal.AutoStealEnabled or _S.isStealing then return end
        if _S.cooldownBlockingSteal then return end
        local p, _, n = _S.findNearestPrompt()
        if p then _S.executeSteal(p, n) end
    end)
end

_S.stopAutoSteal = function()
    if _S.Conns.autoSteal then _S.Conns.autoSteal:Disconnect(); _S.Conns.autoSteal = nil end
    _S.isStealing = false
    _S.currentStealToken = _S.currentStealToken + 1
    for _, d in pairs(_S.Steal.Data) do d.ready = true end
    if _S.progressFill then TS:Create(_S.progressFill, TweenInfo.new(0.2), { Size = UDim2.new(0, 0, 1, 0) }):Play() end
    if _S.progressPct then _S.progressPct.Text = "0%" end
end

_S._noCollide = {}
_S._noCollideTrack = function(p)
    local old = _S._noCollide[p]
    if old and old.conn then old.conn:Disconnect() end
    local char = p.Character
    if not char then _S._noCollide[p] = nil; return end
    local entry = { parts = {} }
    for _, d in ipairs(char:GetDescendants()) do
        if d:IsA("BasePart") then entry.parts[#entry.parts + 1] = d end
    end
    entry.conn = char.DescendantAdded:Connect(function(d)
        if d:IsA("BasePart") then entry.parts[#entry.parts + 1] = d end
    end)
    _S._noCollide[p] = entry
end
_S._noCollideUntrack = function(p)
    local old = _S._noCollide[p]
    if old and old.conn then old.conn:Disconnect() end
    _S._noCollide[p] = nil
end
_S._noCollideWatch = function(p)
    if p == LP then return end
    p.CharacterAdded:Connect(function() task.defer(_S._noCollideTrack, p) end)
    if p.Character then _S._noCollideTrack(p) end
end
for _, p in ipairs(Players:GetPlayers()) do _S._noCollideWatch(p) end
Players.PlayerAdded:Connect(_S._noCollideWatch)
Players.PlayerRemoving:Connect(_S._noCollideUntrack)

RunService.Stepped:Connect(function()
    for _, entry in pairs(_S._noCollide) do
        local parts = entry.parts
        local i = 1
        while i <= #parts do
            local part = parts[i]
            if part.Parent then
                if part.CanCollide then part.CanCollide = false end
                i = i + 1
            else
                parts[i] = parts[#parts]
                parts[#parts] = nil
            end
        end
    end
end)

-- =============== FIXED STEAL ===============
_S.fixedStealEnabled = false
_S.fixedStealConn = nil
_S.FIXED_STEAL_POINTS = { Vector3.new(-483.20, -5.29, 22.64), Vector3.new(-482.88, -5.22, 97.96) }
_S.FIXED_STEAL_MIN_PCT = 0.60
_S.FIXED_STEAL_PULL_DIST = 6.0
_S.fixedStealStopPercent = 97
_S.fixedStealWasInRange = false
_S.FIXED_STEAL_SPEED_WINDOW = 0.10
_S.FIXED_STEAL_PULL_DELAY = 0.05

_S.fixedStealGetProgress = function()
    if _S.progressFill then
        local s = _S.progressFill.Size
        if s and s.X and s.X.Scale then return s.X.Scale end
    end
    return 0
end

_S.fixedStealNearestPoint = function(pos)
    local best, bestD = nil, math.huge
    for _, p in ipairs(_S.FIXED_STEAL_POINTS) do
        local d = (pos - p).Magnitude
        if d < bestD then bestD = d; best = p end
    end
    return best, bestD
end

_S.fixedStealIsCarrying = function()
    local char = LP.Character; if not char then return false end
    local hum = char:FindFirstChildOfClass("Humanoid"); if not hum then return false end
    return hum.WalkSpeed < 25
end

-- Trava de movimento do usuario SOMENTE para fixar (depois volta ao normal)
_S.FIXED_STEAL_LOCK_LEAD = 0.01        -- trava 0.01s ANTES de fixar
_S.FIXED_STEAL_RELEASE_AFTER = 0.02    -- solta 0.02s DEPOIS de fixado
_S.FIXED_STEAL_LOCK_TIMEOUT = 1.0      -- seguranca: nunca fica travado alem disso
_S.fixedStealMoveLock = false
_S.fixedStealState = "idle"            -- idle | arming | pinned | done
_S._fixedStealToken = 0
_S._fixedStealLockSince = 0
_S._fixedStealLockedRoot = nil
_S._fixedStealPrevAnchored = false

-- A trava usa Anchored no HumanoidRootPart (e nao desativa os controles), entao
-- se o usuario continuar segurando a tecla, ele segue andando assim que soltar.
_S.fixedStealLockMovement = function()
    if _S.fixedStealMoveLock then return end
    local char = LP.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    _S.fixedStealMoveLock = true
    _S._fixedStealLockSince = tick()
    _S._fixedStealLockedRoot = hrp
    _S._fixedStealPrevAnchored = hrp.Anchored
    pcall(function() setRealVelocity(hrp, Vector3.zero) end)
    pcall(function() hrp.Anchored = true end)
    pcall(function() if _S.WH_idle then _S.WH_idle() end end)
end

_S.fixedStealUnlockMovement = function()
    if not _S.fixedStealMoveLock then return end
    _S.fixedStealMoveLock = false
    local hrp = _S._fixedStealLockedRoot
    _S._fixedStealLockedRoot = nil
    if hrp then
        pcall(function() hrp.Anchored = (_S._fixedStealPrevAnchored == true) end)
    end
end

_S.fixedStealReset = function()
    _S.fixedStealState = "idle"
    _S.fixedStealWasInRange = false
    _S._fixedStealToken = (_S._fixedStealToken or 0) + 1
    _S.fixedStealUnlockMovement()
end

_S.startFixedSteal = function()
    if _S.fixedStealConn then return end
    _S.fixedStealConn = RunService.Heartbeat:Connect(function()
        if not _S.fixedStealEnabled or not _S.isStealing then
            _S.fixedStealReset()
            return
        end
        if _S.fixedStealIsCarrying() then
            _S.fixedStealReset()
            return
        end
        local pct = _S.fixedStealGetProgress()
        local maxPct = math.clamp(_S.fixedStealStopPercent, 60, 99) / 100
        if pct < _S.FIXED_STEAL_MIN_PCT or pct > maxPct then
            _S.fixedStealReset()
            return
        end
        local char = LP.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        if not hrp then _S.fixedStealReset(); return end

        -- seguranca: se por algum motivo ficar travado demais, solta
        if _S.fixedStealMoveLock and (tick() - _S._fixedStealLockSince) > _S.FIXED_STEAL_LOCK_TIMEOUT then
            _S.fixedStealUnlockMovement()
            _S.fixedStealState = "done"
            return
        end

        local state = _S.fixedStealState
        if state == "idle" then
            local nearest, dist = _S.fixedStealNearestPoint(hrp.Position)
            if nearest and dist <= _S.FIXED_STEAL_PULL_DIST then
                _S.fixedStealState = "arming"
                _S.fixedStealWasInRange = true
                _S.fixedStealSpeedUntil = tick() + _S.FIXED_STEAL_SPEED_WINDOW

                local token = (_S._fixedStealToken or 0) + 1
                _S._fixedStealToken = token
                local targetPos = nearest
                local pinDelay = math.max(0, _S.FIXED_STEAL_PULL_DELAY)
                local lockDelay = math.max(0, pinDelay - _S.FIXED_STEAL_LOCK_LEAD)
                local function valid()
                    return _S.fixedStealEnabled and _S.isStealing and _S._fixedStealToken == token
                end

                -- 0.01s antes de fixar: bloqueia o movimento
                task.delay(lockDelay, function()
                    if valid() then _S.fixedStealLockMovement() end
                end)

                -- fixa no ponto e, 0.02s depois, devolve o movimento
                task.delay(pinDelay, function()
                    if not valid() then return end
                    _S.fixedStealLockMovement()
                    local c = LP.Character
                    local r = c and c:FindFirstChild("HumanoidRootPart")
                    if not r then return end
                    r.CFrame = CFrame.new(targetPos)
                    setRealVelocity(r, Vector3.zero)
                    r.AssemblyAngularVelocity = Vector3.zero
                    _S.fixedStealState = "pinned"
                    task.delay(_S.FIXED_STEAL_RELEASE_AFTER, function()
                        if _S._fixedStealToken ~= token then return end
                        _S.fixedStealUnlockMovement()
                        _S.fixedStealState = "done"
                    end)
                end)
            end
        elseif state == "arming" then
            local nearest, dist = _S.fixedStealNearestPoint(hrp.Position)
            if not nearest or dist > _S.FIXED_STEAL_PULL_DIST then
                _S.fixedStealReset()
            end
        end
        -- "pinned" / "done": nada a fazer ate o steal acabar (reset)
    end)
end

_S.stopFixedSteal = function()
    if _S.fixedStealConn then _S.fixedStealConn:Disconnect(); _S.fixedStealConn = nil end
    _S.fixedStealReset()
    _S.fixedStealSpeedUntil = 0
end

-- =============== AUTO LEFT / AUTO RIGHT (portado do makima) ===============
_S.AUTO_PATH = {
    L1 = Vector3.new(-476.48, -6.28, 92.73),
    L2 = Vector3.new(-483.12, -4.95, 94.80),
    L_FACE = Vector3.new(-482.25, -4.96, 92.09),
    R1 = Vector3.new(-476.16, -6.52, 25.62),
    R2 = Vector3.new(-483.06, -5.03, 25.48),
    R_FACE = Vector3.new(-482.06, -6.93, 35.47),
}
_S.autoLeftEnabled = false
_S.autoRightEnabled = false
_S.autoPathState = {
    L = { conn = nil, rsConn = nil, phase = 1, p1 = "L1", p2 = "L2", face = "L_FACE", flag = "autoLeftEnabled",  key = "autoLeft" },
    R = { conn = nil, rsConn = nil, phase = 1, p1 = "R1", p2 = "R2", face = "R_FACE", flag = "autoRightEnabled", key = "autoRight" },
}
_S.floatToggleVisual = _S.floatToggleVisual or {}

-- Auto Left/Right usa sempre a Normal Speed (NS), como no makima
_S.getAutoPathSpeed = function() return NS end

_S.autoPathVisual = function(side, on)
    local st = _S.autoPathState[side]
    local f = _S.floatToggleVisual and _S.floatToggleVisual[st.key]
    if f then pcall(f, on) end
end

_S.autoPathDir = function(fromPos, target)
    local d = Vector3.new(target.X - fromPos.X, 0, target.Z - fromPos.Z)
    local mag = d.Magnitude
    if mag < 0.05 then return nil, mag end
    return d / mag, mag
end

_S.autoPathIsRagdoll = function(hum)
    local st = hum:GetState()
    return st == Enum.HumanoidStateType.Physics
        or st == Enum.HumanoidStateType.Ragdoll
        or st == Enum.HumanoidStateType.FallingDown
end

_S.autoPathStop = function(side)
    local st = _S.autoPathState[side]
    if st.conn then st.conn:Disconnect(); st.conn = nil end
    if st.rsConn then st.rsConn:Disconnect(); st.rsConn = nil end
    st.phase = 1
    _S[st.flag] = false
    local char = LP.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        local root = char:FindFirstChild("HumanoidRootPart")
        if hum then pcall(function() hum:Move(Vector3.zero, false) end) end
        if root then
            local v = getRealVelocity(root)
            setRealVelocity(root, Vector3.new(0, v.Y, 0))
        end
    end
    _S.autoPathVisual(side, false)
end

_S.autoPathApply = function(st, hum, root)
    local P = _S.AUTO_PATH
    local pt = (st.phase == 1) and P[st.p1] or P[st.p2]
    local d = Vector3.new(pt.X - root.Position.X, 0, pt.Z - root.Position.Z)
    if d.Magnitude > 0.05 then
        local mv = d.Unit
        local spd = _S.getAutoPathSpeed()
        pcall(function() hum:Move(mv, false) end)
        local v = getRealVelocity(root)
        setRealVelocity(root, Vector3.new(mv.X * spd, v.Y, mv.Z * spd))
    end
end

_S.autoPathStart = function(side)
    local other = (side == "L") and "R" or "L"
    local st = _S.autoPathState[side]
    if _S[_S.autoPathState[other].flag] then _S.autoPathStop(other) end

    -- desliga o auto bat
    if _S.autoBatEnabled then
        pcall(_S.disableAutoBat)
        if _S.autoBatSetVisual then pcall(_S.autoBatSetVisual, false) end
    end

    if st.conn then st.conn:Disconnect(); st.conn = nil end
    if st.rsConn then st.rsConn:Disconnect(); st.rsConn = nil end
    _S[st.flag] = true
    st.phase = 1
    _S.autoPathVisual(side, true)

    st.conn = RunService.Heartbeat:Connect(function()
        if not _S[st.flag] then return end
        local char = LP.Character
        if not char then return end
        local root = char:FindFirstChild("HumanoidRootPart")
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not root or not hum or hum.Health <= 0 then return end
        if _S.autoPathIsRagdoll(hum) then return end

        local P = _S.AUTO_PATH
        local target = (st.phase == 1) and P[st.p1] or P[st.p2]
        local tgt = Vector3.new(target.X, root.Position.Y, target.Z)
        local mv, dist = _S.autoPathDir(root.Position, tgt)
        if st.phase == 1 then
            if dist < 1.5 then st.phase = 2 end
        elseif st.phase == 2 then
            if dist < 1.5 then
                _S.autoPathStop(side)
                local facePos = Vector3.new(P[st.face].X, root.Position.Y, P[st.face].Z)
                if (facePos - root.Position).Magnitude > 0.05 then
                    root.CFrame = CFrame.new(root.Position, facePos)
                end
                return
            end
        end
        _S.autoPathApply(st, hum, root)
    end)

    -- reaplica a cada frame para a fisica nao cancelar o movimento
    st.rsConn = RunService.RenderStepped:Connect(function()
        if not _S[st.flag] then return end
        local char = LP.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if not root or not hum or hum.Health <= 0 then return end
        if _S.autoPathIsRagdoll(hum) then return end
        _S.autoPathApply(st, hum, root)
    end)
end

_S.toggleAutoPath = function(side)
    local st = _S.autoPathState[side]
    if _S[st.flag] then _S.autoPathStop(side) else _S.autoPathStart(side) end
    markConfigDirty()
end

LP.CharacterAdded:Connect(function()
    if _S.autoLeftEnabled then _S.autoPathStop("L") end
    if _S.autoRightEnabled then _S.autoPathStop("R") end
end)

-- =============== UNWALK ===============
_S.unwalkLoopConnection = nil

_S.killAllAnimations = function(char)
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid"); if not hum then return end
    local animator = hum:FindFirstChildOfClass("Animator")
    if animator then
        for _, track in pairs(animator:GetPlayingAnimationTracks()) do pcall(function() track:Stop() end) end
    end
    local animate = char:FindFirstChild("Animate")
    if animate and animate:IsA("LocalScript") then animate.Disabled = true end
    if hum and hum:GetState() ~= Enum.HumanoidStateType.Running then pcall(function() hum:ChangeState(Enum.HumanoidStateType.Running) end) end
end

_S.restoreAnimations = function(char)
    if not char then return end
    local animate = char:FindFirstChild("Animate")
    if animate and animate:IsA("LocalScript") then animate.Disabled = false end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum then task.wait(); pcall(function() hum:ChangeState(Enum.HumanoidStateType.GettingUp) end) end
end

_S.startUnwalkLoop = function()
    if _S.unwalkLoopConnection then return end
    _S.unwalkLoopConnection = RunService.Heartbeat:Connect(function()
        if not _S.unwalkEnabled then return end
        local char = LP.Character; if not char then return end
        local hum = char:FindFirstChildOfClass("Humanoid"); if not hum then return end
        local hasAnim = false
        local animator = hum:FindFirstChildOfClass("Animator")
        if animator then
            local tracks = animator:GetPlayingAnimationTracks()
            if #tracks > 0 then hasAnim = true; for _, t in pairs(tracks) do pcall(function() t:Stop() end) end end
        end
        local animate = char:FindFirstChild("Animate")
        if animate and animate:IsA("LocalScript") and not animate.Disabled then animate.Disabled = true; hasAnim = true end
        if hasAnim then pcall(function() hum:ChangeState(Enum.HumanoidStateType.Running) end) end
    end)
end

_S.stopUnwalkLoop = function()
    if _S.unwalkLoopConnection then _S.unwalkLoopConnection:Disconnect(); _S.unwalkLoopConnection = nil end
    local char = LP.Character; if char then _S.restoreAnimations(char) end
end

_S.startUnwalk = function()
    if _S.unwalkEnabled then return end
    _S.unwalkEnabled = true
    local char = LP.Character; if char then _S.killAllAnimations(char) end
    _S.startUnwalkLoop()
end

_S.stopUnwalk = function()
    if not _S.unwalkEnabled then return end
    _S.unwalkEnabled = false
    _S.stopUnwalkLoop()
    local char = LP.Character; if char then _S.restoreAnimations(char) end
end

-- =============== ESP ===============
_S.removeEspForPlayer = function(p)
    if _S.espObjects[p] then
        pcall(function() if _S.espObjects[p].highlight and _S.espObjects[p].highlight.Parent then _S.espObjects[p].highlight:Destroy() end end)
        _S.espObjects[p] = nil
    end
    if _S.espLines[p] then
        pcall(function() if _S.espLines[p] and _S.espLines[p].Parent then _S.espLines[p]:Destroy() end end)
        _S.espLines[p] = nil
    end
end

_S.createEspForPlayer = function(p)
    if p == LP then return end
    _S.removeEspForPlayer(p)
    local char = p.Character; if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart"); if not hrp then return end
    local hl = Instance.new("Highlight")
    hl.Name = "MAKIMAESP_HL"; hl.Adornee = char
    hl.FillColor = Color3.fromRGB(200, 200, 200); hl.FillTransparency = 0.93
    hl.OutlineColor = Color3.fromRGB(220, 220, 220); hl.OutlineTransparency = 0.2
    hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop; hl.Parent = workspace
    local beam = Instance.new("Beam")
    beam.Name = "MAKIMAESP_Beam"; beam.Color = ColorSequence.new(_S.hubColor)
    beam.Width0 = 0.15; beam.Width1 = 0.15; beam.FaceCamera = true; beam.Enabled = true; beam.Parent = workspace
    local attachment0 = Instance.new("Attachment", workspace.Terrain)
    attachment0.Name = "MAKIMAESP_Att0_" .. p.UserId
    local attachment1 = Instance.new("Attachment", workspace.Terrain)
    attachment1.Name = "MAKIMAESP_Att1_" .. p.UserId
    beam.Attachment0 = attachment0; beam.Attachment1 = attachment1
    _S.espObjects[p] = { highlight = hl, char = char, att0 = attachment0, att1 = attachment1 }
    _S.espLines[p] = beam
end

_S.updateEspLinesInternal = function()
    if not _S.espEnabled then return end
    local myChar = LP.Character; if not myChar then return end
    local myTorso = myChar:FindFirstChild("UpperTorso") or myChar:FindFirstChild("Torso"); if not myTorso then return end
    for p, data in pairs(_S.espObjects) do
        if data.char and data.char.Parent then
            local enemyTorso = data.char:FindFirstChild("UpperTorso") or data.char:FindFirstChild("Torso")
            if enemyTorso and data.att0 and data.att1 then
                data.att0.WorldPosition = myTorso.Position
                data.att1.WorldPosition = enemyTorso.Position
                if _S.espLines[p] and _S.espLines[p]:IsA("Beam") then _S.espLines[p].Color = ColorSequence.new(_S.hubColor) end
            end
        end
    end
end

_S.startEsp = function()
    if _S.espConn then return end
    for _, p in ipairs(Players:GetPlayers()) do if p ~= LP then _S.createEspForPlayer(p) end end
    _S.espConn = RunService.Heartbeat:Connect(function()
        if not _S.espEnabled then return end
        for p, data in pairs(_S.espObjects) do
            if not p or not p.Parent then _S.removeEspForPlayer(p); continue end
            if p.Character ~= data.char then _S.removeEspForPlayer(p); _S.createEspForPlayer(p); continue end
        end
        _S.updateEspLinesInternal()
    end)
end

_S.stopEsp = function()
    if _S.espConn then _S.espConn:Disconnect(); _S.espConn = nil end
    for p in pairs(_S.espObjects) do _S.removeEspForPlayer(p) end
    _S.espObjects = {}; _S.espLines = {}
end

Players.PlayerAdded:Connect(function(p)
    if _S.espEnabled then
        p.CharacterAdded:Connect(function() task.wait(0.5); if _S.espEnabled then _S.createEspForPlayer(p) end end)
    end
end)
Players.PlayerRemoving:Connect(function(p) _S.removeEspForPlayer(p) end)

-- =============== MEDUSA COUNTER ===============
_S.MedusaCounter = { enabled=false, cooldown=8, checkTransparency=0.9, debounce=false, lastUsed=0, anchorConnections={}, heartbeatConn=nil }

_S.MC_findMedusa = function()
    local char = LP.Character; if not char then return nil end
    for _, tool in ipairs(char:GetChildren()) do
        if tool:IsA("Tool") then
            local n = tool.Name:lower()
            if n:find("medusa") or n:find("head") or n:find("stone") then return tool end
        end
    end
    local bp = LP:FindFirstChild("Backpack")
    if bp then
        for _, tool in ipairs(bp:GetChildren()) do
            if tool:IsA("Tool") then
                local n = tool.Name:lower()
                if n:find("medusa") or n:find("head") or n:find("stone") then return tool end
            end
        end
    end
    return nil
end

_S.MC_useCounter = function()
    if _S.MedusaCounter.debounce then return end
    if (tick() - _S.MedusaCounter.lastUsed) < _S.MedusaCounter.cooldown then return end
    local char = LP.Character; if not char then return end
    _S.MedusaCounter.debounce = true
    local medusa = _S.MC_findMedusa()
    if not medusa then _S.MedusaCounter.debounce = false; return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if medusa.Parent ~= char and hum then pcall(function() hum:EquipTool(medusa) end) end
    pcall(function() medusa:Activate() end)
    pcall(function()
        local rem = medusa:FindFirstChildWhichIsA("RemoteEvent", true)
        if rem then rem:FireServer() end
    end)
    _S.MedusaCounter.lastUsed = tick()
    task.defer(function() _S.MedusaCounter.debounce = false end)
end

_S.MC_onAnchorChanged = function(part)
    return part:GetPropertyChangedSignal("Anchored"):Connect(function()
        if not _S.MedusaCounter.enabled then return end
        if part.Anchored and (part.Transparency >= _S.MedusaCounter.checkTransparency or part.LocalTransparencyModifier >= _S.MedusaCounter.checkTransparency) then _S.MC_useCounter() end
    end)
end

_S.MC_setup = function(char)
    for _, c in pairs(_S.MedusaCounter.anchorConnections) do pcall(function() c:Disconnect() end) end
    _S.MedusaCounter.anchorConnections = {}
    if not char then return end
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") then table.insert(_S.MedusaCounter.anchorConnections, _S.MC_onAnchorChanged(part)) end
    end
    table.insert(_S.MedusaCounter.anchorConnections, char.DescendantAdded:Connect(function(part)
        if part:IsA("BasePart") then table.insert(_S.MedusaCounter.anchorConnections, _S.MC_onAnchorChanged(part)) end
    end))
    if _S.MedusaCounter.heartbeatConn then _S.MedusaCounter.heartbeatConn:Disconnect() end
    _S.MedusaCounter.heartbeatConn = RunService.Heartbeat:Connect(function()
        if not _S.MedusaCounter.enabled or _S.MedusaCounter.debounce then return end
        if not char or not char.Parent then return end
        for _, part in ipairs(char:GetChildren()) do
            if part:IsA("BasePart") and part.Anchored then
                if part.Transparency >= _S.MedusaCounter.checkTransparency or part.LocalTransparencyModifier >= _S.MedusaCounter.checkTransparency or part.Name == "HumanoidRootPart" then
                    _S.MC_useCounter(); return
                end
            end
        end
    end)
end

_S.MC_stop = function()
    for _, c in pairs(_S.MedusaCounter.anchorConnections) do pcall(function() c:Disconnect() end) end
    _S.MedusaCounter.anchorConnections = {}
    if _S.MedusaCounter.heartbeatConn then _S.MedusaCounter.heartbeatConn:Disconnect(); _S.MedusaCounter.heartbeatConn = nil end
end

LP.CharacterAdded:Connect(function(char) task.wait(0.5); if _S.MedusaCounter.enabled then _S.MC_setup(char) end end)

_S.setupMedusa = function(char) _S.MedusaCounter.enabled = true; _S.MC_setup(char or LP.Character) end
_S.stopMedusaCounter = function() _S.MedusaCounter.enabled = false; _S.MC_stop() end

-- =============== AUTO MEDUSE ===============
_S.AM_findMedusaInHand = function()
    local char = LP.Character
    if not char then return nil end
    for _, tool in ipairs(char:GetChildren()) do
        if tool:IsA("Tool") then
            local n = tool.Name:lower()
            if n:find("medusa") or n:find("head") or n:find("stone") then
                return tool
            end
        end
    end
    return nil
end

_S.AM_getNearestEnemyDistance = function()
    local char = LP.Character
    if not char then return math.huge end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return math.huge end
    local minDist = math.huge
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP and plr.Character then
            local tHum = plr.Character:FindFirstChildOfClass("Humanoid")
            if tHum and tHum.Health > 0 then
                local tHrp = plr.Character:FindFirstChild("HumanoidRootPart")
                if tHrp then
                    local d = (hrp.Position - tHrp.Position).Magnitude
                    if d < minDist then minDist = d end
                end
            end
        end
    end
    return minDist
end

_S.AM_activate = function(medusa)
    pcall(function() medusa:Activate() end)
    pcall(function()
        local rem = medusa:FindFirstChildWhichIsA("RemoteEvent", true)
        if rem then rem:FireServer() end
    end)
end

_S.startAutoMeduse = function()
    if _S.autoMeduseConn then return end
    _S.autoMeduseConn = RunService.Heartbeat:Connect(function()
        if not _S.autoMeduseEnabled then return end
        if _S.autoMeduseDebounce then return end
        if _S._medusaTempHolding then return end
        local medusa = _S.AM_findMedusaInHand()
        if not medusa then return end
        local dist = _S.AM_getNearestEnemyDistance()
        if dist <= _S.autoMeduseRadius then
            _S.autoMeduseDebounce = true
            _S.AM_activate(medusa)
            task.delay(_S.autoMeduseCooldown, function() _S.autoMeduseDebounce = false end)
        end
    end)
end

_S.stopAutoMeduse = function()
    if _S.autoMeduseConn then _S.autoMeduseConn:Disconnect(); _S.autoMeduseConn = nil end
    _S.autoMeduseDebounce = false
end

-- =============== RESET AFTER MEDUSA ===============
_S.setResetAfterMedusaVisual = nil
_S.resetAfterMedusaEnabled = false
_S.RESET_AFTER_MEDUSA_DELAY = 1.5
_S.RESET_AFTER_MEDUSA_DEBOUNCE = 1.2
_S.resetAfterMedusaConn = nil
_S._ramPendingReset = false
_S._ramLastFireAt = 0

_S._ramIsFrozenByMedusa = function()
    local char = LP.Character
    if not char then return false end
    local count = 0
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") and part.Anchored then
            if part.Transparency >= 0.9 or part.LocalTransparencyModifier >= 0.9 then
                count = count + 1
                if count >= 2 then return true end
            end
        end
    end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if hrp and hrp.Anchored
        and (hrp.Transparency >= 0.9 or hrp.LocalTransparencyModifier >= 0.9) then
        return true
    end
    return false
end

_S._ramUnanchor = function()
    local char = LP.Character
    if not char then return end
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") and part.Anchored then
            pcall(function() part.Anchored = false end)
        end
    end
end

_S._ramTryFire = function()
    if not _S.resetAfterMedusaEnabled then return end
    if _S._ramPendingReset then return end
    if (tick() - _S._ramLastFireAt) < _S.RESET_AFTER_MEDUSA_DEBOUNCE then return end
    _S._ramPendingReset = true
    _S._ramLastFireAt = tick()
    task.delay(_S.RESET_AFTER_MEDUSA_DELAY, function()
        if not _S.resetAfterMedusaEnabled then _S._ramPendingReset = false; return end
        _S._ramUnanchor()
        task.wait(0.05)
        triggerInstaReset()
        task.wait(0.6)
        _S._ramPendingReset = false
    end)
end

_S.startResetAfterMedusa = function()
    if _S.resetAfterMedusaConn then return end
    _S.resetAfterMedusaConn = RunService.Heartbeat:Connect(function()
        if not _S.resetAfterMedusaEnabled then return end
        if _S._ramIsFrozenByMedusa() then
            _S._ramTryFire()
        end
    end)
end

_S.stopResetAfterMedusa = function()
    if _S.resetAfterMedusaConn then _S.resetAfterMedusaConn:Disconnect(); _S.resetAfterMedusaConn = nil end
    _S._ramPendingReset = false
end

-- =============== FOV 120 ===============
_S.enableFOV120 = function()
    _S.fov120Enabled = true
    local cam = workspace.CurrentCamera; if cam then cam.FieldOfView = _S.FOV_TARGET end
    if _S.fov120Conn then _S.fov120Conn:Disconnect() end
    _S.fov120Conn = RunService.RenderStepped:Connect(function()
        if not _S.fov120Enabled then _S.fov120Conn:Disconnect(); _S.fov120Conn = nil; return end
        local c = workspace.CurrentCamera
        if c and c.FieldOfView ~= _S.FOV_TARGET then c.FieldOfView = _S.FOV_TARGET end
    end)
end

_S.disableFOV120 = function()
    _S.fov120Enabled = false
    if _S.fov120Conn then _S.fov120Conn:Disconnect(); _S.fov120Conn = nil end
    local cam = workspace.CurrentCamera; if cam then cam.FieldOfView = _S.defaultFOV end
end

-- =============== NIGHT MODE ===============
_S.origLighting = {
    Ambient=Lighting.Ambient, Brightness=Lighting.Brightness, ClockTime=Lighting.ClockTime,
    FogColor=Lighting.FogColor, FogEnd=Lighting.FogEnd, GlobalShadows=Lighting.GlobalShadows,
    EnvironmentDiffuseScale=Lighting.EnvironmentDiffuseScale, EnvironmentSpecularScale=Lighting.EnvironmentSpecularScale,
}

_S.clearColorCorr = function()
    if _S.activeColorCorr then pcall(function() _S.activeColorCorr:Destroy() end); _S.activeColorCorr = nil end
end

_S.restoreLighting = function()
    _S.clearColorCorr()
    pcall(function()
        Lighting.Ambient = _S.origLighting.Ambient
        Lighting.Brightness = _S.origLighting.Brightness
        Lighting.ClockTime = _S.origLighting.ClockTime
        Lighting.FogColor = _S.origLighting.FogColor
        Lighting.FogEnd = _S.origLighting.FogEnd
        Lighting.GlobalShadows = _S.origLighting.GlobalShadows
        Lighting.EnvironmentDiffuseScale = _S.origLighting.EnvironmentDiffuseScale
        Lighting.EnvironmentSpecularScale = _S.origLighting.EnvironmentSpecularScale
    end)
end

-- Skyboxes customizados por asset ID (Sky object do Roblox)
_S.CUSTOM_SKIES = {
    { key = "sky1",  label = "V1 Custom",        id = "rbxassetid://110290405998332"  },
    { key = "sky2",  label = "V2 Custom",        id = "rbxassetid://111080263497388"  },
    { key = "sky3",  label = "V3 Kota",          id = "rbxassetid://128763770105019"  },
    { key = "sky4",  label = "V4 Sky 1",         id = "rbxassetid://93763227842651"   },
    { key = "sky5",  label = "V5 Space",         id = "rbxassetid://11675661848"      },
    { key = "sky6",  label = "V6 Night FX",      id = "rbxassetid://4951222008"       },
    { key = "sky7",  label = "V7 Galaxy",        id = "rbxassetid://18618101697"      },
    { key = "sky8",  label = "V8 Anime Blue",    id = "rbxassetid://82390108122526"   },
}
_S.customSkyObj = nil  -- instancia Sky atual

-- =============== FLOOR TEXTURES ===============
_S.FLOOR_TEXTURES = {
    { key = "ftex1",  label = "Metal",   id = "rbxassetid://8767499996"    },
    { key = "ftex2",  label = "Adm",     id = "rbxassetid://9502409265"    },
    { key = "ftex3",  label = "Madeira", id = "rbxassetid://132755306087104" },
    { key = "ftex4",  label = "Cizen",   id = "rbxassetid://6970293031"    },
    { key = "ftex5",  label = "Fred",    id = "rbxassetid://79363063836576" },
    { key = "ftex6",  label = "Old",     id = "rbxassetid://9502407991"    },
    { key = "ftex7",  label = "Vo",      id = "rbxassetid://98433841068323" },
    { key = "ftex8",  label = "Areia",   id = "rbxassetid://2385544052"    },
    { key = "ftex9",  label = "Mats",    id = "rbxassetid://6052880791"    },
    { key = "ftex10", label = "Lua",     id = "rbxassetid://2344453892"    },
}

local function _getFloorTexEntry(key)
    for _, e in ipairs(_S.FLOOR_TEXTURES) do
        if e.key == key then return e end
    end
    return nil
end

_S.applyFloorTexture = function(key)
    -- remove texturas antigas
    for part, texObj in pairs(_S._floorTexObjs) do
        pcall(function() if texObj and texObj.Parent then texObj:Destroy() end end)
    end
    _S._floorTexObjs = {}

    local entry = _getFloorTexEntry(key)
    if not entry then
        _S.floorTextureActive = false
        _S.floorTextureKey = nil
        return
    end

    _S.floorTextureKey = key
    _S.floorTextureActive = true

    -- aplica em todas as pecas do chao ja mapeadas
    for part, _ in pairs(_S._floorOrigTransp) do
        pcall(function()
            if part and part.Parent then
                local t = Instance.new("Texture")
                t.Texture = entry.id
                t.Face = Enum.NormalId.Top
                t.StudsPerTileU = 4
                t.StudsPerTileV = 4
                t.Parent = part
                _S._floorTexObjs[part] = t
            end
        end)
    end
end

_S.removeFloorTexture = function()
    for part, texObj in pairs(_S._floorTexObjs) do
        pcall(function() if texObj and texObj.Parent then texObj:Destroy() end end)
    end
    _S._floorTexObjs = {}
    _S.floorTextureActive = false
    _S.floorTextureKey = nil
end

-- =============== MAP WALLS / FLOOR TRANSPARENT ===============
-- Bounds exatos do mapa (do RADAR.exe)
local _MAP_MIN_X = -536.2
local _MAP_MAX_X = -421.6
local _MAP_MIN_Z = -74.1
local _MAP_MAX_Z = 194.1
local _MAP_BORDER_MARGIN = 20  -- studs para dentro da borda

-- Retorna true se a parte esta FORA da area interna do mapa
local function _isOutsideMap(part)
    local pos = part.Position
    local innerMinX = _MAP_MIN_X + _MAP_BORDER_MARGIN
    local innerMaxX = _MAP_MAX_X - _MAP_BORDER_MARGIN
    local innerMinZ = _MAP_MIN_Z + _MAP_BORDER_MARGIN
    local innerMaxZ = _MAP_MAX_Z - _MAP_BORDER_MARGIN
    return pos.X < innerMinX or pos.X > innerMaxX or pos.Z < innerMinZ or pos.Z > innerMaxZ
end

-- Retorna true se a parte e uma parede de borda (anchored, grande, fora do limite interno)
local function _isBorderWall(part)
    if not part:IsA("BasePart") then return false end
    if not part.Anchored then return false end
    if part:IsA("Terrain") then return false end
    local sz = part.Size
    local isLarge = sz.X >= 15 or sz.Y >= 15 or sz.Z >= 15
    if not isLarge then return false end
    return _isOutsideMap(part)
end

-- Nivel Y do chao do mapa
local _FLOOR_Y_TOP = -13.0  -- limite: so abaixo daqui e chao (+4 studs de zona opaca)

-- Retorna true se a parte e chao (centro Y abaixo de -9.0)
local function _isFloor(part)
    if not part:IsA("BasePart") then return false end
    if not part.Anchored then return false end
    if part:IsA("Terrain") then return false end
    local posY = part.Position.Y
    if posY >= _FLOOR_Y_TOP then return false end
    local sz = part.Size
    return sz.X >= 5 and sz.Z >= 5
end

_S.hideMapWalls = function()
    _S._wallOrigTransp = {}
    for _, obj in ipairs(workspace:GetDescendants()) do
        if _isBorderWall(obj) then
            _S._wallOrigTransp[obj] = obj.LocalTransparencyModifier
            pcall(function() obj.LocalTransparencyModifier = 1 end)
        end
    end
    _S.mapWallsHidden = true
end

_S.restoreMapWalls = function()
    for part, orig in pairs(_S._wallOrigTransp) do
        pcall(function()
            if part and part.Parent then part.LocalTransparencyModifier = orig end
        end)
    end
    _S._wallOrigTransp = {}
    _S.mapWallsHidden = false
end

-- _floorOrigTransp[part] = { transp = origTransparency, color = origColor }
_S.floorColor = nil  -- nil = nao muda cor; Color3 = aplica cor customizada

-- [FIX PISCAR] reaplica LocalTransparencyModifier/cor em loop leve para evitar flash ao bater
_S._floorReapplyConn = nil
local _floorReapplyTick = 0

local function _startFloorReapply()
    if _S._floorReapplyConn then return end
    _floorReapplyTick = 0
    _S._floorReapplyConn = RunService.Heartbeat:Connect(function()
        if not _S.floorHidden then return end
        _floorReapplyTick = _floorReapplyTick + 1
        if _floorReapplyTick < 10 then return end  -- ~6x/s, leve
        _floorReapplyTick = 0
        local tv = _S.floorTranspPct / 100
        for part, orig in pairs(_S._floorOrigTransp) do
            pcall(function()
                if part and part.Parent then
                    part.LocalTransparencyModifier = tv
                    if _S.floorColorEnabled and _S.floorColor then
                        part.Color = _S.floorColor
                    elseif orig and orig.color then
                        part.Color = orig.color
                    end
                end
            end)
        end
    end)
end

local function _stopFloorReapply()
    if _S._floorReapplyConn then
        _S._floorReapplyConn:Disconnect()
        _S._floorReapplyConn = nil
    end
end

_S.applyFloorTransp = function()
    _S._floorOrigTransp = {}
    local transpVal = math.clamp(_S.floorTranspPct / 100, 0, 1)
    for _, obj in ipairs(workspace:GetDescendants()) do
        if _isFloor(obj) then
            _S._floorOrigTransp[obj] = { transp = obj.Transparency, color = obj.Color }
            pcall(function()
                obj.LocalTransparencyModifier = transpVal
                if _S.floorColorEnabled and _S.floorColor then obj.Color = _S.floorColor end
            end)
        end
    end
    _S.floorHidden = true
    _startFloorReapply()  -- [FIX] mantem chao transparente mesmo apos efeitos de bat
end

_S.restoreFloor = function()
    _stopFloorReapply()   -- [FIX] para o loop antes de restaurar
    for part, orig in pairs(_S._floorOrigTransp) do
        pcall(function()
            if part and part.Parent then
                part.LocalTransparencyModifier = 0
                part.Color = orig.color
            end
        end)
    end
    _S._floorOrigTransp = {}
    _S.floorHidden = false
end

_S.updateFloorTransp = function(pct)
    _S.floorTranspPct = math.clamp(pct, 0, 100)
    if _S.floorHidden then
        local transpVal = _S.floorTranspPct / 100
        for part, _ in pairs(_S._floorOrigTransp) do
            pcall(function()
                if part and part.Parent then
                    part.LocalTransparencyModifier = transpVal
                end
            end)
        end
    end
end

_S.updateFloorColor = function(color)
    _S.floorColor = color
    if _S.floorHidden then
        for part, orig in pairs(_S._floorOrigTransp) do
            pcall(function()
                if part and part.Parent then
                    if _S.floorColorEnabled and color then
                        part.Color = color
                    else
                        part.Color = orig and orig.color or part.Color
                    end
                end
            end)
        end
    end
end

-- Liga/desliga a aplicacao da cor customizada ao chao
_S.setFloorColorEnabled = function(on)
    _S.floorColorEnabled = on
    if _S.floorHidden then
        for part, orig in pairs(_S._floorOrigTransp) do
            pcall(function()
                if part and part.Parent then
                    if on and _S.floorColor then
                        part.Color = _S.floorColor
                    else
                        part.Color = orig and orig.color or part.Color
                    end
                end
            end)
        end
    end
end
-- ═══════════════════════════════════════════════════

-- Remove efeitos de sol/neblina do Lighting que atrapalham o sky customizado
local _S_savedSunRays = nil
local _S_savedAtmosphere = nil
local function removeSunEffects()
    -- Esconde SunRaysEffect (sol visivel)
    for _, ch in ipairs(Lighting:GetChildren()) do
        if ch:IsA("SunRaysEffect") then
            _S_savedSunRays = _S_savedSunRays or {}
            if _S_savedSunRays[ch] == nil then _S_savedSunRays[ch] = ch.Enabled end
            ch.Enabled = false
        end
        if ch:IsA("Atmosphere") then
            _S_savedAtmosphere = _S_savedAtmosphere or {}
            if _S_savedAtmosphere[ch] == nil then _S_savedAtmosphere[ch] = ch.Density end
            ch.Density = 0  -- remove névoa atmosférica que escurece
        end
    end
end
local function restoreSunEffects()
    if _S_savedSunRays then
        for ch, v in pairs(_S_savedSunRays) do
            pcall(function() if ch and ch.Parent then ch.Enabled = v end end)
        end
        _S_savedSunRays = nil
    end
    if _S_savedAtmosphere then
        for ch, v in pairs(_S_savedAtmosphere) do
            pcall(function() if ch and ch.Parent then ch.Density = v end end)
        end
        _S_savedAtmosphere = nil
    end
end

-- [FIX CEU] o ceu do jogo continuava aparecendo porque o Sky original nunca
-- era removido: adicionar outro Sky nao substitui o que ja esta no Lighting.
-- Aqui o Sky original e guardado (Parent = nil, sem destruir) e devolvido
-- quando o Custom Sky desliga. Um vigia reaplica caso o jogo recoloque o ceu.
_S._savedOrigSkies = {}
_S._skyGuardRunning = false

local function _hideOrigSkies()
    for _, ch in ipairs(Lighting:GetChildren()) do
        if ch:IsA("Sky") and ch.Name ~= "MAKIMA_CustomSky" then
            table.insert(_S._savedOrigSkies, ch)
            pcall(function() ch.Parent = nil end)
        end
    end
end

local function _restoreOrigSkies()
    for _, sky in ipairs(_S._savedOrigSkies) do
        pcall(function() if sky then sky.Parent = Lighting end end)
    end
    _S._savedOrigSkies = {}
end

local function _destroyCustomSkyOnly()
    if _S.customSkyObj and _S.customSkyObj.Parent then
        pcall(function() _S.customSkyObj:Destroy() end)
    end
    _S.customSkyObj = nil
    for _, ch in ipairs(Lighting:GetChildren()) do
        if ch:IsA("Sky") and ch.Name == "MAKIMA_CustomSky" then
            pcall(function() ch:Destroy() end)
        end
    end
end

local function _startSkyGuard()
    if _S._skyGuardRunning then return end
    _S._skyGuardRunning = true
    task.spawn(function()
        while _S.customSkyObj do
            task.wait(1)
            if not _S.customSkyObj then break end
            -- jogo recolocou o ceu dele: esconde de novo
            _hideOrigSkies()
            -- se o nosso sumiu, reaplica a versao selecionada
            local found = false
            for _, ch in ipairs(Lighting:GetChildren()) do
                if ch:IsA("Sky") and ch.Name == "MAKIMA_CustomSky" then found = true break end
            end
            if not found and _S.skySelected then
                pcall(function() _S.setCustomSkyByKey(_S.skySelected) end)
            end
        end
        _S._skyGuardRunning = false
    end)
end

-- [FIX NOITE] o jogo tem ciclo dia/noite no servidor: o ClockTime volta
-- para a noite sozinho, e o ceu customizado escurece junto. Enquanto um
-- ceu customizado estiver ativo, o horario e travado em 14h (dia).
_S._dayLockConn = nil
local function _startDayLock()
    if _S._dayLockConn then return end
    local tick = 0
    _S._dayLockConn = RunService.Heartbeat:Connect(function()
        if not _S.customSkyObj then return end
        -- Night Mode tem prioridade: nao trava o dia se ele estiver ativo
        if not (_S.activeSky and _S.activeSky:find("sky")) then return end
        tick = tick + 1
        if tick < 6 then return end
        tick = 0
        if Lighting.ClockTime < 13.9 or Lighting.ClockTime > 14.1 then
            pcall(function() Lighting.ClockTime = 14 end)
        end
    end)
end
local function _stopDayLock()
    if _S._dayLockConn then _S._dayLockConn:Disconnect(); _S._dayLockConn = nil end
end

local function removeCustomSky()
    _destroyCustomSkyOnly()
    _restoreOrigSkies()
    restoreSunEffects()
    _stopDayLock()
    pcall(function() Lighting.ClockTime = _S.origLighting.ClockTime end)
end

local function applyCustomSky(assetId)
    _destroyCustomSkyOnly()
    _hideOrigSkies()
    removeSunEffects()
    local ok, objs = pcall(function() return game:GetObjects(assetId) end)
    if ok and objs and objs[1] and objs[1]:IsA("Sky") then
        local sky = objs[1]
        sky.Name = "MAKIMA_CustomSky"
        sky.Parent = Lighting
        _S.customSkyObj = sky
        _startSkyGuard()
        pcall(function() Lighting.ClockTime = 14 end)
        _startDayLock()
        return true
    end
    -- fallback: cria Sky e aplica as 6 faces da textura
    local sky = Instance.new("Sky")
    sky.Name = "MAKIMA_CustomSky"
    sky.SkyboxBk = assetId; sky.SkyboxDn = assetId
    sky.SkyboxFt = assetId; sky.SkyboxLf = assetId
    sky.SkyboxRt = assetId; sky.SkyboxUp = assetId
    sky.Parent = Lighting
    _S.customSkyObj = sky
    _startSkyGuard()
    pcall(function() Lighting.ClockTime = 14 end)
    _startDayLock()
    return true
end

_S.setCustomSkyByKey = function(key)
    if key == nil or key == "none" then
        removeCustomSky()
        -- se havia um sky de lighting mode ativo, mantem; senao restaura
        if _S.activeSky and not _S.activeSky:find("sky") then
            -- mantém o modo de iluminacao atual
        else
            _S.activeSky = nil
        end
        if _S.setSkyPickerLabel then _S.setSkyPickerLabel("OFF") end
        markConfigDirty(); return
    end
    for _, entry in ipairs(_S.CUSTOM_SKIES) do
        if entry.key == key then
            applyCustomSky(entry.id)
            _S.activeSky = key
            if _S.setSkyPickerLabel then _S.setSkyPickerLabel(entry.label) end
            markConfigDirty(); return
        end
    end
end

_S.applySky = function(kind)
    if kind == nil or kind == "none" then _S.restoreLighting(); removeCustomSky(); _S.activeSky = nil; return end
    -- verifica se e uma key de skybox customizado
    for _, entry in ipairs(_S.CUSTOM_SKIES) do
        if entry.key == kind then _S.setCustomSkyByKey(kind); return end
    end
    _S.clearColorCorr()
    local cc = Instance.new("ColorCorrectionEffect"); cc.Parent = Lighting; _S.activeColorCorr = cc; _S.activeSky = kind
    if kind == "blue" then
        Lighting.Ambient = Color3.fromRGB(30,60,120); Lighting.FogColor = Color3.fromRGB(40,80,160)
        cc.TintColor = Color3.fromRGB(140,180,255); cc.Saturation = 0.4; cc.Contrast = 0.1
    elseif kind == "green" then
        Lighting.Ambient = Color3.fromRGB(40,100,60); Lighting.FogColor = Color3.fromRGB(50,140,80)
        cc.TintColor = Color3.fromRGB(160,255,180); cc.Saturation = 0.5; cc.Contrast = 0.1
    elseif kind == "night" then
        Lighting.ClockTime = 0; Lighting.Brightness = 0.2; Lighting.Ambient = Color3.fromRGB(20,20,35)
        cc.TintColor = Color3.fromRGB(180,180,220); cc.Saturation = -0.2; cc.Contrast = 0.1
    elseif kind == "day" then
        Lighting.ClockTime = 14; Lighting.Brightness = 2; Lighting.Ambient = Color3.fromRGB(140,140,140)
        cc.TintColor = Color3.fromRGB(255,255,255); cc.Saturation = 0.1; cc.Contrast = 0
    end
end

-- =============== BACKGROUND APPLY ===============
_S.backgroundImage = nil
_S.backgroundSetVisual = nil
_S.transparentBgSetVisual = nil

_S.applyBackgroundState = function()
    if not _S.backgroundImage then return end
    local data = BACKGROUNDS[currentBackground]
    if data and data.id then
        _S.backgroundImage.Image = data.id
        _S.backgroundImage.Visible = true
        if backgroundTransparencyOn then
            _S.backgroundImage.ImageTransparency = 0.35
            _S.backgroundImage.BackgroundTransparency = 1
        else
            _S.backgroundImage.ImageTransparency = 1
            _S.backgroundImage.BackgroundTransparency = 0
            _S.backgroundImage.BackgroundColor3 = _S.hubBgWhite and Color3.fromRGB(255,255,255) or Color3.fromRGB(8,8,12)
        end
    else
        _S.backgroundImage.Visible = false
    end
end

_S.setBackground = function(key)
    if BACKGROUNDS[key] == nil then key = "none" end
    currentBackground = key
    _S.applyBackgroundState()
    if _S.backgroundSetVisual then _S.backgroundSetVisual(BACKGROUNDS[key].name) end
    if markConfigDirty then markConfigDirty() end
end

_S.setBackgroundTransparency = function(on)
    backgroundTransparencyOn = on and true or false
    _S.applyBackgroundState()
    if markConfigDirty then markConfigDirty() end
end

-- ======================================================================
-- =============== SKIN CHANGER / HEADLESS / KORBLOX ===================
-- ======================================================================
_S.skinChangerEnabled = false
_S.skinChangerMode = "V1"
_S.headlessVisualEnabled = false
_S.korbloxVisualEnabled = false

_S.__visualAppState = _G.__MAKIMAVisualAppearanceState
if type(_S.__visualAppState) ~= "table" or _S.__visualAppState.version ~= 2 then
    _S.__visualAppState = {
        version = 2,
        headless = setmetatable({}, { __mode = "k" }),
        korblox = setmetatable({}, { __mode = "k" }),
    }
    _G.__MAKIMAVisualAppearanceState = _S.__visualAppState
end

_S.__skinState = _G.__MAKIMASkinChangerState
if type(_S.__skinState) ~= "table" or _S.__skinState.version ~= 2 then
    _S.__skinState = {
        version = 2,
        originals = setmetatable({}, { __mode = "k" }),
        templates = {},
        generation = 0,
    }
    _G.__MAKIMASkinChangerState = _S.__skinState
end

_S.__skinState.presets = {
    V1  = { shirt = 18444465194,     pants = 12405320750,     hair = 105289947281633 },
    V2  = { shirt = 101796619834594, pants = 18975891159,     hair = 115520061093937 },
    V3  = { shirt = 18552805597,     pants = 5414143509,      hair = 84008082880128 },
    V4  = { shirt = 13568074079,     pants = 125988903586414, hair = 119811567808663 },
    V5  = { shirt = 14144260719,     pants = 125988903586414, hair = 98697850665292 },
}

_S.SKIN_MODES = {"V1","V2","V3","V4","V5"}
_S.SKIN_MODES_SET = {}
for _, m in ipairs(_S.SKIN_MODES) do _S.SKIN_MODES_SET[m] = true end

-- CUSTOM SKIN CHANGER: sobrescreve (por versao) shirt/pants/hair do preset padrao do hub
_S.skinCustomEnabled = false
_S.skinCustom = {} -- [versao] = { shirt = id, pants = id, hair = id } (somente os campos editados)
_S.skinGetPreset = function(mode)
    local base = _S.__skinState.presets[mode] or _S.__skinState.presets.V1
    if not _S.skinCustomEnabled then return base end
    local c = _S.skinCustom[mode]
    if not c then return base end
    return { shirt = c.shirt or base.shirt, pants = c.pants or base.pants, hair = c.hair or base.hair }
end

_S.__skinState.isHair = function(acc)
    if not acc:IsA("Accessory") then return false end
    local ok, isHair = pcall(function()
        return acc.AccessoryType == Enum.AccessoryType.Hair
    end)
    return ok and isHair or acc:FindFirstChild("HairAttachment", true) ~= nil
end

_S.__skinState.resolveTemplate = function(id, class, prop)
    local key = tostring(class) .. ":" .. tostring(id)
    if _S.__skinState.templates[key] then return _S.__skinState.templates[key] end
    local url = "rbxassetid://" .. tostring(id)
    local ok, objs = pcall(function() return game:GetObjects(url) end)
    if ok and objs and objs[1] then
        local obj = objs[1]
        local item = obj:IsA(class) and obj or obj:FindFirstChildWhichIsA(class, true)
        if item and item[prop] ~= "" then url = item[prop] end
        pcall(function() obj:Destroy() end)
    end
    _S.__skinState.templates[key] = url
    return url
end

_S.__skinState.removeChanged = function(char)
    for _, child in ipairs(char:GetChildren()) do
        if child:IsA("Shirt") or child:IsA("Pants")
           or child.Name == "MakimaSkinChanger_Hair"
           or _S.__skinState.isHair(child) then
            pcall(function() child:Destroy() end)
        end
    end
end

_S.__skinState.capture = function(char)
    if _S.__skinState.originals[char] then return end
    local data = { items = {} }
    for _, child in ipairs(char:GetChildren()) do
        if child:IsA("Shirt") or child:IsA("Pants") or _S.__skinState.isHair(child) then
            table.insert(data.items, child:Clone())
        end
    end
    _S.__skinState.originals[char] = data
end

_S.__skinState.attachHair = function(char, hum, assetId, gen)
    local ok, objs = pcall(function()
        return game:GetObjects("rbxassetid://" .. tostring(assetId))
    end)
    if not ok or not objs or not objs[1] then
        warn("[Skin Changer] Falha ao carregar hair " .. tostring(assetId))
        return false
    end
    local root = objs[1]
    local acc = root:IsA("Accessory") and root or root:FindFirstChildWhichIsA("Accessory", true)
    if not acc then
        pcall(function() root:Destroy() end)
        return false
    end
    local clone = acc:Clone()
    clone.Name = "MakimaSkinChanger_Hair"
    pcall(function() root:Destroy() end)
    local head = char:FindFirstChild("Head")
    local handle = clone:FindFirstChild("Handle")
    if not head or not handle or not handle:IsA("BasePart") then
        clone:Destroy()
        return false
    end
    if not _S.skinChangerEnabled or LP.Character ~= char or _S.__skinState.generation ~= gen then
        clone:Destroy()
        return false
    end
    local ok2, err = pcall(function()
        for _, d in ipairs(clone:GetDescendants()) do
            if d:IsA("BasePart") then
                d.Anchored = false
                d.CanCollide = false
                d.Massless = true
                d.LocalTransparencyModifier = 0
            end
        end
        handle.Transparency = 0
        pcall(function() hum:AddAccessory(clone) end)
        clone.Parent = char
        local srcAtt, headAtt
        for _, att in ipairs(handle:GetChildren()) do
            if att:IsA("Attachment") then
                local m = head:FindFirstChild(att.Name)
                if m and m:IsA("Attachment") then srcAtt, headAtt = att, m break end
            end
        end
        local c0 = srcAtt and srcAtt.CFrame or clone.AttachmentPoint
        local c1 = headAtt and headAtt.CFrame or CFrame.new(0, head.Size.Y / 2, 0)
        local oldWeld = handle:FindFirstChild("AccessoryWeld")
        if oldWeld then oldWeld:Destroy() end
        handle.CFrame = head.CFrame * c1 * c0:Inverse()
        local weld = Instance.new("Weld")
        weld.Name = "AccessoryWeld"
        weld.Part0 = handle
        weld.Part1 = head
        weld.C0 = c0
        weld.C1 = c1
        weld.Parent = handle
    end)
    if not ok2 then
        clone:Destroy()
        warn("[Skin Changer] Falha weld hair: " .. tostring(err))
        return false
    end
    return true
end

_S.__skinState.apply = function(state, char)
    _S.__skinState.generation = (_S.__skinState.generation or 0) + 1
    local gen = _S.__skinState.generation
    char = char or LP.Character
    if not char then return false end
    local hum = char:FindFirstChildOfClass("Humanoid") or char:WaitForChild("Humanoid", 10)
    if not hum then return false end
    if gen ~= _S.__skinState.generation then return false end
    if state then
        local preset = _S.skinGetPreset(_S.skinChangerMode)
        local shirtUrl = _S.__skinState.resolveTemplate(preset.shirt, "Shirt", "ShirtTemplate")
        local pantsUrl = _S.__skinState.resolveTemplate(preset.pants, "Pants", "PantsTemplate")
        if gen ~= _S.__skinState.generation or not _S.skinChangerEnabled or LP.Character ~= char then
            return false
        end
        _S.__skinState.capture(char)
        _S.__skinState.removeChanged(char)
        local shirt = Instance.new("Shirt")
        shirt.Name = "MakimaSkinChanger_Shirt"
        shirt.ShirtTemplate = shirtUrl
        shirt.Parent = char
        local pants = Instance.new("Pants")
        pants.Name = "MakimaSkinChanger_Pants"
        pants.PantsTemplate = pantsUrl
        pants.Parent = char
        return _S.__skinState.attachHair(char, hum, preset.hair, gen)
    end
    local orig = _S.__skinState.originals[char]
    _S.__skinState.removeChanged(char)
    if not orig then return false end
    for _, item in ipairs(orig.items) do
        local clone = item:Clone()
        if clone:IsA("Accessory") then
            pcall(function() hum:AddAccessory(clone) end)
        else
            clone.Parent = char
        end
    end
    return true
end

_S.skinChangerApply = function(state)
    task.spawn(function()
        if state ~= _S.skinChangerEnabled then return end
        _S.__skinState.apply(state, LP.Character)
    end)
end

LP.CharacterAdded:Connect(function(char)
    if not _S.skinChangerEnabled then return end
    task.wait(0.75)
    if _S.skinChangerEnabled then _S.__skinState.apply(true, char) end
end)

_S.__visualAppState.setHeadless = function(state, char)
    char = char or LP.Character
    local head = char and char:FindFirstChild("Head")
    if not head or not head:IsA("BasePart") then return false end
    if state then
        if not _S.__visualAppState.headless[char] then
            local data = {
                headTransparency = head.Transparency,
                headLocalTransparency = head.LocalTransparencyModifier,
                faces = {},
            }
            for _, child in ipairs(head:GetChildren()) do
                if child:IsA("Decal") or child:IsA("Texture") then
                    table.insert(data.faces, { item = child, transparency = child.Transparency })
                end
            end
            _S.__visualAppState.headless[char] = data
        end
        head.Transparency = 1
        head.LocalTransparencyModifier = 1
        for _, child in ipairs(head:GetChildren()) do
            if child:IsA("Decal") or child:IsA("Texture") then child.Transparency = 1 end
        end
        return true
    end
    local data = _S.__visualAppState.headless[char]
    if not data then return false end
    head.Transparency = data.headTransparency
    head.LocalTransparencyModifier = data.headLocalTransparency
    for _, face in ipairs(data.faces) do
        if face.item and face.item.Parent then face.item.Transparency = face.transparency end
    end
    return true
end

_S.__visualAppState.setKorblox = function(state, char)
    char = char or LP.Character
    if not char then return false end
    local cached = _S.__visualAppState.korblox[char]
    if not state then
        local model = char:FindFirstChild("MakimaVisual_Korblox")
        if model then pcall(function() model:Destroy() end) end
        for _, child in ipairs(char:GetChildren()) do
            if child:IsA("CharacterMesh") and child.Name == "MakimaVisual_KorbloxCharacterMesh" then
                pcall(function() child:Destroy() end)
            end
        end
        if not cached then return false end
        for _, item in ipairs(cached.parts) do
            if item.part and item.part.Parent then
                item.part.Transparency = item.transparency
                item.part.LocalTransparencyModifier = item.localTransparency
            end
        end
        return true
    end
    local leftLeg = char:FindFirstChild("LeftUpperLeg") or char:FindFirstChild("Left Leg")
    if not leftLeg or not leftLeg:IsA("BasePart") then return false end
    local ok, objs = pcall(function()
        return game:GetObjects("rbxassetid://139607673")
    end)
    if not ok or not objs or not objs[1] then
        warn("[Korblox] Nao foi possivel carregar asset 139607673")
        return false
    end
    local existing = char:FindFirstChild("MakimaVisual_Korblox")
    if existing then pcall(function() existing:Destroy() end) end
    for _, child in ipairs(char:GetChildren()) do
        if child:IsA("CharacterMesh") and child.Name == "MakimaVisual_KorbloxCharacterMesh" then
            pcall(function() child:Destroy() end)
        end
    end
    local model = Instance.new("Model")
    model.Name = "MakimaVisual_Korblox"
    for _, obj in ipairs(objs) do obj.Parent = model end
    local parts, meshes = {}, {}
    for _, d in ipairs(model:GetDescendants()) do
        if d:IsA("BasePart") then table.insert(parts, d)
        elseif d:IsA("CharacterMesh") then table.insert(meshes, d) end
    end
    if #parts == 0 and #meshes == 0 then
        model:Destroy()
        return false
    end
    if not cached then
        cached = { parts = {} }
        local names = { "LeftUpperLeg", "LeftLowerLeg", "LeftFoot", "Left Leg" }
        for _, n in ipairs(names) do
            local p = char:FindFirstChild(n)
            if p and p:IsA("BasePart") then
                table.insert(cached.parts, {
                    part = p,
                    transparency = p.Transparency,
                    localTransparency = p.LocalTransparencyModifier,
                })
            end
        end
        _S.__visualAppState.korblox[char] = cached
    end
    model.Parent = char
    if char:FindFirstChild("LeftUpperLeg") ~= nil then
        for _, item in ipairs(cached.parts) do
            if item.part and item.part.Parent then
                item.part.Transparency = 1
                item.part.LocalTransparencyModifier = 1
            end
        end
    end
    for _, part in ipairs(parts) do
        local anchor = char:FindFirstChild(part.Name)
        if not anchor or not anchor:IsA("BasePart") then anchor = leftLeg end
        part.Anchored = false
        part.CanCollide = false
        part.Massless = true
        part.CFrame = anchor.CFrame
        local weld = Instance.new("WeldConstraint")
        weld.Part0 = anchor
        weld.Part1 = part
        weld.Parent = part
    end
    for _, m in ipairs(meshes) do
        m.Name = "MakimaVisual_KorbloxCharacterMesh"
        m.Parent = char
    end
    return true
end

LP.CharacterAdded:Connect(function(char)
    task.wait(0.75)
    if _S.headlessVisualEnabled then _S.__visualAppState.setHeadless(true, char) end
    if _S.korbloxVisualEnabled then task.spawn(_S.__visualAppState.setKorblox, true, char) end
end)
-- ======================================================================

-- ======================================================================
-- =============== CONFIG SAVE/LOAD ====================================
-- ======================================================================

_S._savedGuiMain, _S._savedGuiPb, _S._savedGuiMini = nil, nil, nil
_S._configDirty = false
_S._lastConfigSave = 0
_S._saveInProgress = false
_S._saveGuardTime = 0
_S._saveRetryCount = 0
_S.CONFIG_FILE = "makima_config.json"

function markConfigDirty() _S._configDirty = true end

_S.extraLoaderState = {}
_S.extraLoaderPending = {}
_S.extraLoaderRestoring = {}
_S.extraLoaderOn = function(key)
    return _S.extraLoaderState[key] == true or _S.extraLoaderPending[key] == true or _S.extraLoaderRestoring[key] == true
end

-- executa um passo isolado: um erro nele nao aborta o resto do script nem o resto do load da config
_S._ap = function(f)
    local ok, e = pcall(f)
    if not ok then warn("[MAKIMA Config] passo falhou (ignorado): " .. tostring(e)) end
    return ok
end

_S.buttonsFloatEnabled = false
_S.buttonsSize = 0.70
_S.buttonsLocked = false
_S.buttonsCompactUI = false
_S.buttonsGui = nil
_S.buttonsRefs = {}
_S.setButtonsCompactUIVisual = nil
_S._cfg_buttonsFloatEnabled = nil
_S._cfg_buttonsSize = nil
_S._cfg_buttonsLocked = nil
_S._cfg_buttonsCompactUI = nil
_S._cfg_buttonsPositions = nil

_S.safeNum = function(v, def) if type(v) == "number" and v == v then return v end return def end
_S.safeBool = function(v) return v == true end
_S.safeStr = function(v, def) if type(v) == "string" then return v end return def end

_S.doSaveConfig = function()
    if type(writefile) ~= "function" then
        warn("[MAKIMA Config] writefile indisponível — save cancelado")
        return false
    end
    -- nao sobrescreve o arquivo com defaults antes do load terminar
    if not _S._configLoaded then return false end
    if _S._saveInProgress then
        if tick() - _S._saveGuardTime < 5 then return false end
        _S._saveInProgress = false
    end
    _S._saveInProgress = true
    _S._saveGuardTime = tick()

    local cfg = {}
    -- parte do config anterior: se algum campo falhar, o valor antigo e mantido (nada se perde)
    pcall(function()
        if type(isfile) == "function" and type(readfile) == "function" and isfile(_S.CONFIG_FILE) then
            local old = HS:JSONDecode(readfile(_S.CONFIG_FILE))
            if type(old) == "table" then for k, v in pairs(old) do cfg[k] = v end end
        end
    end)
    _S._cfgWarned = _S._cfgWarned or {}
    local function _sv(key, fn)
        local ok, v = pcall(fn)
        if ok then
            cfg[key] = v
        elseif not _S._cfgWarned[key] then
            _S._cfgWarned[key] = true
            warn("[MAKIMA Config] campo '" .. tostring(key) .. "' falhou ao salvar: " .. tostring(v))
        end
    end

    _sv("normalSpeed", function() return _S.safeNum(NS, 60) end)
    _sv("carrySpeed", function() return _S.safeNum(CS, 23) end)
    _sv("carryMode", function() return _S.safeBool(speedMode) end)
    _sv("laggerEnabled", function() return _S.safeBool(_S.laggerEnabled) end)
    _sv("laggerCarryEnabled", function() return _S.safeBool(_S.laggerCarryEnabled) end)
    _sv("headTxtSpeedometer", function() return _S.safeBool(_S.headTxt.speedometer) end)
    _sv("headTxtSpeedMode", function() return _S.safeBool(_S.headTxt.speedModeText) end)
    _sv("headTxtTag", function() return tostring(_S.headTxt.tag or "makima") end)
    _sv("headTxtNoHttps", function() return _S.safeBool(_S.headTxt.noHttps) end)
    _sv("manualSpeedEnabled", function() return _S.safeBool(manualSpeedEnabled) end)
    _sv("manualSpeedNormal", function() return _S.safeNum(manualSpeedNormal, 45) end)
    _sv("manualSpeedCarry", function() return _S.safeNum(manualSpeedCarry, 22) end)

    _sv("holdJumpEnabled", function() return _S.safeBool(holdJumpEnabled) end)
    _sv("holdJumpForce", function() return _S.safeNum(holdJumpForce, 55) end)

    _sv("batCounter", function() return _S.safeBool(_S.batCounterEnabled) end)
    _sv("autoBat", function() return _S.safeBool(_S.autoBatEnabled) end)
    _sv("fullBat", function() return _S.safeBool(_S.fullBatEnabled) end)
    _sv("antiBat", function() return _S.safeBool(_S.antiBatEnabled) end)
    _sv("predictAheadOverride", function() return _S.safeBool(_S.predictAheadOverrideEnabled) end)
    _sv("predictAheadValue", function() return _S.safeNum(_S.predictAheadOverrideValue, 3) end)
    _sv("medusaTempSeconds", function() return _S.safeNum(_S.medusaTempSeconds, 2) end)
    _sv("medusaTempEnabled", function() return _S.medusaTempEnabled ~= false end)
    _sv("uiScale", function() return _S.safeNum(_S.uiScale, 1) end)
    _sv("autoSwing", function() return _S.autoSwingEnabled ~= false end)
    _sv("autoEquipBat", function() return _S.autoEquipBatEnabled ~= false end)
    _sv("bypassAntiTPEnabled", function() return _S.safeBool(_S.bypassAntiTPEnabled) end)
    _sv("bodyLockEnabled", function() return _S.safeBool(_S.bodyLockEnabled) end)
    _sv("fullModeEnabled", function() return _S.safeBool(_S.fullModeEnabled) end)
    _sv("bypassMoveEnabled", function() return _S.safeBool(_S.bypassMoveEnabled) end)
    _sv("autoTpDownEnabled", function() return _S.safeBool(_S.autoTpDownEnabled) end)
    _sv("autoTpDownHeight", function() return _S.safeNum(_S.autoTpDownHeight, 20) end)
    _sv("ragdollTPEnabled", function() return _S.safeBool(_S.ragdollTPEnabled) end)
    _sv("batConfigMode", function() return _S.safeStr(_S.batConfigMode, "V1") end)
    _sv("batConfigMode2", function() return _S.safeStr(_S.batConfigMode2, "NONE") end)
    _sv("customBatSpeed", function() return _S.safeNum(_S.BAT_CONFIG_CUSTOM.speedNormal, 58) end)
    _sv("customBatSpeedClose", function() return _S.safeNum(_S.BAT_CONFIG_CUSTOM.speedClose, 70) end)
    _sv("customBatCloseRange", function() return _S.safeNum(_S.BAT_CONFIG_CUSTOM.closeRange, 4) end)
    _sv("customBatAttackDist", function() return _S.safeNum(_S.BAT_CONFIG_CUSTOM.attackDist, 5) end)
    _sv("customBatAutoSwing", function() return _S.BAT_CONFIG_CUSTOM.autoSwing ~= false end)
    _sv("bypassAimbotSpeed", function() return _S.safeNum(_S.BYPASS_AIMBOT_SPEED, 55) end)
    _sv("mvpBatTPBatMode", function() return _S.safeBool(_G.MVPBatBypassInstance and _G.MVPBatBypassInstance.tpBatMode) end)

    _sv("grabRadius", function() return _S.safeNum(_S.Steal and _S.Steal.StealRadius, 20) end)
    _sv("autoStealEnabled", function() return _S.safeBool(_S.Steal and _S.Steal.AutoStealEnabled) end)
    _sv("delayRadius", function() return _S.safeNum(_S.autoGrabSetDelayRadius, 8) end)
    _sv("stopTime", function() return _S.safeNum(_S.autoGrabStopTime, 1.29) end)
    _sv("stopEnabled", function() return _S.safeBool(_S.autoGrabStopEnabled) end)
    _sv("stopPercent", function() return _S.safeNum(_S.autoGrabStopPercent, 79) end)
    _sv("cooldownStealEnabled", function() return _S.safeBool(_S.cooldownStealEnabled) end)
    _sv("fixedStealEnabled", function() return _S.safeBool(_S.fixedStealEnabled) end)
    _sv("fixedStealStopPercent", function() return _S.safeNum(_S.fixedStealStopPercent, 97) end)
    _sv("lockStealBarEnabled", function() return _S.safeBool(_S.lockStealBarEnabled) end)

    _sv("stretchRez", function() return _S.safeBool(_S.stretchRezEnabled) end)
    _sv("stretchRezFactor", function() return _S.safeNum(_S.stretchRezFactor, 0.7) end)
    _sv("unwalkEnabled", function() return _S.safeBool(_S.unwalkEnabled) end)
    _sv("espEnabled", function() return _S.safeBool(_S.espEnabled) end)
    _sv("espLineEnabled", function() return _S.safeBool(_S.espLineEnabled) end)
    _sv("medusaCounter", function() return _S.safeBool(_S.medusaCounterEnabled) end)
    _sv("autoMeduseEnabled", function() return _S.safeBool(_S.autoMeduseEnabled) end)
    _sv("autoMeduseRadius", function() return _S.safeNum(_S.autoMeduseRadius, 5) end)
    _sv("autoMeduseCooldown", function() return _S.safeNum(_S.autoMeduseCooldown, 0.35) end)
    _sv("resetAfterMedusaEnabled", function() return _S.safeBool(_S.resetAfterMedusaEnabled) end)
    _sv("antiDieEnabled", function() return _S.safeBool(antiDieState and antiDieState.toggled) end)
    _sv("antiDieV2Enabled", function() return _S.safeBool(antiDieV2State.toggled) end)
    _sv("antiFlingEnabled", function() return _S.safeBool(antiFlingEnabled) end)
    _sv("autoSwitchEnabled", function() return _S.safeBool(_S.autoSwitchSpeedEnabled) end)
    _sv("resetBugEnabled", function() return _S.safeBool(_S.resetBugEnabled) end)

    _sv("fov120Enabled", function() return _S.safeBool(_S.fov120Enabled) end)
    _sv("fovValue", function() return _S.safeNum(_S.FOV_TARGET, 120) end)
    _sv("skyMode", function() return _S.activeSky end)
    _sv("antiLagEnabled", function() return _S.safeBool(_S.antiLagEnabled) end)
    _sv("removeAccessoriesEnabled", function() return _S.safeBool(_S.removeAccessoriesOptionEnabled) end)
    _sv("hubColorIndex", function() return _S.safeNum(_S.currentColorIndex, 1) end)
    _sv("hubColorName", function() return _S.safeStr(_S.hubColorName, "Vermelho") end)
    _sv("hubBgWhite", function() return _S.safeBool(_S.hubBgWhite) end)
    _sv("background", function() return _S.safeStr(currentBackground, "none") end)
    _sv("backgroundTransparencyOn", function() return backgroundTransparencyOn ~= false end)
    _sv("animPack", function() return _S.currentAnimPack end)
    _sv("textTema", function() return _S.safeBool(_S.TextTema.enabled) end)
    _sv("walkAnimEnabled", function() return _S.safeBool(_S.walkAnimEnabled) end)
    _sv("animSelected", function() return _S.animSelected end)
    _sv("mapWallsHidden",     function() return _S.safeBool(_S.mapWallsHidden) end)
    _sv("floorHidden",        function() return _S.safeBool(_S.floorHidden) end)
    _sv("floorTranspPct",     function() return _S.floorTranspPct end)
    _sv("floorColorHex",      function() return _S.floorColorHex end)
    _sv("floorColorEnabled",  function() return _S.safeBool(_S.floorColorEnabled) end)
    _sv("floorTextureKey",    function() return _S.floorTextureKey or "" end)
    _sv("floorTextureActive", function() return _S.safeBool(_S.floorTextureActive) end)
    _sv("customToolsEnabled", function() return _S.safeBool(_S.customToolsEnabled) end)
    _sv("rainbowToolsEnabled", function() return _S.safeBool(_S.rainbowToolsEnabled) end)
    _sv("transparentToolsEnabled", function() return _S.safeBool(_S.transparentToolsEnabled) end)
    _sv("customSoundsEnabled", function() return _S.safeBool(_S.customSoundsEnabled) end)
    _sv("trailPlayerOn",    function() return _S.safeBool(_S.trailPlayerOn) end)
    _sv("trailPlayerColor", function() return tonumber(_S.trailPlayerColor) or 6 end)
    _sv("trailEnemyOn",     function() return _S.safeBool(_S.trailEnemyOn) end)
    _sv("trailEnemyColor",  function() return tonumber(_S.trailEnemyColor) or 2 end)
    _sv("attackAnimEnabled",   function() return _S.safeBool(_S.attackAnimEnabled) end)
    _sv("skinChangerEnabled", function() return _S.safeBool(_S.skinChangerEnabled) end)
    _sv("skinChangerMode", function() return _S.safeStr(_S.skinChangerMode, "V1") end)
    _sv("skinCustomEnabled", function() return _S.safeBool(_S.skinCustomEnabled) end)
    _sv("skinCustomPresets", function()
        local out = {}
        for mode, t in pairs(_S.skinCustom) do
            local e = {}
            for f, v in pairs(t) do e[f] = string.format("%.0f", v) end
            out[mode] = e
        end
        return out
    end)
    _sv("headlessVisualEnabled", function() return _S.safeBool(_S.headlessVisualEnabled) end)
    _sv("korbloxVisualEnabled", function() return _S.safeBool(_S.korbloxVisualEnabled) end)

    pcall(function()
        local skins = _G.AmbitiousCustomToolSkins
        if type(skins) == "table" then
            local clean = {}
            for k, v in pairs(skins) do
                if type(k) == "string" and type(v) == "string" then clean[k] = v end
            end
            cfg.customToolSkins = clean
        else
            cfg.customToolSkins = {}
        end
    end)


    _sv("heliEnabled", function() return _S.safeBool(heliEnabled) end)
    _sv("heliLevel", function() return _S.safeNum(heliLevel, 1) end)
    pcall(function()
        local hs = {}
        for i = 1, 3 do hs[i] = _S.safeNum(heliSpeeds[i], 10) end
        cfg.heliSpeeds = hs
    end)
    _sv("autoBrainrot", function() return _S.safeBool(autoBrainrot) end)
    _sv("ignoreShiftLock", function() return ignoreShiftLock ~= false end)
    _sv("heliKey", function() return (KB.HeliSpin.kb and KB.HeliSpin.kb.Name) or "P" end)

    _sv("extraRadar", function() return _S.extraLoaderOn("RADAR") end)
    _sv("extraAntiTPBat", function() return _S.extraLoaderOn("ANTI_TP_BAT") end)
    _sv("extraTimer", function() return _S.extraLoaderOn("TIMER") end)
    _sv("extraSpinBot", function() return _S.extraLoaderOn("SPIN_BOT") end)

    pcall(function()
        local kbs = {}
        local map = {
            autoBat = "AutoBat", tpFloor = "TPFloor", dropBrainrot = "DropBrainrot",
            speedToggle = "SpeedToggle", instaReset = "InstaReset",
            toggleManualSpeed = "ToggleManualSpeed", heliSpin = "HeliSpin",
            autoLeft = "AutoLeft", autoRight = "AutoRight",
            autoBat2 = "AutoBat2",   -- [ADDED]
        }
        for k, name in pairs(map) do
            local ok, v = pcall(function() return KB[name].kb.Name end)
            if ok and v then kbs[k] = v end
        end
        cfg.keybinds = kbs
    end)

    _sv("buttonsFloatEnabled", function() return _S.safeBool(_S.buttonsFloatEnabled) end)
    _sv("buttonsSize", function() return _S.safeNum(_S.buttonsSize, 0.70) end)
    _sv("buttonsLocked", function() return _S.safeBool(_S.buttonsLocked) end)
    _sv("buttonsCompactUI", function() return _S.safeBool(_S.buttonsCompactUI) end)
    pcall(function()
        local bp = {}
        for k, v in pairs(_G.MAKIMAButtonPositions or {}) do
            if type(k) == "string" and v and v.X and v.Y then
                bp[k] = {
                    xs = v.X.Scale, xo = v.X.Offset,
                    ys = v.Y.Scale, yo = v.Y.Offset,
                }
            end
        end
        cfg.buttonsPositions = bp
    end)

    pcall(function()
        if mainFrame and mainFrame.Position then
            local p = mainFrame.Position
            cfg.guiMain = {xs = p.X.Scale, x = p.X.Offset, ys = p.Y.Scale, y = p.Y.Offset}
        end
    end)
    pcall(function()
        if pbFrame and pbFrame.Position then
            local p = pbFrame.Position
            cfg.guiPb = {xs = p.X.Scale, x = p.X.Offset, ys = p.Y.Scale, y = p.Y.Offset}
        end
    end)
    pcall(function()
        if miniButton and miniButton.Position then
            local p = miniButton.Position
            cfg.guiMini = {xs = p.X.Scale, x = p.X.Offset, ys = p.Y.Scale, y = p.Y.Offset}
        end
    end)

    -- remove valores que o JSONEncode nao aceita (NaN / infinito / funcoes) para o save nunca falhar inteiro
    local function _clean(t, depth)
        if depth > 6 then return end
        for k, v in pairs(t) do
            local tv = type(v)
            if tv == "number" then
                if v ~= v or v == math.huge or v == -math.huge then t[k] = nil end
            elseif tv == "table" then
                _clean(v, depth + 1)
            elseif tv ~= "string" and tv ~= "boolean" then
                t[k] = nil
            end
        end
    end
    pcall(_clean, cfg, 0)
    local encodeOk, encoded = pcall(function() return HS:JSONEncode(cfg) end)
    if not encodeOk then
        -- fallback: descobre e descarta so a(s) chave(s) problematica(s)
        for k, v in pairs(cfg) do
            local okk = pcall(function() return HS:JSONEncode({[k] = v}) end)
            if not okk then warn("[MAKIMA Config] chave '" .. tostring(k) .. "' nao serializavel — descartada"); cfg[k] = nil end
        end
        encodeOk, encoded = pcall(function() return HS:JSONEncode(cfg) end)
    end
    if not encodeOk or type(encoded) ~= "string" or #encoded < 10 then
        warn("[MAKIMA Config] Falha ao encodar JSON: " .. tostring(encoded))
        _S._saveInProgress = false
        return false
    end

    if encoded == _S._lastEncodedCfg then
        _S._saveInProgress = false
        _S._configDirty = false
        _S._lastConfigSave = tick()
        return true
    end
    local writeOk, writeErr = pcall(function() writefile(_S.CONFIG_FILE, encoded) end)
    _S._saveInProgress = false
    if writeOk then _S._lastEncodedCfg = encoded end

    if writeOk then
        _S._configDirty = false
        _S._lastConfigSave = tick()
        _S._saveRetryCount = 0
        return true
    else
        warn("[MAKIMA Config] Falha ao escrever " .. _S.CONFIG_FILE .. ": " .. tostring(writeErr))
        _S._saveRetryCount = _S._saveRetryCount + 1
        return false
    end
end

function saveConfig() return _S.doSaveConfig() end

task.spawn(function()
    local lastPeriodic = tick()
    while task.wait(1) do
        local now = tick()
        if _S._configDirty and (now - (_S._lastConfigSave or 0)) >= 1.5 then
            pcall(_S.doSaveConfig)
        elseif now - lastPeriodic >= 20 then
            lastPeriodic = now
            pcall(_S.doSaveConfig)
        end
    end
end)
task.spawn(function() UIS.WindowFocusReleased:Connect(function() pcall(_S.doSaveConfig) end) end)
task.spawn(function() game:BindToClose(function() pcall(_S.doSaveConfig) end) end)

_S._applyPredictCfg = function(cfg)
    if cfg.predictAheadOverride ~= nil then _S.predictAheadOverrideEnabled = cfg.predictAheadOverride == true end
    local pv = tonumber(cfg.predictAheadValue)
    if pv and pv == pv then _S.predictAheadOverrideValue = math.clamp(pv, 0, 30) end
    local ms = tonumber(cfg.medusaTempSeconds)
    if ms and ms == ms then _S.medusaTempSeconds = math.clamp(ms, 0, 30) end
    if cfg.medusaTempEnabled ~= nil then _S.medusaTempEnabled = cfg.medusaTempEnabled == true end
end

_S._loadConfigRaw = function()
    if type(isfile) ~= "function" or type(readfile) ~= "function" then
        warn("[MAKIMA Config] isfile/readfile indisponível — load cancelado")
        return
    end
    if not isfile(_S.CONFIG_FILE) then
        print("[MAKIMA Config] Nenhum config encontrado — iniciando com defaults")
        _S._noConfigFound = true
        return
    end
    local ok, cfg = pcall(function() return HS:JSONDecode(readfile(_S.CONFIG_FILE)) end)
    if not ok or not cfg or type(cfg) ~= "table" then
        warn("[MAKIMA Config] Falha ao decodificar config")
        return
    end

    -- [FIX] Predict carregado antes de qualquer outra linha: um erro mais abaixo no load
    -- nao pode mais deixar o Predict no default (nem sobrescrever o arquivo com o default).
    pcall(_S._applyPredictCfg, cfg)

    _S._ap(function()
    if cfg.normalSpeed then NS = cfg.normalSpeed end
    end)
    _S._ap(function()
    if cfg.carrySpeed then CS = cfg.carrySpeed end
    end)
    _S._ap(function()
    if cfg.carryMode ~= nil then speedMode = cfg.carryMode == true end
    end)
    _S._ap(function()
    if cfg.laggerEnabled ~= nil then _S.laggerEnabled = cfg.laggerEnabled == true end
    if cfg.laggerCarryEnabled ~= nil then _S.laggerCarryEnabled = cfg.laggerCarryEnabled == true end
    end)
    _S._ap(function()
    if cfg.skinCustomEnabled ~= nil then _S.skinCustomEnabled = cfg.skinCustomEnabled == true end
    if type(cfg.skinCustomPresets) == "table" then
        local loaded = {}
        for mode, t in pairs(cfg.skinCustomPresets) do
            if _S.SKIN_MODES_SET[mode] and type(t) == "table" then
                local e = {}
                for _, f in ipairs({"shirt", "pants", "hair"}) do
                    local n = tonumber(t[f])
                    if n and n > 0 and n < 9007199254740992 then e[f] = math.floor(n) end
                end
                loaded[mode] = e
            end
        end
        _S.skinCustom = loaded
    end
    end)
    _S._ap(function()
    -- [REMOVIDO] TEXTS HEAD: so Velocimetro e .gg/makima; ignora o salvo de Speed Mode, dice, helix e NO HTTPS
    _S.headTxt.speedometer = true
    _S.headTxt.speedModeText = false
    _S.headTxt.tag = "makima"
    _S.headTxt.noHttps = false
    end)
    _S._ap(function()
    if cfg.grabRadius and type(cfg.grabRadius) == "number" and cfg.grabRadius > 0 then _S.Steal.StealRadius = cfg.grabRadius end
    end)
    _S._ap(function()
    if cfg.autoSwing ~= nil then _S.autoSwingEnabled = cfg.autoSwing == true end
    end)
    _S._ap(function()
    if cfg.autoEquipBat ~= nil then _S.autoEquipBatEnabled = cfg.autoEquipBat == true end
    end)
    _S._ap(function()
    if cfg.delayRadius then _S.autoGrabSetDelayRadius = cfg.delayRadius end
    end)
    _S._ap(function()
    if cfg.stopTime then _S.autoGrabStopTime = cfg.stopTime end
    end)
    _S._ap(function()
    if cfg.stopPercent ~= nil then _S.autoGrabStopPercent = math.clamp(cfg.stopPercent, 1, 99) end
    end)
    _S._ap(function()
    if cfg.fixedStealStopPercent ~= nil then _S.fixedStealStopPercent = math.clamp(math.floor(cfg.fixedStealStopPercent), 60, 99) end
    end)
    _S._ap(function()
    if cfg.skyMode then _S.activeSky = cfg.skyMode end
    end)
    _S._ap(function()
    if cfg.hubColorIndex then
        _S.currentColorIndex = math.clamp(cfg.hubColorIndex, 1, #_S.HUB_COLORS)
        _S.hubColor = _S.HUB_COLORS[_S.currentColorIndex].color
        _S.hubColorName = _S.HUB_COLORS[_S.currentColorIndex].name
        _S.hubBgColor = _S.HUB_COLORS[_S.currentColorIndex].bg
        _S.hubDimColor = _S.HUB_COLORS[_S.currentColorIndex].dim
        _S.hubBorderColor = _S.HUB_COLORS[_S.currentColorIndex].border
        _S.hubBorder2Color = _S.HUB_COLORS[_S.currentColorIndex].border2
    end
    end)
    _S._ap(function()
    if cfg.hubBgWhite ~= nil then _S.hubBgWhite = cfg.hubBgWhite == true end
    end)
    _S._ap(function()
    if cfg.manualSpeedEnabled ~= nil then manualSpeedEnabled = cfg.manualSpeedEnabled == true end
    end)
    _S._ap(function()
    if cfg.manualSpeedNormal ~= nil then manualSpeedNormal = cfg.manualSpeedNormal end
    end)
    _S._ap(function()
    if cfg.manualSpeedCarry ~= nil then manualSpeedCarry = cfg.manualSpeedCarry end
    end)
    _S._ap(function()
    if cfg.background then currentBackground = cfg.background end
    end)
    _S._ap(function()
    if cfg.backgroundTransparencyOn ~= nil then backgroundTransparencyOn = cfg.backgroundTransparencyOn ~= false end
    end)
    _S._ap(function()
    if cfg.removeAccessoriesEnabled ~= nil then
        _S.removeAccessoriesOptionEnabled = cfg.removeAccessoriesEnabled == true
    end
    end)
    _S._ap(function()
    if cfg.stretchRezFactor then
        _S.stretchRezFactor = math.clamp(tonumber(cfg.stretchRezFactor) or 0.7, _S.STRETCH_REZ_MIN, _S.STRETCH_REZ_MAX)
    end
    end)

    _S._ap(function()
    if cfg.bypassAntiTPEnabled ~= nil then _S.bypassAntiTPEnabled = cfg.bypassAntiTPEnabled == true end
    end)
    _S._ap(function()
    if cfg.bodyLockEnabled ~= nil then _S.bodyLockEnabled = cfg.bodyLockEnabled == true end
    end)
    _S._ap(function()
    if cfg.fullModeEnabled ~= nil then _S.fullModeEnabled = cfg.fullModeEnabled == true end
    end)
    _S._ap(function()
    if cfg.bypassMoveEnabled ~= nil then _S.bypassMoveEnabled = cfg.bypassMoveEnabled == true end
    end)
    _S._ap(function()
    if cfg.autoTpDownEnabled ~= nil then _S.autoTpDownEnabled = cfg.autoTpDownEnabled == true end
    if type(cfg.autoTpDownHeight) == "number" then _S.autoTpDownHeight = math.clamp(cfg.autoTpDownHeight, 1, 500) end
    end)
    _S._ap(function()
    if cfg.batConfigMode == "V1" or cfg.batConfigMode == "V2" or cfg.batConfigMode == "CUSTOM"
       or cfg.batConfigMode == "V4" or cfg.batConfigMode == "V5" or cfg.batConfigMode == "V6" or cfg.batConfigMode == "V7" then
        _S.batConfigMode = cfg.batConfigMode
    end
    end)
    _S._ap(function()
    if cfg.batConfigMode2 == "NONE" or cfg.batConfigMode2 == "V1" or cfg.batConfigMode2 == "V2" or cfg.batConfigMode2 == "CUSTOM"
       or cfg.batConfigMode2 == "V4" or cfg.batConfigMode2 == "V5" or cfg.batConfigMode2 == "V6" or cfg.batConfigMode2 == "V7" then
        _S.batConfigMode2 = cfg.batConfigMode2
    end
    end)
    _S._ap(function()
    if cfg.customBatSpeed ~= nil then _S.BAT_CONFIG_CUSTOM.speedNormal = math.clamp(cfg.customBatSpeed, 1, 500) end
    end)
    _S._ap(function()
    if cfg.customBatSpeedClose ~= nil then _S.BAT_CONFIG_CUSTOM.speedClose = math.clamp(cfg.customBatSpeedClose, 1, 500) end
    end)
    _S._ap(function()
    if cfg.customBatCloseRange ~= nil then _S.BAT_CONFIG_CUSTOM.closeRange = math.clamp(cfg.customBatCloseRange, 1, 50) end
    end)
    _S._ap(function()
    if cfg.customBatAttackDist ~= nil then _S.BAT_CONFIG_CUSTOM.attackDist = math.clamp(cfg.customBatAttackDist, 1, 50) end
    end)
    _S._ap(function()
    if cfg.customBatAutoSwing ~= nil then _S.BAT_CONFIG_CUSTOM.autoSwing = cfg.customBatAutoSwing == true end
    end)
    _S._ap(function()
    if cfg.bypassAimbotSpeed ~= nil then _S.BYPASS_AIMBOT_SPEED = math.clamp(cfg.bypassAimbotSpeed, 1, 500) end
    end)

    _S._ap(function()
    _S.autoBatEnabled = cfg.autoBat == true
    end)
    _S._ap(function()
    _S.fullBatEnabled = cfg.fullBat == true
    end)
    _S._ap(function()
    _S.antiBatEnabled = cfg.antiBat == true
    end)
    _S._ap(function()
    _S.predictAheadOverrideEnabled = cfg.predictAheadOverride == true
    end)
    _S._ap(function()
    if type(cfg.predictAheadValue) == "number" then _S.predictAheadOverrideValue = math.clamp(cfg.predictAheadValue, 0, 30) end
    end)
    _S._ap(function()
    if type(cfg.medusaTempSeconds) == "number" then _S.medusaTempSeconds = math.clamp(cfg.medusaTempSeconds, 0, 30) end
    end)
    _S._ap(function()
    if cfg.medusaTempEnabled ~= nil then _S.medusaTempEnabled = cfg.medusaTempEnabled == true end
    end)
    _S._ap(function()
    if type(cfg.uiScale) == "number" then _S._cfg_uiScale = math.clamp(cfg.uiScale, 0.30, 1.50) end
    end)
    _S._ap(function()
    _S.batCounterEnabled = cfg.batCounter == true
    end)
    _S._ap(function()
    holdJumpEnabled = cfg.holdJumpEnabled == true
    end)
    _S._ap(function()
    if cfg.holdJumpForce ~= nil then holdJumpForce = math.clamp(tonumber(cfg.holdJumpForce) or 55, 10, 200) end
    end)
    _S._ap(function()
    _S.ragdollTPEnabled = cfg.ragdollTPEnabled == true
    end)

    _S._ap(function()
    _S.Steal.AutoStealEnabled = cfg.autoStealEnabled == true
    end)
    _S._ap(function()
    _S.autoGrabStopEnabled = cfg.stopEnabled == true
    end)
    _S._ap(function()
    _S.cooldownStealEnabled = cfg.cooldownStealEnabled == true
    end)
    _S._ap(function()
    _S.fixedStealEnabled = cfg.fixedStealEnabled == true
    end)
    _S._ap(function()
    _S.lockStealBarEnabled = cfg.lockStealBarEnabled == true
    end)

    _S._ap(function()
    _S.unwalkEnabled = cfg.unwalkEnabled == true
    end)
    _S._ap(function()
    _S.espEnabled = cfg.espEnabled == true
    end)
    _S._ap(function()
    _S.espLineEnabled = cfg.espLineEnabled == true
    end)
    _S._ap(function()
    _S.medusaCounterEnabled = cfg.medusaCounter == true
    end)
    _S._ap(function()
    _S.autoMeduseEnabled = cfg.autoMeduseEnabled == true
    end)
    _S._ap(function()
    if cfg.autoMeduseRadius ~= nil then _S.autoMeduseRadius = math.clamp(cfg.autoMeduseRadius, 0.5, 30) end
    end)
    _S._ap(function()
    if cfg.autoMeduseCooldown ~= nil then _S.autoMeduseCooldown = math.clamp(cfg.autoMeduseCooldown, 0.01, 2) end
    end)
    _S._ap(function()
    _S.resetAfterMedusaEnabled = cfg.resetAfterMedusaEnabled == true
    end)
    _S._ap(function()
    antiDieState.toggled = cfg.antiDieEnabled == true
    end)
    _S._ap(function()
    antiDieV2State.toggled = cfg.antiDieV2Enabled == true
    end)
    _S._ap(function()
    antiFlingEnabled = cfg.antiFlingEnabled == true
    end)
    _S._ap(function()
    _S.autoSwitchSpeedEnabled = cfg.autoSwitchEnabled == true
    end)
    _S._ap(function()
    _S.resetBugEnabled = cfg.resetBugEnabled == true
    end)

    _S._ap(function()
    _S.stretchRezEnabled = cfg.stretchRez == true
    end)
    _S._ap(function()
    _S.fov120Enabled = cfg.fov120Enabled == true
    end)
    _S._ap(function()
    if type(cfg.fovValue) == "number" then _S.FOV_TARGET = math.clamp(cfg.fovValue, 30, 120) end
    end)
    _S._ap(function()
    _S.antiLagEnabled = cfg.antiLagEnabled == true
    end)
    _S._ap(function()
    if type(cfg.animPack) == "string" and _S.PACKS[cfg.animPack] then _S.currentAnimPack = cfg.animPack
    elseif cfg.vampireAnimEnabled then _S.currentAnimPack = "Vampire"
    elseif cfg.zombieAnimEnabled then _S.currentAnimPack = "Zombie" end
    end)
    _S._ap(function()
    _S.TextTema.enabled = cfg.textTema == true
    end)
    _S._ap(function()
    _S.walkAnimEnabled = cfg.walkAnimEnabled == true
    end)
    _S._ap(function()
    -- [REMOVIDO] Map Walls Transp e Opacidade retirados: nao reaplica o salvo; paredes ficam visiveis e o chao usa o padrao (70%)
    if type(cfg.floorColorHex) == "string" and #cfg.floorColorHex == 6 then
        local r = tonumber(cfg.floorColorHex:sub(1,2),16) or 255
        local g = tonumber(cfg.floorColorHex:sub(3,4),16) or 255
        local b = tonumber(cfg.floorColorHex:sub(5,6),16) or 255
        _S.floorColorHex = cfg.floorColorHex
        _S.floorColor = Color3.fromRGB(r, g, b)
    end
    if cfg.floorColorEnabled == true then _S.floorColorEnabled = true end
    if cfg.floorHidden == true then pcall(_S.applyFloorTransp) end
    if cfg.floorTextureActive == true and type(cfg.floorTextureKey) == "string" and cfg.floorTextureKey ~= "" then
        pcall(function() _S.applyFloorTexture(cfg.floorTextureKey) end)
    end
    _S.customToolsEnabled = cfg.customToolsEnabled == true
    end)
    _S._ap(function()
    _S.rainbowToolsEnabled = cfg.rainbowToolsEnabled == true
    end)
    _S._ap(function()
    _S.transparentToolsEnabled = cfg.transparentToolsEnabled == true
    end)
    _S._ap(function()
    _S.customSoundsEnabled = cfg.customSoundsEnabled == true
    end)
    _S._ap(function()
    _S.trailPlayerOn    = cfg.trailPlayerOn == true
    _S.trailPlayerColor = tonumber(cfg.trailPlayerColor) or 6
    _S.trailEnemyOn     = cfg.trailEnemyOn == true
    _S.trailEnemyColor  = tonumber(cfg.trailEnemyColor) or 2
    end)
    _S._ap(function()
    _S.attackAnimEnabled = cfg.attackAnimEnabled == true
    end)
    _S._ap(function()
    _S.skinChangerEnabled = cfg.skinChangerEnabled == true
    end)
    _S._ap(function()
    if type(cfg.skinChangerMode) == "string" and table.find(_S.SKIN_MODES, cfg.skinChangerMode) then
        _S.skinChangerMode = cfg.skinChangerMode
    end
    end)
    _S._ap(function()
    if type(cfg.animSelected) == "string" and (cfg.animSelected == "Custom Walk" or _S.PACKS[cfg.animSelected]) then
        _S.animSelected = cfg.animSelected
    end
    end)
    _S._ap(function()
    _S._cfgMvpBatTPBatMode = cfg.mvpBatTPBatMode
    end)
    _S._ap(function()
    _S.headlessVisualEnabled = cfg.headlessVisualEnabled == true
    end)
    _S._ap(function()
    _S.korbloxVisualEnabled = cfg.korbloxVisualEnabled == true
    end)

    _S._ap(function()
    heliEnabled = cfg.heliEnabled == true
    end)
    _S._ap(function()
    heliLevel = math.clamp(tonumber(cfg.heliLevel) or 1, 1, 3)
    end)
    _S._ap(function()
    if type(cfg.heliSpeeds) == "table" then
        for i = 1, 3 do
            if cfg.heliSpeeds[i] then
                heliSpeeds[i] = math.clamp(tonumber(cfg.heliSpeeds[i]) or 10, HELI_SPEED_MIN, HELI_SPEED_MAX)
            end
        end
    end
    end)
    _S._ap(function()
    autoBrainrot = cfg.autoBrainrot == true
    end)
    _S._ap(function()
    if cfg.ignoreShiftLock ~= nil then ignoreShiftLock = cfg.ignoreShiftLock ~= false end
    end)
    _S._ap(function()
    if cfg.heliKey and _S._safeKey(cfg.heliKey) then KB.HeliSpin.kb = _S._safeKey(cfg.heliKey) end
    end)

    _S._ap(function()
    _S.extraLoaderState.RADAR = cfg.extraRadar == true
    end)
    _S._ap(function()
    _S.extraLoaderState.ANTI_TP_BAT = cfg.extraAntiTPBat == true
    end)
    _S._ap(function()
    _S.extraLoaderState.TIMER = cfg.extraTimer == true
    end)
    _S._ap(function()
    _S.extraLoaderState.SPIN_BOT = cfg.extraSpinBot == true
    end)

    _S._ap(function()
    _S.buttonsFloatEnabled = cfg.buttonsFloatEnabled == true
    end)
    _S._ap(function()
    _S.buttonsSize = type(cfg.buttonsSize) == "number" and math.clamp(cfg.buttonsSize, 0.30, 2.00) or 0.70
    end)
    _S._ap(function()
    _S.buttonsLocked = cfg.buttonsLocked == true
    end)
    _S._ap(function()
    _S.buttonsCompactUI = cfg.buttonsCompactUI == true
    end)
    _S._ap(function()
    _S._cfg_buttonsFloatEnabled = _S.buttonsFloatEnabled
    end)
    _S._ap(function()
    _S._cfg_buttonsSize = _S.buttonsSize
    end)
    _S._ap(function()
    _S._cfg_buttonsLocked = _S.buttonsLocked
    end)
    _S._ap(function()
    _S._cfg_buttonsCompactUI = _S.buttonsCompactUI
    end)
    _S._ap(function()
    if type(cfg.buttonsPositions) == "table" then
        _G.MAKIMAButtonPositions = {}
        for k, v in pairs(cfg.buttonsPositions) do
            if type(v) == "table" then
                local xs = v.xs or 0
                local xo = v.xo or 0
                local ys = v.ys or 0
                local yo = v.yo or 0
                _G.MAKIMAButtonPositions[k] = UDim2.new(xs, xo, ys, yo)
            end
        end
    end
    end)

    _S._ap(function()
    if cfg.customToolSkins and type(cfg.customToolSkins) == "table" then
        _G.AmbitiousCustomToolSkins = cfg.customToolSkins
    end
    end)

    _S._ap(function()
    if cfg.keybinds then
        local kb = cfg.keybinds
        if kb.autoBat and Enum.KeyCode[kb.autoBat] then KB.AutoBat.kb = Enum.KeyCode[kb.autoBat] end
        if kb.tpFloor and Enum.KeyCode[kb.tpFloor] then KB.TPFloor.kb = Enum.KeyCode[kb.tpFloor] end
        if kb.dropBrainrot and Enum.KeyCode[kb.dropBrainrot] then KB.DropBrainrot.kb = Enum.KeyCode[kb.dropBrainrot] end
        if kb.speedToggle and Enum.KeyCode[kb.speedToggle] then KB.SpeedToggle.kb = Enum.KeyCode[kb.speedToggle] end
        if kb.instaReset and Enum.KeyCode[kb.instaReset] then KB.InstaReset.kb = Enum.KeyCode[kb.instaReset] end
        if kb.toggleManualSpeed and Enum.KeyCode[kb.toggleManualSpeed] then KB.ToggleManualSpeed.kb = Enum.KeyCode[kb.toggleManualSpeed] end
        if kb.heliSpin and Enum.KeyCode[kb.heliSpin] then KB.HeliSpin.kb = Enum.KeyCode[kb.heliSpin] end
        if kb.autoLeft and Enum.KeyCode[kb.autoLeft] then KB.AutoLeft.kb = Enum.KeyCode[kb.autoLeft] end
        if kb.autoRight and Enum.KeyCode[kb.autoRight] then KB.AutoRight.kb = Enum.KeyCode[kb.autoRight] end
        if kb.autoBat2 and Enum.KeyCode[kb.autoBat2] then KB.AutoBat2.kb = Enum.KeyCode[kb.autoBat2] end  -- [ADDED]
    end
    end)

    _S._ap(function()
    if cfg.guiMain then _S._savedGuiMain = cfg.guiMain end
    end)
    _S._ap(function()
    if cfg.guiPb then _S._savedGuiPb = cfg.guiPb end
    end)
    _S._ap(function()
    if cfg.guiMini then _S._savedGuiMini = cfg.guiMini end
    end)

    print("[MAKIMA Config] LOADED: unwalk=" .. tostring(_S.unwalkEnabled) ..
          " esp=" .. tostring(_S.espEnabled) ..
          " espLine=" .. tostring(_S.espLineEnabled) ..
          " medusa=" .. tostring(_S.medusaCounterEnabled) ..
          " autoMeduse=" .. tostring(_S.autoMeduseEnabled) ..
          " resetAfterMedusa=" .. tostring(_S.resetAfterMedusaEnabled) ..
          " antiDie=" .. tostring(antiDieState.toggled) ..
          " antiDieV2=" .. tostring(antiDieV2State.toggled) ..
          " antiFling=" .. tostring(antiFlingEnabled) ..
          " autoSwitch=" .. tostring(_S.autoSwitchSpeedEnabled) ..
          " resetBug=" .. tostring(_S.resetBugEnabled) ..
          " fov120=" .. tostring(_S.fov120Enabled) ..
          " stretchRez=" .. tostring(_S.stretchRezEnabled) ..
          " antiLag=" .. tostring(_S.antiLagEnabled) ..
          " heli=" .. tostring(heliEnabled))
end

_S._configLoaded = false
_S.loadConfig = function()
    local ok, err = pcall(_S._loadConfigRaw)
    if not ok then warn("[MAKIMA Config] erro ao carregar config: " .. tostring(err)) end
    _S._configLoaded = true
end

-- =============== KEYBIND HANDLER ===============

UIS.InputBegan:Connect(function(input, gp)
    -- [FIX controle] botoes de gamepad chegam com gp=true quando o Roblox os consome: nao bloquear
    if gp and not _S.isGamepadInput(input) then return end
    if UIS:GetFocusedTextBox() then return end
    local key = input.KeyCode
    if key == KB.AutoBat.kb then if not _S.autoBatEnabled then _S.enableAutoBat() else _S.disableAutoBat() end markConfigDirty() end
    if key == KB.AutoBat2.kb and KB.AutoBat2.kb ~= KB.AutoBat.kb then _S.toggleAutoBatSlot(2); markConfigDirty() end  -- [ADDED] keybind Auto Bat 2
    if key == KB.AutoLeft.kb then _S.toggleAutoPath("L") end
    if key == KB.AutoRight.kb then _S.toggleAutoPath("R") end
    if key == KB.TPFloor.kb then _S.runTPFloor() end
    if key == KB.DropBrainrot.kb then _S.runJumpDrop() end
    if key == KB.SpeedToggle.kb then _S.toggleCarryMode() end
    if key == KB.InstaReset.kb then triggerInstaReset() end
    if key == KB.ToggleManualSpeed.kb then manualSpeedEnabled = not manualSpeedEnabled; _S.WH_SPEED = _S.WH_getCurrentSpeed(); markConfigDirty() end
    if key == KB.HeliSpin.kb then
        toggleHelicopter()
    end
end)

-- =============== BUTTONS SYSTEM ===============
_G.MAKIMAButtonPositions = _G.MAKIMAButtonPositions or {}

_S.getDefaultButtonPosition = function(key)
    local btnW, btnH = 78, 50
    local pad = 6
    local startX = 14
    local startY = 14
    local defaults = {
        autoBat = {1, 1},
        autoBat2 = {3, 1},
        tpDown = {2, 1},
        instaReset = {1, 2},
        speedToggle = {2, 2},
        drop = {1, 3},
        autoLeft = {1, 4},
        autoRight = {2, 4},
        lagger = {3, 2},
        laggerCarry = {3, 3},
    }
    local d = defaults[key]
    if not d then return UDim2.new(0, 20, 0, 20) end
    return UDim2.new(0, startX + (d[1]-1)*(btnW+pad), 0, startY + (d[2]-1)*(btnH+pad))
end

-- Estilo dos botoes flutuantes do Makima Cenarios: vermelho com gradiente,
-- texto branco e borda branca (ligado = gradiente mais claro e borda grossa).
_S._paintFloatBtn = function(ref, on)
    if not ref or not ref.btn or not ref.btn.Parent then return end
    local btn = ref.btn
    local grad = btn:FindFirstChild("BtnGrad")
    if grad then
        grad.Enabled = true
        grad.Rotation = on and 135 or 125
        grad.Color = on and ColorSequence.new({
            ColorSequenceKeypoint.new(0.00, Color3.fromRGB(255, 150, 150)),
            ColorSequenceKeypoint.new(0.45, Color3.fromRGB(255, 35, 55)),
            ColorSequenceKeypoint.new(1.00, Color3.fromRGB(115, 0, 15)),
        }) or ColorSequence.new({
            ColorSequenceKeypoint.new(0.00, Color3.fromRGB(255, 70, 70)),
            ColorSequenceKeypoint.new(0.50, Color3.fromRGB(190, 20, 35)),
            ColorSequenceKeypoint.new(1.00, Color3.fromRGB(95, 0, 12)),
        })
    end
    btn.BackgroundColor3 = on and Color3.fromRGB(245, 25, 45) or Color3.fromRGB(170, 12, 28)
    local lbl = ref.lbl
    if lbl then
        lbl.TextColor3 = Color3.fromRGB(255, 255, 255)
        lbl.TextStrokeTransparency = on and 0.12 or 0.65
    end
    local stroke = ref.stroke
    if stroke then
        stroke.Color = Color3.fromRGB(255, 255, 255)
        stroke.Thickness = on and 3 or 1.5
        stroke.Transparency = on and 0 or 0.18
    end
end

_S.refreshFloatBorders = function()
    if not _S.buttonsRefs then return end
    for _, ref in pairs(_S.buttonsRefs) do
        if ref.getState and ref.btn and ref.btn.Parent then
            local okS, st = pcall(ref.getState)
            local on = okS and st == true
            if on ~= ref.lastOn then
                ref.lastOn = on
                _S._paintFloatBtn(ref, on)
            end
        end
    end
end
_S.floatBorderConn = RunService.Heartbeat:Connect(function() pcall(_S.refreshFloatBorders) end)

_S.buildFloatingButtons = function()
    if _S.buttonsGui then _S.buttonsGui:Destroy() end
    _S.buttonsRefs = {}
    if not _S.buttonsFloatEnabled then return end

    local gui = Instance.new("ScreenGui")
    gui.Name = "MAKIMA_Buttons"
    gui.ResetOnSpawn = false
    gui.IgnoreGuiInset = true
    gui.DisplayOrder = 2147483646
    gui.Parent = CoreGui
    _S.buttonsGui = gui

    local btnW, btnH = 78, 50
    local positions = _G.MAKIMAButtonPositions or {}

    local function makeBtn(key, label, callback, getState, accent)
        local holder = Instance.new("Frame", gui)
        holder.Name = "BtnHolder_" .. key
        holder.Size = UDim2.new(0, btnW, 0, btnH)
        holder.Position = positions[key] or _S.getDefaultButtonPosition(key)
        holder.BackgroundTransparency = 1
        holder.ZIndex = 1000

        local btn = Instance.new("TextButton", holder)
        btn.Size = UDim2.new(1, 0, 1, 0)
        btn.BackgroundColor3 = Color3.fromRGB(170, 12, 28)
        btn.BackgroundTransparency = 0
        btn.BorderSizePixel = 0
        btn.Text = ""
        btn.AutoButtonColor = false
        btn.ZIndex = 1001
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 14)
        local grad = Instance.new("UIGradient", btn)
        grad.Name = "BtnGrad"
        grad.Rotation = 125
        grad.Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0.00, Color3.fromRGB(255, 70, 70)),
            ColorSequenceKeypoint.new(0.50, Color3.fromRGB(190, 20, 35)),
            ColorSequenceKeypoint.new(1.00, Color3.fromRGB(95, 0, 12)),
        })
        local stroke = Instance.new("UIStroke", btn)
        stroke.Color = Color3.fromRGB(255, 255, 255)
        stroke.Thickness = 1.5
        stroke.Transparency = 0.18

        local lbl = Instance.new("TextLabel", btn)
        lbl.Name = "BtnLabel"
        lbl.Size = UDim2.new(1, -6, 1, -6)
        lbl.Position = UDim2.new(0, 3, 0, 3)
        lbl.BackgroundTransparency = 1
        lbl.Text = label
        lbl.TextColor3 = Color3.fromRGB(255, 255, 255)
        lbl.Font = Enum.Font.GothamBold
        lbl.TextSize = 10
        lbl.TextWrapped = true
        lbl.TextStrokeTransparency = 0.65
        lbl.ZIndex = 1002

        local pressing, dragging = false, false
        local pressPos, startPos = nil, nil
        local fired = false

        local function endPress()
            if not pressing then return end
            if not dragging then
                if fired then return end
                fired = true
                pcall(callback)
                task.delay(0.25, function() fired = false end)
            end
            pressing = false
            dragging = false
        end

        btn.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1
                or input.UserInputType == Enum.UserInputType.Touch then
                pressing = true
                dragging = false
                fired = false
                pressPos = input.Position
                startPos = holder.Position
            end
        end)

        UIS.InputChanged:Connect(function(input)
            if not pressing then return end
            if _S.buttonsLocked then return end
            if input.UserInputType ~= Enum.UserInputType.MouseMovement
                and input.UserInputType ~= Enum.UserInputType.Touch then return end
            local delta = input.Position - pressPos
            if not dragging and (math.abs(delta.X) > 6 or math.abs(delta.Y) > 6) then
                dragging = true
            end
            if dragging then
                holder.Position = UDim2.new(
                    startPos.X.Scale, startPos.X.Offset + delta.X,
                    startPos.Y.Scale, startPos.Y.Offset + delta.Y
                )
            end
        end)

        UIS.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1
                or input.UserInputType == Enum.UserInputType.Touch then
                if pressing then
                    if dragging then
                        local p = holder.Position
                        _G.MAKIMAButtonPositions[key] = UDim2.new(p.X.Scale, p.X.Offset, p.Y.Scale, p.Y.Offset)
                        markConfigDirty()
                        pcall(_S.doSaveConfig)
                    end
                    endPress()
                end
            end
        end)

        btn.Activated:Connect(function()
            if dragging then return end
            if pressing then endPress() end
        end)

        -- toggle: no estilo Cenarios, o estado aparece no gradiente/borda
        if getState then
            _S.floatToggleVisual = _S.floatToggleVisual or {}
            _S.floatToggleVisual[key] = function(on)
                local ref = _S.buttonsRefs[key]
                if ref then _S._paintFloatBtn(ref, on == true) end
            end
            local okState, st = pcall(getState)
            _S._paintFloatBtn({ btn = btn, lbl = lbl, stroke = stroke }, okState and st == true)
        end

        _S.buttonsRefs[key] = { holder = holder, btn = btn, lbl = lbl, stroke = stroke, getState = getState, accent = accent }
        return holder
    end

    makeBtn("autoBat", "AUTO\nBAT", function()
        _S.toggleAutoBatSlot(1)
    end, function() return _S.autoBatEnabled == true and _S.autoBatSlot ~= 2 end)
    makeBtn("autoBat2", "AUTO\nBAT 2", function()
        _S.toggleAutoBatSlot(2)
    end, function() return _S.autoBatEnabled == true and _S.autoBatSlot == 2 end, _S.BAT_SLOT2_COLOR)

    _S.refreshBatButtonLabels = function()
        local refs1 = _S.buttonsRefs and _S.buttonsRefs["autoBat"]
        local refs2 = _S.buttonsRefs and _S.buttonsRefs["autoBat2"]
        if refs1 and refs1.lbl and refs1.lbl.Parent then
            local m = _S.batConfigMode or "V1"
            refs1.lbl.Text = "AUTO\nBAT " .. m
        end
        if refs2 and refs2.lbl and refs2.lbl.Parent then
            local m2 = _S.batConfigMode2 or "NONE"
            refs2.lbl.Text = m2 == "NONE" and "AUTO\nBAT 2" or ("AUTO\nBAT " .. m2)
        end
    end
    pcall(_S.refreshBatButtonLabels)
    makeBtn("tpDown", "TP\nDOWN", function() _S.runTPFloor() end)
    makeBtn("instaReset", "INSTA\nRESET", function() triggerInstaReset() end)
    makeBtn("speedToggle", "CARRY\nSPD", function() _S.toggleCarryMode() end, function() return speedMode == true end)
    makeBtn("lagger", "NORMAL\nLAGGER", function() _S.toggleLaggerMode() end, function() return _S.laggerEnabled == true end)
    makeBtn("laggerCarry", "CARRY\nLAGGER", function() _S.toggleLaggerCarryMode() end, function() return _S.laggerCarryEnabled == true end)
    makeBtn("drop", "DROP\nBR", function() _S.runJumpDrop() end)

    makeBtn("autoLeft", "AUTO\nPLAY", function() _S.toggleAutoPath("L") end, function() return _S.autoLeftEnabled end)
    makeBtn("autoRight", "AUTO\nRIGHT", function() _S.toggleAutoPath("R") end, function() return _S.autoRightEnabled end)

    local scale = Instance.new("UIScale", gui)
    scale.Scale = _S.buttonsSize
end

_S.applyButtonsState = function()
    if _S.buttonsGui then _S.buttonsGui.Enabled = _S.buttonsFloatEnabled end
end

_S.applyButtonsSize = function(size)
    _S.buttonsSize = math.clamp(size, 0.30, 2.00)
    if _S.buttonsGui then
        local sc = _S.buttonsGui:FindFirstChildOfClass("UIScale")
        if not sc then sc = Instance.new("UIScale", _S.buttonsGui) end
        sc.Scale = _S.buttonsSize
    end
end

_S.rebuildButtons = function()
    _S.buildFloatingButtons()
    _S.applyButtonsState()
    _S.applyButtonsSize(_S.buttonsSize)
end

_S.resetButtonsPositions = function()
    _G.MAKIMAButtonPositions = {}
    if pbFrame then
        pbFrame.AnchorPoint = Vector2.new(0.5, 0)
        pbFrame.Position = UDim2.new(0.5, -140, 1, -66)
    end
    _S.rebuildButtons()
    markConfigDirty()
    pcall(_S.doSaveConfig)
end

-- =============== STEAL BAR POSITION ===============
_S.STEAL_BAR_FILE = "makima_stealbar_pos.json"

_S.loadStealBarPos = function()
    if type(isfile) == "function" and isfile(_S.STEAL_BAR_FILE) then
        local ok, data = pcall(function() return HS:JSONDecode(readfile(_S.STEAL_BAR_FILE)) end)
        if ok and data and type(data.xs)=="number" and type(data.ys)=="number" then
            return UDim2.new(data.xs, data.xo or 0, data.ys, data.yo or 0)
        end
    end
    return nil
end

_S.saveStealBarPos = function()
    if type(writefile) == "function" and pbFrame then
        local p = pbFrame.Position
        pcall(function()
            writefile(_S.STEAL_BAR_FILE, HS:JSONEncode({
                xs = p.X.Scale, xo = p.X.Offset,
                ys = p.Y.Scale, yo = p.Y.Offset
            }))
        end)
    end
end

_S.stealBarDragging = false
_S.stealBarDragStart = nil
_S.stealBarStartPos = nil

_S.setupStealBarDragging = function()
    if not pbFrame then return end
    pbFrame.InputBegan:Connect(function(input)
        if _S.lockStealBarEnabled then return end
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            _S.stealBarDragging = true
            _S.stealBarDragStart = input.Position
            _S.stealBarStartPos = pbFrame.Position
        end
    end)
    UIS.InputChanged:Connect(function(input)
        if not _S.stealBarDragging or _S.lockStealBarEnabled then return end
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            local delta = input.Position - _S.stealBarDragStart
            pbFrame.Position = UDim2.new(
                _S.stealBarStartPos.X.Scale, _S.stealBarStartPos.X.Offset + delta.X,
                _S.stealBarStartPos.Y.Scale, _S.stealBarStartPos.Y.Offset + delta.Y
            )
        end
    end)
    UIS.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            if _S.stealBarDragging then
                _S.stealBarDragging = false
                _S.saveStealBarPos()
                markConfigDirty()
            end
        end
    end)
end

-- =============== GUI ===============
_S.setAutoSwingVisual = nil
_S.setUnwalkVisual, _S.setMedusaVisual = nil, nil
_S.radInput = nil
_S.normalBox, _S.carryBox = nil, nil
_S.setAntiDieVisual, _S.setAntiDieV2Visual, _S.setAntiFlingVisual, _S.setAutoSwitchVisual, _S.setCooldownStealVisual = nil, nil, nil, nil, nil
_S.setFixedStealVisual = nil
_S.fixedStealPctBox = nil
_S.setCustomToolsVisual, _S.setRainbowToolsVisual, _S.setTransparentToolsVisual, _S.setCustomSoundsVisual, _S.setAttackAnimVisual = nil, nil, nil, nil, nil
_S.setBatModeV1Visual, _S.setBatModeV2Visual, _S.setBatModeCustomVisual = nil, nil, nil
_S.setBatModeV4Visual, _S.setBatModeV5Visual, _S.setBatModeV6Visual, _S.setBatModeV7Visual = nil, nil, nil, nil
_S.customBatSpeedBox, _S.customBatSpeedCloseBox, _S.customBatCloseRangeBox, _S.customBatAttackDistBox = nil, nil, nil, nil
_S.setCustomBatAutoSwingVisual = nil
_S.customBatContainer = nil
_S.setBypassAntiTPVisual = nil
_S.setBodyLockVisual = nil
_S.setFullModeVisual = nil
_S.setBypassMoveVisual = nil
_S.autoMeduseRadiusBox = nil
_S.autoMeduseCooldownBox = nil
_S.setAutoEquipBatVisual = nil
_S.setSkinChangerVisual, _S.setHeadlessVisual, _S.setKorbloxVisual = nil, nil, nil
_S.bypassAimbotSpeedBox = nil
_S.setV6TPBatModeVisual = nil
_S.setFullBatVisual = nil
_S.setResetBugVisual = nil
_S.setButtonsFloatVisual = nil
_S.buttonsSizeBox = nil
_S.setButtonsLockVisual = nil
_S.resetButtonsBtn = nil
_S.setHeliToggleVisual, _S.setAutoBrainrotVisual, _S.setIgnoreShiftLockVisual = nil, nil, nil
_S.heliLevelBtn = nil
_S.heliSpeedBoxes = {}
_S.setHoldJumpVisual = nil
_S.holdJumpForceBox = nil
_S.stretchRezFactorBox = nil

-- =============== EXTRA LOADERS ===============
_S.EXTRA_LOADERS = {
    RADAR = {
        label = "RADAR.exe",
        url = "",
        requiresKey = false,
    },
    ANTI_TP_BAT = {
        label = "PING BYPASS.exe",
        url = "",
        requiresKey = false,
    },
    TIMER = {
        label = "PACKET.exe",
        url = "",
        requiresKey = false,
    },
    SPIN_BOT = {
        label = "SPIN BOT",
        url = nil,
        requiresKey = false,
    },
}
_S.extraLoaderVisuals = {}

_S.showExtraLoaderWarning = function(key)
    local data = _S.EXTRA_LOADERS[key]
    if not data then return end
    warn(("[MAKIMA +] O loader '%s' requer uma KEY válida do Luarmor. Sem a key o Luarmor dá kick. Loader NÃO injetado automaticamente."):format(tostring(data.label)))
    pcall(function()
        local gui = CoreGui:FindFirstChild("MAKIMAHub")
        if not gui then return end
        local note = Instance.new("TextLabel")
        note.Size = UDim2.new(0, 300, 0, 60)
        note.Position = UDim2.new(0.5, -150, 0, 20)
        note.BackgroundColor3 = Color3.fromRGB(60, 20, 20)
        note.BorderSizePixel = 0
        note.Text = data.label .. " requer KEY do Luarmor.\nNão será injetado automaticamente."
        note.TextColor3 = Color3.fromRGB(255, 200, 200)
        note.Font = Enum.Font.GothamBold
        note.TextSize = 11
        note.TextWrapped = true
        note.ZIndex = 9999
        note.Parent = gui
        Instance.new("UICorner", note).CornerRadius = UDim.new(0, 8)
        task.delay(4, function() if note and note.Parent then note:Destroy() end end)
    end)
end

_S.injectExtraLoader = function(key, skipVisual, isUserAction)
    local data = _S.EXTRA_LOADERS[key]
    if not data then return end
    if _S.extraLoaderState[key] then return end
    if not data.url or data.url == "" then
        if not skipVisual and _S.extraLoaderVisuals[key] then _S.extraLoaderVisuals[key](false) end
        return
    end
    if data.requiresKey and not isUserAction then
        if not skipVisual and _S.extraLoaderVisuals[key] then _S.extraLoaderVisuals[key](false) end
        return
    end
    if data.requiresKey and isUserAction then
        _S.showExtraLoaderWarning(key)
        if not skipVisual and _S.extraLoaderVisuals[key] then _S.extraLoaderVisuals[key](false) end
        return
    end
    -- [FIX] cada loader executa NO MAXIMO UMA VEZ por partida (JobId); religar o toggle so reativa o estado
    _G.__MAKIMAExtraInjected = _G.__MAKIMAExtraInjected or {}
    local jobId = tostring(game.JobId)
    if _G.__MAKIMAExtraInjected[key] == jobId then
        _S.extraLoaderState[key] = true
        if not skipVisual and _S.extraLoaderVisuals[key] then _S.extraLoaderVisuals[key](true) end
        markConfigDirty()
        return
    end
    _G.__MAKIMAExtraInjected[key] = jobId
    _S.extraLoaderPending[key] = true
    task.spawn(function()
        local ok, err = pcall(function()
            local code = game:HttpGet(data.url)
            local fn = loadstring(code)
            if fn then fn() end
        end)
        if not ok then
            _S.extraLoaderPending[key] = nil
            if _G.__MAKIMAExtraInjected then _G.__MAKIMAExtraInjected[key] = nil end
            warn("[MAKIMA +] Erro ao injetar " .. tostring(data.label) .. ": " .. tostring(err))
            if not skipVisual and _S.extraLoaderVisuals[key] then _S.extraLoaderVisuals[key](false) end
        else
            _S.extraLoaderPending[key] = nil
            _S.extraLoaderState[key] = true
            if not skipVisual and _S.extraLoaderVisuals[key] then _S.extraLoaderVisuals[key](true) end
            markConfigDirty()
            pcall(_S.doSaveConfig)
        end
    end)
end

-- reinjeta, ao entrar no jogo, os loaders que estavam LIGADOS na config salva
_S.restoreExtraLoader = function(key)
    local data = _S.EXTRA_LOADERS[key]
    if not data or not data.url or data.url == "" then return end
    _S.extraLoaderRestoring[key] = true
    _S.extraLoaderState[key] = false
    task.spawn(function()
        _S.injectExtraLoader(key, false, false) -- executa uma unica vez (guarda por partida)
        local t0 = tick()
        while tick() - t0 < 90 and not _S.extraLoaderState[key]
            and _S.extraLoaderPending[key] and _S.extraLoaderRestoring[key] do
            task.wait(0.25)
        end
        local stillWanted = _S.extraLoaderRestoring[key]
        _S.extraLoaderRestoring[key] = nil
        if stillWanted and _S.extraLoaderVisuals[key] then
            _S.extraLoaderVisuals[key](_S.extraLoaderState[key] == true or _S.extraLoaderPending[key] == true)
        end
        markConfigDirty()
    end)
end

_S.GUI_POS_FILE = "makima_gui_pos.json"
_S.loadGuiPos = function()
    if type(isfile) == "function" and isfile(_S.GUI_POS_FILE) then
        local ok, data = pcall(function() return HS:JSONDecode(readfile(_S.GUI_POS_FILE)) end)
        if ok and data and type(data.x)=="number" and type(data.y)=="number" then return data.x, data.y end
    end
    return 20, 20
end

-- =============== PICKER (reescrito) ===============
-- Catalogo de reserva: garante que as opcoes SEMPRE aparecem, mesmo se o modulo de Custom Tools nao tiver carregado
_S.TOOL_ASSET_FALLBACK = {
    Knife          = { cat = "Bat",    label = "Knife (Faca)",       dynamic = true, view = 4.2 },
    Katana         = { cat = "Bat",    label = "Katana",             mesh = "rbxassetid://53528521", tex = "rbxassetid://53528524", scale = Vector3.new(1, 1, 1), view = 5.0 },
    Machado        = { cat = "Bat",    label = "Machado",            dynamic = true, view = 4.5 },
    Foice2         = { cat = "Bat",    label = "Foice 2",            dynamic = true, view = 5.0 },
    Adaga          = { cat = "Bat",    label = "Adaga",              dynamic = true, view = 3.8 },
    Adaga2         = { cat = "Bat",    label = "Adaga 2",            dynamic = true, view = 3.8 },
    Star           = { cat = "Bat",    label = "Star",               dynamic = true, view = 3.5 },
    Skull          = { cat = "Medusa", label = "Skull",              mesh = "rbxassetid://2050312704", tex = "rbxassetid://2050313393", scale = Vector3.new(1, 1, 1), view = 4.2 },
    GoldenDesertEagle = { cat = "Medusa", label = "Golden Desert Eagle", mesh = "rbxassetid://430251413", tex = "rbxassetid://435840335", scale = Vector3.new(0.01, 0.01, 0.01), view = 3.0 },
}

_S.openToolsPicker = function()
    pcall(function()
        local existing = CoreGui:FindFirstChild("MAKIMA_CustomToolsPicker")
        if existing then existing:Destroy() end
    end)

    local function getAssets()
        local a = _G.AmbitiousCustomToolAssets
        if type(a) ~= "table" or next(a) == nil then a = _S.TOOL_ASSET_FALLBACK end
        return a
    end
    local function getSkins()
        if type(_G.AmbitiousCustomToolSkins) ~= "table" then
            _G.AmbitiousCustomToolSkins = { Bat = "Knife", Medusa = "GoldenDesertEagle" }
        end
        return _G.AmbitiousCustomToolSkins
    end

    local picker = Instance.new("ScreenGui")
    picker.Name = "MAKIMA_CustomToolsPicker"; picker.ResetOnSpawn = false; picker.IgnoreGuiInset = true
    picker.DisplayOrder = 9999; picker.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    local okParent = pcall(function() picker.Parent = CoreGui end)
    if not okParent or not picker.Parent then
        pcall(function() picker.Parent = LP:WaitForChild("PlayerGui", 3) end)
    end

    local C_ROW_P = _S.hubBgWhite and Color3.fromRGB(230, 230, 230) or Color3.fromRGB(20, 20, 26)
    local C_BORDER2_P = _S.hubBgWhite and Color3.fromRGB(150, 150, 150) or (_S.hubBorder2Color or Color3.fromRGB(60, 60, 70))
    local C_KEY_BG_P = _S.hubBgWhite and Color3.fromRGB(210, 210, 210) or Color3.fromRGB(28, 28, 34)
    local C_ACCENT2_P = _S.hubColor or Color3.fromRGB(120, 120, 255)
    local C_DIM_P = _S.hubBgWhite and Color3.fromRGB(120, 120, 120) or Color3.fromRGB(160, 160, 170)
    local C_WHITE_P = Color3.fromRGB(255, 255, 255)

    local backdrop = Instance.new("TextButton", picker)
    backdrop.Size = UDim2.new(1, 0, 1, 0); backdrop.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    backdrop.BackgroundTransparency = 0.5; backdrop.BorderSizePixel = 0; backdrop.Text = ""
    backdrop.AutoButtonColor = false; backdrop.ZIndex = 1
    backdrop.Activated:Connect(function() if picker.Parent then picker:Destroy() end end)

    local frame = Instance.new("Frame", picker)
    frame.Size = UDim2.new(0, 360, 0, 400); frame.Position = UDim2.new(0.5, -180, 0.5, -200)
    frame.BackgroundColor3 = _S.hubBgWhite and Color3.fromRGB(245, 245, 245) or Color3.fromRGB(12, 12, 16)
    frame.BorderSizePixel = 0; frame.ZIndex = 2; frame.Active = true
    Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 12)
    local fs = Instance.new("UIStroke", frame); fs.Color = C_BORDER2_P; fs.Thickness = 1

    local title = Instance.new("TextLabel", frame)
    title.Size = UDim2.new(1, -56, 0, 38); title.Position = UDim2.new(0, 14, 0, 2)
    title.BackgroundTransparency = 1; title.Text = "CUSTOM TOOLS SELECTOR"; title.ZIndex = 3
    title.TextColor3 = C_ACCENT2_P; title.Font = Enum.Font.GothamBlack; title.TextSize = 13
    title.TextXAlignment = Enum.TextXAlignment.Left

    local close = Instance.new("TextButton", frame)
    close.Size = UDim2.new(0, 30, 0, 30); close.Position = UDim2.new(1, -38, 0, 6)
    close.BackgroundColor3 = C_ROW_P; close.BorderSizePixel = 0; close.Text = "X"; close.ZIndex = 3
    close.TextColor3 = C_ACCENT2_P; close.Font = Enum.Font.GothamBlack; close.TextSize = 12
    Instance.new("UICorner", close).CornerRadius = UDim.new(0, 7)
    close.Activated:Connect(function() if picker.Parent then picker:Destroy() end end)

    local tabsHolder = Instance.new("Frame", frame)
    tabsHolder.Size = UDim2.new(1, -24, 0, 34); tabsHolder.Position = UDim2.new(0, 12, 0, 46)
    tabsHolder.BackgroundColor3 = C_ROW_P; tabsHolder.BorderSizePixel = 0; tabsHolder.ZIndex = 3
    Instance.new("UICorner", tabsHolder).CornerRadius = UDim.new(0, 8)

    local page = Instance.new("ScrollingFrame", frame)
    page.Size = UDim2.new(1, -24, 1, -94); page.Position = UDim2.new(0, 12, 0, 86)
    page.BackgroundTransparency = 1; page.BorderSizePixel = 0; page.ZIndex = 3
    page.ScrollBarThickness = 4; page.CanvasSize = UDim2.new(0, 0, 0, 0)
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.ScrollingDirection = Enum.ScrollingDirection.Y

    local grid = Instance.new("UIGridLayout", page)
    grid.CellPadding = UDim2.new(0, 8, 0, 8); grid.CellSize = UDim2.new(0.5, -8, 0, 140)
    grid.SortOrder = Enum.SortOrder.LayoutOrder
    grid.HorizontalAlignment = Enum.HorizontalAlignment.Left

    local currentCat = "Bat"
    local tabButtons = {}
    local cards = {}
    local renderCards

    local function refreshTabs()
        for cat, btn in pairs(tabButtons) do
            btn.TextColor3 = (cat == currentCat) and C_WHITE_P or C_DIM_P
            btn.BackgroundColor3 = (cat == currentCat) and C_ACCENT2_P or C_ROW_P
        end
    end

    local function clearCards()
        for _, c in ipairs(cards) do if c and c.Parent then c:Destroy() end end
        table.clear(cards)
    end

    local function addCard(key, def, order)
        local skins = getSkins()
        local card = Instance.new("Frame", page)
        card.BackgroundColor3 = C_ROW_P; card.BorderSizePixel = 0; card.LayoutOrder = order; card.ZIndex = 4
        Instance.new("UICorner", card).CornerRadius = UDim.new(0, 8)
        local cs = Instance.new("UIStroke", card)
        cs.Color = (skins[def.cat] == key) and C_ACCENT2_P or C_BORDER2_P
        table.insert(cards, card)

        local previewOk = false
        if def.mesh and def.mesh ~= "" then
            previewOk = pcall(function()
                local vp = Instance.new("ViewportFrame", card)
                vp.Size = UDim2.new(1, -12, 0, 92); vp.Position = UDim2.new(0, 6, 0, 6)
                vp.BackgroundColor3 = Color3.fromRGB(248, 248, 248); vp.BorderSizePixel = 0; vp.ZIndex = 5
                vp.Ambient = Color3.fromRGB(190, 190, 200); vp.LightColor = Color3.fromRGB(255, 255, 255)
                Instance.new("UICorner", vp).CornerRadius = UDim.new(0, 6)
                local cam = Instance.new("Camera", vp); cam.FieldOfView = 45; vp.CurrentCamera = cam
                local part = Instance.new("Part", vp)
                part.Anchored = true; part.CanCollide = false; part.Size = Vector3.new(1, 1, 1)
                local mesh = Instance.new("SpecialMesh", part)
                mesh.MeshType = Enum.MeshType.FileMesh
                mesh.MeshId = def.mesh; mesh.TextureId = def.tex or ""
                mesh.Scale = def.scale or Vector3.new(1, 1, 1)
                cam.CFrame = CFrame.new(Vector3.new(0, 1.2, def.view or 4), Vector3.new(0, 0, 0))
            end)
        end
        if not previewOk then
            local ph = Instance.new("TextLabel", card)
            ph.Size = UDim2.new(1, -12, 0, 92); ph.Position = UDim2.new(0, 6, 0, 6)
            ph.BackgroundColor3 = Color3.fromRGB(40, 40, 48); ph.BorderSizePixel = 0; ph.ZIndex = 5
            ph.Text = string.upper(def.label or key); ph.TextColor3 = C_WHITE_P
            ph.Font = Enum.Font.GothamBlack; ph.TextSize = 12; ph.TextWrapped = true
            Instance.new("UICorner", ph).CornerRadius = UDim.new(0, 6)
        end

        local label = Instance.new("TextLabel", card)
        label.Size = UDim2.new(1, -12, 0, 18); label.Position = UDim2.new(0, 6, 0, 102)
        label.BackgroundTransparency = 1; label.Text = def.label or key; label.ZIndex = 5
        label.TextColor3 = C_ACCENT2_P; label.Font = Enum.Font.GothamBold; label.TextSize = 10; label.TextWrapped = true

        local pick = Instance.new("TextButton", card)
        pick.Size = UDim2.new(1, -12, 0, 24); pick.Position = UDim2.new(0, 6, 1, -30)
        pick.BackgroundColor3 = C_KEY_BG_P; pick.BorderSizePixel = 0; pick.ZIndex = 5
        pick.Text = (skins[def.cat] == key) and "SELECTED" or "USE"
        pick.TextColor3 = C_WHITE_P; pick.Font = Enum.Font.GothamBlack; pick.TextSize = 10
        Instance.new("UICorner", pick).CornerRadius = UDim.new(0, 6)

        pick.Activated:Connect(function()
            getSkins()[def.cat] = key
            if _G.AmbitiousSetCustomToolSkin then pcall(_G.AmbitiousSetCustomToolSkin, def.cat, key) end
            renderCards()
            markConfigDirty()
            pcall(_S.doSaveConfig)
        end)
    end

    renderCards = function()
        clearCards()
        local keys = {}
        for key, def in pairs(getAssets()) do
            if def.cat == currentCat then table.insert(keys, key) end
        end
        table.sort(keys)
        for i, key in ipairs(keys) do
            local ok, err = pcall(addCard, key, getAssets()[key], i)
            if not ok then warn("[MAKIMA Picker] erro no card " .. tostring(key) .. ": " .. tostring(err)) end
        end
    end

    local function setCategory(cat)
        currentCat = cat
        refreshTabs()
        renderCards()
    end

    for i, cat in ipairs({ "Bat", "Medusa" }) do
        local b = Instance.new("TextButton", tabsHolder)
        b.Size = UDim2.new(0.5, -6, 1, -6)
        b.Position = UDim2.new((i - 1) * 0.5, 3, 0, 3)
        b.BackgroundColor3 = C_ROW_P; b.BorderSizePixel = 0; b.ZIndex = 4
        b.Text = string.upper(cat); b.TextColor3 = C_DIM_P; b.Font = Enum.Font.GothamBlack; b.TextSize = 10
        Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
        tabButtons[cat] = b
        b.Activated:Connect(function() setCategory(cat) end)
    end

    -- Botao para abrir o ajustador de posicao/escala
    local adjBtn = Instance.new("TextButton", frame)
    adjBtn.Size = UDim2.new(1, -24, 0, 28); adjBtn.Position = UDim2.new(0, 12, 1, -38)
    adjBtn.BackgroundColor3 = C_KEY_BG_P; adjBtn.BorderSizePixel = 0; adjBtn.ZIndex = 3
    adjBtn.Text = "⚙  AJUSTAR POSICAO / ESCALA"; adjBtn.TextColor3 = C_ACCENT2_P
    adjBtn.Font = Enum.Font.GothamBlack; adjBtn.TextSize = 11
    Instance.new("UICorner", adjBtn).CornerRadius = UDim.new(0, 7)
    -- Reajusta pagina para nao sobrepor o botao
    page.Size = UDim2.new(1, -24, 1, -132)
    adjBtn.Activated:Connect(function()
        local skins = getSkins()
        local skinKey = skins[currentCat] or "Knife"
        if picker.Parent then picker:Destroy() end
        _S.openToolAdjuster(skinKey)
    end)

    setCategory("Bat")
end

-- =====================================================
-- AJUSTADOR DE POSICAO/ESCALA/SOM DA TOOL (IN-GAME)
-- =====================================================
_S.openToolAdjuster = function(skinKey)
    skinKey = skinKey or "Knife"
    pcall(function()
        local ex = CoreGui:FindFirstChild("MAKIMA_ToolAdjuster")
        if ex then ex:Destroy() end
    end)

    local ov = _G.AmbitiousSkinOverrides and _G.AmbitiousSkinOverrides[skinKey]
    local assets = (_G.AmbitiousCustomToolAssets and _G.AmbitiousCustomToolAssets[skinKey])
                or _S.TOOL_ASSET_FALLBACK[skinKey] or {}

    local baseC0 = assets.c0 or CFrame.new(0,0,0)
    local baseScale = assets.scale and assets.scale.X or 1.0

    local vals = {
        ox    = ov and ov.ox    or baseC0.X,
        oy    = ov and ov.oy    or baseC0.Y,
        oz    = ov and ov.oz    or baseC0.Z,
        rx    = ov and ov.rx    or math.deg(select(1, baseC0:ToEulerAnglesXYZ())),
        ry    = ov and ov.ry    or math.deg(select(2, baseC0:ToEulerAnglesXYZ())),
        rz    = ov and ov.rz    or math.deg(select(3, baseC0:ToEulerAnglesXYZ())),
        scale = ov and ov.scale or baseScale,
    }

    -- Catálogo de sons disponíveis para escolha
    local SOUND_OPTIONS = {
        { label = "Faca (padrão)",   ids = { "rbxassetid://7801336419", "rbxassetid://129582509517716" }, minDelay = 0.73 },
        { label = "Faca (som 2)",    ids = { "rbxassetid://129582509517716" }, minDelay = 0.73 },
    }

    -- Descobre qual opção está atualmente configurada para esse skin
    local function getCurrentSoundIdx()
        local sk = _G.AmbitiousGetSkinSounds and _G.AmbitiousGetSkinSounds()
        local cur = sk and sk[skinKey]
        if not cur then return 1 end
        for i, opt in ipairs(SOUND_OPTIONS) do
            if opt.id and opt.id == cur.id then return i end
            if opt.ids and cur.ids and opt.ids[1] == cur.ids[1] then return i end
        end
        return 1
    end

    local CA = _S.hubColor or Color3.fromRGB(120, 120, 255)
    local CB = _S.hubBgWhite and Color3.fromRGB(245,245,245) or Color3.fromRGB(12,12,16)
    local CR = _S.hubBgWhite and Color3.fromRGB(230,230,230) or Color3.fromRGB(20,20,26)
    local CW = Color3.fromRGB(255,255,255)
    local CD = _S.hubBgWhite and Color3.fromRGB(100,100,100) or Color3.fromRGB(160,160,170)

    local gui2 = Instance.new("ScreenGui")
    gui2.Name = "MAKIMA_ToolAdjuster"; gui2.ResetOnSpawn = false; gui2.IgnoreGuiInset = true
    gui2.DisplayOrder = 10000; gui2.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    local ok2 = pcall(function() gui2.Parent = CoreGui end)
    if not ok2 or not gui2.Parent then
        pcall(function() gui2.Parent = LP:WaitForChild("PlayerGui", 3) end)
    end

    -- Altura total: 7 linhas * 42 + cabecalho(44) + secao sons(100) + botoes(44) + padding
    local W = 320
    local panel = Instance.new("Frame", gui2)
    panel.Size = UDim2.new(0, W, 0, 10); panel.Position = UDim2.new(0.5, -W/2, 0.5, -200)
    panel.BackgroundColor3 = CB; panel.BorderSizePixel = 0; panel.Active = true; panel.ZIndex = 2
    panel.AutomaticSize = Enum.AutomaticSize.Y
    Instance.new("UICorner", panel).CornerRadius = UDim.new(0, 12)
    local ps = Instance.new("UIStroke", panel); ps.Color = CA; ps.Thickness = 1

    -- Drag (apenas pelo header)
    local dragging, dragS, startP = false, nil, nil
    panel.InputBegan:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
            dragging = true; dragS = inp.Position; startP = panel.Position
        end
    end)
    local UIS = game:GetService("UserInputService")
    local _dragConn = UIS.InputChanged:Connect(function(inp)
        if dragging and (inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch) then
            local d = inp.Position - dragS
            panel.Position = UDim2.new(startP.X.Scale, startP.X.Offset + d.X, startP.Y.Scale, startP.Y.Offset + d.Y)
        end
    end)
    local _dragEnd = UIS.InputEnded:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
    gui2.Destroying:Connect(function() pcall(function() _dragConn:Disconnect() end); pcall(function() _dragEnd:Disconnect() end) end)

    local content = Instance.new("Frame", panel)
    content.Size = UDim2.new(1, 0, 0, 0); content.BackgroundTransparency = 1
    content.AutomaticSize = Enum.AutomaticSize.Y; content.ZIndex = 2
    local contentLayout = Instance.new("UIListLayout", content)
    contentLayout.Padding = UDim.new(0, 0); contentLayout.SortOrder = Enum.SortOrder.LayoutOrder
    local contentPad = Instance.new("UIPadding", content)
    contentPad.PaddingLeft = UDim.new(0, 10); contentPad.PaddingRight = UDim.new(0, 10)
    contentPad.PaddingBottom = UDim.new(0, 10)

    -- Cabecalho
    local header = Instance.new("Frame", content)
    header.Size = UDim2.new(1, 0, 0, 40); header.BackgroundTransparency = 1
    header.ZIndex = 3; header.LayoutOrder = 0

    local titleL = Instance.new("TextLabel", header)
    titleL.Size = UDim2.new(1, -44, 1, 0); titleL.Position = UDim2.new(0, 2, 0, 0)
    titleL.BackgroundTransparency = 1; titleL.ZIndex = 3
    titleL.Text = "⚙  " .. string.upper(skinKey)
    titleL.TextColor3 = CA; titleL.Font = Enum.Font.GothamBlack; titleL.TextSize = 12
    titleL.TextXAlignment = Enum.TextXAlignment.Left

    local closeBtn = Instance.new("TextButton", header)
    closeBtn.Size = UDim2.new(0, 28, 0, 28); closeBtn.Position = UDim2.new(1, -28, 0.5, -14)
    closeBtn.BackgroundColor3 = CR; closeBtn.BorderSizePixel = 0; closeBtn.ZIndex = 3
    closeBtn.Text = "X"; closeBtn.TextColor3 = CA; closeBtn.Font = Enum.Font.GothamBlack; closeBtn.TextSize = 11
    Instance.new("UICorner", closeBtn).CornerRadius = UDim.new(0, 6)
    closeBtn.Activated:Connect(function() if gui2.Parent then gui2:Destroy() end end)

    -- Funcao interna de update live (sem recriar replica)
    local function pushLive()
        if not _G.AmbitiousSkinOverrides then return end
        _G.AmbitiousSkinOverrides[skinKey] = {
            ox = vals.ox, oy = vals.oy, oz = vals.oz,
            rx = vals.rx, ry = vals.ry, rz = vals.rz,
            scale = vals.scale,
        }
        if _G.AmbitiousLiveUpdateReplica then
            pcall(_G.AmbitiousLiveUpdateReplica, skinKey)
        end
    end

    -- Cria uma linha de ajuste: label | [−] valor [+]
    local function makeRow(labelTxt, field, step, fmt, lo)
        local row = Instance.new("Frame", content)
        row.Size = UDim2.new(1, 0, 0, 38); row.BackgroundColor3 = CR
        row.BorderSizePixel = 0; row.ZIndex = 3; row.LayoutOrder = lo
        Instance.new("UICorner", row).CornerRadius = UDim.new(0, 7)
        local rp = Instance.new("UIPadding", row)
        rp.PaddingTop = UDim.new(0, 1); rp.PaddingBottom = UDim.new(0, 1)

        local lbl = Instance.new("TextLabel", row)
        lbl.Size = UDim2.new(0, 68, 1, 0); lbl.Position = UDim2.new(0, 6, 0, 0)
        lbl.BackgroundTransparency = 1; lbl.Text = labelTxt; lbl.ZIndex = 4
        lbl.TextColor3 = CD; lbl.Font = Enum.Font.GothamBold; lbl.TextSize = 10
        lbl.TextXAlignment = Enum.TextXAlignment.Left

        local valLbl = Instance.new("TextLabel", row)
        valLbl.Size = UDim2.new(0, 60, 1, 0); valLbl.Position = UDim2.new(0.5, -30, 0, 0)
        valLbl.BackgroundTransparency = 1; valLbl.ZIndex = 4
        valLbl.TextColor3 = CW; valLbl.Font = Enum.Font.GothamBlack; valLbl.TextSize = 11

        local function updateDisplay()
            valLbl.Text = string.format(fmt or "%.2f", vals[field])
        end
        updateDisplay()

        local function mkBtn(txt, posX)
            local b = Instance.new("TextButton", row)
            b.Size = UDim2.new(0, 30, 0, 26); b.Position = UDim2.new(posX, 0, 0.5, -13)
            b.BackgroundColor3 = Color3.fromRGB(40,40,52); b.BorderSizePixel = 0; b.ZIndex = 4
            b.Text = txt; b.TextColor3 = CW; b.Font = Enum.Font.GothamBlack; b.TextSize = 15
            Instance.new("UICorner", b).CornerRadius = UDim.new(0, 5)
            return b
        end
        local btnM = mkBtn("−", 0, true); btnM.Position = UDim2.new(0, 72, 0.5, -13)
        local btnP = mkBtn("+", 0, false); btnP.Position = UDim2.new(1, -32, 0.5, -13)

        local function change(delta)
            vals[field] = vals[field] + delta
            updateDisplay()
            pushLive()
        end

        local function holdLoop(btn, delta)
            local held = false
            btn.MouseButton1Down:Connect(function()
                held = true; change(delta)
                task.spawn(function()
                    task.wait(0.35)
                    while held do change(delta); task.wait(0.07) end
                end)
            end)
            local function stop() held = false end
            btn.MouseButton1Up:Connect(stop); btn.MouseLeave:Connect(stop)
        end
        holdLoop(btnM, -step); holdLoop(btnP, step)
        return row
    end

    -- Separador visual
    local function makeSep(label, lo)
        local sep = Instance.new("Frame", content)
        sep.Size = UDim2.new(1, 0, 0, 24); sep.BackgroundTransparency = 1
        sep.ZIndex = 3; sep.LayoutOrder = lo
        local sl = Instance.new("TextLabel", sep)
        sl.Size = UDim2.new(1, 0, 1, 0); sl.BackgroundTransparency = 1; sl.ZIndex = 3
        sl.Text = label; sl.TextColor3 = CA; sl.Font = Enum.Font.GothamBlack; sl.TextSize = 10
        sl.TextXAlignment = Enum.TextXAlignment.Left
    end

    makeSep("— POSICAO", 1)
    makeRow("Pos X",  "ox",    0.05, "%.2f", 2)
    makeRow("Pos Y",  "oy",    0.05, "%.2f", 3)
    makeRow("Pos Z",  "oz",    0.05, "%.2f", 4)
    makeSep("— ROTACAO", 5)
    makeRow("Rot X°", "rx",    5,    "%.0f°", 6)
    makeRow("Rot Y°", "ry",    5,    "%.0f°", 7)
    makeRow("Rot Z°", "rz",    5,    "%.0f°", 8)
    makeSep("— ESCALA", 9)
    makeRow("Escala", "scale", 0.02, "%.2f", 10)

    -- ==== SECAO DE SONS ====
    makeSep("— SOM AO BATER", 11)

    local soundIdx = getCurrentSoundIdx()
    local soundRow = Instance.new("Frame", content)
    soundRow.Size = UDim2.new(1, 0, 0, 38); soundRow.BackgroundColor3 = CR
    soundRow.BorderSizePixel = 0; soundRow.ZIndex = 3; soundRow.LayoutOrder = 12
    Instance.new("UICorner", soundRow).CornerRadius = UDim.new(0, 7)

    local soundLbl = Instance.new("TextLabel", soundRow)
    soundLbl.Size = UDim2.new(1, -68, 1, 0); soundLbl.Position = UDim2.new(0, 8, 0, 0)
    soundLbl.BackgroundTransparency = 1; soundLbl.ZIndex = 4
    soundLbl.TextColor3 = CW; soundLbl.Font = Enum.Font.GothamBold; soundLbl.TextSize = 10
    soundLbl.TextXAlignment = Enum.TextXAlignment.Left
    soundLbl.TextWrapped = true

    local function updateSoundLabel()
        soundLbl.Text = SOUND_OPTIONS[soundIdx].label
    end
    updateSoundLabel()

    local function mkSndBtn(txt, posX)
        local b = Instance.new("TextButton", soundRow)
        b.Size = UDim2.new(0, 28, 0, 26); b.Position = UDim2.new(posX, 0, 0.5, -13)
        b.BackgroundColor3 = Color3.fromRGB(40,40,52); b.BorderSizePixel = 0; b.ZIndex = 4
        b.Text = txt; b.TextColor3 = CW; b.Font = Enum.Font.GothamBlack; b.TextSize = 13
        Instance.new("UICorner", b).CornerRadius = UDim.new(0, 5)
        return b
    end
    local sndPrev = mkSndBtn("◀", 0); sndPrev.Position = UDim2.new(1, -62, 0.5, -13)
    local sndNext = mkSndBtn("▶", 0); sndNext.Position = UDim2.new(1, -32, 0.5, -13)

    local function applySound()
        if _G.AmbitiousSetSkinSound then
            local opt = SOUND_OPTIONS[soundIdx]
            local data
            if opt.ids then
                data = { ids = opt.ids, minDelay = opt.minDelay }
            else
                data = { id = opt.id, minDelay = opt.minDelay }
            end
            pcall(_G.AmbitiousSetSkinSound, skinKey, data)
        end
    end

    sndPrev.Activated:Connect(function()
        soundIdx = soundIdx - 1
        if soundIdx < 1 then soundIdx = #SOUND_OPTIONS end
        updateSoundLabel(); applySound()
    end)
    sndNext.Activated:Connect(function()
        soundIdx = soundIdx + 1
        if soundIdx > #SOUND_OPTIONS then soundIdx = 1 end
        updateSoundLabel(); applySound()
    end)

    -- ==== BOTOES INFERIORES ====
    local btnRow = Instance.new("Frame", content)
    btnRow.Size = UDim2.new(1, 0, 0, 36); btnRow.BackgroundTransparency = 1
    btnRow.ZIndex = 3; btnRow.LayoutOrder = 20

    local resetBtn = Instance.new("TextButton", btnRow)
    resetBtn.Size = UDim2.new(0.48, -4, 1, -4); resetBtn.Position = UDim2.new(0, 0, 0, 2)
    resetBtn.BackgroundColor3 = Color3.fromRGB(80,30,30); resetBtn.BorderSizePixel = 0; resetBtn.ZIndex = 3
    resetBtn.Text = "RESET"; resetBtn.TextColor3 = CW; resetBtn.Font = Enum.Font.GothamBlack; resetBtn.TextSize = 11
    Instance.new("UICorner", resetBtn).CornerRadius = UDim.new(0, 7)
    resetBtn.Activated:Connect(function()
        if _G.AmbitiousSkinOverrides then _G.AmbitiousSkinOverrides[skinKey] = nil end
        if _G.AmbitiousApplySkinOverride then pcall(_G.AmbitiousApplySkinOverride, skinKey) end
        if gui2.Parent then gui2:Destroy() end
        task.defer(function() _S.openToolAdjuster(skinKey) end)
    end)

    local backBtn = Instance.new("TextButton", btnRow)
    backBtn.Size = UDim2.new(0.48, -4, 1, -4); backBtn.Position = UDim2.new(0.52, 4, 0, 2)
    backBtn.BackgroundColor3 = CR; backBtn.BorderSizePixel = 0; backBtn.ZIndex = 3
    backBtn.Text = "← PICKER"; backBtn.TextColor3 = CA; backBtn.Font = Enum.Font.GothamBlack; backBtn.TextSize = 11
    Instance.new("UICorner", backBtn).CornerRadius = UDim.new(0, 7)
    backBtn.Activated:Connect(function()
        if gui2.Parent then gui2:Destroy() end
        task.defer(_S.openToolsPicker)
    end)
end

-- =============== LOGO MAKIMA (imagem enviada pelo Isaac) ===============
-- Foto 256x256 (recorte quadrado da imagem original), embutida em base64 e
-- gravada em MakimaHubLogo.jpg a cada execucao, como no Auto Steal.
local MAKIMA_LOGO_B64 = {
    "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",
    "at++eeGhM//Z",
}

local function _makimaB64Decode(data)
    local b = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
    local map = {}
    for i = 1, #b do map[b:sub(i, i)] = i - 1 end
    data = data:gsub("[^%w%+%/%=]", "")
    local out = {}
    for i = 1, #data, 4 do
        local c1 = map[data:sub(i, i)] or 0
        local c2 = map[data:sub(i + 1, i + 1)] or 0
        local c3 = map[data:sub(i + 2, i + 2)] or 0
        local c4 = map[data:sub(i + 3, i + 3)] or 0
        local n = c1 * 262144 + c2 * 4096 + c3 * 64 + c4
        table.insert(out, string.char(math.floor(n / 65536) % 256))
        if data:sub(i + 2, i + 2) ~= "=" then table.insert(out, string.char(math.floor(n / 256) % 256)) end
        if data:sub(i + 3, i + 3) ~= "=" then table.insert(out, string.char(n % 256)) end
    end
    return table.concat(out)
end

local function _makimaLogoAsset()
    local ok, asset = pcall(function()
        if not (writefile and getcustomasset) then return nil end
        writefile("MakimaHubLogo.jpg", _makimaB64Decode(table.concat(MAKIMA_LOGO_B64)))
        return getcustomasset("MakimaHubLogo.jpg")
    end)
    if ok then return asset end
    return nil
end

-- =============== CONSTRUÇÃO DA GUI ===============
_S.buildGui = function()
    local oldGui = CoreGui:FindFirstChild("MAKIMAHub")
    if oldGui then oldGui:Destroy() end


    local gui = Instance.new("ScreenGui")
    gui.Name = "MAKIMAHub"; gui.ResetOnSpawn = false; gui.DisplayOrder = 10
    gui.IgnoreGuiInset = true; gui.Parent = CoreGui

    _S.backgroundImage = Instance.new("ImageLabel", gui)
    _S.backgroundImage.Name = "HubBackground"
    _S.backgroundImage.Size = UDim2.new(1, 0, 1, 0); _S.backgroundImage.BackgroundTransparency = 1
    _S.backgroundImage.ImageTransparency = 0.35; _S.backgroundImage.ScaleType = Enum.ScaleType.Crop
    _S.backgroundImage.ZIndex = 0; _S.backgroundImage.Visible = false

    local C_BG      = _S.hubBgWhite and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(8, 8, 12)
    local C_PANEL   = _S.hubBgWhite and Color3.fromRGB(240, 240, 240) or Color3.fromRGB(14, 14, 18)
    local C_BLOCK   = _S.hubBgWhite and Color3.fromRGB(230, 230, 230) or Color3.fromRGB(12, 12, 16)
    local C_ROW     = _S.hubBgWhite and Color3.fromRGB(220, 220, 220) or Color3.fromRGB(18, 18, 24)
    local C_ROW_HOV = _S.hubBgWhite and Color3.fromRGB(200, 200, 200) or Color3.fromRGB(26, 26, 32)
    local C_BORDER  = _S.hubBgWhite and Color3.fromRGB(180, 180, 180) or _S.hubBorderColor
    local C_BORDER2 = _S.hubBgWhite and Color3.fromRGB(150, 150, 150) or _S.hubBorder2Color
    local C_DIM     = _S.hubBgWhite and Color3.fromRGB(150, 150, 150) or _S.hubDimColor
    local C_WHITE   = Color3.fromRGB(255, 255, 255)
    local C_ON_BG   = _S.hubBgWhite and Color3.fromRGB(180, 180, 180) or _S.hubBgColor
    local C_OFF_BG  = _S.hubBgWhite and Color3.fromRGB(200, 200, 200) or Color3.fromRGB(22, 22, 28)
    local C_KEY_BG  = _S.hubBgWhite and Color3.fromRGB(210, 210, 210) or Color3.fromRGB(20, 20, 26)
    local C_CARRY_COLOR = Color3.fromRGB(220, 180, 60)
    local TEXT_PRIMARY = _S.hubBgWhite and Color3.fromRGB(0, 0, 0) or Color3.fromRGB(230, 230, 230)
    local TEXT_MUTED = _S.hubBgWhite and Color3.fromRGB(90, 90, 90) or C_DIM

    local TAB_INACTIVE_BG = _S.hubBgWhite and Color3.fromRGB(230, 230, 230) or Color3.fromRGB(30, 30, 38)
    local TAB_INACTIVE_TXT = _S.hubBgWhite and Color3.fromRGB(80, 80, 80) or Color3.fromRGB(160, 160, 170)
    local TAB_ACTIVE_BG = _S.hubBgWhite and Color3.fromRGB(40, 40, 48) or Color3.fromRGB(245, 245, 250)
    local TAB_ACTIVE_TXT = _S.hubBgWhite and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(20, 20, 25)
    local TAB_HOVER_BG = _S.hubBgWhite and Color3.fromRGB(200, 200, 200) or Color3.fromRGB(50, 50, 60)

    local HEADER_H = 95
    local SIDEBAR_W = 72
    local BASE_MAIN_W = 275
    local BASE_MAIN_H = 600
    local savedX, savedY = _S.loadGuiPos()

    shadowFrame = Instance.new("Frame", gui)
    shadowFrame.Name = "Shadow"
    shadowFrame.Size = UDim2.new(0, BASE_MAIN_W + 6, 0, BASE_MAIN_H + 6)
    shadowFrame.Position = UDim2.new(0, savedX+3, 0, savedY+3)
    shadowFrame.BackgroundColor3 = Color3.fromRGB(0,0,0); shadowFrame.BackgroundTransparency = 1
    shadowFrame.BorderSizePixel = 0; shadowFrame.ZIndex = 2
    Instance.new("UICorner", shadowFrame).CornerRadius = UDim.new(0, 18)

    mainFrame = Instance.new("Frame", gui)
    mainFrame.Name = "Main"; mainFrame.Size = UDim2.new(0, BASE_MAIN_W, 0, BASE_MAIN_H)
    mainFrame.Position = UDim2.new(0, savedX, 0, savedY)
    if _S.hubRebuildState and _S.hubRebuildState.pos then mainFrame.Position = _S.hubRebuildState.pos end
    mainFrame.BackgroundColor3 = C_BG; mainFrame.BackgroundTransparency = 0.15
    mainFrame.BorderSizePixel = 0; mainFrame.ClipsDescendants = true; mainFrame.ZIndex = 3
    Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0, 16)
    local mainStroke = Instance.new("UIStroke", mainFrame)
    mainStroke.Color = C_BORDER2; mainStroke.Thickness = 1

    local mainScale = Instance.new("UIScale", mainFrame)
    mainScale.Scale = _S.uiScale or 1.0
    _S.mainScaleObj = mainScale

    -- AbsoluteContentSize vem em pixels da tela (ja com o UIScale aplicado);
    -- o Size do frame usa offset. Sem dividir pela escala, no celular
    -- (UI Size diferente de 1) o frame fica curto e os blocos de baixo
    -- (ANIMATIONS, TEXTS HEAD...) sobem por cima das linhas dele.
    local function _layoutOffsetH(layout)
        local sc = (_S.mainScaleObj and _S.mainScaleObj.Scale) or (_S.uiScale or 1)
        if type(sc) ~= "number" or sc <= 0 then sc = 1 end
        return layout.AbsoluteContentSize.Y / sc
    end

    local sidebar = Instance.new("Frame", mainFrame)
    sidebar.Name = "Sidebar"; sidebar.Size = UDim2.new(0, SIDEBAR_W, 1, -HEADER_H)
    sidebar.BackgroundTransparency = 1; sidebar.BorderSizePixel = 0; sidebar.ZIndex = 3

    local contentFrame = Instance.new("Frame", mainFrame)
    contentFrame.Name = "Content"; contentFrame.Size = UDim2.new(1, -SIDEBAR_W, 1, -HEADER_H)
    contentFrame.Position = UDim2.new(0, SIDEBAR_W, 0, 0); contentFrame.BackgroundTransparency = 1
    contentFrame.BorderSizePixel = 0; contentFrame.ClipsDescendants = true; contentFrame.ZIndex = 3

    local tabFrames = {}
    local tabButtons = {}
    local activeTab = "SPEEDS"

    local function createTabContent(tabName)
        local tf = Instance.new("ScrollingFrame", contentFrame)
        tf.Name = "Tab_" .. tabName; tf.Size = UDim2.new(1, 0, 1, 0)
        tf.BackgroundTransparency = 1; tf.BorderSizePixel = 0
        tf.ScrollBarThickness = 4; tf.ScrollBarImageColor3 = _S.hubColor
        tf.AutomaticCanvasSize = Enum.AutomaticSize.Y; tf.CanvasSize = UDim2.new(0, 0, 0, 0)
        tf.Visible = false; tf.ZIndex = 3
        local tl = Instance.new("UIListLayout", tf)
        tl.SortOrder = Enum.SortOrder.LayoutOrder; tl.Padding = UDim.new(0, 4)
        local tp = Instance.new("UIPadding", tf)
        tp.PaddingLeft = UDim.new(0, 6); tp.PaddingRight = UDim.new(0, 6)
        tp.PaddingTop = UDim.new(0, 6); tp.PaddingBottom = UDim.new(0, 6)
        tabFrames[tabName] = tf
        return tf
    end

    local function updateTabVisuals()
        for name, frame in pairs(tabFrames) do frame.Visible = (name == activeTab) end
        for name, btn in pairs(tabButtons) do
            local isActive = (name == activeTab)
            local lbl = btn:FindFirstChild("TabLabel")
            local stroke = btn:FindFirstChildOfClass("UIStroke")
            if isActive then
                btn.BackgroundColor3 = TAB_ACTIVE_BG
                if lbl then lbl.TextColor3 = TAB_ACTIVE_TXT end
                if stroke then stroke.Color = _S.hubColor; stroke.Transparency = 0 end
            else
                btn.BackgroundColor3 = TAB_INACTIVE_BG
                if lbl then lbl.TextColor3 = TAB_INACTIVE_TXT end
                if stroke then stroke.Color = _S.hubColor; stroke.Transparency = 0.25 end
            end
        end
    end

    local function switchTab(tabName)
        if activeTab == tabName then return end
        activeTab = tabName; _S.hubActiveTab = tabName; playSound(soundTabClick); updateTabVisuals()
    end

    local function makeTabButton(tabName, label, index)
        local btn = Instance.new("TextButton", sidebar)
        btn.Name = "Tab_" .. tabName; btn.Size = UDim2.new(1, -16, 0, 40)
        btn.Position = UDim2.new(0, 8, 0, 12 + (40 + 6) * (index - 1))
        btn.BackgroundColor3 = TAB_INACTIVE_BG; btn.BorderSizePixel = 0
        btn.Text = ""; btn.AutoButtonColor = false; btn.ZIndex = 4
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 14)
        local stroke = Instance.new("UIStroke", btn)
        stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        stroke.Color = _S.hubColor; stroke.Thickness = 1; stroke.Transparency = 0.25
        local lbl = Instance.new("TextLabel", btn)
        lbl.Name = "TabLabel"; lbl.Size = UDim2.new(1, 0, 1, 0); lbl.BackgroundTransparency = 1
        lbl.Text = label; lbl.TextColor3 = TAB_INACTIVE_TXT; lbl.Font = Enum.Font.GothamBold
        lbl.TextSize = 10; lbl.ZIndex = 5
        btn.MouseEnter:Connect(function()
            if activeTab == tabName then return end
            TS:Create(btn, TweenInfo.new(0.12), { BackgroundColor3 = TAB_HOVER_BG }):Play()
        end)
        btn.MouseLeave:Connect(function()
            if activeTab == tabName then return end
            TS:Create(btn, TweenInfo.new(0.12), { BackgroundColor3 = TAB_INACTIVE_BG }):Play()
        end)
        btn.MouseButton1Click:Connect(function() switchTab(tabName) end)
        tabButtons[tabName] = btn
        return btn
    end

    createTabContent("SPEEDS")
    createTabContent("COMBAT")
    createTabContent("STEAL")
    createTabContent("MISC")
    createTabContent("VISUAL")
    createTabContent("UTILS")
    createTabContent("PLUS")
    createTabContent("BUTTONS")
    createTabContent("CITIZEN")

    makeTabButton("SPEEDS", "SPEED", 1)
    makeTabButton("COMBAT", "COMBAT", 2)
    makeTabButton("STEAL", "STEAL", 3)
    makeTabButton("MISC", "MISC", 4)
    makeTabButton("VISUAL", "VISUAL", 5)
    makeTabButton("UTILS", "UTILS", 6)
    makeTabButton("PLUS", "+++", 7)
    makeTabButton("BUTTONS", "BTNS", 8)
    makeTabButton("CITIZEN", "CTZN", 9)

    local function makeBlock(sectionName, rowCount, parentFrame, autoFit)
        local totalH = 26 + rowCount * 34 + (rowCount - 1) * 3 + 10
        local block = Instance.new("Frame", parentFrame)
        block.Size = UDim2.new(1, 0, 0, totalH); block.BackgroundColor3 = C_BLOCK
        block.BorderSizePixel = 0; block.LayoutOrder = #parentFrame:GetChildren() * 10
        block.ClipsDescendants = not autoFit; block.ZIndex = 3
        Instance.new("UICorner", block).CornerRadius = UDim.new(0, 10)
        local blockStroke = Instance.new("UIStroke", block); blockStroke.Color = C_BORDER; blockStroke.Thickness = 1
        local slbl = Instance.new("TextLabel", block)
        slbl.Size = UDim2.new(1, -16, 0, 20); slbl.Position = UDim2.new(0, 8, 0, 4)
        slbl.BackgroundTransparency = 1; slbl.Text = sectionName:upper(); slbl.TextColor3 = _S.hubColor
        slbl.Font = Enum.Font.GothamBold; slbl.TextSize = 9
        slbl.TextXAlignment = Enum.TextXAlignment.Left; slbl.ZIndex = 4
        local inner = Instance.new("Frame", block)
        inner.Size = UDim2.new(1, -16, 0, rowCount * 34 + (rowCount - 1) * 3)
        inner.Position = UDim2.new(0, 8, 0, 26); inner.BackgroundTransparency = 1
        inner.BorderSizePixel = 0; inner.ZIndex = 4
        local il = Instance.new("UIListLayout", inner)
        il.SortOrder = Enum.SortOrder.LayoutOrder; il.Padding = UDim.new(0, 3)

        -- AUTO-FIT: o bloco cresce/encolhe conforme as linhas visiveis (nada mais e cortado)
        if autoFit then
            local function refit()
                local h, n = 0, 0
                for _, ch in ipairs(inner:GetChildren()) do
                    if ch:IsA("GuiObject") and ch.Visible then
                        h = h + ch.Size.Y.Offset
                        n = n + 1
                    end
                end
                if n > 1 then h = h + (n - 1) * 3 end
                if h <= 0 then return end
                inner.Size = UDim2.new(1, -16, 0, h)
                block.Size = UDim2.new(1, 0, 0, 26 + h + 10)
            end
            local function hook(ch)
                if ch:IsA("GuiObject") then
                    ch:GetPropertyChangedSignal("Visible"):Connect(refit)
                    ch:GetPropertyChangedSignal("Size"):Connect(refit)
                end
            end
            for _, ch in ipairs(inner:GetChildren()) do hook(ch) end
            inner.ChildAdded:Connect(function(ch) hook(ch); task.defer(refit) end)
            inner.ChildRemoved:Connect(function() task.defer(refit) end)
            -- refit após 1 frame (pega todos os items adicionados no mesmo frame)
            task.defer(function() task.defer(refit) end)
        end
        return inner
    end

    local function makeRow(parent, label, defaultOn, onToggle)
        local row = Instance.new("Frame", parent)
        row.Size = UDim2.new(1, 0, 0, 34); row.BackgroundColor3 = C_ROW
        row.BorderSizePixel = 0; row.LayoutOrder = #parent:GetChildren() * 10; row.ZIndex = 3
        Instance.new("UICorner", row).CornerRadius = UDim.new(0, 10)
        local rowStroke = Instance.new("UIStroke", row); rowStroke.Color = C_BORDER; rowStroke.Thickness = 1
        local lbl = Instance.new("TextLabel", row)
        lbl.Size = UDim2.new(0.62, 0, 1, 0); lbl.Position = UDim2.new(0, 10, 0, 0)
        lbl.BackgroundTransparency = 1; lbl.Text = label; lbl.TextColor3 = TEXT_PRIMARY
        lbl.Font = Enum.Font.GothamBold; lbl.TextSize = 10
        lbl.TextXAlignment = Enum.TextXAlignment.Left; lbl.ZIndex = 4
        local pillBg = Instance.new("Frame", row)
        pillBg.Size = UDim2.new(0, 40, 0, 20); pillBg.Position = UDim2.new(1, -46, 0.5, -10)
        pillBg.BackgroundColor3 = defaultOn and C_ON_BG or C_OFF_BG; pillBg.BorderSizePixel = 0; pillBg.ZIndex = 4
        Instance.new("UICorner", pillBg).CornerRadius = UDim.new(1, 0)
        local pStroke = Instance.new("UIStroke", pillBg)
        pStroke.Color = defaultOn and _S.hubColor or C_BORDER; pStroke.Thickness = 1
        local dot = Instance.new("Frame", pillBg)
        dot.Size = UDim2.new(0, 14, 0, 14)
        dot.Position = defaultOn and UDim2.new(1, -17, 0.5, -7) or UDim2.new(0, 3, 0.5, -7)
        dot.BackgroundColor3 = defaultOn and _S.hubColor or C_DIM; dot.BorderSizePixel = 0; dot.ZIndex = 5
        Instance.new("UICorner", dot).CornerRadius = UDim.new(1, 0)
        local isOn = defaultOn or false
        local function setOn(v)
            isOn = v
            TS:Create(pillBg, TweenInfo.new(0.2), { BackgroundColor3 = v and C_ON_BG or C_OFF_BG }):Play()
            TS:Create(pStroke, TweenInfo.new(0.2), { Color = v and _S.hubColor or C_BORDER }):Play()
            TS:Create(dot, TweenInfo.new(0.2, Enum.EasingStyle.Back), {
                Position = v and UDim2.new(1, -17, 0.5, -7) or UDim2.new(0, 3, 0.5, -7),
                BackgroundColor3 = v and _S.hubColor or C_DIM
            }):Play()
        end
        local clk = Instance.new("TextButton", pillBg)
        clk.Size = UDim2.new(1, 0, 1, 0); clk.BackgroundTransparency = 1; clk.Text = ""; clk.ZIndex = 6
        clk.Activated:Connect(function()
            isOn = not isOn
            setOn(isOn)
            markConfigDirty()
            if onToggle then onToggle(isOn) end
            local okSave = _S.doSaveConfig()
            if not okSave then
                task.delay(0.3, function() pcall(_S.doSaveConfig) end)
            end
        end)
        row.MouseEnter:Connect(function() TS:Create(row, TweenInfo.new(0.1), { BackgroundColor3 = C_ROW_HOV }):Play() end)
        row.MouseLeave:Connect(function() TS:Create(row, TweenInfo.new(0.1), { BackgroundColor3 = C_ROW }):Play() end)
        return setOn
    end

    local function makeKeyOnlyRow(parent, label, keyEntry, onKeyChange)
        local row = Instance.new("Frame", parent)
        row.Size = UDim2.new(1, 0, 0, 34); row.BackgroundColor3 = C_ROW
        row.BorderSizePixel = 0; row.LayoutOrder = #parent:GetChildren() * 10; row.ZIndex = 3
        Instance.new("UICorner", row).CornerRadius = UDim.new(0, 10)
        local rowStroke = Instance.new("UIStroke", row); rowStroke.Color = C_BORDER; rowStroke.Thickness = 1
        local lbl = Instance.new("TextLabel", row)
        lbl.Size = UDim2.new(0.6, 0, 1, 0); lbl.Position = UDim2.new(0, 10, 0, 0)
        lbl.BackgroundTransparency = 1; lbl.Text = label; lbl.TextColor3 = TEXT_PRIMARY
        lbl.Font = Enum.Font.GothamBold; lbl.TextSize = 10
        lbl.TextXAlignment = Enum.TextXAlignment.Left; lbl.ZIndex = 4
        local keyBtn = Instance.new("TextButton", row)
        keyBtn.Size = UDim2.new(0, 70, 0, 24); keyBtn.Position = UDim2.new(1, -76, 0.5, -12)
        keyBtn.BackgroundColor3 = C_KEY_BG; keyBtn.BorderSizePixel = 0
        keyBtn.Text = keyEntry and keyEntry.kb and keyEntry.kb.Name or "None"
        keyBtn.TextColor3 = _S.hubColor; keyBtn.Font = Enum.Font.GothamBold; keyBtn.TextSize = 10; keyBtn.ZIndex = 4
        Instance.new("UICorner", keyBtn).CornerRadius = UDim.new(0, 5)
        local ks = Instance.new("UIStroke", keyBtn); ks.Color = C_BORDER2; ks.Thickness = 1
        local listening = false
        local listenConn = nil
        -- Retorna label curto para o botao (gamepad usa nome sem "Button")
        local function keyLabel(kc)
            if kc == nil then return "None" end
            local n = kc.Name
            -- encurta nomes de gamepad para caber no botao
            n = n:gsub("^Button", "Btn")
            n = n:gsub("^DPad", "D")
            n = n:gsub("^Thumbstick", "Stick")
            return n
        end
        local function stopListen(key)
            listening = false
            if listenConn then listenConn:Disconnect(); listenConn = nil end
            TS:Create(ks, TweenInfo.new(0.12), { Color = C_BORDER2 }):Play()
            keyBtn.TextColor3 = _S.hubColor
            if key then
                keyBtn.Text = keyLabel(key)
                if onKeyChange then onKeyChange(key) end
                markConfigDirty()
                pcall(_S.doSaveConfig)
            else
                keyBtn.Text = keyLabel(keyEntry and keyEntry.kb)
            end
        end
        keyBtn.Text = keyLabel(keyEntry and keyEntry.kb)
        keyBtn.MouseButton1Click:Connect(function()
            playSound(soundTabClick)
            if listening then stopListen(nil); return end
            listening = true; keyBtn.Text = "aperte..."
            TS:Create(ks, TweenInfo.new(0.12), { Color = _S.hubColor }):Play()
            listenConn = UIS.InputBegan:Connect(function(inp)
                if not listening then return end
                local isKb = inp.UserInputType == Enum.UserInputType.Keyboard
                local isGp = _S.isGamepadInput(inp)
                if not isKb and not isGp then return end
                -- Escape (teclado) cancela
                if isKb and inp.KeyCode == Enum.KeyCode.Escape then stopListen(nil); return end
                -- botao Start do controle cancela (equivalente ao Escape)
                if isGp and inp.KeyCode == Enum.KeyCode.ButtonStart then stopListen(nil); return end
                -- analogicos nao servem como bind
                if not _S.isBindableInput(inp) then return end
                stopListen(inp.KeyCode)
            end)
        end)
        row.MouseEnter:Connect(function() TS:Create(row, TweenInfo.new(0.1), { BackgroundColor3 = C_ROW_HOV }):Play() end)
        row.MouseLeave:Connect(function() TS:Create(row, TweenInfo.new(0.1), { BackgroundColor3 = C_ROW }):Play() end)
        return keyBtn
    end

    local function makeInputRow(parent, label, defaultValue, onChange)
        local row = Instance.new("Frame", parent)
        row.Size = UDim2.new(1, 0, 0, 34); row.BackgroundColor3 = C_ROW
        row.BorderSizePixel = 0; row.LayoutOrder = #parent:GetChildren() * 10; row.ZIndex = 3
        Instance.new("UICorner", row).CornerRadius = UDim.new(0, 10)
        local rowStroke = Instance.new("UIStroke", row); rowStroke.Color = C_BORDER; rowStroke.Thickness = 1
        local lbl = Instance.new("TextLabel", row)
        lbl.Size = UDim2.new(0.55, 0, 1, 0); lbl.Position = UDim2.new(0, 10, 0, 0)
        lbl.BackgroundTransparency = 1; lbl.Text = label; lbl.TextColor3 = TEXT_PRIMARY
        lbl.Font = Enum.Font.GothamBold; lbl.TextSize = 10
        lbl.TextXAlignment = Enum.TextXAlignment.Left; lbl.ZIndex = 4
        local box = Instance.new("TextBox", row)
        box.Size = UDim2.new(0, 78, 0, 24); box.Position = UDim2.new(1, -84, 0.5, -12)
        box.BackgroundColor3 = C_KEY_BG; box.BorderSizePixel = 0
        box.Text = tostring(defaultValue); box.TextColor3 = _S.hubColor
        box.Font = Enum.Font.GothamBold; box.TextSize = 10; box.ClearTextOnFocus = false; box.ZIndex = 4
        Instance.new("UICorner", box).CornerRadius = UDim.new(0, 5)
        local bs = Instance.new("UIStroke", box); bs.Color = C_BORDER2; bs.Thickness = 1
        box.Focused:Connect(function() TS:Create(bs, TweenInfo.new(0.15), { Color = _S.hubColor }):Play() end)
        box.FocusLost:Connect(function()
            TS:Create(bs, TweenInfo.new(0.15), { Color = C_BORDER2 }):Play()
            if onChange then
                local n = tonumber(box.Text)
                if n then
                    onChange(n)
                    markConfigDirty()
                    local okSave = _S.doSaveConfig()
                    if not okSave then task.delay(0.3, function() pcall(_S.doSaveConfig) end) end
                else
                    box.Text = tostring(defaultValue)
                end
            end
        end)
        row.MouseEnter:Connect(function() TS:Create(row, TweenInfo.new(0.1), { BackgroundColor3 = C_ROW_HOV }):Play() end)
        row.MouseLeave:Connect(function() TS:Create(row, TweenInfo.new(0.1), { BackgroundColor3 = C_ROW }):Play() end)
        return box
    end

    local function makeGap(px, parent)
        local f = Instance.new("Frame", parent)
        f.Size = UDim2.new(1, 0, 0, px or 4); f.BackgroundTransparency = 1
        f.BorderSizePixel = 0; f.LayoutOrder = #parent:GetChildren() * 10; f.ZIndex = 3
    end

    -- ABA SPEEDS
    do
        local tf = tabFrames["SPEEDS"]
        local bSpeed = makeBlock("SPEED", 2, tf)
        _S.normalBox = makeInputRow(bSpeed, "Normal Speed", NS, function(v)
            if v and v > 0 and v <= 500 then NS = v; _S.WH_SPEED = _S.WH_getCurrentSpeed(); markConfigDirty() end
        end)
        _S.carryBox = makeInputRow(bSpeed, "Carry Speed", CS, function(v)
            if v and v > 0 and v <= 500 then CS = v; _S.WH_SPEED = _S.WH_getCurrentSpeed(); markConfigDirty() end
        end)

        local bTpDown = makeBlock("TP DOWN", 2, tf)
        _S.setAutoTpDownVisual = makeRow(bTpDown, "Auto TP Down", _S.autoTpDownEnabled, function(on)
            _S.setAutoTpDown(on)
            markConfigDirty()
        end)
        _S.autoTpDownHeightBox = makeInputRow(bTpDown, "Trigger Height", _S.autoTpDownHeight, function(v)
            if v and v > 0 then _S.autoTpDownHeight = math.min(v, 500); markConfigDirty()
            elseif _S.autoTpDownHeightBox then _S.autoTpDownHeightBox.Text = tostring(_S.autoTpDownHeight) end
        end)

        local bLagger = makeBlock("MANUAL SPEED", 4, tf)
        makeRow(bLagger, "Manual Speed", manualSpeedEnabled, function(on)
            manualSpeedEnabled = on; _S.WH_SPEED = _S.WH_getCurrentSpeed(); markConfigDirty()
        end)
        makeInputRow(bLagger, "Normal Manual", manualSpeedNormal, function(v)
            if v and v > 0 and v <= 500 then manualSpeedNormal = v; _S.WH_SPEED = _S.WH_getCurrentSpeed(); markConfigDirty() end
        end)
        makeInputRow(bLagger, "Carry Manual", manualSpeedCarry, function(v)
            if v and v > 0 and v <= 500 then manualSpeedCarry = v; _S.WH_SPEED = _S.WH_getCurrentSpeed(); markConfigDirty() end
        end)
    end

    -- ABA COMBAT
    do
        local tf = tabFrames["COMBAT"]

        local combatMainFrame = Instance.new("Frame", tf)
        combatMainFrame.Name = "CombatMain"
        combatMainFrame.Size = UDim2.new(1, 0, 0, 10)
        combatMainFrame.BackgroundTransparency = 1
        combatMainFrame.BorderSizePixel = 0
        combatMainFrame.LayoutOrder = -50
        combatMainFrame.ZIndex = 3
        local cml = Instance.new("UIListLayout", combatMainFrame)
        cml.SortOrder = Enum.SortOrder.LayoutOrder
        cml.Padding = UDim.new(0, 4)
        cml:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
            combatMainFrame.Size = UDim2.new(1, 0, 0, _layoutOffsetH(cml) + 8)
        end)

        local bCombat = makeBlock("COMBAT", 8, combatMainFrame)
        _S.autoBatSetVisual = makeRow(bCombat, "Auto Bat", _S.autoBatEnabled, function(on)
            if on then _S.enableAutoBat() else _S.disableAutoBat() end; markConfigDirty()
        end)
        _S.setFullBatVisual = makeRow(bCombat, "Full Bat", _S.fullBatEnabled, function(on)
            _S.setFullBat(on)
        end)
        _S.setAutoEquipBatVisual = makeRow(bCombat, "Auto Equip Bat", _S.autoEquipBatEnabled, function(on)
            _S.autoEquipBatEnabled = on
            if on and _S.autoBatEnabled then
                if not _S.autoBatEquippedThisRun then
                    _S.autoBatEquippedThisRun = true
                    _S.equipBatOnce()
                end
            end
            markConfigDirty()
        end)
        _S.setBodyLockVisual = makeRow(bCombat, "Body Lock", _S.bodyLockEnabled, function(on) _S.bodyLockEnabled = on; markConfigDirty() end)
        _S.setFullModeVisual = makeRow(bCombat, "Aim Full", _S.fullModeEnabled, function(on) _S.fullModeEnabled = on; markConfigDirty() end)
        _S.setBypassMoveVisual = makeRow(bCombat, "Bypass Move", _S.bypassMoveEnabled, function(on)
            _S.bypassMoveEnabled = on
            if not on then _S._bmHistory = {} end
            markConfigDirty()
        end)
        _S.setBypassAntiTPVisual = makeRow(bCombat, "Bypass Anti TP", _S.bypassAntiTPEnabled, function(on) _S.bypassAntiTPEnabled = on; markConfigDirty() end)
        _S.setRagdollTPVisual = makeRow(bCombat, "TP COUNTER.exe", _S.ragdollTPEnabled, function(on)
            if on then _S.startRagdollTP() else _S.stopRagdollTP() end
            markConfigDirty()
        end)

        _S.setBatCounterVisual = makeRow(bCombat, "BAT COUNTER.exe", _S.batCounterEnabled, function(on)
            _S.batCounterEnabled = on
            if on then _S.startBatCounter() else _S.stopBatCounter() end
            markConfigDirty()
        end)

        makeGap(4, combatMainFrame)
        local bPredMed = makeBlock("PREDICT / MEDUSA", 4, combatMainFrame)
        _S.setPredictOverrideVisual = makeRow(bPredMed, "PREDICT_AHEAD Override", _S.predictAheadOverrideEnabled, function(on)
            _S.predictAheadOverrideEnabled = on
            markConfigDirty()
        end)
        _S.predictAheadBox = makeInputRow(bPredMed, "PREDICT_AHEAD Dist", _S.predictAheadOverrideValue, function(v)
            if v and v >= 0 and v <= 30 then
                _S.predictAheadOverrideValue = v
                markConfigDirty()
            elseif _S.predictAheadBox then
                _S.predictAheadBox.Text = tostring(_S.predictAheadOverrideValue)
            end
        end)
        _S.setMedusaTempVisual = makeRow(bPredMed, "Medusa Temp", _S.medusaTempEnabled, function(on)
            _S.medusaTempEnabled = on
            if not on and _S._medusaTempHolding then _S._medusaTempFinish(true) end
            markConfigDirty()
        end)
        _S.medusaTempBox = makeInputRow(bPredMed, "Medusa Temp (s, 0=off)", _S.medusaTempSeconds, function(v)
            if v and v >= 0 and v <= 30 then
                _S.medusaTempSeconds = v
                markConfigDirty()
            elseif _S.medusaTempBox then
                _S.medusaTempBox.Text = tostring(_S.medusaTempSeconds)
            end
        end)

        makeGap(4, combatMainFrame)

        local bBatCfg = makeBlock("AUTO BAT CONFIGS  (1 = AUTO BAT   2 = AUTO BAT 2)", 9, combatMainFrame, true)

        _S.batModeSyncers = _S.batModeSyncers or {}
        local function makeModeToggle(parent, label, mode)
            local row = Instance.new("Frame", parent)
            row.Size = UDim2.new(1, 0, 0, 34); row.BackgroundColor3 = C_ROW
            row.BorderSizePixel = 0; row.LayoutOrder = #parent:GetChildren() * 10; row.ZIndex = 3
            Instance.new("UICorner", row).CornerRadius = UDim.new(0, 10)
            local rowStroke = Instance.new("UIStroke", row); rowStroke.Color = C_BORDER; rowStroke.Thickness = 1
            local lbl = Instance.new("TextLabel", row)
            lbl.Size = UDim2.new(0.5, 0, 1, 0); lbl.Position = UDim2.new(0, 10, 0, 0)
            lbl.BackgroundTransparency = 1; lbl.Text = label; lbl.TextColor3 = TEXT_PRIMARY
            lbl.Font = Enum.Font.GothamBold; lbl.TextSize = 10
            lbl.TextXAlignment = Enum.TextXAlignment.Left; lbl.ZIndex = 4

            -- pilula de um slot: slot 1 = AUTO BAT (cor normal), slot 2 = AUTO BAT 2 (cor de destaque)
            local function makePill(xOffset, colorFn, isOn, onPress)
                local pillBg = Instance.new("Frame", row)
                pillBg.Size = UDim2.new(0, 40, 0, 20); pillBg.Position = UDim2.new(1, xOffset, 0.5, -10)
                pillBg.BorderSizePixel = 0; pillBg.ZIndex = 4
                Instance.new("UICorner", pillBg).CornerRadius = UDim.new(1, 0)
                local pStroke = Instance.new("UIStroke", pillBg); pStroke.Thickness = 1
                local dot = Instance.new("Frame", pillBg)
                dot.Size = UDim2.new(0, 14, 0, 14); dot.BorderSizePixel = 0; dot.ZIndex = 5
                Instance.new("UICorner", dot).CornerRadius = UDim.new(1, 0)

                local function paint(animated)
                    local on = isOn()
                    local col = colorFn()
                    local bg = on and C_ON_BG or C_OFF_BG
                    local stroke = on and col or C_BORDER
                    local pos = on and UDim2.new(1, -17, 0.5, -7) or UDim2.new(0, 3, 0.5, -7)
                    local dotCol = on and col or C_DIM
                    if animated then
                        TS:Create(pillBg, TweenInfo.new(0.2), { BackgroundColor3 = bg }):Play()
                        TS:Create(pStroke, TweenInfo.new(0.2), { Color = stroke }):Play()
                        TS:Create(dot, TweenInfo.new(0.2, Enum.EasingStyle.Back), { Position = pos, BackgroundColor3 = dotCol }):Play()
                    else
                        pillBg.BackgroundColor3 = bg; pStroke.Color = stroke
                        dot.Position = pos; dot.BackgroundColor3 = dotCol
                    end
                end
                paint(false)

                local clk = Instance.new("TextButton", pillBg)
                clk.Size = UDim2.new(1, 0, 1, 0); clk.BackgroundTransparency = 1; clk.Text = ""; clk.ZIndex = 6
                clk.Activated:Connect(function()
                    onPress()
                end)
                return paint
            end

            local paintSlot1 = makePill(-46, function() return _S.hubColor end,
                function() return _S.batConfigMode == mode end,
                function()
                    _S.batConfigMode = mode          -- slot 1 e sempre uma versao escolhida (radio)
                    _S.afterBatSlotChange(1)
                end)
            local paintSlot2 = makePill(-92, function() return _S.BAT_SLOT2_COLOR end,
                function() return _S.batConfigMode2 == mode end,
                function()
                    if _S.batConfigMode2 == mode then _S.batConfigMode2 = "NONE" else _S.batConfigMode2 = mode end
                    _S.afterBatSlotChange(2)
                end)

            local function sync(animated)
                paintSlot1(animated); paintSlot2(animated)
            end
            table.insert(_S.batModeSyncers, sync)
            return function() sync(true) end
        end

        _S.setBatModeV1Visual = makeModeToggle(bBatCfg, "AUTO BAT V1", "V1")
        _S.setBatModeV2Visual = makeModeToggle(bBatCfg, "AUTO BAT V2", "V2")
        _S.setBatModeCustomVisual = makeModeToggle(bBatCfg, "CUSTOM BAT", "CUSTOM")
        _S.setBatModeV4Visual = makeModeToggle(bBatCfg, "AUTO BAT V4", "V4")
        _S.setBatModeV5Visual = nil  -- [REMOVIDO] AUTO BAT V5 removido
        _S.setBatModeV6Visual = makeModeToggle(bBatCfg, "AUTO BAT V6", "V6")
        _S.setBatModeV7Visual = makeModeToggle(bBatCfg, "AUTO BAT V7", "V7")
        _S.refreshBatModeVisuals = function()
            for _, fn in ipairs(_S.batModeSyncers or {}) do pcall(fn, true) end
            if _S.customBatContainer then _S.customBatContainer.Visible = (_S.batConfigMode == "CUSTOM") end
            if _S.refreshBatButtonLabels then pcall(_S.refreshBatButtonLabels) end
        end

        _S.setV6TPBatModeVisual = makeRow(bBatCfg, "V6 TP Bat Mode", (_G.MVPBatBypassInstance and _G.MVPBatBypassInstance.tpBatMode) or false, function(on)
            if _G.MVPBatBypassInstance then _G.MVPBatBypassInstance:setTPBatMode(on) end
            markConfigDirty()
        end)

        _S.customBatContainer = Instance.new("Frame", bBatCfg)
        _S.customBatContainer.Size = UDim2.new(1, 0, 0, 34 * 5 + 3 * 4)
        _S.customBatContainer.BackgroundTransparency = 1; _S.customBatContainer.BorderSizePixel = 0
        _S.customBatContainer.LayoutOrder = #bBatCfg:GetChildren() * 10; _S.customBatContainer.ZIndex = 3
        _S.customBatContainer.ClipsDescendants = true; _S.customBatContainer.Visible = (_S.batConfigMode == "CUSTOM")
        local customIL = Instance.new("UIListLayout", _S.customBatContainer)
        customIL.SortOrder = Enum.SortOrder.LayoutOrder; customIL.Padding = UDim.new(0, 3)

        _S.customBatSpeedBox = makeInputRow(_S.customBatContainer, "Speed", _S.BAT_CONFIG_CUSTOM.speedNormal, function(v)
            if v and v > 0 and v <= 500 then _S.BAT_CONFIG_CUSTOM.speedNormal = v; markConfigDirty() end
        end)
        _S.customBatSpeedCloseBox = makeInputRow(_S.customBatContainer, "Close Speed", _S.BAT_CONFIG_CUSTOM.speedClose, function(v)
            if v and v > 0 and v <= 500 then _S.BAT_CONFIG_CUSTOM.speedClose = v; markConfigDirty() end
        end)
        _S.customBatCloseRangeBox = makeInputRow(_S.customBatContainer, "Close Range", _S.BAT_CONFIG_CUSTOM.closeRange, function(v)
            if v and v > 0 and v <= 50 then _S.BAT_CONFIG_CUSTOM.closeRange = v; markConfigDirty() end
        end)
        _S.customBatAttackDistBox = makeInputRow(_S.customBatContainer, "Attack Distance", _S.BAT_CONFIG_CUSTOM.attackDist, function(v)
            if v and v > 0 and v <= 50 then _S.BAT_CONFIG_CUSTOM.attackDist = v; markConfigDirty() end
        end)
        _S.setCustomBatAutoSwingVisual = makeRow(_S.customBatContainer, "Auto Swing", _S.BAT_CONFIG_CUSTOM.autoSwing, function(on)
            _S.BAT_CONFIG_CUSTOM.autoSwing = on; markConfigDirty()
        end)

        _S.bypassAimbotSpeedBox = makeInputRow(bBatCfg, "V6 Bypass Speed", _S.BYPASS_AIMBOT_SPEED, function(v)
            if v and v > 0 and v <= 500 then _S.BYPASS_AIMBOT_SPEED = v; markConfigDirty() end
        end)

    end

    -- ABA STEAL
    do
        local tf = tabFrames["STEAL"]
        local bSteal = makeBlock("STEAL", 9, tf, true)
        _S.radInput = makeInputRow(bSteal, "Steal Radius", _S.Steal.StealRadius, function(v)
            if v and v >= 1 and v <= 500 then _S.Steal.StealRadius = v; if _S.progressRadLbl then _S.progressRadLbl.Text = string.format("Radius: %.2g", _S.Steal.StealRadius) end; markConfigDirty() end
        end)
        _S.delayRadiusBox = makeInputRow(bSteal, "Delay Radius", _S.autoGrabSetDelayRadius, function(v)
            if v and v >= 1 and v <= 40 then _S.autoGrabSetDelayRadius = v; markConfigDirty() end
        end)
        _S.stopTimeBox = makeInputRow(bSteal, "Stop Time (s)", _S.autoGrabStopTime, function(v)
            if v and v >= 0.05 and v <= 1.29 then _S.autoGrabStopTime = v; markConfigDirty(); pcall(_S.doSaveConfig) end
        end)
        _S.stopPercentBox = makeInputRow(bSteal, "Stop Time %", _S.autoGrabStopPercent, function(v)
            if v and v >= 1 and v <= 99 then _S.autoGrabStopPercent = math.clamp(v, 1, 99); markConfigDirty() end
        end)
        _S.setStopTime = makeRow(bSteal, "Stop Time", _S.autoGrabStopEnabled, function(on) _S.autoGrabStopEnabled = on; markConfigDirty(); pcall(_S.doSaveConfig) end)
        _S.setInstaGrab = makeRow(bSteal, "Auto Steal", _S.Steal.AutoStealEnabled, function(on)
            _S.Steal.AutoStealEnabled = on
            if on then
                if not pcall(_S.startAutoSteal) then _S.Steal.AutoStealEnabled = false; if _S.setInstaGrab then _S.setInstaGrab(false) end end
            else _S.stopAutoSteal() end
            markConfigDirty()
        end)
        _S.setCooldownStealVisual = makeRow(bSteal, "Cooldown Steal", _S.cooldownStealEnabled, function(on)
            _S.cooldownStealEnabled = on
            if on then _S.startCooldownStealSystem() else _S.stopCooldownStealSystem() end
            markConfigDirty()
        end)
        _S.setFixedStealVisual = makeRow(bSteal, "Fixed Steal", _S.fixedStealEnabled, function(on)
            _S.fixedStealEnabled = on
            if on then _S.startFixedSteal() else _S.stopFixedSteal() end
            markConfigDirty()
        end)
        _S.fixedStealPctBox = makeInputRow(bSteal, "Fixed Max %", _S.fixedStealStopPercent, function(v)
            if v and v >= 60 and v <= 99 then _S.fixedStealStopPercent = math.floor(v); markConfigDirty() end
        end)
    end

    -- ABA MISC
    do
        local tf = tabFrames["MISC"]
        local bMisc = makeBlock("MISC", 16, tf)
        _S.setHoldJumpVisual = makeRow(bMisc, "Hold Jump", holdJumpEnabled, function(on)
            setHoldJump(on)
            markConfigDirty()
        end)
        _S.holdJumpForceBox = makeInputRow(bMisc, "Hold Jump Force", holdJumpForce, function(v)
            if v and v >= 10 and v <= 200 then
                holdJumpForce = math.floor(v)
                markConfigDirty()
            elseif _S.holdJumpForceBox then
                _S.holdJumpForceBox.Text = tostring(holdJumpForce)
            end
        end)
        _S.setUnwalkVisual = makeRow(bMisc, "Unwalk", _S.unwalkEnabled, function(on) if on then _S.startUnwalk() else _S.stopUnwalk() end; markConfigDirty() end)
        _S.setEspVisual = makeRow(bMisc, "ESP", _S.espEnabled, function(on) _S.espEnabled = on; if on then _S.startEsp() else _S.stopEsp() end; markConfigDirty() end)
        _S.setEspLineVisual = makeRow(bMisc, "ESP Line", _S.espLineEnabled, function(on)
            _S.espLineEnabled = on
            if on then _S.startEspLine() else _S.stopEspLine() end
            markConfigDirty()
        end)
        _S.setMedusaVisual = makeRow(bMisc, "Medusa Counter", _S.medusaCounterEnabled, function(on)
            _S.medusaCounterEnabled = on
            if on then _S.setupMedusa(LP.Character) else _S.stopMedusaCounter() end
            markConfigDirty()
        end)
        _S.setAutoMeduseVisual = makeRow(bMisc, "Auto Meduse", _S.autoMeduseEnabled, function(on)
            _S.autoMeduseEnabled = on
            if on then _S.startAutoMeduse() else _S.stopAutoMeduse() end
            markConfigDirty()
        end)
        _S.autoMeduseRadiusBox = makeInputRow(bMisc, "Auto Meduse Radius", _S.autoMeduseRadius, function(v)
            if v and v >= 0.5 and v <= 30 then
                _S.autoMeduseRadius = math.clamp(v, 0.5, 30)
                markConfigDirty()
            else
                if _S.autoMeduseRadiusBox then _S.autoMeduseRadiusBox.Text = tostring(_S.autoMeduseRadius) end
            end
        end)
        _S.autoMeduseCooldownBox = makeInputRow(bMisc, "Auto Meduse Cooldown", _S.autoMeduseCooldown, function(v)
            if v and v >= 0.01 and v <= 2 then
                _S.autoMeduseCooldown = math.clamp(v, 0.01, 2)
                markConfigDirty()
            else
                if _S.autoMeduseCooldownBox then _S.autoMeduseCooldownBox.Text = tostring(_S.autoMeduseCooldown) end
            end
        end)
        _S.setResetAfterMedusaVisual = makeRow(bMisc, "Reset After Medusa", _S.resetAfterMedusaEnabled, function(on)
            _S.resetAfterMedusaEnabled = on
            if on then _S.startResetAfterMedusa() else _S.stopResetAfterMedusa() end
            markConfigDirty()
        end)
        _S.setAntiDieVisual = makeRow(bMisc, "Anti Die", antiDieState.toggled, function(on) toggleAntiDie(on); markConfigDirty() end)
        _S.setAntiDieV2Visual = makeRow(bMisc, "Anti Die V2", antiDieV2State.toggled, function(on)
            toggleAntiDieV2(on)
            markConfigDirty()
        end)
        _S.setAntiFlingVisual = makeRow(bMisc, "Anti Fling", antiFlingEnabled, function(on) _S.toggleAntiFling(on) end)
        _S.setResetBugVisual = makeRow(bMisc, "Reset Bug", _S.resetBugEnabled, function(on)
            if on then _S.startResetBug() else _S.stopResetBug() end
            markConfigDirty()
            pcall(_S.doSaveConfig)
        end)
        _S.setAutoSwitchVisual = makeRow(bMisc, "Auto Switch", _S.autoSwitchSpeedEnabled, function(on)
            _S.autoSwitchSpeedEnabled = on
            if on then _S.startAutoSwitch()
            else _S.stopAutoSwitch(); _S._autoSwitchWasSteal = false; _S.autoSwitchActive = false
                if _S.speedLabel then _S.speedLabel.TextColor3 = _S.hubColor end
                _S.WH_SPEED = _S.WH_getCurrentSpeed()
            end
            markConfigDirty()
        end)
        -- [REMOVIDO] opcao "Map Walls Transp" retirada da aba MISC
        _S.setMapWallsVisual = nil

        -- [REMOVIDO] bloco CHAO retirado da aba MISC; opcoes ja existem na aba CITIZEN
        -- callbacks de sync ficam nil para que a aba CITIZEN nao tente atualizar widgets inexistentes
        _S.setFloorVisual = nil
        _S.setFloorColorVisual = nil
        _S.floorSliderUpdate = nil
        _S.miscFloorColorSync = nil
    end

    -- ABA VISUAL
    do
        local tf = tabFrames["VISUAL"]

        -- ══════════════════ SUB-ABAS VISUAL ══════════════════
        local vSubTabBar = Instance.new("Frame", tf)
        vSubTabBar.Name = "VisualSubTabs"
        vSubTabBar.Size = UDim2.new(1, 0, 0, 30)
        vSubTabBar.BackgroundColor3 = C_BLOCK
        vSubTabBar.BorderSizePixel = 0
        vSubTabBar.LayoutOrder = -100
        vSubTabBar.ZIndex = 3
        Instance.new("UICorner", vSubTabBar).CornerRadius = UDim.new(0, 8)

        local vstLayout = Instance.new("UIListLayout", vSubTabBar)
        vstLayout.FillDirection = Enum.FillDirection.Horizontal
        vstLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
        vstLayout.VerticalAlignment = Enum.VerticalAlignment.Center
        vstLayout.Padding = UDim.new(0, 4)

        local vMainBtn = Instance.new("TextButton", vSubTabBar)
        vMainBtn.Size = UDim2.new(0, 120, 0, 22)
        vMainBtn.BackgroundColor3 = _S.hubColor
        vMainBtn.BorderSizePixel = 0
        vMainBtn.Text = "MAIN"
        vMainBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        vMainBtn.Font = Enum.Font.GothamBold
        vMainBtn.TextSize = 10
        vMainBtn.AutoButtonColor = false
        vMainBtn.ZIndex = 4
        Instance.new("UICorner", vMainBtn).CornerRadius = UDim.new(0, 6)

        local vSkyBtn = Instance.new("TextButton", vSubTabBar)
        vSkyBtn.Size = UDim2.new(0, 120, 0, 22)
        vSkyBtn.BackgroundColor3 = C_ROW
        vSkyBtn.BorderSizePixel = 0
        vSkyBtn.Text = "SKY"
        vSkyBtn.TextColor3 = TEXT_PRIMARY
        vSkyBtn.Font = Enum.Font.GothamBold
        vSkyBtn.TextSize = 10
        vSkyBtn.AutoButtonColor = false
        vSkyBtn.ZIndex = 4
        Instance.new("UICorner", vSkyBtn).CornerRadius = UDim.new(0, 6)

        -- frame do conteúdo MAIN (todos os blocos originais)
        local visualMainFrame = Instance.new("Frame", tf)
        visualMainFrame.Name = "VisualMain"
        visualMainFrame.Size = UDim2.new(1, 0, 0, 10)
        visualMainFrame.BackgroundTransparency = 1
        visualMainFrame.BorderSizePixel = 0
        visualMainFrame.LayoutOrder = -50
        visualMainFrame.ZIndex = 3
        local vml = Instance.new("UIListLayout", visualMainFrame)
        vml.SortOrder = Enum.SortOrder.LayoutOrder
        vml.Padding = UDim.new(0, 4)
        -- propaga altura real ao ScrollingFrame
        vml:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
            visualMainFrame.Size = UDim2.new(1, 0, 0, _layoutOffsetH(vml) + 8)
        end)

        -- frame do conteúdo SKY (12 toggles)
        local visualSkyFrame = Instance.new("Frame", tf)
        visualSkyFrame.Name = "VisualSky"
        visualSkyFrame.Size = UDim2.new(1, 0, 0, 10)
        visualSkyFrame.BackgroundTransparency = 1
        visualSkyFrame.BorderSizePixel = 0
        visualSkyFrame.LayoutOrder = -49
        visualSkyFrame.Visible = false
        visualSkyFrame.ZIndex = 3
        local vsl = Instance.new("UIListLayout", visualSkyFrame)
        vsl.SortOrder = Enum.SortOrder.LayoutOrder
        vsl.Padding = UDim.new(0, 4)
        vsl:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
            visualSkyFrame.Size = UDim2.new(1, 0, 0, _layoutOffsetH(vsl) + 8)
        end)

        local function switchVisualSubTab(tab)
            local isMain = tab == "MAIN"
            visualMainFrame.Visible = isMain
            visualSkyFrame.Visible = not isMain
            vMainBtn.BackgroundColor3 = isMain and _S.hubColor or C_ROW
            vMainBtn.TextColor3 = isMain and Color3.fromRGB(255, 255, 255) or TEXT_PRIMARY
            vSkyBtn.BackgroundColor3 = (not isMain) and _S.hubColor or C_ROW
            vSkyBtn.TextColor3 = (not isMain) and Color3.fromRGB(255, 255, 255) or TEXT_PRIMARY
        end
        vMainBtn.MouseButton1Click:Connect(function() playSound(soundTabClick); switchVisualSubTab("MAIN") end)
        vSkyBtn.MouseButton1Click:Connect(function() playSound(soundTabClick); switchVisualSubTab("SKY") end)

        -- ══════════════════ BLOCO SKY (toggle + ciclo de versao) ══════════════════
        local bSky = makeBlock("CEU CUSTOMIZADO", 2, visualSkyFrame)

        -- estado: qual versao esta selecionada (mesmo sem estar ativa)
        if not _S.skySelected then
            _S.skySelected = (_S.activeSky and _S.activeSky:find("sky")) and _S.activeSky or _S.CUSTOM_SKIES[1].key
        end
        local function skyIsOn() return (_S.activeSky ~= nil and _S.activeSky:find("sky") ~= nil) end
        local function skyLabelFor(key)
            for _, e in ipairs(_S.CUSTOM_SKIES) do if e.key == key then return e.label end end
            return key
        end

        _S.setSkyToggleVisual = makeRow(bSky, "Custom Sky", skyIsOn(), function(on)
            if on then
                _S.setCustomSkyByKey(_S.skySelected)
            else
                _S.setCustomSkyByKey(nil)
            end
            markConfigDirty()
        end)

        do
            local skySelRow = Instance.new("Frame", bSky)
            skySelRow.Size = UDim2.new(1, 0, 0, 34); skySelRow.BackgroundColor3 = C_ROW
            skySelRow.BorderSizePixel = 0; skySelRow.LayoutOrder = #bSky:GetChildren() * 10; skySelRow.ZIndex = 3
            Instance.new("UICorner", skySelRow).CornerRadius = UDim.new(0, 10)
            local ssStroke = Instance.new("UIStroke", skySelRow); ssStroke.Color = C_BORDER; ssStroke.Thickness = 1
            local ssLbl = Instance.new("TextLabel", skySelRow)
            ssLbl.Size = UDim2.new(0.4, 0, 1, 0); ssLbl.Position = UDim2.new(0, 10, 0, 0)
            ssLbl.BackgroundTransparency = 1; ssLbl.Text = "Versao"; ssLbl.TextColor3 = TEXT_PRIMARY
            ssLbl.Font = Enum.Font.GothamBold; ssLbl.TextSize = 10
            ssLbl.TextXAlignment = Enum.TextXAlignment.Left; ssLbl.ZIndex = 4
            local ssBtn = Instance.new("TextButton", skySelRow)
            ssBtn.Size = UDim2.new(0, 104, 0, 24); ssBtn.Position = UDim2.new(1, -110, 0.5, -12)
            ssBtn.BackgroundColor3 = C_KEY_BG; ssBtn.BorderSizePixel = 0
            ssBtn.Text = skyLabelFor(_S.skySelected); ssBtn.TextColor3 = _S.hubColor
            ssBtn.Font = Enum.Font.GothamBold; ssBtn.TextSize = 10; ssBtn.ZIndex = 4
            Instance.new("UICorner", ssBtn).CornerRadius = UDim.new(0, 5)
            _S.skySelectBtn = ssBtn
            ssBtn.MouseButton1Click:Connect(function()
                playSound(soundTabClick)
                local keys = {}; for _, e in ipairs(_S.CUSTOM_SKIES) do keys[#keys+1] = e.key end
                local idx = table.find(keys, _S.skySelected) or 0
                _S.skySelected = keys[idx % #keys + 1]
                ssBtn.Text = skyLabelFor(_S.skySelected)
                if skyIsOn() then
                    task.spawn(function()
                        _S.setCustomSkyByKey(_S.skySelected)
                        markConfigDirty()
                        pcall(_S.doSaveConfig)
                    end)
                end
                markConfigDirty()
                pcall(_S.doSaveConfig)
            end)
        end
        -- ════════════════════════════════════════════════════════

        -- bVisual agora vai para visualMainFrame
        local bVisual = makeBlock("VISUAL", 12, visualMainFrame, true)
        _S.setStretchRezVisual = makeRow(bVisual, "Stretch Rez", _S.stretchRezEnabled, function(on)
            if on then _S.enableStretchRez() else _S.disableStretchRez() end; markConfigDirty()
        end)
        _S.stretchRezFactorBox = makeInputRow(bVisual, "Stretch Factor", _S.stretchRezFactor, function(v)
            if v and v >= _S.STRETCH_REZ_MIN and v <= _S.STRETCH_REZ_MAX then
                _S.updateStretchRezFactor(v)
            elseif _S.stretchRezFactorBox then
                _S.stretchRezFactorBox.Text = tostring(_S.stretchRezFactor)
            end
        end)
        _S.setFOV120Visual = makeRow(bVisual, "FOV", _S.fov120Enabled, function(on)
            if on then _S.enableFOV120() else _S.disableFOV120() end; markConfigDirty()
        end)
        _S.fovValueBox = makeInputRow(bVisual, "FOV Value", _S.FOV_TARGET, function(v)
            if v and v >= 30 and v <= 120 then
                _S.FOV_TARGET = v
                if _S.fov120Enabled then
                    local cam = workspace.CurrentCamera
                    if cam then cam.FieldOfView = v end
                end
                markConfigDirty()
            elseif _S.fovValueBox then
                _S.fovValueBox.Text = tostring(_S.FOV_TARGET)
            end
        end)
        makeRow(bVisual, "Night Mode", (_S.activeSky == "night"), function(on)
            if on then _S.applySky("night") else _S.applySky(nil) end; markConfigDirty()
        end)
        _S.setAntiLagVisual = makeRow(bVisual, "Anti-Lag", _S.antiLagEnabled, function(on)
            if on then _S.enableAntiLag() else _S.disableAntiLag() end
            _S.antiLagEnabled = on; markConfigDirty()
        end)
        _S.setRemoveAccessoriesVisual = makeRow(bVisual, "Remove Accessories", _S.removeAccessoriesOptionEnabled, function(on)
            if on then _S.enableRemoveAccessories() else _S.disableRemoveAccessories() end
            markConfigDirty()
        end)
        _S.TextTema.setVisual = makeRow(bVisual, "Text Tema", _S.TextTema.enabled, function(on)
            _S.TextTema.set(on)
            markConfigDirty()
        end)

        local colorRow = Instance.new("Frame", bVisual)
        colorRow.Size = UDim2.new(1, 0, 0, 34); colorRow.BackgroundColor3 = C_ROW
        colorRow.BorderSizePixel = 0; colorRow.LayoutOrder = #bVisual:GetChildren() * 10; colorRow.ZIndex = 3
        Instance.new("UICorner", colorRow).CornerRadius = UDim.new(0, 10)
        local colorStroke = Instance.new("UIStroke", colorRow); colorStroke.Color = C_BORDER; colorStroke.Thickness = 1
        local colorLbl = Instance.new("TextLabel", colorRow)
        colorLbl.Size = UDim2.new(0.5, 0, 1, 0); colorLbl.Position = UDim2.new(0, 10, 0, 0)
        colorLbl.BackgroundTransparency = 1; colorLbl.Text = "Hub Color"; colorLbl.TextColor3 = TEXT_PRIMARY
        colorLbl.Font = Enum.Font.GothamBold; colorLbl.TextSize = 10
        colorLbl.TextXAlignment = Enum.TextXAlignment.Left; colorLbl.ZIndex = 4
        local colorBtn = Instance.new("TextButton", colorRow)
        colorBtn.Size = UDim2.new(0, 78, 0, 24); colorBtn.Position = UDim2.new(1, -84, 0.5, -12)
        colorBtn.BackgroundColor3 = C_KEY_BG; colorBtn.BorderSizePixel = 0
        colorBtn.Text = "CYCLE"; colorBtn.TextColor3 = _S.hubColor
        colorBtn.Font = Enum.Font.GothamBold; colorBtn.TextSize = 10; colorBtn.ZIndex = 4
        Instance.new("UICorner", colorBtn).CornerRadius = UDim.new(0, 5)
        colorBtn.MouseButton1Click:Connect(function()
            playSound(soundTabClick)
            _S.cycleHubColor()
            _S.doSaveConfig()
            task.defer(_S.reloadHubGui)
        end)

        local whiteBgRow = Instance.new("Frame", bVisual)
        whiteBgRow.Size = UDim2.new(1, 0, 0, 34); whiteBgRow.BackgroundColor3 = C_ROW
        whiteBgRow.BorderSizePixel = 0; whiteBgRow.LayoutOrder = #bVisual:GetChildren() * 10; whiteBgRow.ZIndex = 3
        Instance.new("UICorner", whiteBgRow).CornerRadius = UDim.new(0, 10)
        local whiteBgStroke = Instance.new("UIStroke", whiteBgRow); whiteBgStroke.Color = C_BORDER; whiteBgStroke.Thickness = 1
        local whiteBgLbl = Instance.new("TextLabel", whiteBgRow)
        whiteBgLbl.Size = UDim2.new(0.62, 0, 1, 0); whiteBgLbl.Position = UDim2.new(0, 10, 0, 0)
        whiteBgLbl.BackgroundTransparency = 1; whiteBgLbl.Text = "White BG"; whiteBgLbl.TextColor3 = TEXT_PRIMARY
        whiteBgLbl.Font = Enum.Font.GothamBold; whiteBgLbl.TextSize = 10
        whiteBgLbl.TextXAlignment = Enum.TextXAlignment.Left; whiteBgLbl.ZIndex = 4
        local whiteBgPill = Instance.new("Frame", whiteBgRow)
        whiteBgPill.Size = UDim2.new(0, 40, 0, 20); whiteBgPill.Position = UDim2.new(1, -46, 0.5, -10)
        whiteBgPill.BackgroundColor3 = _S.hubBgWhite and C_ON_BG or C_OFF_BG
        whiteBgPill.BorderSizePixel = 0; whiteBgPill.ZIndex = 4
        Instance.new("UICorner", whiteBgPill).CornerRadius = UDim.new(1, 0)
        local whiteBgDot = Instance.new("Frame", whiteBgPill)
        whiteBgDot.Size = UDim2.new(0, 14, 0, 14)
        whiteBgDot.Position = _S.hubBgWhite and UDim2.new(1, -17, 0.5, -7) or UDim2.new(0, 3, 0.5, -7)
        whiteBgDot.BackgroundColor3 = _S.hubBgWhite and _S.hubColor or C_DIM
        whiteBgDot.BorderSizePixel = 0; whiteBgDot.ZIndex = 5
        Instance.new("UICorner", whiteBgDot).CornerRadius = UDim.new(1, 0)
        local whiteBgClk = Instance.new("TextButton", whiteBgPill)
        whiteBgClk.Size = UDim2.new(1, 0, 1, 0); whiteBgClk.BackgroundTransparency = 1; whiteBgClk.Text = ""; whiteBgClk.ZIndex = 6
        whiteBgClk.Activated:Connect(function()
            _S.hubBgWhite = not _S.hubBgWhite
            markConfigDirty()
            _S.doSaveConfig()
            task.defer(_S.reloadHubGui)
        end)

        local bgRow = Instance.new("Frame", bVisual)
        bgRow.Size = UDim2.new(1, 0, 0, 34); bgRow.BackgroundColor3 = C_ROW
        bgRow.BorderSizePixel = 0; bgRow.LayoutOrder = #bVisual:GetChildren() * 10; bgRow.ZIndex = 3
        Instance.new("UICorner", bgRow).CornerRadius = UDim.new(0, 10)
        local bgStroke = Instance.new("UIStroke", bgRow); bgStroke.Color = C_BORDER; bgStroke.Thickness = 1
        local bgLbl = Instance.new("TextLabel", bgRow)
        bgLbl.Size = UDim2.new(0.5, 0, 1, 0); bgLbl.Position = UDim2.new(0, 10, 0, 0)
        bgLbl.BackgroundTransparency = 1; bgLbl.Text = "Background Image"; bgLbl.TextColor3 = TEXT_PRIMARY
        bgLbl.Font = Enum.Font.GothamBold; bgLbl.TextSize = 10
        bgLbl.TextXAlignment = Enum.TextXAlignment.Left; bgLbl.ZIndex = 4
        local bgBtn = Instance.new("TextButton", bgRow)
        bgBtn.Size = UDim2.new(0, 88, 0, 24); bgBtn.Position = UDim2.new(1, -94, 0.5, -12)
        bgBtn.BackgroundColor3 = C_KEY_BG; bgBtn.BorderSizePixel = 0
        bgBtn.Text = BACKGROUNDS[currentBackground].name; bgBtn.TextColor3 = _S.hubColor
        bgBtn.Font = Enum.Font.GothamBold; bgBtn.TextSize = 10; bgBtn.ZIndex = 4
        Instance.new("UICorner", bgBtn).CornerRadius = UDim.new(0, 5)
        _S.backgroundSetVisual = function(name) if bgBtn then bgBtn.Text = name end end
        bgBtn.MouseButton1Click:Connect(function()
            playSound(soundTabClick)
            local idx = 1
            for i, k in ipairs(BACKGROUND_ORDER) do if k == currentBackground then idx = i; break end end
            idx = idx % #BACKGROUND_ORDER + 1
            _S.setBackground(BACKGROUND_ORDER[idx])
            pcall(_S.doSaveConfig)
        end)
        _S.transparentBgSetVisual = makeRow(bVisual, "Transparent BG", backgroundTransparencyOn, function(on) _S.setBackgroundTransparency(on) end)

        makeGap(6, visualMainFrame)
        local bSkinVisual = makeBlock("SKIN / VISUAL", 9, visualMainFrame, true)
        _S.setSkinChangerVisual = makeRow(bSkinVisual, "Skin Changer", _S.skinChangerEnabled, function(on)
            _S.skinChangerEnabled = on
            if on then _S.skinChangerApply(true) else _S.skinChangerApply(false) end
            markConfigDirty()
        end)
        local skinModeRow = Instance.new("Frame", bSkinVisual)
        skinModeRow.Size = UDim2.new(1, 0, 0, 34); skinModeRow.BackgroundColor3 = C_ROW
        skinModeRow.BorderSizePixel = 0; skinModeRow.LayoutOrder = #bSkinVisual:GetChildren() * 10; skinModeRow.ZIndex = 3
        Instance.new("UICorner", skinModeRow).CornerRadius = UDim.new(0, 10)
        local skinStroke = Instance.new("UIStroke", skinModeRow); skinStroke.Color = C_BORDER; skinStroke.Thickness = 1
        local skinLbl = Instance.new("TextLabel", skinModeRow)
        skinLbl.Size = UDim2.new(0.5, 0, 1, 0); skinLbl.Position = UDim2.new(0, 10, 0, 0)
        skinLbl.BackgroundTransparency = 1; skinLbl.Text = "Skin Mode"; skinLbl.TextColor3 = TEXT_PRIMARY
        skinLbl.Font = Enum.Font.GothamBold; skinLbl.TextSize = 10
        skinLbl.TextXAlignment = Enum.TextXAlignment.Left; skinLbl.ZIndex = 4
        local skinModeBtn = Instance.new("TextButton", skinModeRow)
        skinModeBtn.Size = UDim2.new(0, 60, 0, 24); skinModeBtn.Position = UDim2.new(1, -68, 0.5, -12)
        skinModeBtn.BackgroundColor3 = C_KEY_BG; skinModeBtn.BorderSizePixel = 0
        skinModeBtn.Text = _S.skinChangerMode; skinModeBtn.TextColor3 = _S.hubColor
        skinModeBtn.Font = Enum.Font.GothamBold; skinModeBtn.TextSize = 10; skinModeBtn.ZIndex = 4
        Instance.new("UICorner", skinModeBtn).CornerRadius = UDim.new(0, 5)
        skinModeBtn.MouseButton1Click:Connect(function()
            playSound(soundTabClick)
            local idx = table.find(_S.SKIN_MODES, _S.skinChangerMode) or 1
            _S.skinChangerMode = _S.SKIN_MODES[idx % #_S.SKIN_MODES + 1]
            skinModeBtn.Text = _S.skinChangerMode
            if _S.skinCustomRefresh then _S.skinCustomRefresh() end
            if _S.skinChangerEnabled then _S.skinChangerApply(true) end
            markConfigDirty()
            pcall(_S.doSaveConfig)
        end)
        -- CUSTOM SKIN CHANGER (shirt / pants / hair editaveis da versao atual + reset)
        local skinCustomRows, skinCustomBoxes = {}, {}
        _S.skinCustomRefresh = function()
            local mode = _S.skinChangerMode
            local base = _S.__skinState.presets[mode] or _S.__skinState.presets.V1
            local c = _S.skinCustom[mode] or {}
            for field, box in pairs(skinCustomBoxes) do
                box.Text = string.format("%.0f", c[field] or base[field])
            end
            for _, r in ipairs(skinCustomRows) do r.Visible = _S.skinCustomEnabled == true end
        end
        _S.setSkinCustomVisual = makeRow(bSkinVisual, "Custom Skin Changer", _S.skinCustomEnabled, function(on)
            _S.skinCustomEnabled = on
            _S.skinCustomRefresh()
            if _S.skinChangerEnabled then _S.skinChangerApply(true) end
            markConfigDirty()
        end)
        for _, field in ipairs({"shirt", "pants", "hair"}) do
            local row = Instance.new("Frame", bSkinVisual)
            row.Size = UDim2.new(1, 0, 0, 34); row.BackgroundColor3 = C_ROW
            row.BorderSizePixel = 0; row.LayoutOrder = #bSkinVisual:GetChildren() * 10; row.ZIndex = 3
            row.Visible = _S.skinCustomEnabled == true
            Instance.new("UICorner", row).CornerRadius = UDim.new(0, 10)
            local rowStroke = Instance.new("UIStroke", row); rowStroke.Color = C_BORDER; rowStroke.Thickness = 1
            local lbl = Instance.new("TextLabel", row)
            lbl.Size = UDim2.new(0, 48, 1, 0); lbl.Position = UDim2.new(0, 8, 0, 0)
            lbl.BackgroundTransparency = 1; lbl.Text = field .. " ="; lbl.TextColor3 = TEXT_PRIMARY
            lbl.Font = Enum.Font.GothamBold; lbl.TextSize = 10
            lbl.TextXAlignment = Enum.TextXAlignment.Left; lbl.ZIndex = 4
            local box = Instance.new("TextBox", row)
            box.Size = UDim2.new(0, 112, 0, 24); box.Position = UDim2.new(1, -118, 0.5, -12)
            box.BackgroundColor3 = C_KEY_BG; box.BorderSizePixel = 0
            box.TextColor3 = _S.hubColor; box.Font = Enum.Font.GothamBold; box.TextSize = 10
            box.ClearTextOnFocus = false; box.PlaceholderText = "XXX"; box.ZIndex = 4
            Instance.new("UICorner", box).CornerRadius = UDim.new(0, 5)
            box.FocusLost:Connect(function()
                local digits = (box.Text:gsub("%D", ""))
                local n = tonumber(digits)
                if n and n > 0 and n < 9007199254740992 then
                    local mode = _S.skinChangerMode
                    _S.skinCustom[mode] = _S.skinCustom[mode] or {}
                    _S.skinCustom[mode][field] = math.floor(n)
                    if _S.skinChangerEnabled then _S.skinChangerApply(true) end
                    markConfigDirty()
                    pcall(_S.doSaveConfig)
                end
                _S.skinCustomRefresh() -- mostra o valor valido (ou volta ao anterior se digitou algo invalido)
            end)
            skinCustomBoxes[field] = box
            skinCustomRows[#skinCustomRows + 1] = row
        end
        do
            local resetBtn = Instance.new("TextButton", bSkinVisual)
            resetBtn.Size = UDim2.new(1, 0, 0, 34); resetBtn.BackgroundColor3 = C_ROW
            resetBtn.BorderSizePixel = 0; resetBtn.LayoutOrder = #bSkinVisual:GetChildren() * 10; resetBtn.ZIndex = 3
            resetBtn.Text = "RESET ALL CUSTOMS"; resetBtn.TextColor3 = _S.hubColor
            resetBtn.Font = Enum.Font.GothamBold; resetBtn.TextSize = 10; resetBtn.AutoButtonColor = true
            resetBtn.Visible = _S.skinCustomEnabled == true
            Instance.new("UICorner", resetBtn).CornerRadius = UDim.new(0, 10)
            local rs = Instance.new("UIStroke", resetBtn); rs.Color = C_BORDER; rs.Thickness = 1
            resetBtn.MouseButton1Click:Connect(function()
                playSound(soundTabClick)
                _S.skinCustom = {} -- volta TODAS as versoes ao padrao do hub
                _S.skinCustomRefresh()
                if _S.skinChangerEnabled then _S.skinChangerApply(true) end
                markConfigDirty()
                pcall(_S.doSaveConfig)
            end)
            skinCustomRows[#skinCustomRows + 1] = resetBtn
        end
        _S.skinCustomRefresh()
        _S.setHeadlessVisual = makeRow(bSkinVisual, "Headless Visual", _S.headlessVisualEnabled, function(on)
            _S.headlessVisualEnabled = on
            _S.__visualAppState.setHeadless(on, LP.Character)
            markConfigDirty()
        end)
        _S.setKorbloxVisual = makeRow(bSkinVisual, "Korblox Visual", _S.korbloxVisualEnabled, function(on)
            _S.korbloxVisualEnabled = on
            task.spawn(_S.__visualAppState.setKorblox, on, LP.Character)
            markConfigDirty()
        end)
    end

    -- ANIMATIONS (um unico toggle + seletor de pack)
    do
        local tf = tabFrames["VISUAL"]
        makeGap(4, tf)
        local bAnim = makeBlock("ANIMATIONS", 2, tf)

        _S.ANIM_OPTIONS = {}
        for _, n in ipairs(_S.PACK_ORDER) do _S.ANIM_OPTIONS[#_S.ANIM_OPTIONS + 1] = n end
        _S.ANIM_OPTIONS[#_S.ANIM_OPTIONS + 1] = "Custom Walk"

        if not _S.animSelected or not table.find(_S.ANIM_OPTIONS, _S.animSelected) then
            if _S.currentAnimPack and _S.PACKS[_S.currentAnimPack] then
                _S.animSelected = _S.currentAnimPack
            elseif _S.walkAnimEnabled then
                _S.animSelected = "Custom Walk"
            else
                _S.animSelected = _S.ANIM_OPTIONS[1]
            end
        end

        local function animIsOn()
            return (_S.currentAnimPack ~= nil) or (_S.walkAnimEnabled == true)
        end

        local function applySelection()
            local sel = _S.animSelected
            if sel == "Custom Walk" then
                _S.applyWalkAnim()
            else
                if _S.walkAnimEnabled then _S.removeWalkAnim() end
                _S.applyPack(sel)
            end
        end

        local function clearAnimations()
            if _S.currentAnimPack then _S.removePack() end
            if _S.walkAnimEnabled then _S.removeWalkAnim() end
        end

        _S.setAnimToggleVisual = makeRow(bAnim, "Animation", animIsOn(), function(on)
            task.spawn(function()
                if on then applySelection() else clearAnimations() end
                markConfigDirty()
            end)
        end)

        do
            local selRow = Instance.new("Frame", bAnim)
            selRow.Size = UDim2.new(1, 0, 0, 34); selRow.BackgroundColor3 = C_ROW
            selRow.BorderSizePixel = 0; selRow.LayoutOrder = #bAnim:GetChildren() * 10; selRow.ZIndex = 3
            Instance.new("UICorner", selRow).CornerRadius = UDim.new(0, 10)
            local sStroke = Instance.new("UIStroke", selRow); sStroke.Color = C_BORDER; sStroke.Thickness = 1
            local sLbl = Instance.new("TextLabel", selRow)
            sLbl.Size = UDim2.new(0.4, 0, 1, 0); sLbl.Position = UDim2.new(0, 10, 0, 0)
            sLbl.BackgroundTransparency = 1; sLbl.Text = "Pack"; sLbl.TextColor3 = TEXT_PRIMARY
            sLbl.Font = Enum.Font.GothamBold; sLbl.TextSize = 10
            sLbl.TextXAlignment = Enum.TextXAlignment.Left; sLbl.ZIndex = 4
            local sBtn = Instance.new("TextButton", selRow)
            sBtn.Size = UDim2.new(0, 104, 0, 24); sBtn.Position = UDim2.new(1, -110, 0.5, -12)
            sBtn.BackgroundColor3 = C_KEY_BG; sBtn.BorderSizePixel = 0
            sBtn.Text = _S.animSelected; sBtn.TextColor3 = _S.hubColor
            sBtn.Font = Enum.Font.GothamBold; sBtn.TextSize = 10; sBtn.ZIndex = 4
            Instance.new("UICorner", sBtn).CornerRadius = UDim.new(0, 5)
            _S.animSelectBtn = sBtn
            _S.setAnimSelectVisual = function(v) if sBtn then sBtn.Text = v end end
            sBtn.MouseButton1Click:Connect(function()
                playSound(soundTabClick)
                local idx = table.find(_S.ANIM_OPTIONS, _S.animSelected) or 0
                _S.animSelected = _S.ANIM_OPTIONS[idx % #_S.ANIM_OPTIONS + 1]
                sBtn.Text = _S.animSelected
                if animIsOn() then
                    task.spawn(function()
                        applySelection()
                        markConfigDirty()
                        pcall(_S.doSaveConfig)
                    end)
                end
                markConfigDirty()
                pcall(_S.doSaveConfig)
            end)
        end
    end

    -- TEXTS HEAD (textos acima da cabeca)
    do
        local tf = tabFrames["VISUAL"]
        makeGap(4, tf)
        local bHead = makeBlock("TEXTS HEAD", 2, tf)
        local V = {}
        _S.headTxtVisuals = V
        _S.headTxtRefreshVisuals = function()
            local h = _S.headTxt
            if V.speedometer then V.speedometer(h.speedometer == true) end
            if V.makima then V.makima(h.tag == "makima") end
        end
        local function afterChange()
            _S.headTxtRefreshVisuals()
            _S.headTxtApply()
            markConfigDirty()
        end
        -- velocimetro sempre ligado
        V.speedometer = makeRow(bHead, "Velocimetro", _S.headTxt.speedometer, function(on)
            _S.headTxt.speedometer = true
            _S.headTxt.speedModeText = false
            afterChange()
        end)
        -- [REMOVIDO] opcao "Speed Mode (NORMAL / CARRY)" retirada do TEXTS HEAD
        local function tagRow(key, label)
            V[key] = makeRow(bHead, label, _S.headTxt.tag == key, function(on)
                _S.headTxt.tag = key -- sempre uma ligada: desligar a ativa nao faz nada (religa na hora)
                afterChange()
            end)
        end
        tagRow("makima", ".gg/makima")
        -- [REMOVIDO] tags dice/helix e "NO HTTPS" retirados do TEXTS HEAD
    end

    -- ABA UTILS
    do
        local tf = tabFrames["UTILS"]
        local bUtil = makeBlock("KEYBINDS", 15, tf, true)
        makeKeyOnlyRow(bUtil, "Auto Bat",    KB.AutoBat,    function(k) KB.AutoBat.kb = k end)
        makeKeyOnlyRow(bUtil, "Auto Bat 2",  KB.AutoBat2,   function(k) KB.AutoBat2.kb = k end)   -- [ADDED]
        makeKeyOnlyRow(bUtil, "Speed Toggle",KB.SpeedToggle,function(k) KB.SpeedToggle.kb = k end)
        makeKeyOnlyRow(bUtil, "TP Down",     KB.TPFloor,    function(k) KB.TPFloor.kb = k end)
        makeKeyOnlyRow(bUtil, "Drop Brainrot",KB.DropBrainrot,function(k) KB.DropBrainrot.kb = k end)
        makeKeyOnlyRow(bUtil, "Insta Reset", KB.InstaReset, function(k) KB.InstaReset.kb = k end)
        makeKeyOnlyRow(bUtil, "Manual Speed",KB.ToggleManualSpeed,function(k) KB.ToggleManualSpeed.kb = k end)
        makeKeyOnlyRow(bUtil, "Heli Spin", KB.HeliSpin, function(k) KB.HeliSpin.kb = k end)
        makeKeyOnlyRow(bUtil, "Auto Left", KB.AutoLeft, function(k) KB.AutoLeft.kb = k end)
        makeKeyOnlyRow(bUtil, "Auto Right", KB.AutoRight, function(k) KB.AutoRight.kb = k end)
    end

    -- ABA BUTTONS
    do
        local tf = tabFrames["BUTTONS"]
        local bButtons = makeBlock("FLOATING BUTTONS", 6, tf)
        _S.setButtonsFloatVisual = makeRow(bButtons, "Enable Buttons", _S.buttonsFloatEnabled, function(on)
            _S.buttonsFloatEnabled = on
            _S.rebuildButtons()
            markConfigDirty()
        end)
        _S.buttonsSizeBox = makeInputRow(bButtons, "Button Size", _S.buttonsSize, function(v)
            if v and v >= 0.30 and v <= 2.00 then
                _S.buttonsSize = math.clamp(v, 0.30, 2.00)
                _S.applyButtonsSize(_S.buttonsSize)
                markConfigDirty()
            elseif _S.buttonsSizeBox then
                _S.buttonsSizeBox.Text = tostring(_S.buttonsSize)
            end
        end)
        _S.setButtonsLockVisual = makeRow(bButtons, "Block Buttons", _S.buttonsLocked, function(on)
            _S.buttonsLocked = on
            markConfigDirty()
            pcall(_S.doSaveConfig)
        end)
        _S.uiScaleBox = makeInputRow(bButtons, "UI Size (0.30-1.50)", _S.uiScale or 1, function(v)
            if v and v >= 0.30 and v <= 1.50 then
                _S.uiScale = v
                if _S.mainScaleObj and _S.mainScaleObj.Parent then _S.mainScaleObj.Scale = v end
                if _S.pbScaleObj and _S.pbScaleObj.Parent then _S.pbScaleObj.Scale = v end
                markConfigDirty()
            elseif _S.uiScaleBox then
                _S.uiScaleBox.Text = tostring(_S.uiScale or 1)
            end
        end)

        local lockBarRow = Instance.new("Frame", bButtons)
        lockBarRow.Size = UDim2.new(1, 0, 0, 34); lockBarRow.BackgroundColor3 = C_ROW
        lockBarRow.BorderSizePixel = 0; lockBarRow.LayoutOrder = #bButtons:GetChildren() * 10; lockBarRow.ZIndex = 3
        Instance.new("UICorner", lockBarRow).CornerRadius = UDim.new(0, 10)
        local lockBarStroke = Instance.new("UIStroke", lockBarRow); lockBarStroke.Color = C_BORDER; lockBarStroke.Thickness = 1
        local lockBarLbl = Instance.new("TextLabel", lockBarRow)
        lockBarLbl.Size = UDim2.new(0.62, 0, 1, 0); lockBarLbl.Position = UDim2.new(0, 10, 0, 0)
        lockBarLbl.BackgroundTransparency = 1; lockBarLbl.Text = "Lock Steal Bar"; lockBarLbl.TextColor3 = TEXT_PRIMARY
        lockBarLbl.Font = Enum.Font.GothamBold; lockBarLbl.TextSize = 10
        lockBarLbl.TextXAlignment = Enum.TextXAlignment.Left; lockBarLbl.ZIndex = 4
        local lockBarPill = Instance.new("Frame", lockBarRow)
        lockBarPill.Size = UDim2.new(0, 40, 0, 20); lockBarPill.Position = UDim2.new(1, -46, 0.5, -10)
        lockBarPill.BackgroundColor3 = _S.lockStealBarEnabled and C_ON_BG or C_OFF_BG
        lockBarPill.BorderSizePixel = 0; lockBarPill.ZIndex = 4
        Instance.new("UICorner", lockBarPill).CornerRadius = UDim.new(1, 0)
        local lbStroke = Instance.new("UIStroke", lockBarPill)
        lbStroke.Color = _S.lockStealBarEnabled and _S.hubColor or C_BORDER; lbStroke.Thickness = 1
        local lbDot = Instance.new("Frame", lockBarPill)
        lbDot.Size = UDim2.new(0, 14, 0, 14)
        lbDot.Position = _S.lockStealBarEnabled and UDim2.new(1, -17, 0.5, -7) or UDim2.new(0, 3, 0.5, -7)
        lbDot.BackgroundColor3 = _S.lockStealBarEnabled and _S.hubColor or C_DIM
        lbDot.BorderSizePixel = 0; lbDot.ZIndex = 5
        Instance.new("UICorner", lbDot).CornerRadius = UDim.new(1, 0)
        local lbClk = Instance.new("TextButton", lockBarPill)
        lbClk.Size = UDim2.new(1, 0, 1, 0); lbClk.BackgroundTransparency = 1; lbClk.Text = ""; lbClk.ZIndex = 6
        lbClk.Activated:Connect(function()
            _S.lockStealBarEnabled = not _S.lockStealBarEnabled
            TS:Create(lockBarPill, TweenInfo.new(0.2), { BackgroundColor3 = _S.lockStealBarEnabled and C_ON_BG or C_OFF_BG }):Play()
            TS:Create(lbStroke, TweenInfo.new(0.2), { Color = _S.lockStealBarEnabled and _S.hubColor or C_BORDER }):Play()
            TS:Create(lbDot, TweenInfo.new(0.2, Enum.EasingStyle.Back), {
                Position = _S.lockStealBarEnabled and UDim2.new(1, -17, 0.5, -7) or UDim2.new(0, 3, 0.5, -7),
                BackgroundColor3 = _S.lockStealBarEnabled and _S.hubColor or C_DIM
            }):Play()
            _S.applyLockStealBar()
            markConfigDirty()
            pcall(_S.doSaveConfig)
        end)

        local resetRow = Instance.new("Frame", bButtons)
        resetRow.Size = UDim2.new(1, 0, 0, 34); resetRow.BackgroundColor3 = C_ROW
        resetRow.BorderSizePixel = 0; resetRow.LayoutOrder = #bButtons:GetChildren() * 10; resetRow.ZIndex = 3
        Instance.new("UICorner", resetRow).CornerRadius = UDim.new(0, 10)
        local resetStroke = Instance.new("UIStroke", resetRow); resetStroke.Color = C_BORDER; resetStroke.Thickness = 1
        local resetLbl = Instance.new("TextLabel", resetRow)
        resetLbl.Size = UDim2.new(0.6, 0, 1, 0); resetLbl.Position = UDim2.new(0, 10, 0, 0)
        resetLbl.BackgroundTransparency = 1; resetLbl.Text = "Reset Buttons"; resetLbl.TextColor3 = TEXT_PRIMARY
        resetLbl.Font = Enum.Font.GothamBold; resetLbl.TextSize = 10
        resetLbl.TextXAlignment = Enum.TextXAlignment.Left; resetLbl.ZIndex = 4
        local resetBtn = Instance.new("TextButton", resetRow)
        resetBtn.Size = UDim2.new(0, 60, 0, 24); resetBtn.Position = UDim2.new(1, -68, 0.5, -12)
        resetBtn.BackgroundColor3 = C_ON_BG; resetBtn.BorderSizePixel = 0
        resetBtn.Text = "RESET"; resetBtn.TextColor3 = C_WHITE
        resetBtn.Font = Enum.Font.GothamBlack; resetBtn.TextSize = 10; resetBtn.ZIndex = 4
        Instance.new("UICorner", resetBtn).CornerRadius = UDim.new(0, 6)
        resetBtn.MouseButton1Click:Connect(function()
            playSound(soundTabClick)
            _S.resetButtonsPositions()
        end)
    end

    -- ABA CITIZEN (SKY + TOOLS)
    do
        local tf = tabFrames["CITIZEN"]

        -- bloco SKY (toggle + ciclo de versao, igual ao anim pack)
        local bCitizenSky = makeBlock("CEU CUSTOMIZADO", 2, tf)

        local function ctzSkyIsOn() return (_S.activeSky ~= nil and _S.activeSky:find("sky") ~= nil) end
        local function ctzSkyLabel(key)
            for _, e in ipairs(_S.CUSTOM_SKIES) do if e.key == key then return e.label end end
            return key
        end

        _S.setCtzSkyToggleVisual = makeRow(bCitizenSky, "Custom Sky", ctzSkyIsOn(), function(on)
            if on then
                _S.setCustomSkyByKey(_S.skySelected)
            else
                _S.setCustomSkyByKey(nil)
            end
            markConfigDirty()
        end)

        do
            local ctzSelRow = Instance.new("Frame", bCitizenSky)
            ctzSelRow.Size = UDim2.new(1, 0, 0, 34); ctzSelRow.BackgroundColor3 = C_ROW
            ctzSelRow.BorderSizePixel = 0; ctzSelRow.LayoutOrder = #bCitizenSky:GetChildren() * 10; ctzSelRow.ZIndex = 3
            Instance.new("UICorner", ctzSelRow).CornerRadius = UDim.new(0, 10)
            local csStroke = Instance.new("UIStroke", ctzSelRow); csStroke.Color = C_BORDER; csStroke.Thickness = 1
            local csLbl = Instance.new("TextLabel", ctzSelRow)
            csLbl.Size = UDim2.new(0.4, 0, 1, 0); csLbl.Position = UDim2.new(0, 10, 0, 0)
            csLbl.BackgroundTransparency = 1; csLbl.Text = "Versao"; csLbl.TextColor3 = TEXT_PRIMARY
            csLbl.Font = Enum.Font.GothamBold; csLbl.TextSize = 10
            csLbl.TextXAlignment = Enum.TextXAlignment.Left; csLbl.ZIndex = 4
            local csBtn = Instance.new("TextButton", ctzSelRow)
            csBtn.Size = UDim2.new(0, 104, 0, 24); csBtn.Position = UDim2.new(1, -110, 0.5, -12)
            csBtn.BackgroundColor3 = C_KEY_BG; csBtn.BorderSizePixel = 0
            csBtn.Text = ctzSkyLabel(_S.skySelected); csBtn.TextColor3 = _S.hubColor
            csBtn.Font = Enum.Font.GothamBold; csBtn.TextSize = 10; csBtn.ZIndex = 4
            Instance.new("UICorner", csBtn).CornerRadius = UDim.new(0, 5)
            _S.ctzSkySelectBtn = csBtn
            csBtn.MouseButton1Click:Connect(function()
                playSound(soundTabClick)
                local keys = {}; for _, e in ipairs(_S.CUSTOM_SKIES) do keys[#keys+1] = e.key end
                local idx = table.find(keys, _S.skySelected) or 0
                _S.skySelected = keys[idx % #keys + 1]
                csBtn.Text = ctzSkyLabel(_S.skySelected)
                -- sincroniza botao da aba VISUAL tambem
                if _S.skySelectBtn then _S.skySelectBtn.Text = ctzSkyLabel(_S.skySelected) end
                if ctzSkyIsOn() then
                    task.spawn(function()
                        _S.setCustomSkyByKey(_S.skySelected)
                        markConfigDirty()
                        pcall(_S.doSaveConfig)
                    end)
                end
                markConfigDirty()
                pcall(_S.doSaveConfig)
            end)
        end

        makeGap(6, tf)

        -- bloco TOOLS
        local bCitizenTools = makeBlock("TOOLS", 6, tf, true)
        _S.setCustomToolsVisual = makeRow(bCitizenTools, "Custom Tools", _S.customToolsEnabled, function(on)
            _S.customToolsEnabled = on
            if _G.AmbitiousCustomTools then _G.AmbitiousCustomTools.setEnabled(on) end
            markConfigDirty()
        end)
        _S.setRainbowToolsVisual = makeRow(bCitizenTools, "Rainbow Tools", _S.rainbowToolsEnabled, function(on)
            _S.rainbowToolsEnabled = on
            if _G.AmbitiousRainbowTools then _G.AmbitiousRainbowTools.setEnabled(on) end
            markConfigDirty()
        end)
        _S.setTransparentToolsVisual = makeRow(bCitizenTools, "Transparent Tools", _S.transparentToolsEnabled, function(on)
            _S.transparentToolsEnabled = on
            if _G.AmbitiousTransparentTools then _G.AmbitiousTransparentTools.setEnabled(on) end
            markConfigDirty()
        end)
        _S.setCustomSoundsVisual = makeRow(bCitizenTools, "Custom Sounds", _S.customSoundsEnabled, function(on)
            _S.customSoundsEnabled = on
            if _G.AmbitiousCustomSounds then _G.AmbitiousCustomSounds:setEnabled(on) end
            markConfigDirty()
        end)
        _S.setAttackAnimVisual = makeRow(bCitizenTools, "Attack Anim", _S.attackAnimEnabled, function(on)
            _S.attackAnimEnabled = on
            if _G.AmbitiousAttackAnim then _G.AmbitiousAttackAnim.setEnabled(on) end
            markConfigDirty()
        end)
        local ctzPickRow = Instance.new("Frame", bCitizenTools)
        ctzPickRow.Size = UDim2.new(1,0,0,34); ctzPickRow.BackgroundColor3 = C_ROW
        ctzPickRow.BorderSizePixel = 0; ctzPickRow.LayoutOrder = 9999; ctzPickRow.ZIndex = 3
        Instance.new("UICorner", ctzPickRow).CornerRadius = UDim.new(0, 10)
        Instance.new("UIStroke", ctzPickRow).Color = C_BORDER
        local ctzPLbl = Instance.new("TextLabel", ctzPickRow)
        ctzPLbl.Size = UDim2.new(0.6,0,1,0); ctzPLbl.Position = UDim2.new(0,10,0,0)
        ctzPLbl.BackgroundTransparency = 1; ctzPLbl.Text = "Tools Selector"; ctzPLbl.TextColor3 = TEXT_PRIMARY
        ctzPLbl.Font = Enum.Font.GothamBold; ctzPLbl.TextSize = 10
        ctzPLbl.TextXAlignment = Enum.TextXAlignment.Left; ctzPLbl.ZIndex = 4
        local ctzPBtn = Instance.new("TextButton", ctzPickRow)
        ctzPBtn.Size = UDim2.new(0,60,0,24); ctzPBtn.Position = UDim2.new(1,-68,0.5,-12)
        ctzPBtn.BackgroundColor3 = C_ON_BG; ctzPBtn.BorderSizePixel = 0
        ctzPBtn.Text = "PICK"; ctzPBtn.TextColor3 = C_WHITE
        ctzPBtn.Font = Enum.Font.GothamBlack; ctzPBtn.TextSize = 10; ctzPBtn.ZIndex = 4
        Instance.new("UICorner", ctzPBtn).CornerRadius = UDim.new(0, 6)
        ctzPBtn.MouseButton1Click:Connect(function() playSound(soundTabClick); _S.openToolsPicker() end)

        makeGap(6, tf)

        -- bloco RASTRO: rastro saindo do peito (player = seu personagem, inimigo = outros jogadores)
        do
            local TRAIL_PALETTE = {
                Color3.fromRGB(255,255,255), Color3.fromRGB(255,50,50),  Color3.fromRGB(255,140,0),
                Color3.fromRGB(255,230,0),   Color3.fromRGB(50,220,80),  Color3.fromRGB(0,220,255),
                Color3.fromRGB(50,110,255),  Color3.fromRGB(170,70,255), Color3.fromRGB(255,80,190),
            }
            local TRAIL_COLOR_NAMES = { "Branco", "Vermelho", "Laranja", "Amarelo", "Verde", "Ciano", "Azul", "Roxo", "Rosa" }
            if _S.trailPlayerOn == nil then _S.trailPlayerOn = false end
            if _S.trailEnemyOn == nil then _S.trailEnemyOn = false end
            _S.trailPlayerColor = tonumber(_S.trailPlayerColor) or 6
            _S.trailEnemyColor  = tonumber(_S.trailEnemyColor)  or 2

            local TRAIL_NAME = "AmbTrailChest"
            local function trailClear(torso)
                local tr = torso:FindFirstChild(TRAIL_NAME); if tr then tr:Destroy() end
                for _, n in ipairs({ "AmbTrailA0", "AmbTrailA1" }) do
                    local a = torso:FindFirstChild(n); if a then a:Destroy() end
                end
            end
            local function trailApply(char, on, colorIdx)
                local torso = char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso")
                if not torso then return end
                if not on then trailClear(torso); return end
                local col = TRAIL_PALETTE[colorIdx] or TRAIL_PALETTE[1]
                local tr = torso:FindFirstChild(TRAIL_NAME)
                if not tr then
                    trailClear(torso)
                    local a0 = Instance.new("Attachment")
                    a0.Name = "AmbTrailA0"; a0.Position = Vector3.new(0, 0.4, 0); a0.Parent = torso
                    local a1 = Instance.new("Attachment")
                    a1.Name = "AmbTrailA1"; a1.Position = Vector3.new(0, -0.4, 0); a1.Parent = torso
                    tr = Instance.new("Trail")
                    tr.Name = TRAIL_NAME
                    tr.Attachment0 = a0; tr.Attachment1 = a1
                    tr.Lifetime = 1.2          -- tempo ate o rastro sumir
                    tr.MinLength = 0.05
                    tr.FaceCamera = true
                    tr.LightEmission = 0.5
                    tr.WidthScale = NumberSequence.new(1)
                    tr.Transparency = NumberSequence.new({
                        NumberSequenceKeypoint.new(0, 0.15),
                        NumberSequenceKeypoint.new(1, 1),
                    })
                    tr.Parent = torso
                end
                tr.Color = ColorSequence.new(col)
            end

            local function trailSync()
                local Players_ = game:GetService("Players")
                local lp = Players_.LocalPlayer
                for _, plr in ipairs(Players_:GetPlayers()) do
                    local char = plr.Character
                    if char then
                        if plr == lp then
                            pcall(trailApply, char, _S.trailPlayerOn, _S.trailPlayerColor)
                        else
                            pcall(trailApply, char, _S.trailEnemyOn, _S.trailEnemyColor)
                        end
                    end
                end
            end
            _S.trailSync = trailSync
            task.spawn(function()
                while true do
                    pcall(trailSync)
                    task.wait(0.5)
                end
            end)

            local bCitizenTrail = makeBlock("RASTRO", 4, tf, true)
            local function trailRow(label, onKey, colKey)
                local setter = makeRow(bCitizenTrail, label, _S[onKey], function(on)
                    _S[onKey] = on
                    trailSync()
                    markConfigDirty()
                end)
                local strip = Instance.new("Frame", bCitizenTrail)
                strip.Size = UDim2.new(1, 0, 0, 30); strip.BackgroundColor3 = C_ROW
                strip.BorderSizePixel = 0; strip.ZIndex = 3
                strip.LayoutOrder = #bCitizenTrail:GetChildren() * 10
                Instance.new("UICorner", strip).CornerRadius = UDim.new(0, 10)
                Instance.new("UIStroke", strip).Color = C_BORDER
                local lay = Instance.new("UIListLayout", strip)
                lay.FillDirection = Enum.FillDirection.Horizontal
                lay.HorizontalAlignment = Enum.HorizontalAlignment.Center
                lay.VerticalAlignment = Enum.VerticalAlignment.Center
                lay.Padding = UDim.new(0, 8)

                local function mkArrowBtn(txt)
                    local b = Instance.new("TextButton", strip)
                    b.Size = UDim2.fromOffset(30, 26); b.BackgroundColor3 = Color3.fromRGB(40, 40, 52)
                    b.BorderSizePixel = 0; b.Text = txt; b.TextColor3 = C_WHITE
                    b.Font = Enum.Font.GothamBlack; b.TextSize = 14; b.ZIndex = 4
                    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
                    return b
                end
                local prevBtn = mkArrowBtn("◀")
                local preview = Instance.new("Frame", strip)
                preview.Size = UDim2.fromOffset(26, 26)
                preview.BackgroundColor3 = TRAIL_PALETTE[_S[colKey]] or TRAIL_PALETTE[1]
                preview.BorderSizePixel = 0; preview.ZIndex = 4
                Instance.new("UICorner", preview).CornerRadius = UDim.new(1, 0)
                local previewStroke = Instance.new("UIStroke", preview)
                previewStroke.Color = C_WHITE; previewStroke.Thickness = 2
                local nameLbl = Instance.new("TextLabel", strip)
                nameLbl.Size = UDim2.fromOffset(90, 26); nameLbl.BackgroundTransparency = 1
                nameLbl.TextColor3 = TEXT_PRIMARY; nameLbl.Font = Enum.Font.GothamBold
                nameLbl.TextSize = 11; nameLbl.ZIndex = 4
                local nextBtn = mkArrowBtn("▶")

                local function paint()
                    local idx = tonumber(_S[colKey]) or 1
                    if idx < 1 then idx = 1 end
                    if idx > #TRAIL_PALETTE then idx = #TRAIL_PALETTE end
                    _S[colKey] = idx
                    preview.BackgroundColor3 = TRAIL_PALETTE[idx]
                    nameLbl.Text = (TRAIL_COLOR_NAMES[idx] or "") .. " (" .. idx .. "/" .. #TRAIL_PALETTE .. ")"
                end
                local function step(delta)
                    local idx = (tonumber(_S[colKey]) or 1) + delta
                    if idx < 1 then idx = #TRAIL_PALETTE end
                    if idx > #TRAIL_PALETTE then idx = 1 end
                    _S[colKey] = idx; paint(); trailSync(); markConfigDirty()
                end
                prevBtn.Activated:Connect(function() step(-1) end)
                nextBtn.Activated:Connect(function() step(1) end)
                paint()
                return setter, paint
            end

            local setP, paintP = trailRow("Rastro Player", "trailPlayerOn", "trailPlayerColor")
            local setE, paintE = trailRow("Rastro Inimigo", "trailEnemyOn", "trailEnemyColor")
            _S.setTrailPlayerVisual = setP; _S.setTrailEnemyVisual = setE
            _S.trailPaintPlayer = paintP;   _S.trailPaintEnemy = paintE
        end

        makeGap(6, tf)

        -- bloco MAP WALLS + CHAO
        local bCitizenMapWalls = makeBlock("MAPA", 3, tf, true)
        -- [REMOVIDO] opcao "Map Walls Transp" retirada da aba CITIZEN
        _S.setCtzMapWallsVisual = nil
        _S.setCtzFloorVisual = makeRow(bCitizenMapWalls, "Chao Transp", _S.floorHidden, function(on)
            if on then _S.applyFloorTransp() else _S.restoreFloor() end
            if _S.setFloorVisual then _S.setFloorVisual(on) end
            markConfigDirty()
        end)
        -- [REMOVIDO] slider "Opacidade" do chao retirado; transparencia do chao fica no padrao (70%)
        -- toggle para ligar/desligar a cor customizada do chao (citizen)
        _S.setCtzFloorColorVisual = makeRow(bCitizenMapWalls, "Cor do Chao", _S.floorColorEnabled, function(on)
            _S.setFloorColorEnabled(on)
            if _S.setFloorColorVisual then _S.setFloorColorVisual(on) end
            markConfigDirty()
        end)
        -- fita RGB do chao no citizen (3 sliders + preview + reset)
        do
            local _rgbV2 = {r=200, g=200, b=200}
            if _S.floorColor then
                _rgbV2.r = math.round(_S.floorColor.R * 255)
                _rgbV2.g = math.round(_S.floorColor.G * 255)
                _rgbV2.b = math.round(_S.floorColor.B * 255)
            end

            local function _makeRgbSliderRow2(parent, lbl, colorKey, barColor, layoutOrder)
                local row = Instance.new("Frame", parent)
                row.Size = UDim2.new(1, 0, 0, 28); row.BackgroundColor3 = C_ROW
                row.BorderSizePixel = 0; row.LayoutOrder = layoutOrder; row.ZIndex = 3
                Instance.new("UICorner", row).CornerRadius = UDim.new(0, 8)
                Instance.new("UIStroke", row).Color = C_BORDER

                local lbTxt = Instance.new("TextLabel", row)
                lbTxt.Size = UDim2.new(0, 14, 1, 0); lbTxt.Position = UDim2.new(0, 8, 0, 0)
                lbTxt.BackgroundTransparency = 1; lbTxt.Text = lbl
                lbTxt.TextColor3 = barColor; lbTxt.Font = Enum.Font.GothamBold
                lbTxt.TextSize = 10; lbTxt.ZIndex = 4

                local valLbl = Instance.new("TextLabel", row)
                valLbl.Size = UDim2.new(0, 28, 0, 18); valLbl.Position = UDim2.new(0, 24, 0.5, -9)
                valLbl.BackgroundTransparency = 1; valLbl.Text = tostring(_rgbV2[colorKey])
                valLbl.TextColor3 = TEXT_PRIMARY; valLbl.Font = Enum.Font.GothamBold
                valLbl.TextSize = 9; valLbl.ZIndex = 4

                local track = Instance.new("Frame", row)
                track.Size = UDim2.new(1, -98, 0, 6); track.Position = UDim2.new(0, 54, 0.5, -3)
                track.BackgroundColor3 = C_BLOCK; track.BorderSizePixel = 0; track.ZIndex = 4
                Instance.new("UICorner", track).CornerRadius = UDim.new(1, 0)

                local fill = Instance.new("Frame", track)
                fill.Size = UDim2.new(_rgbV2[colorKey]/255, 0, 1, 0)
                fill.BackgroundColor3 = barColor; fill.BorderSizePixel = 0; fill.ZIndex = 5
                Instance.new("UICorner", fill).CornerRadius = UDim.new(1, 0)

                local knob = Instance.new("Frame", track)
                knob.Size = UDim2.fromOffset(10, 10)
                knob.Position = UDim2.new(_rgbV2[colorKey]/255, -5, 0.5, -5)
                knob.BackgroundColor3 = C_WHITE; knob.BorderSizePixel = 0; knob.ZIndex = 6
                Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

                local function updateUI()
                    local r2 = _rgbV2[colorKey] / 255
                    fill.Size = UDim2.new(r2, 0, 1, 0)
                    knob.Position = UDim2.new(r2, -5, 0.5, -5)
                    valLbl.Text = tostring(_rgbV2[colorKey])
                end

                local sliding = false
                local function setVal(px)
                    local tw = track.AbsoluteSize.X
                    if tw > 0 then
                        _rgbV2[colorKey] = math.round(math.clamp((px - track.AbsolutePosition.X) / tw, 0, 1) * 255)
                        updateUI()
                    end
                end

                track.InputBegan:Connect(function(inp)
                    if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
                        sliding = true; setVal(inp.Position.X)
                    end
                end)
                UIS.InputChanged:Connect(function(inp)
                    if sliding and (inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch) then
                        setVal(inp.Position.X)
                    end
                end)
                UIS.InputEnded:Connect(function(inp)
                    if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
                        sliding = false
                    end
                end)

                return updateUI
            end

            local previewRow2 = Instance.new("Frame", bCitizenMapWalls)
            previewRow2.Size = UDim2.new(1, 0, 0, 28); previewRow2.BackgroundColor3 = C_ROW
            previewRow2.BorderSizePixel = 0; previewRow2.LayoutOrder = 990; previewRow2.ZIndex = 3
            Instance.new("UICorner", previewRow2).CornerRadius = UDim.new(0, 8)
            Instance.new("UIStroke", previewRow2).Color = C_BORDER

            local crLblPrev2 = Instance.new("TextLabel", previewRow2)
            crLblPrev2.Size = UDim2.new(0, 68, 1, 0); crLblPrev2.Position = UDim2.new(0, 8, 0, 0)
            crLblPrev2.BackgroundTransparency = 1; crLblPrev2.Text = "Cor Chao"
            crLblPrev2.TextColor3 = TEXT_PRIMARY; crLblPrev2.Font = Enum.Font.GothamBold
            crLblPrev2.TextSize = 10; crLblPrev2.TextXAlignment = Enum.TextXAlignment.Left; crLblPrev2.ZIndex = 4

            local crPreview2 = Instance.new("Frame", previewRow2)
            crPreview2.Size = UDim2.fromOffset(32, 16); crPreview2.Position = UDim2.new(0, 78, 0.5, -8)
            crPreview2.BackgroundColor3 = _S.floorColor or Color3.fromRGB(_rgbV2.r, _rgbV2.g, _rgbV2.b)
            crPreview2.BorderSizePixel = 0; crPreview2.ZIndex = 4
            Instance.new("UICorner", crPreview2).CornerRadius = UDim.new(0, 4)
            Instance.new("UIStroke", crPreview2).Color = C_BORDER

            local crReset2 = Instance.new("TextButton", previewRow2)
            crReset2.Size = UDim2.fromOffset(36, 18); crReset2.Position = UDim2.new(1, -44, 0.5, -9)
            crReset2.BackgroundColor3 = C_BLOCK; crReset2.BorderSizePixel = 0
            crReset2.Text = "Reset"; crReset2.TextColor3 = TEXT_PRIMARY
            crReset2.Font = Enum.Font.GothamBold; crReset2.TextSize = 9; crReset2.ZIndex = 4
            Instance.new("UICorner", crReset2).CornerRadius = UDim.new(0, 6)

            local updR2 = _makeRgbSliderRow2(bCitizenMapWalls, "R", "r", Color3.fromRGB(220,60,60),  991)
            local updG2 = _makeRgbSliderRow2(bCitizenMapWalls, "G", "g", Color3.fromRGB(60,200,60),  992)
            local updB2 = _makeRgbSliderRow2(bCitizenMapWalls, "B", "b", Color3.fromRGB(60,120,255), 993)

            local function applyRgbColor2()
                local c3 = Color3.fromRGB(_rgbV2.r, _rgbV2.g, _rgbV2.b)
                local hex = string.format("%02X%02X%02X", _rgbV2.r, _rgbV2.g, _rgbV2.b)
                _S.floorColorHex = hex
                _S.updateFloorColor(c3)
                crPreview2.BackgroundColor3 = c3
                if _S.miscFloorColorSync then _S.miscFloorColorSync(_rgbV2.r, _rgbV2.g, _rgbV2.b) end
                markConfigDirty()
            end

            UIS.InputEnded:Connect(function(inp)
                if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
                    if _S.floorColor or _S.floorColorHex then
                        applyRgbColor2()
                    end
                end
            end)
            UIS.InputChanged:Connect(function(inp)
                if inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch then
                    local c3 = Color3.fromRGB(_rgbV2.r, _rgbV2.g, _rgbV2.b)
                    crPreview2.BackgroundColor3 = c3
                    _S.updateFloorColor(c3)
                end
            end)

            local crApply2 = Instance.new("TextButton", previewRow2)
            crApply2.Size = UDim2.fromOffset(36, 18); crApply2.Position = UDim2.new(1, -84, 0.5, -9)
            crApply2.BackgroundColor3 = _S.hubColor; crApply2.BorderSizePixel = 0
            crApply2.Text = "OK"; crApply2.TextColor3 = C_WHITE
            crApply2.Font = Enum.Font.GothamBold; crApply2.TextSize = 9; crApply2.ZIndex = 4
            Instance.new("UICorner", crApply2).CornerRadius = UDim.new(0, 6)
            crApply2.MouseButton1Click:Connect(applyRgbColor2)

            crReset2.MouseButton1Click:Connect(function()
                _rgbV2.r = 200; _rgbV2.g = 200; _rgbV2.b = 200
                updR2(); updG2(); updB2()
                _S.floorColorHex = nil
                _S.updateFloorColor(nil)
                crPreview2.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
                if _S.miscFloorColorSync then _S.miscFloorColorSync(nil, nil, nil) end
                markConfigDirty()
            end)

            _S.ctzFloorColorSync = function(rv, gv, bv)
                if rv == nil then
                    _rgbV2.r = 200; _rgbV2.g = 200; _rgbV2.b = 200
                    crPreview2.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
                else
                    _rgbV2.r = rv; _rgbV2.g = gv; _rgbV2.b = bv
                    crPreview2.BackgroundColor3 = Color3.fromRGB(rv, gv, bv)
                end
                updR2(); updG2(); updB2()
            end
        end

        -- bloco TEXTURA DO CHAO (citizen)
        do
            local bFloorTex = makeBlock("TEXTURA DO CHAO", 2, tf, true)

            -- toggle ligar/desligar
            if not _S.floorTexSelected then
                _S.floorTexSelected = (_S.floorTextureActive and _S.floorTextureKey) or _S.FLOOR_TEXTURES[1].key
            end
            local function texIsOn() return _S.floorTextureActive end
            local function texLabelFor(key)
                for _, e in ipairs(_S.FLOOR_TEXTURES) do if e.key == key then return e.label end end
                return key
            end

            _S.setFloorTexToggleVisual = makeRow(bFloorTex, "Textura Chao", texIsOn(), function(on)
                if on then
                    _S.applyFloorTexture(_S.floorTexSelected)
                else
                    _S.removeFloorTexture()
                end
                markConfigDirty()
            end)

            -- linha de selecao de preset (ciclo)
            do
                local texSelRow = Instance.new("Frame", bFloorTex)
                texSelRow.Size = UDim2.new(1, 0, 0, 34); texSelRow.BackgroundColor3 = C_ROW
                texSelRow.BorderSizePixel = 0; texSelRow.LayoutOrder = #bFloorTex:GetChildren() * 10; texSelRow.ZIndex = 3
                Instance.new("UICorner", texSelRow).CornerRadius = UDim.new(0, 10)
                local tsStroke = Instance.new("UIStroke", texSelRow); tsStroke.Color = C_BORDER; tsStroke.Thickness = 1

                local tsLbl = Instance.new("TextLabel", texSelRow)
                tsLbl.Size = UDim2.new(0.4, 0, 1, 0); tsLbl.Position = UDim2.new(0, 10, 0, 0)
                tsLbl.BackgroundTransparency = 1; tsLbl.Text = "Preset"; tsLbl.TextColor3 = TEXT_PRIMARY
                tsLbl.Font = Enum.Font.GothamBold; tsLbl.TextSize = 10
                tsLbl.TextXAlignment = Enum.TextXAlignment.Left; tsLbl.ZIndex = 4

                local tsBtn = Instance.new("TextButton", texSelRow)
                tsBtn.Size = UDim2.new(0, 104, 0, 24); tsBtn.Position = UDim2.new(1, -110, 0.5, -12)
                tsBtn.BackgroundColor3 = C_KEY_BG; tsBtn.BorderSizePixel = 0
                tsBtn.Text = texLabelFor(_S.floorTexSelected); tsBtn.TextColor3 = _S.hubColor
                tsBtn.Font = Enum.Font.GothamBold; tsBtn.TextSize = 10; tsBtn.ZIndex = 4
                Instance.new("UICorner", tsBtn).CornerRadius = UDim.new(0, 5)
                _S.floorTexSelectBtn = tsBtn

                tsBtn.MouseButton1Click:Connect(function()
                    playSound(soundTabClick)
                    local keys = {}; for _, e in ipairs(_S.FLOOR_TEXTURES) do keys[#keys+1] = e.key end
                    local idx = table.find(keys, _S.floorTexSelected) or 0
                    _S.floorTexSelected = keys[idx % #keys + 1]
                    tsBtn.Text = texLabelFor(_S.floorTexSelected)
                    if texIsOn() then
                        task.spawn(function()
                            _S.applyFloorTexture(_S.floorTexSelected)
                            markConfigDirty()
                            pcall(_S.doSaveConfig)
                        end)
                    end
                    markConfigDirty()
                    pcall(_S.doSaveConfig)
                end)
            end
        end
    end  -- fim ABA CITIZEN

    -- ABA +++ (HELI SPIN)
    do
        local tf = tabFrames["PLUS"]
        local bAnti = makeBlock("ANTI BAT", 1, tf)
        _S.setAntiBatVisual = makeRow(bAnti, "Anti Bat", _S.antiBatEnabled, function(on)
            _S.setAntiBat(on)
        end)
        makeGap(6, tf)
        local bExtra = makeBlock("EXTRA LOADERS", 3, tf)
        _S.extraLoaderVisuals = {}
        for _, key in ipairs({"RADAR", "ANTI_TP_BAT", "TIMER"}) do
            local data = _S.EXTRA_LOADERS[key]
            local isAvailable = data.url ~= nil and data.url ~= ""
            local labelSuffix = ""
            if data.requiresKey then
                labelSuffix = " [KEY]"
            elseif not isAvailable then
                labelSuffix = " (internal)"
            end
            local setOn = makeRow(bExtra, data.label .. labelSuffix, _S.extraLoaderState[key] == true, function(on)
                if data.requiresKey then
                    if on then
                        _S.injectExtraLoader(key, false, true)
                    else
                        _S.extraLoaderState[key] = false
                        _S.extraLoaderPending[key] = nil
                        _S.extraLoaderRestoring[key] = nil
                        if _S.extraLoaderVisuals[key] then _S.extraLoaderVisuals[key](false) end
                    end
                    markConfigDirty()
                    pcall(_S.doSaveConfig)
                    return
                end
                if not isAvailable then
                    if _S.extraLoaderVisuals[key] then _S.extraLoaderVisuals[key](false) end
                    return
                end
                if on then
                    _S.injectExtraLoader(key, false, true)
                else
                    _S.extraLoaderState[key] = false
                    _S.extraLoaderPending[key] = nil
                    _S.extraLoaderRestoring[key] = nil
                end
                markConfigDirty()
                pcall(_S.doSaveConfig)
            end)
            _S.extraLoaderVisuals[key] = setOn
        end

        makeGap(6, tf)
        local bHeli = makeBlock("HELI SPIN", 4, tf)
        _S.setHeliToggleVisual = makeRow(bHeli, "Enable Heli Spin", heliEnabled, function(on)
            toggleHelicopter(on)
            pcall(_S.doSaveConfig)
        end)
        _S.setAutoBrainrotVisual = makeRow(bHeli, "Auto Brainrot", autoBrainrot, function(on)
            autoBrainrot = on
            markConfigDirty()
            pcall(_S.doSaveConfig)
        end)
        _S.setIgnoreShiftLockVisual = makeRow(bHeli, "Ignore Shift Lock", ignoreShiftLock, function(on)
            ignoreShiftLock = on
            applyAutoRotateState()
            markConfigDirty()
            pcall(_S.doSaveConfig)
        end)
        _S.heliLevelBtn = Instance.new("TextButton", bHeli)
        _S.heliLevelBtn.Size = UDim2.new(1, 0, 0, 34)
        _S.heliLevelBtn.BackgroundColor3 = C_ROW
        _S.heliLevelBtn.BorderSizePixel = 0
        _S.heliLevelBtn.Text = "LEVEL: " .. ({"LENTO", "MÉDIO", "RÁPIDO"})[heliLevel] .. " (" .. heliSpeeds[heliLevel] .. ")"
        _S.heliLevelBtn.TextColor3 = _S.hubColor
        _S.heliLevelBtn.Font = Enum.Font.GothamBold
        _S.heliLevelBtn.TextSize = 10
        _S.heliLevelBtn.AutoButtonColor = false
        _S.heliLevelBtn.ZIndex = 4
        _S.heliLevelBtn.LayoutOrder = #bHeli:GetChildren() * 10
        Instance.new("UICorner", _S.heliLevelBtn).CornerRadius = UDim.new(0, 10)
        _S.heliLevelBtn.MouseButton1Click:Connect(function()
            playSound(soundTabClick)
            cycleHeliLevel()
            _S.heliLevelBtn.Text = "LEVEL: " .. ({"LENTO", "MÉDIO", "RÁPIDO"})[heliLevel] .. " (" .. heliSpeeds[heliLevel] .. ")"
            pcall(_S.doSaveConfig)
        end)

        makeGap(6, tf)
        local bHeliSpeeds = makeBlock("HELI SPEEDS", 3, tf)
        for i = 1, 3 do
            local box = makeInputRow(bHeliSpeeds, ({"LENTO", "MÉDIO", "RÁPIDO"})[i], heliSpeeds[i], function(v)
                if v and v >= HELI_SPEED_MIN and v <= HELI_SPEED_MAX then
                    heliSpeeds[i] = math.clamp(v, HELI_SPEED_MIN, HELI_SPEED_MAX)
                    if heliLevel == i and heliEnabled then updateHelicopter() end
                    if _S.heliLevelBtn then
                        _S.heliLevelBtn.Text = "LEVEL: " .. ({"LENTO", "MÉDIO", "RÁPIDO"})[heliLevel] .. " (" .. heliSpeeds[heliLevel] .. ")"
                    end
                    markConfigDirty()
                else
                    box.Text = tostring(heliSpeeds[i])
                end
            end)
            _S.heliSpeedBoxes[i] = box
        end
    end

    -- HEADER
    local header = Instance.new("Frame", mainFrame)
    header.Size = UDim2.new(1, 0, 0, HEADER_H); header.Position = UDim2.new(0, 0, 1, -HEADER_H)
    header.BackgroundColor3 = _S.hubBgWhite and Color3.fromRGB(230, 230, 230) or Color3.fromRGB(13, 13, 17)
    header.BackgroundTransparency = 0.15; header.BorderSizePixel = 0; header.ZIndex = 4
    Instance.new("UICorner", header).CornerRadius = UDim.new(0, 16)

    local logoFrame = Instance.new("Frame", header)
    logoFrame.Size = UDim2.new(0, 36, 0, 36); logoFrame.Position = UDim2.new(0, 10, 0, 10)
    logoFrame.BackgroundColor3 = _S.hubBgWhite and Color3.fromRGB(220, 220, 220) or Color3.fromRGB(15, 5, 5)
    logoFrame.BorderSizePixel = 0; logoFrame.ZIndex = 5
    Instance.new("UICorner", logoFrame).CornerRadius = UDim.new(0, 10)
    local logoStroke = Instance.new("UIStroke", logoFrame); logoStroke.Color = _S.hubColor; logoStroke.Thickness = 1
    local logoImage = Instance.new("ImageLabel", logoFrame)
    logoImage.Size = UDim2.new(1, 0, 1, 0); logoImage.BackgroundTransparency = 1
    logoImage.Image = _makimaLogoAsset() or ""; logoImage.ScaleType = Enum.ScaleType.Fit; logoImage.ZIndex = 6
    Instance.new("UICorner", logoImage).CornerRadius = UDim.new(0, 10)

    local titleBold = Instance.new("TextLabel", header)
    titleBold.Size = UDim2.new(0, 160, 0, 22); titleBold.Position = UDim2.new(0, 53, 0, 8)
    titleBold.BackgroundTransparency = 1; titleBold.Text = "MAKIMA.exe"; titleBold.TextColor3 = _S.hubColor
    titleBold.Font = Enum.Font.GothamBlack; titleBold.TextSize = 18
    titleBold.TextXAlignment = Enum.TextXAlignment.Left; titleBold.ZIndex = 5

    local subLbl = Instance.new("TextLabel", header)
    subLbl.Size = UDim2.new(0, 160, 0, 14); subLbl.Position = UDim2.new(0, 53, 0, 30)
    subLbl.BackgroundTransparency = 1; subLbl.Text = "Duel archive"
    subLbl.TextColor3 = _S.hubBgWhite and Color3.fromRGB(120, 120, 120) or Color3.fromRGB(90, 40, 40)
    subLbl.Font = Enum.Font.GothamBold; subLbl.TextSize = 12
    subLbl.TextXAlignment = Enum.TextXAlignment.Left; subLbl.ZIndex = 5

    _S.modeLbl = Instance.new("TextLabel", header)
    _S.modeLbl.Name = "ModeLabel"; _S.modeLbl.Size = UDim2.new(0, 70, 0, 16)
    _S.modeLbl.Position = UDim2.new(1, -82, 0, 32); _S.modeLbl.BackgroundTransparency = 1
    _S.modeLbl.TextScaled = true
    _S.refreshSpeedModeLabels()
    _S.modeLbl.Font = Enum.Font.GothamBlack; _S.modeLbl.TextSize = 10
    _S.modeLbl.TextXAlignment = Enum.TextXAlignment.Right; _S.modeLbl.ZIndex = 5

    minimizeBtn = Instance.new("TextButton", header)
    minimizeBtn.Size = UDim2.new(0, 26, 0, 26); minimizeBtn.Position = UDim2.new(1, -36, 0, 10)
    minimizeBtn.BackgroundColor3 = _S.hubBgWhite and Color3.fromRGB(210, 210, 210) or Color3.fromRGB(22, 15, 15)
    minimizeBtn.BorderSizePixel = 0; minimizeBtn.Text = "−"; minimizeBtn.TextColor3 = _S.hubColor
    minimizeBtn.Font = Enum.Font.GothamBlack; minimizeBtn.TextSize = 18; minimizeBtn.ZIndex = 5
    Instance.new("UICorner", minimizeBtn).CornerRadius = UDim.new(0, 6)

    local statsRow = Instance.new("Frame", header)
    statsRow.Size = UDim2.new(1, -20, 0, 30); statsRow.Position = UDim2.new(0, 10, 0, 55)
    statsRow.BackgroundColor3 = _S.hubBgWhite and Color3.fromRGB(235, 235, 235) or C_PANEL
    statsRow.BorderSizePixel = 0; statsRow.ZIndex = 5
    Instance.new("UICorner", statsRow).CornerRadius = UDim.new(0, 6)

    local fpsLbl = Instance.new("TextLabel", statsRow)
    fpsLbl.Size = UDim2.new(0.5, -6, 1, 0); fpsLbl.Position = UDim2.new(0, 10, 0, 0)
    fpsLbl.BackgroundTransparency = 1; fpsLbl.Text = "FPS  --"; fpsLbl.TextColor3 = _S.hubColor
    fpsLbl.Font = Enum.Font.GothamBold; fpsLbl.TextSize = 10
    fpsLbl.TextXAlignment = Enum.TextXAlignment.Left; fpsLbl.ZIndex = 6

    local pingLbl = Instance.new("TextLabel", statsRow)
    pingLbl.Size = UDim2.new(0.5, -6, 1, 0); pingLbl.Position = UDim2.new(0.5, 0, 0, 0)
    pingLbl.BackgroundTransparency = 1; pingLbl.Text = "PING  --ms"; pingLbl.TextColor3 = _S.hubColor
    pingLbl.Font = Enum.Font.GothamBold; pingLbl.TextSize = 10
    pingLbl.TextXAlignment = Enum.TextXAlignment.Right; pingLbl.ZIndex = 6

    local isMinimized = false

    local function minimizeGUI()
        if isMinimized then return end
        isMinimized = true
        local ti = TweenInfo.new(0.22, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
        TS:Create(mainFrame, ti, { Size = UDim2.new(0, BASE_MAIN_W, 0, HEADER_H) }):Play()
        TS:Create(shadowFrame, ti, { Size = UDim2.new(0, BASE_MAIN_W + 6, 0, HEADER_H) }):Play()
        contentFrame.Visible = false; sidebar.Visible = false; minimizeBtn.Text = "+"
    end

    local function restoreGUI()
        if not isMinimized then return end
        isMinimized = false
        local ti = TweenInfo.new(0.22, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
        TS:Create(mainFrame, ti, { Size = UDim2.new(0, BASE_MAIN_W, 0, BASE_MAIN_H) }):Play()
        TS:Create(shadowFrame, ti, { Size = UDim2.new(0, BASE_MAIN_W + 6, 0, BASE_MAIN_H + 6) }):Play()
        contentFrame.Visible = true; sidebar.Visible = true; minimizeBtn.Text = "−"
    end

    minimizeBtn.MouseButton1Click:Connect(function()
        playSound(soundTabClick)
        if isMinimized then restoreGUI() else minimizeGUI() end
    end)

    do
        local dragging, dragInput, dragStart, startMainPos = false, nil, nil, nil
        header.InputBegan:Connect(function(inp)
            if isMinimized then return end
            if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
                dragging = true; dragStart = inp.Position; startMainPos = mainFrame.Position
                inp.Changed:Connect(function() if inp.UserInputState == Enum.UserInputState.End then dragging = false end end)
            end
        end)
        header.InputChanged:Connect(function(inp)
            if inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch then dragInput = inp end
        end)
        UIS.InputChanged:Connect(function(inp)
            if inp == dragInput and dragging and not isMinimized then
                local dx = inp.Position.X - dragStart.X
                local dy = inp.Position.Y - dragStart.Y
                local nx = startMainPos.X.Offset + dx
                local ny = startMainPos.Y.Offset + dy
                mainFrame.Position = UDim2.new(0, nx, 0, ny)
                shadowFrame.Position = UDim2.new(0, nx + 3, 0, ny + 3)
            end
        end)
        UIS.InputEnded:Connect(function(inp)
            if (inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch) and dragging then
                dragging = false; markConfigDirty()
            end
        end)
    end

    pbFrame = Instance.new("Frame", gui)
    pbFrame.Size = UDim2.new(0, 280, 0, 50)
    local savedStealBarPos = _S.loadStealBarPos()
    if savedStealBarPos then
        pbFrame.AnchorPoint = Vector2.new(0, 0)
        pbFrame.Position = savedStealBarPos
    else
        pbFrame.AnchorPoint = Vector2.new(0.5, 0)
        pbFrame.Position = UDim2.new(0.5, -140, 1, -66)
    end
    pbFrame.BackgroundColor3 = _S.hubBgWhite and Color3.fromRGB(240, 240, 240) or C_PANEL
    pbFrame.BackgroundTransparency = 0.1; pbFrame.BorderSizePixel = 0
    pbFrame.Active = true; pbFrame.ZIndex = 4
    Instance.new("UICorner", pbFrame).CornerRadius = UDim.new(0, 9)

    local pbScale = Instance.new("UIScale", pbFrame)
    pbScale.Scale = _S.uiScale or 1.0
    _S.pbScaleObj = pbScale

    _S.progressPct = Instance.new("TextLabel", pbFrame)
    _S.progressPct.Size = UDim2.new(0, 44, 0, 16); _S.progressPct.Position = UDim2.new(0, 9, 0, 7)
    _S.progressPct.BackgroundTransparency = 1; _S.progressPct.Text = "0%"; _S.progressPct.TextColor3 = _S.hubColor
    _S.progressPct.Font = Enum.Font.GothamBold; _S.progressPct.TextSize = 11
    _S.progressPct.TextXAlignment = Enum.TextXAlignment.Left; _S.progressPct.ZIndex = 5

    _S.progressRadLbl = Instance.new("TextLabel", pbFrame)
    _S.progressRadLbl.Size = UDim2.new(0, 104, 0, 16); _S.progressRadLbl.Position = UDim2.new(1, -112, 0, 7)
    _S.progressRadLbl.BackgroundTransparency = 1; _S.progressRadLbl.Text = string.format("Radius: %.2g", _S.Steal.StealRadius)
    _S.progressRadLbl.TextColor3 = C_DIM; _S.progressRadLbl.Font = Enum.Font.GothamBold
    _S.progressRadLbl.TextSize = 11; _S.progressRadLbl.TextXAlignment = Enum.TextXAlignment.Right; _S.progressRadLbl.ZIndex = 5

    local pbg = Instance.new("Frame", pbFrame)
    pbg.Size = UDim2.new(1, -18, 0, 11); pbg.Position = UDim2.new(0, 9, 0, 30)
    pbg.BackgroundColor3 = _S.hubBgWhite and Color3.fromRGB(220, 220, 220) or Color3.fromRGB(15, 15, 17)
    pbg.BorderSizePixel = 0; pbg.ZIndex = 5
    Instance.new("UICorner", pbg).CornerRadius = UDim.new(1, 0)

    _S.progressFill = Instance.new("Frame", pbg)
    _S.progressFill.Size = UDim2.new(0, 0, 1, 0); _S.progressFill.BackgroundColor3 = _S.hubColor
    _S.progressFill.BorderSizePixel = 0; _S.progressFill.ZIndex = 6
    Instance.new("UICorner", _S.progressFill).CornerRadius = UDim.new(1, 0)

    _S.setupStealBarDragging()

    miniButton = Instance.new("TextButton", gui)
    miniButton.Name = "MiniButton"; miniButton.Size = UDim2.new(0, 120, 0, 28)
    miniButton.Position = UDim2.new(0, savedX, 0, savedY)
    miniButton.BackgroundColor3 = C_ON_BG; miniButton.BorderSizePixel = 0
    miniButton.Text = "MAKIMA HUB"; miniButton.TextColor3 = _S.hubColor
    miniButton.Font = Enum.Font.GothamBold; miniButton.TextSize = 11
    miniButton.ZIndex = 20; miniButton.Visible = false
    Instance.new("UICorner", miniButton).CornerRadius = UDim.new(0, 7)
    Instance.new("UIStroke", miniButton).Color = _S.hubColor
    miniButton.MouseButton1Click:Connect(function()
        playSound(soundTabClick)
        mainFrame.Visible = true; shadowFrame.Visible = true; pbFrame.Visible = true; miniButton.Visible = false
    end)

    activeTab = (_S.hubRebuildState and _S.hubRebuildState.tab) or "SPEEDS"
    -- Primeira vez no celular: abre direto na aba BTNS, que tem
    -- Button Size e UI Size, para ajustar o tamanho logo de cara.
    -- (So na primeira execucao: sem config salvo; rebuild mantem a aba atual.)
    if not _S.hubRebuildState and _S._noConfigFound then
        local isMobile = false
        pcall(function() isMobile = UIS.TouchEnabled == true end)
        if isMobile then activeTab = "BUTTONS" end
    end
    _S.hubActiveTab = activeTab
    _S.hubRebuildState = nil
    updateTabVisuals()
    _S.applyBackgroundState()
    _S.applyLockStealBar()

    local frameCount, lastTime = 0, tick()
    RunService.RenderStepped:Connect(function()
        frameCount = frameCount + 1
        local now = tick()
        if now - lastTime >= 1 then
            local fps = frameCount
            local fc = fps >= 50 and _S.hubColor or fps >= 30 and Color3.fromRGB(220, 180, 60) or Color3.fromRGB(200, 60, 60)
            if fpsLbl then fpsLbl.Text = "FPS  " .. fps; fpsLbl.TextColor3 = fc end
            frameCount = 0; lastTime = now
        end
    end)

    task.spawn(function()
        while true do
            task.wait(2)
            local ping = LP:GetNetworkPing()
            if ping and pingLbl then
                local ms = math.floor(ping * 1000)
                local pc = ms <= 80 and _S.hubColor or ms <= 150 and Color3.fromRGB(220, 180, 60) or Color3.fromRGB(200, 60, 60)
                pingLbl.Text = "PING  " .. ms .. "ms"; pingLbl.TextColor3 = pc
            end
        end
    end)

    _S.colorChangeCallback = function(newColor)
        _S.hubColor = newColor
        if titleBold then titleBold.TextColor3 = newColor end
        if logoStroke then logoStroke.Color = newColor end
        if mainStroke then mainStroke.Color = _S.hubBorder2Color end
        pcall(_S.refreshSpeedModeLabels)
        if _S.speedLabel then _S.speedLabel.TextColor3 = speedMode and _S.CARRY_COLOR_GLOBAL or newColor end
        if _S.tagLabel then _S.tagLabel.TextColor3 = newColor end
        if minimizeBtn then minimizeBtn.TextColor3 = newColor end
        if miniButton then miniButton.TextColor3 = newColor end
        if _S.progressFill then _S.progressFill.BackgroundColor3 = newColor end
        if _S.progressPct then _S.progressPct.TextColor3 = newColor end
        if fpsLbl then fpsLbl.TextColor3 = newColor end
        for _, tabFrame in pairs(tabFrames) do
            for _, block in ipairs(tabFrame:GetChildren()) do
                if block:IsA("Frame") and block:FindFirstChildOfClass("TextLabel") then
                    local lbl = block:FindFirstChildOfClass("TextLabel")
                    if lbl and lbl.Text and lbl.Text:match("^[A-Z ]+$") then lbl.TextColor3 = newColor end
                end
            end
            for _, row in ipairs(tabFrame:GetDescendants()) do
                if row:IsA("TextBox") then row.TextColor3 = newColor end
            end
        end
        for _, btn in pairs(tabButtons) do
            local stroke = btn:FindFirstChildOfClass("UIStroke")
            if stroke then
                local isActive = (btn.Name == "Tab_" .. activeTab)
                stroke.Color = newColor
                stroke.Transparency = isActive and 0 or 0.25
            end
        end
        if _S.espEnabled then
            for _, beam in pairs(_S.espLines) do if beam:IsA("Beam") then beam.Color = ColorSequence.new(newColor) end end
        end
        if _S.espLineEnabled then
            for _, data in pairs(_S.espLineObjects) do
                if data.beam and data.beam.Parent then
                    data.beam.Color = ColorSequence.new(newColor)
                end
            end
        end
        -- botoes flutuantes ficam no estilo do Cenarios (vermelho/branco),
        -- nao acompanham a cor do hub
        markConfigDirty()
    end
end

-- =============== CARREGAR CONFIG ===============
_S.loadConfig()

_S.buttonsFloatEnabled = _S._cfg_buttonsFloatEnabled == true
_S.buttonsSize = _S._cfg_buttonsSize or 0.70
_S.buttonsLocked = _S._cfg_buttonsLocked == true
_S.buttonsCompactUI = _S._cfg_buttonsCompactUI == true
_S.uiScale = _S._cfg_uiScale or (_S.buttonsCompactUI and 0.45 or 1.0)
_S.buttonsCompactUI = false

_S.applySavedStates = function()
    _S._ap(function()
    if _S.antiBatEnabled then _S.startAntiBat() end
    end)
    _S._ap(function()
    if _S.autoBatEnabled then _S.enableAutoBat() end
    end)
    _S._ap(function()
    if _S.fullBatEnabled then _S.setFullBat(true) end
    end)
    _S._ap(function()
    if _S.batCounterEnabled then _S.startBatCounter() end
    end)
    _S._ap(function()
    if holdJumpEnabled then setHoldJump(true) end
    end)
    _S._ap(function()
    if _S.lockStealBarEnabled then _S.applyLockStealBar() end
    end)
    _S._ap(function()
    if _S.unwalkEnabled then _S.startUnwalk() end
    end)
    _S._ap(function()
    if _S.espEnabled then _S.startEsp() end
    end)
    _S._ap(function()
    if _S.espLineEnabled then _S.startEspLine() end
    end)
    _S._ap(function()
    if _S.medusaCounterEnabled then _S.setupMedusa(LP.Character) end
    end)
    _S._ap(function()
    if _S.autoMeduseEnabled then _S.startAutoMeduse() end
    end)
    _S._ap(function()
    if _S.resetAfterMedusaEnabled then _S.startResetAfterMedusa() end
    end)
    _S._ap(function()
    if _S.stretchRezEnabled then _S.enableStretchRez() end
    end)
    _S._ap(function()
    if _S.fov120Enabled then _S.enableFOV120() end
    end)
    _S._ap(function()
    if antiDieState.toggled then antiDieStart() end
    end)
    _S._ap(function()
    if antiDieV2State.toggled then antiDieV2Start() end
    end)
    _S._ap(function()
    if antiFlingEnabled then _S.startAntiFling() end
    end)
    _S._ap(function()
    if _S.autoSwitchSpeedEnabled then _S.startAutoSwitch() end
    end)
    _S._ap(function()
    if _S.cooldownStealEnabled then _S.startCooldownStealSystem() end
    end)
    _S._ap(function()
    if _S.fixedStealEnabled then _S.startFixedSteal() end
    end)
    _S._ap(function()
    if _S.antiLagEnabled then _S.enableAntiLag() end
    end)
    _S._ap(function()
    if _S.removeAccessoriesOptionEnabled then task.defer(_S.enableRemoveAccessories) end
    end)
    _S._ap(function()
    if _S.Steal.AutoStealEnabled then _S.startAutoSteal() end
    end)
    _S._ap(function()
    if _S.ragdollTPEnabled then _S.startRagdollTP() end
    end)
    _S._ap(function()
    if _S.resetBugEnabled then _S.startResetBug() end
    end)
    _S._ap(function()
    if _S._cfgMvpBatTPBatMode ~= nil and _G.MVPBatBypassInstance then
        pcall(function() _G.MVPBatBypassInstance:setTPBatMode(_S._cfgMvpBatTPBatMode == true) end)
    end
    end)

    _S._ap(function()
    if _S.currentAnimPack and _S.PACKS[_S.currentAnimPack] then
        local savedPack = _S.currentAnimPack
        task.spawn(function() task.wait(0.8); _S.applyPack(savedPack) end)
    elseif _S.walkAnimEnabled then task.spawn(function() task.wait(0.8); _S.applyWalkAnim() end) end
    end)

    _S._ap(function()
    if _S.TextTema.enabled then task.spawn(_S.TextTema.set, true) end
    end)

    _S._ap(function()
    if _S.activeSky and _S.activeSky ~= "none" then _S.applySky(_S.activeSky) end
    end)
    _S._ap(function()
    if currentBackground and currentBackground ~= "none" then _S.applyBackgroundState() end
    end)

    _S._ap(function()
    if heliEnabled then
        task.delay(1.0, function() updateHelicopter() end)
    end
    end)

    _S._ap(function()
    if _S.skinChangerEnabled then
        task.delay(0.5, function() _S.skinChangerApply(true) end)
    end
    end)
    _S._ap(function()
    if _S.headlessVisualEnabled then
        task.delay(0.5, function() _S.__visualAppState.setHeadless(true, LP.Character) end)
    end
    end)
    _S._ap(function()
    if _S.korbloxVisualEnabled then
        task.delay(0.5, function() task.spawn(_S.__visualAppState.setKorblox, true, LP.Character) end)
    end
    end)


    _S._ap(function()
    _S.rebuildButtons()
    end)

    _S._ap(function()
    task.spawn(function()
        task.wait(1.2)
        if _S.customToolsEnabled and _G.AmbitiousCustomTools then _G.AmbitiousCustomTools.setEnabled(true) end
        if _S.rainbowToolsEnabled and _G.AmbitiousRainbowTools then _G.AmbitiousRainbowTools.setEnabled(true) end
        if _S.transparentToolsEnabled and _G.AmbitiousTransparentTools then _G.AmbitiousTransparentTools.setEnabled(true) end
        if _S.customSoundsEnabled and _G.AmbitiousCustomSounds then _G.AmbitiousCustomSounds.setEnabled(true) end
        if _S.attackAnimEnabled and _G.AmbitiousAttackAnim then _G.AmbitiousAttackAnim.setEnabled(true) end
    end)
    end)

    -- extra loaders que estavam ligados na config: injeta de novo
    _S._ap(function()
        for _, key in ipairs({"RADAR", "ANTI_TP_BAT", "TIMER"}) do
            if _S.extraLoaderState[key] then _S.restoreExtraLoader(key) end
        end
    end)
end

_S.buildGui()

if _S._savedGuiMain and mainFrame then
    local d = _S._savedGuiMain
    mainFrame.Position = UDim2.new(d.xs or 0, d.x or 20, d.ys or 0, d.y or 20)
    if shadowFrame then shadowFrame.Position = UDim2.new(d.xs or 0, (d.x or 20) + 3, d.ys or 0, d.y or 20) end
end
if _S._savedGuiPb and pbFrame then
    local d = _S._savedGuiPb
    pbFrame.Position = UDim2.new(d.xs or 0.5, d.x or -140, d.ys or 1, d.y or -66)
end
if _S._savedGuiMini and miniButton then
    local d = _S._savedGuiMini
    miniButton.Position = UDim2.new(d.xs or 0, d.x or 20, d.ys or 0, d.y or 20)
end

-- aplica os estados salvos so quando o personagem existe (varias funcoes dependem dele) e sem poder abortar o resto do script
task.spawn(function()
    local c = LP.Character
    if not (c and c:FindFirstChildOfClass("Humanoid") and c:FindFirstChild("HumanoidRootPart")) then
        _S._waitCharReady(20)
        task.wait(0.5)
    end
    local ok, err = pcall(_S.applySavedStates)
    if not ok then warn("[MAKIMA Config] applySavedStates falhou: " .. tostring(err)) end
end)

-- ========== APLICAR ESTADOS VISUAIS DOS TOGGLES ==========
_S._ap(function() if _S.headTxtRefreshVisuals then _S.headTxtRefreshVisuals() end end)
_S._ap(function()
if _S.autoBatSetVisual then _S.autoBatSetVisual(_S.autoBatEnabled) end
end)
_S._ap(function()
if _S.setFullBatVisual then _S.setFullBatVisual(_S.fullBatEnabled) end
end)
_S._ap(function()
if _S.setAutoEquipBatVisual then _S.setAutoEquipBatVisual(_S.autoEquipBatEnabled) end
end)
_S._ap(function()
if _S.setMedusaTempVisual then _S.setMedusaTempVisual(_S.medusaTempEnabled) end
end)
_S._ap(function()
if _S.medusaTempBox then _S.medusaTempBox.Text = tostring(_S.medusaTempSeconds) end
end)
_S._ap(function()
if _S.setBypassAntiTPVisual then _S.setBypassAntiTPVisual(_S.bypassAntiTPEnabled) end
end)
_S._ap(function()
if _S.setBodyLockVisual then _S.setBodyLockVisual(_S.bodyLockEnabled) end
end)
_S._ap(function()
if _S.setFullModeVisual then _S.setFullModeVisual(_S.fullModeEnabled) end
end)
_S._ap(function()
if _S.setBypassMoveVisual then _S.setBypassMoveVisual(_S.bypassMoveEnabled) end
end)
_S._ap(function()
if _S.setAutoTpDownVisual then _S.setAutoTpDownVisual(_S.autoTpDownEnabled) end
if _S.autoTpDownHeightBox then _S.autoTpDownHeightBox.Text = tostring(_S.autoTpDownHeight) end
if _S.autoTpDownEnabled then _S.setAutoTpDown(true) end
end)
_S._ap(function()
if _S.setBatCounterVisual then _S.setBatCounterVisual(_S.batCounterEnabled) end
end)
_S._ap(function()
if _S.setHoldJumpVisual then _S.setHoldJumpVisual(holdJumpEnabled) end
end)
_S._ap(function()
if _S.holdJumpForceBox then _S.holdJumpForceBox.Text = tostring(holdJumpForce) end
end)
_S._ap(function()
if _S.setUnwalkVisual then _S.setUnwalkVisual(_S.unwalkEnabled) end
end)
_S._ap(function()
if _S.setEspVisual then _S.setEspVisual(_S.espEnabled) end
end)
_S._ap(function()
if _S.setEspLineVisual then _S.setEspLineVisual(_S.espLineEnabled) end
end)
_S._ap(function()
if _S.setMedusaVisual then _S.setMedusaVisual(_S.medusaCounterEnabled) end
end)
_S._ap(function()
if _S.setAutoMeduseVisual then _S.setAutoMeduseVisual(_S.autoMeduseEnabled) end
end)
_S._ap(function()
if _S.setResetAfterMedusaVisual then _S.setResetAfterMedusaVisual(_S.resetAfterMedusaEnabled) end
end)
_S._ap(function()
if _S.setAntiDieVisual then _S.setAntiDieVisual(antiDieState.toggled) end
end)
_S._ap(function()
if _S.setAntiDieV2Visual then _S.setAntiDieV2Visual(antiDieV2State.toggled) end
end)
_S._ap(function()
if _S.setAntiFlingVisual then _S.setAntiFlingVisual(antiFlingEnabled) end
end)
_S._ap(function()
if _S.setResetBugVisual then _S.setResetBugVisual(_S.resetBugEnabled) end
end)
_S._ap(function()
if _S.setAutoSwitchVisual then _S.setAutoSwitchVisual(_S.autoSwitchSpeedEnabled) end
end)
_S._ap(function()
if _S.setCooldownStealVisual then _S.setCooldownStealVisual(_S.cooldownStealEnabled) end
end)
_S._ap(function()
if _S.setFixedStealVisual then _S.setFixedStealVisual(_S.fixedStealEnabled) end
end)
_S._ap(function()
if _S.setStretchRezVisual then _S.setStretchRezVisual(_S.stretchRezEnabled) end
end)
_S._ap(function()
if _S.stretchRezFactorBox then _S.stretchRezFactorBox.Text = tostring(_S.stretchRezFactor) end
end)
_S._ap(function()
if _S.setFOV120Visual then _S.setFOV120Visual(_S.fov120Enabled) end
end)
_S._ap(function()
if _S.fovValueBox then _S.fovValueBox.Text = tostring(_S.FOV_TARGET) end
end)
_S._ap(function()
if _S.setAntiLagVisual then _S.setAntiLagVisual(_S.antiLagEnabled) end
end)
_S._ap(function()
if _S.setRemoveAccessoriesVisual then _S.setRemoveAccessoriesVisual(_S.removeAccessoriesOptionEnabled) end
end)
_S._ap(function()
if _S.setInstaGrab then _S.setInstaGrab(_S.Steal.AutoStealEnabled) end
end)
_S._ap(function()
if _S.setCustomToolsVisual then _S.setCustomToolsVisual(_S.customToolsEnabled) end
end)
_S._ap(function()
if _S.setRainbowToolsVisual then _S.setRainbowToolsVisual(_S.rainbowToolsEnabled) end
end)
_S._ap(function()
if _S.setTransparentToolsVisual then _S.setTransparentToolsVisual(_S.transparentToolsEnabled) end
end)
_S._ap(function()
if _S.setCustomSoundsVisual then _S.setCustomSoundsVisual(_S.customSoundsEnabled) end
end)
_S._ap(function()
if _S.setTrailPlayerVisual then _S.setTrailPlayerVisual(_S.trailPlayerOn) end
if _S.setTrailEnemyVisual then _S.setTrailEnemyVisual(_S.trailEnemyOn) end
if _S.trailPaintPlayer then _S.trailPaintPlayer() end
if _S.trailPaintEnemy then _S.trailPaintEnemy() end
if _S.trailSync then _S.trailSync() end
end)
_S._ap(function()
if _S.setAttackAnimVisual then _S.setAttackAnimVisual(_S.attackAnimEnabled) end
end)
_S._ap(function()
if _S.setBatModeV1Visual then _S.setBatModeV1Visual(_S.batConfigMode == "V1") end
end)
_S._ap(function()
if _S.setBatModeV2Visual then _S.setBatModeV2Visual(_S.batConfigMode == "V2") end
end)
_S._ap(function()
if _S.setBatModeCustomVisual then _S.setBatModeCustomVisual(_S.batConfigMode == "CUSTOM") end
end)
_S._ap(function()
if _S.setBatModeV4Visual then _S.setBatModeV4Visual(_S.batConfigMode == "V4") end
end)
_S._ap(function()
if _S.setBatModeV5Visual then _S.setBatModeV5Visual(_S.batConfigMode == "V5") end
end)
_S._ap(function()
if _S.setBatModeV6Visual then _S.setBatModeV6Visual(_S.batConfigMode == "V6") end
end)
_S._ap(function()
if _S.setBatModeV7Visual then _S.setBatModeV7Visual(_S.batConfigMode == "V7") end
end)
_S._ap(function()
if _S.setV6TPBatModeVisual then _S.setV6TPBatModeVisual((_G.MVPBatBypassInstance and _G.MVPBatBypassInstance.tpBatMode) or false) end
end)
_S._ap(function()
if _S.customBatContainer then _S.customBatContainer.Visible = (_S.batConfigMode == "CUSTOM") end
end)
_S._ap(function()
if _S.setRagdollTPVisual then _S.setRagdollTPVisual(_S.ragdollTPEnabled) end
end)
_S._ap(function()
if _S.setAntiBatVisual then _S.setAntiBatVisual(_S.antiBatEnabled) end
end)
_S._ap(function()
if _S.setPredictOverrideVisual then _S.setPredictOverrideVisual(_S.predictAheadOverrideEnabled) end
end)
_S._ap(function()
if _S.predictAheadBox then _S.predictAheadBox.Text = tostring(_S.predictAheadOverrideValue) end
end)
_S._ap(function()
if _S.setSkinChangerVisual then _S.setSkinChangerVisual(_S.skinChangerEnabled) end
end)
_S._ap(function()
if _S.setSkinCustomVisual then _S.setSkinCustomVisual(_S.skinCustomEnabled) end
if _S.skinCustomRefresh then _S.skinCustomRefresh() end
end)
_S._ap(function()
if _S.setHeadlessVisual then _S.setHeadlessVisual(_S.headlessVisualEnabled) end
end)
_S._ap(function()
if _S.setKorbloxVisual then _S.setKorbloxVisual(_S.korbloxVisualEnabled) end
end)
_S._ap(function()
if _S.setAnimToggleVisual then _S.setAnimToggleVisual((_S.currentAnimPack ~= nil) or (_S.walkAnimEnabled == true)) end
end)
_S._ap(function()
if _S.setAnimSelectVisual and _S.animSelected then _S.setAnimSelectVisual(_S.animSelected) end
end)
_S._ap(function()
if _S.bypassAimbotSpeedBox then _S.bypassAimbotSpeedBox.Text = tostring(_S.BYPASS_AIMBOT_SPEED) end
end)
_S._ap(function()
if _S.setButtonsFloatVisual then _S.setButtonsFloatVisual(_S.buttonsFloatEnabled) end
end)
_S._ap(function()
if _S.buttonsSizeBox then _S.buttonsSizeBox.Text = tostring(_S.buttonsSize) end
end)
_S._ap(function()
if _S.setButtonsLockVisual then _S.setButtonsLockVisual(_S.buttonsLocked) end
end)
_S._ap(function()
if _S.setButtonsCompactUIVisual then _S.setButtonsCompactUIVisual(_S.buttonsCompactUI) end
end)
_S._ap(function()
if _S.stopTimeBox then _S.stopTimeBox.Text = tostring(_S.autoGrabStopTime) end
end)

_S._ap(function()
if _S.setHeliToggleVisual then _S.setHeliToggleVisual(heliEnabled) end
end)
_S._ap(function()
if _S.setAutoBrainrotVisual then _S.setAutoBrainrotVisual(autoBrainrot) end
end)
_S._ap(function()
if _S.setIgnoreShiftLockVisual then _S.setIgnoreShiftLockVisual(ignoreShiftLock) end
end)
_S._ap(function()
if _S.heliLevelBtn then
    _S.heliLevelBtn.Text = "LEVEL: " .. ({"LENTO", "MÉDIO", "RÁPIDO"})[heliLevel] .. " (" .. heliSpeeds[heliLevel] .. ")"
end
end)
_S._ap(function()
for i = 1, 3 do
    if _S.heliSpeedBoxes[i] then _S.heliSpeedBoxes[i].Text = tostring(heliSpeeds[i]) end
end
end)

task.spawn(function()
    task.wait(2)
    pcall(_S.doSaveConfig)
    print("[MAKIMA Config] Configuração salva em " .. _S.CONFIG_FILE)
end)

LP.CharacterAdded:Connect(function(char)
    task.wait(0.5)
    _S.setupHeadLabel(LP, char)
    _S.setupRagdollTimer(char, LP)
    task.wait(0.5)
    if antiDieV2State.toggled then
        task.wait(0.3)
        antiDieV2ProtectChar(char)
    end
    if _S.resetBugEnabled then
        _S.resetBugLastReset = tick()
    end
    if heliEnabled then
        task.wait(0.3)
        updateHelicopter()
    end
    _S.rebuildButtons()
end)

if LP.Character then
    task.spawn(function()
        task.wait(0.5)
        _S.setupHeadLabel(LP, LP.Character)
        _S.setupRagdollTimer(LP.Character, LP)
    end)
end

pcall(_S.setupAllHeadLabels)

-- garante que o .gg/makima + velocimetro sempre existam acima da cabeca
task.spawn(function()
    while task.wait(1.5) do
        pcall(function()
            local c = LP.Character
            local head = c and c:FindFirstChild("Head")
            if head and not head:FindFirstChild("MAKIMABB") then
                _S.setupHeadLabel(LP, c)
            elseif head then
                local bb = head:FindFirstChild("MAKIMABB")
                if bb and not bb.Enabled then bb.Enabled = true end
                if _S.speedLabel and not _S.speedLabel.Parent then _S.setupHeadLabel(LP, c) end
            end
        end)
    end
end)

-- [FIX] Auto Bat (V4/V5/V6/V7): se o aimbot nao estiver rodando quando o personagem nasce, religa
LP.CharacterAdded:Connect(function()
    task.spawn(function()
        if not _S._waitCharReady(15) then return end
        task.wait(0.3)
        if not _S.autoBatEnabled then return end
        pcall(function()
            local mode = _S.getBatRunMode()
            if mode == "V4" and _G.AkatsukiAimbot and not _G.AkatsukiAimbot.state.connection then
                _G.AkatsukiAimbot.start()
            elseif mode == "V5" and _G.VX7BatBypassInstance and not _G.VX7BatBypassInstance.connection then
                _G.VX7BatBypassInstance:start()
            elseif mode == "V6" and _G.MVPBatBypassInstance and not _G.MVPBatBypassInstance:isRunning() then
                _G.MVPBatBypassInstance:start()
            elseif mode == "V7" and _G.BatV7Instance and not _G.BatV7Instance.connection then
                _G.BatV7Instance:start()
            end
        end)
    end)
end)

-- =============== MOTOR TOOLS ===============
do
    local _Players    = game:GetService("Players")
    local _RunService = game:GetService("RunService")
    local _LP         = _Players.LocalPlayer

    local CT_ITEMS = {
        { key = "Bat",    match = function(n) n = n:lower() return n:find("bat") ~= nil or n:find("slap") ~= nil end },
        { key = "Medusa", match = function(n) return n:lower():find("medusa") ~= nil end },
    }
    -- NOTA: CT_ITEMS define quais tools do JOGO o sistema intercepta.
    -- "Bat" = ferramentas com "Bat"/"Slap" no nome | "Medusa" = ferramentas com "Medusa" no nome.
    -- Os skins (ASSETS) e sons (SOUNDS) sao definidos dentro dos blocos "CUSTOM TOOLS" e "CUSTOM SOUNDS" abaixo.

    local function ctMatchItem(inst)
        if not (inst:IsA("Tool") or inst:IsA("Model") or inst:IsA("Accessory") or inst:IsA("BasePart")) then return nil end
        for _, item in ipairs(CT_ITEMS) do if item.match(inst.Name) then return item end end
        return nil
    end

    local function isReplicaStuff(d)
        if d.Name == "LocalReplica" then return true end
        return d:FindFirstAncestor("LocalReplica") ~= nil
    end

    local CT_Trans = {}
    do
        local PRIORITY = { "custom", "rainbow", "transparent" }
        local baseline = setmetatable({}, { __mode = "k" })
        local claims   = setmetatable({}, { __mode = "k" })
        local guards   = setmetatable({}, { __mode = "k" })

        function CT_Trans.getBaseline(part)
            local b = baseline[part]
            if b ~= nil then return b end
            local ok, val = pcall(function() return part.Transparency end)
            if not ok then return nil end
            baseline[part] = val
            return val
        end

        local function wantedValue(part)
            local c = claims[part]
            if not c then return nil end
            for _, who in ipairs(PRIORITY) do if c[who] ~= nil then return c[who] end end
            return nil
        end

        local function setIfDifferent(part, v)
            local ok, cur = pcall(function() return part.Transparency end)
            if ok and cur ~= nil and math.abs(cur - v) <= 0.001 then return end
            pcall(function() part.Transparency = v end)
        end

        local function resolve(part)
            local v = wantedValue(part)
            if v ~= nil then setIfDifferent(part, v); return end
            local b = baseline[part]
            if b ~= nil then setIfDifferent(part, b) end
        end

        local function armGuard(part)
            if guards[part] then return end
            local ok, conn = pcall(function()
                return part:GetPropertyChangedSignal("Transparency"):Connect(function()
                    local v = wantedValue(part)
                    if v == nil then return end
                    local ok2, cur = pcall(function() return part.Transparency end)
                    if ok2 and cur ~= nil and math.abs(cur - v) > 0.001 then pcall(function() part.Transparency = v end) end
                end)
            end)
            if ok and conn then guards[part] = conn end
        end

        local function disarmGuard(part)
            local conn = guards[part]
            if conn then pcall(function() conn:Disconnect() end); guards[part] = nil end
        end

        function CT_Trans.enforce()
            for part, _ in pairs(claims) do
                if part.Parent then
                    local v = wantedValue(part)
                    if v ~= nil then
                        local ok, cur = pcall(function() return part.Transparency end)
                        if ok and cur ~= nil and math.abs(cur - v) > 0.001 then pcall(function() part.Transparency = v end) end
                    end
                end
            end
        end

        function CT_Trans.claim(part, who, value)
            if not part then return end
            if CT_Trans.getBaseline(part) == nil then return end
            local c = claims[part]
            if not c then c = {}; claims[part] = c end
            c[who] = value
            armGuard(part)
            resolve(part)
        end

        function CT_Trans.release(part, who)
            if not part then return end
            local c = claims[part]
            if not c then return end
            c[who] = nil
            if next(c) == nil then claims[part] = nil; disarmGuard(part) end
            if part.Parent then resolve(part) end
        end
    end

    local CT_JANITORS = {}
    task.spawn(function()
        while true do
            task.wait(10)
            for _, fn in ipairs(CT_JANITORS) do pcall(fn) end
        end
    end)

    task.spawn(function()
        while true do
            task.wait(0.25)
            if _G.AmbitiousCustomToolsEnabled == true or _G.AmbitiousTransparentToolsEnabled == true or _G.AmbitiousRainbowToolsEnabled == true then
                pcall(CT_Trans.enforce)
            end
        end
    end)

    -- RAINBOW TOOLS
    do
        local SPEED, SPREAD, UPDATE_STEP = 0.35, 0.035, 1/40
        local enabled = false
        local tracked = setmetatable({}, { __mode = "k" })
        local watchers = setmetatable({}, { __mode = "k" })
        local unregister

        local function classify(d)
            if d:IsA("MeshPart") then return { obj = d, kind = "part", props = { "Color", "Material", "TextureID" }, clearTexture = "TextureID" }
            elseif d:IsA("BasePart") then return { obj = d, kind = "part", props = { "Color", "Material" } }
            elseif d:IsA("SurfaceAppearance") then return { obj = d, kind = "surface", props = { "Parent" } }
            elseif d:IsA("Decal") or d:IsA("Texture") then return { obj = d, kind = "decal", props = {} }
            elseif d:IsA("SpecialMesh") then return { obj = d, kind = "vector", prop = "VertexColor", props = { "VertexColor", "TextureId" }, clearTexture = "TextureId" }
            elseif d:IsA("ParticleEmitter") or d:IsA("Beam") or d:IsA("Trail") then return { obj = d, kind = "sequence", prop = "Color", props = { "Color" } }
            elseif d:IsA("PointLight") or d:IsA("SpotLight") or d:IsA("SurfaceLight") then return { obj = d, kind = "color", prop = "Color", props = { "Color" } }
            elseif d:IsA("Highlight") then return { obj = d, kind = "color", prop = "FillColor", props = { "FillColor" } } end
            return nil
        end

        local function snapshot(node)
            node.original = {}
            for _, prop in ipairs(node.props) do
                local ok, val = pcall(function() return node.obj[prop] end)
                if ok then node.original[prop] = val end
            end
        end

        local function restoreNode(node)
            if node.kind == "decal" then CT_Trans.release(node.obj, "rainbow") end
            if not node.original then return end
            for prop, val in pairs(node.original) do pcall(function() node.obj[prop] = val end) end
        end

        local function applyOnce(node)
            if node.kind == "surface" then pcall(function() node.obj.Parent = nil end)
            elseif node.kind == "decal" then CT_Trans.claim(node.obj, "rainbow", 1)
            elseif node.clearTexture then pcall(function() node.obj[node.clearTexture] = "" end) end
        end

        local function addNode(entry, d)
            local node = classify(d)
            if not node then return end
            snapshot(node); applyOnce(node)
            if node.kind == "part" then table.insert(entry.parts, node)
            elseif node.kind == "surface" or node.kind == "decal" then table.insert(entry.statics, node)
            else table.insert(entry.effects, node) end
        end

        local function register(root)
            if tracked[root] then return end
            local entry = { parts = {}, effects = {}, statics = {}, conns = {} }
            tracked[root] = entry
            for _, d in ipairs(root:GetDescendants()) do addNode(entry, d) end
            if root:IsA("BasePart") then addNode(entry, root) end
            table.insert(entry.conns, root.DescendantAdded:Connect(function(d) addNode(entry, d) end))
            table.insert(entry.conns, root.AncestryChanged:Connect(function(_, parent) if not parent then unregister(root, false) end end))
        end

        function unregister(root, doRestore)
            local entry = tracked[root]
            if not entry then return end
            for _, conn in ipairs(entry.conns) do pcall(function() conn:Disconnect() end) end
            if doRestore then
                for _, node in ipairs(entry.parts) do restoreNode(node) end
                for _, node in ipairs(entry.effects) do restoreNode(node) end
                for _, node in ipairs(entry.statics) do restoreNode(node) end
            end
            tracked[root] = nil
        end

        local function tryRegister(inst) if not enabled then return end; if ctMatchItem(inst) then register(inst) end end
        local function unwatch(container)
            local conns = watchers[container]
            if not conns then return end
            for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
            watchers[container] = nil
        end

        local function watch(container)
            if not container or watchers[container] then return end
            watchers[container] = { container.ChildAdded:Connect(tryRegister) }
            for _, child in ipairs(container:GetChildren()) do tryRegister(child) end
        end

        local function watchAll()
            watch(_LP:FindFirstChildOfClass("Backpack"))
            watch(_LP.Character)
        end

        _LP.ChildAdded:Connect(function(child) if enabled and child:IsA("Backpack") then watch(child) end end)

        _LP.CharacterAdded:Connect(function(char)
            for root in pairs(tracked) do unregister(root, false) end
            for container in pairs(watchers) do unwatch(container) end
            if not enabled then return end
            watch(char)
            task.defer(function() if enabled then watchAll() end end)
        end)

        local acc = 0
        _RunService.Heartbeat:Connect(function(dt)
            if not enabled then return end
            if next(tracked) == nil then return end
            acc = acc + dt
            if acc < UPDATE_STEP then return end
            acc = 0
            local baseHue = (tick() * SPEED) % 1
            for _, entry in pairs(tracked) do
                for i, node in ipairs(entry.parts) do
                    local part = node.obj
                    if part.Parent then pcall(function() part.Color = Color3.fromHSV((baseHue + (i - 1) * SPREAD) % 1, 1, 1) end) end
                end
                for i, node in ipairs(entry.effects) do
                    if node.obj.Parent then
                        local col = Color3.fromHSV((baseHue + (i - 1) * SPREAD) % 1, 1, 1)
                        if node.kind == "sequence" then pcall(function() node.obj[node.prop] = ColorSequence.new(col) end)
                        elseif node.kind == "vector" then pcall(function() node.obj[node.prop] = Vector3.new(col.R, col.G, col.B) end)
                        else pcall(function() node.obj[node.prop] = col end) end
                    end
                end
            end
        end)

        table.insert(CT_JANITORS, function()
            for root in pairs(tracked) do if not root.Parent then unregister(root, false) end end
            for container in pairs(watchers) do if container ~= workspace and not container.Parent then unwatch(container) end end
        end)

        _G.AmbitiousRainbowTools = {
            setEnabled = function(on)
                on = on and true or false; enabled = on; _G.AmbitiousRainbowToolsEnabled = on
                if on then watchAll()
                else
                    for root in pairs(tracked) do unregister(root, true) end
                    for container in pairs(watchers) do unwatch(container) end
                end
            end,
            isEnabled = function() return enabled end,
        }
    end

    -- TRANSPARENT TOOLS
    do
        local TRANSPARENCY = 0.5
        local enabled = false
        local tracked = setmetatable({}, { __mode = "k" })
        local watchers = setmetatable({}, { __mode = "k" })
        local unregister

        local function canTouch(d)
            if not d:IsA("BasePart") then return false end
            local base = CT_Trans.getBaseline(d)
            if base == nil or base >= 1 then return false end
            return true
        end

        local function addNode(entry, d)
            if not canTouch(d) then return end
            if entry.seen[d] then return end
            entry.seen[d] = true
            table.insert(entry.parts, { obj = d })
            CT_Trans.claim(d, "transparent", TRANSPARENCY)
        end

        local function register(root)
            if tracked[root] then return end
            local entry = { parts = {}, seen = {}, conns = {} }
            tracked[root] = entry
            for _, d in ipairs(root:GetDescendants()) do addNode(entry, d) end
            if root:IsA("BasePart") then addNode(entry, root) end
            table.insert(entry.conns, root.DescendantAdded:Connect(function(d) addNode(entry, d) end))
            table.insert(entry.conns, root.AncestryChanged:Connect(function(_, parent) if not parent then unregister(root, false) end end))
        end

        function unregister(root, doRestore)
            local entry = tracked[root]
            if not entry then return end
            for _, conn in ipairs(entry.conns) do pcall(function() conn:Disconnect() end) end
            for _, node in ipairs(entry.parts) do CT_Trans.release(node.obj, "transparent") end
            tracked[root] = nil
        end

        local function tryRegister(inst) if not enabled then return end; if ctMatchItem(inst) then register(inst) end end
        local function unwatch(container)
            local conns = watchers[container]
            if not conns then return end
            for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
            watchers[container] = nil
        end

        local function watch(container)
            if not container or watchers[container] then return end
            watchers[container] = { container.ChildAdded:Connect(tryRegister) }
            for _, child in ipairs(container:GetChildren()) do tryRegister(child) end
        end

        local function watchAll()
            watch(_LP:FindFirstChildOfClass("Backpack"))
            watch(_LP.Character)
        end

        _LP.ChildAdded:Connect(function(child) if enabled and child:IsA("Backpack") then watch(child) end end)

        _LP.CharacterAdded:Connect(function(char)
            for root in pairs(tracked) do unregister(root, false) end
            for container in pairs(watchers) do unwatch(container) end
            if not enabled then return end
            watch(char)
            task.defer(function() if enabled then watchAll() end end)
        end)

        table.insert(CT_JANITORS, function()
            for root in pairs(tracked) do if not root.Parent then unregister(root, false) end end
            for container in pairs(watchers) do if not container.Parent then unwatch(container) end end
        end)

        _G.AmbitiousTransparentTools = {
            setEnabled = function(on)
                on = on and true or false; enabled = on; _G.AmbitiousTransparentToolsEnabled = on
                if on then watchAll()
                else
                    for root in pairs(tracked) do unregister(root, true) end
                    for container in pairs(watchers) do unwatch(container) end
                end
            end,
            isEnabled = function() return enabled end,
        }
    end

    -- CUSTOM TOOLS
    do
        local KNIFE_MODEL_ID = 1413421223

        -- Cache de mesh por skin dinamica: [skinKey] = { meshId, texId, color, ready }
        local DYN_CACHE = {}

        -- Baixa modelo e popula DYN_CACHE[skinKey]
        local function loadDynamicSkin(skinKey, modelId)
            if DYN_CACHE[skinKey] then return end
            DYN_CACHE[skinKey] = { meshId = "", texId = "", color = Color3.fromRGB(200,200,200), ready = false }
            task.spawn(function()
                local ok, objs = pcall(function()
                    return game:GetObjects("rbxassetid://" .. modelId)
                end)
                if not ok or not objs or not objs[1] then
                    warn("[DynSkin] Falha ao baixar modelo " .. tostring(modelId) .. " para skin '" .. skinKey .. "'")
                    return
                end
                local root = objs[1]
                local entry = DYN_CACHE[skinKey]
                for _, d in ipairs(root:GetDescendants()) do
                    if d:IsA("MeshPart") and d.MeshId ~= "" then
                        entry.meshId = d.MeshId
                        entry.texId  = d.TextureID
                        entry.color  = d.Color
                        entry.ready  = true
                        break
                    end
                end
                if not entry.ready then
                    for _, d in ipairs(root:GetDescendants()) do
                        if d:IsA("SpecialMesh") and d.MeshId ~= "" then
                            entry.meshId = d.MeshId
                            entry.texId  = d.TextureId
                            local p = d.Parent
                            if p and p:IsA("BasePart") then entry.color = p.Color end
                            entry.ready = true
                            break
                        end
                    end
                end
                pcall(function() root:Destroy() end)
            end)
        end

        -- Alias de retrocompatibilidade (Knife usa KNIFE_MODEL_ID)
        local function KNIFE_READY_check() return DYN_CACHE["Knife"] and DYN_CACHE["Knife"].ready end
        local function KNIFE_MESH_ID_get()    return DYN_CACHE["Knife"] and DYN_CACHE["Knife"].meshId or "" end
        local function KNIFE_TEXTURE_ID_get() return DYN_CACHE["Knife"] and DYN_CACHE["Knife"].texId  or "" end
        local function KNIFE_COLOR_get()      return DYN_CACHE["Knife"] and DYN_CACHE["Knife"].color  or Color3.fromRGB(200,200,200) end

        -- Pre-carrega todos os skins dinamicos
        local DYN_MODEL_IDS = {
            Knife    = 1413421223,
            Machado  = 1830309579,
            Foice2   = 13892123300,
            Adaga    = 35033696,
            Adaga2   = 3606088065,
            Star     = 118522145138464,
        }
        for sk, mid in pairs(DYN_MODEL_IDS) do
            loadDynamicSkin(sk, mid)
        end

        local ASSETS = {
            -- ======= BAT SKINS =======
            Knife = {
                cat = "Bat",
                label = "Knife (Faca)",
                dynamic = true,
                scale = Vector3.new(0.27, 0.27, 0.27),
                c0 = CFrame.new(-0.10, -0.75, 0.00)
                    * CFrame.Angles(math.rad(140), math.rad(10), math.rad(0)),
                view = 4.2,
            },
            Katana = {
                cat = "Bat", label = "Katana",
                mesh = "rbxassetid://53528521", tex = "rbxassetid://53528524",
                scale = Vector3.new(1.0, 1.0, 1.0),
                c0 = CFrame.new(-0.05, -0.5, 0.0) * CFrame.Angles(math.rad(90), math.rad(0), math.rad(0)),
                view = 5.0
            },
            Machado = {
                cat = "Bat", label = "Machado",
                dynamic = true,
                scale = Vector3.new(0.28, 0.28, 0.28),
                c0 = CFrame.new(-0.10, -0.80, 0.00)
                    * CFrame.Angles(math.rad(135), math.rad(0), math.rad(0)),
                view = 4.5,
            },
            Foice2 = {
                cat = "Bat", label = "Foice 2",
                dynamic = true,
                black = true,
                scale = Vector3.new(0.25, 0.25, 0.25),
                c0 = CFrame.new(-0.10, -0.85, 0.00)
                    * CFrame.Angles(math.rad(130), math.rad(0), math.rad(0)),
                view = 5.0,
            },
            Adaga = {
                cat = "Bat", label = "Adaga",
                dynamic = true,
                scale = Vector3.new(0.22, 0.22, 0.22),
                c0 = CFrame.new(-0.10, -0.70, 0.00)
                    * CFrame.Angles(math.rad(145), math.rad(5), math.rad(0)),
                view = 3.8,
            },
            Adaga2 = {
                cat = "Bat", label = "Adaga 2",
                dynamic = true,
                scale = Vector3.new(0.22, 0.22, 0.22),
                c0 = CFrame.new(-0.10, -0.70, 0.00)
                    * CFrame.Angles(math.rad(145), math.rad(5), math.rad(0)),
                view = 3.8,
            },
            Star = {
                cat = "Bat", label = "Star",
                dynamic = true,
                scale = Vector3.new(0.20, 0.20, 0.20),
                c0 = CFrame.new(0.00, -0.60, 0.00)
                    * CFrame.Angles(math.rad(0), math.rad(0), math.rad(45)),
                view = 3.5,
            },
            -- ======= MEDUSA SKINS =======
            Skull = {
                cat = "Medusa", label = "Skull",
                mesh = "rbxassetid://2050312704", tex = "rbxassetid://2050313393",
                scale = Vector3.new(1, 1, 1),
                c0 = CFrame.new(0, 0.65, -0.4) * CFrame.Angles(math.rad(330), 0, 0),
                view = 4.2
            },
            GoldenDesertEagle = {
                cat = "Medusa", label = "Golden Desert Eagle",
                mesh = "rbxassetid://430251413", tex = "rbxassetid://435840335",
                scale = Vector3.new(0.01, 0.01, 0.01),
                c0 = CFrame.new(0, 0, -0.8) * CFrame.Angles(math.rad(330), math.rad(180), 0),
                view = 3.0
            },
        }
        _G.AmbitiousCustomToolAssets = ASSETS
        _G.AmbitiousCustomToolSkins = _G.AmbitiousCustomToolSkins or { Bat = "Knife", Medusa = "GoldenDesertEagle" }

        -- Overrides de posicao/escala por skin (editados pelo ajustador in-game)
        -- Formato: [skinKey] = { ox, oy, oz, rx, ry, rz, scale }
        local SKIN_OVERRIDES = {}
        _G.AmbitiousSkinOverrides = SKIN_OVERRIDES
        -- tracked precisa existir ANTES de liveUpdateReplica e do loop por frame
        local tracked = setmetatable({}, { __mode = "k" })

        -- Atualiza em tempo real Motor6D + Scale sem recriar o replica inteiro
        local function liveUpdateReplica(skinKey)
            local ov = SKIN_OVERRIDES[skinKey]
            local data = ASSETS[skinKey]
            if not data then return end

            local function patchHandle(handle)
                local rep = handle:FindFirstChild("LocalReplica")
                if not rep then return end
                local mainPart = rep:FindFirstChild("MainPart")
                if not mainPart then return end
                local mesh = mainPart:FindFirstChildOfClass("SpecialMesh")
                local weld = mainPart:FindFirstChildOfClass("Motor6D")
                if ov then
                    local sc = ov.scale or (data.scale and data.scale.X) or 1
                    if mesh then mesh.Scale = Vector3.new(sc, sc, sc) end
                    if weld then
                        weld.C0 = CFrame.new(ov.ox or 0, ov.oy or 0, ov.oz or 0)
                            * CFrame.Angles(math.rad(ov.rx or 0), math.rad(ov.ry or 0), math.rad(ov.rz or 0))
                    end
                else
                    if mesh and data.scale then mesh.Scale = data.scale end
                    if weld and data.c0 then weld.C0 = data.c0 end
                end
            end

            -- Tenta via tracked primeiro
            local found = false
            for tool, entry in pairs(tracked) do
                if entry.cat and _G.AmbitiousCustomToolSkins[entry.cat] == skinKey then
                    local handle = tool:FindFirstChild("Handle")
                    if handle then found = true; patchHandle(handle) end
                end
            end

            -- Fallback: busca direto no personagem (tool equipada na mao)
            if not found then
                local char = LP and LP.Character
                if char then
                    for _, obj in ipairs(char:GetChildren()) do
                        if obj:IsA("Tool") then
                            local handle = obj:FindFirstChild("Handle")
                            if handle then patchHandle(handle) end
                        end
                    end
                end
            end
        end

        -- Loop por frame: aplica SKIN_OVERRIDES no Motor6D da tool equipada.
        -- Assim qualquer ajuste aparece na hora, sem depender de chamada manual.
        _RunService.Heartbeat:Connect(function()
            for tool, entry in pairs(tracked) do
                if entry.cat then
                    local sk = _G.AmbitiousCustomToolSkins and _G.AmbitiousCustomToolSkins[entry.cat]
                    local ov = sk and SKIN_OVERRIDES[sk]
                    local data = sk and ASSETS[sk]
                    if ov and data then
                        local handle = tool:FindFirstChild("Handle")
                        local rep = handle and handle:FindFirstChild("LocalReplica")
                        local mp = rep and rep:FindFirstChild("MainPart")
                        if mp then
                            local weld = mp:FindFirstChildOfClass("Motor6D")
                            local mesh = mp:FindFirstChildOfClass("SpecialMesh")
                            local sc = ov.scale or (data.scale and data.scale.X) or 1
                            if mesh and mesh.Scale ~= Vector3.new(sc, sc, sc) then
                                mesh.Scale = Vector3.new(sc, sc, sc)
                            end
                            if weld then
                                local want = CFrame.new(ov.ox or 0, ov.oy or 0, ov.oz or 0)
                                    * CFrame.Angles(math.rad(ov.rx or 0), math.rad(ov.ry or 0), math.rad(ov.rz or 0))
                                if weld.C0 ~= want then weld.C0 = want end
                            end
                        end
                    end
                end
            end
        end)

        -- Aplica override de um skin (reconstroi replica para garantir mesh correto)
        local function applyOverride(skinKey)
            for tool, entry in pairs(tracked) do
                if entry.cat and _G.AmbitiousCustomToolSkins[entry.cat] == skinKey then
                    local handle = tool:FindFirstChild("Handle")
                    if handle then pcall(buildReplica, handle, skinKey) end
                end
            end
        end
        _G.AmbitiousApplySkinOverride = applyOverride
        _G.AmbitiousLiveUpdateReplica = liveUpdateReplica

        local function skinFor(cat)
            local key = _G.AmbitiousCustomToolSkins[cat]
            if key and ASSETS[key] and ASSETS[key].cat == cat then return key end
            return (cat == "Bat") and "Knife" or "GoldenDesertEagle"
        end

        local enabled = false
        local watchers = setmetatable({}, { __mode = "k" })
        local pendingHandle = setmetatable({}, { __mode = "k" })
        local teardown

        local function buildReplica(handle, mode)
            local existing = handle:FindFirstChild("LocalReplica")
            if existing then existing:Destroy() end

            local data = ASSETS[mode] or ASSETS.Knife
            local m = Instance.new("Model"); m.Name = "LocalReplica"
            local p = Instance.new("Part")
            p.Name = "MainPart"
            p.CanCollide = false; p.CanQuery = false; p.CanTouch = false
            p.Massless = true; p.Size = Vector3.new(1, 1, 1)
            p.Transparency = 0; p.Anchored = false
            p.Parent = m

            local mesh = Instance.new("SpecialMesh")
            mesh.MeshType = Enum.MeshType.FileMesh

            if data.dynamic then
                local dynEntry = DYN_CACHE[mode]
                if not dynEntry or not dynEntry.ready then
                    task.delay(0.35, function()
                        if handle and handle.Parent then
                            local parentTool = handle.Parent
                            if tracked[parentTool] then
                                buildReplica(handle, mode)
                            end
                        end
                    end)
                end
                local meshId = (dynEntry and dynEntry.meshId) or ""
                local texId  = (dynEntry and dynEntry.texId)  or ""
                local dynCol = (dynEntry and dynEntry.color)  or Color3.fromRGB(200,200,200)
                mesh.MeshId    = meshId
                mesh.TextureId = texId
                if texId == "" then
                    mesh.VertexColor = Vector3.new(dynCol.R, dynCol.G, dynCol.B)
                end
            else
                mesh.MeshId    = data.mesh
                mesh.TextureId = data.tex
                -- suporte a vertexColor para recolorir skins
                if data.vertexColor then
                    mesh.VertexColor = data.vertexColor
                end
            end

            -- skin toda preta (VertexColor multiplica a textura por zero)
            if data.black then mesh.VertexColor = Vector3.new(0, 0, 0) end

            -- Aplica override de escala/posicao/rotacao se existir
            local ov = SKIN_OVERRIDES[mode]
            if ov then
                local sc = ov.scale or (data.scale and data.scale.X) or 1
                mesh.Scale = Vector3.new(sc, sc, sc)
                mesh.Parent = p
                local w = Instance.new("Motor6D")
                w.Part0 = handle; w.Part1 = p
                w.C0 = CFrame.new(ov.ox or 0, ov.oy or 0, ov.oz or 0)
                    * CFrame.Angles(math.rad(ov.rx or 0), math.rad(ov.ry or 0), math.rad(ov.rz or 0))
                w.Parent = p
            else
                mesh.Scale = data.scale
                mesh.Parent = p
                local w = Instance.new("Motor6D")
                w.Part0 = handle; w.Part1 = p
                w.C0 = data.c0
                w.Parent = p
            end

            m.Parent = handle
            return m
        end

        local function hideNode(entry, d)
            if isReplicaStuff(d) then return end
            if d:IsA("BasePart") or d:IsA("Decal") or d:IsA("Texture") then
                entry.hidden[d] = true
                CT_Trans.claim(d, "custom", 1)
            end
        end

        local function setupTool(tool)
            if tracked[tool] then return end
            local handle = tool:FindFirstChild("Handle")
            if not handle then
                if pendingHandle[tool] then return end
                local c
                c = tool.ChildAdded:Connect(function(child)
                    if child.Name == "Handle" then
                        pcall(function() c:Disconnect() end)
                        pendingHandle[tool] = nil
                        if enabled then setupTool(tool) end
                    end
                end)
                pendingHandle[tool] = c
                return
            end
            local entry = { hidden = {}, conns = {} }
            tracked[tool] = entry
            for _, d in ipairs(tool:GetDescendants()) do hideNode(entry, d) end
            local item = ctMatchItem(tool)
            local mode = skinFor((item and item.key == "Bat") and "Bat" or "Medusa")
            entry.cat = (item and item.key == "Bat") and "Bat" or "Medusa"
            buildReplica(handle, mode)
            table.insert(entry.conns, tool.DescendantAdded:Connect(function(d)
                task.defer(function() if tracked[tool] then hideNode(entry, d) end end)
            end))
            table.insert(entry.conns, tool.AncestryChanged:Connect(function(_, parent)
                if not parent then teardown(tool, false) end
            end))
        end

        function teardown(tool, doRestore)
            local entry = tracked[tool]
            if not entry then return end
            for _, conn in ipairs(entry.conns) do pcall(function() conn:Disconnect() end) end
            local handle = tool:FindFirstChild("Handle")
            if handle then
                local rep = handle:FindFirstChild("LocalReplica")
                if rep then pcall(function() rep:Destroy() end) end
            end
            for obj in pairs(entry.hidden) do CT_Trans.release(obj, "custom") end
            entry.hidden = {}
            tracked[tool] = nil
        end

        local function tryRegister(inst) if not enabled then return end; if inst:IsA("Tool") and ctMatchItem(inst) then setupTool(inst) end end
        local function unwatch(container)
            local conns = watchers[container]
            if not conns then return end
            for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
            watchers[container] = nil
        end

        local function watch(container)
            if not container or watchers[container] then return end
            watchers[container] = { container.ChildAdded:Connect(tryRegister) }
            for _, child in ipairs(container:GetChildren()) do tryRegister(child) end
        end

        local function watchAll()
            watch(_LP:FindFirstChildOfClass("Backpack"))
            watch(_LP.Character)
        end

        _LP.ChildAdded:Connect(function(child)
            if enabled and child:IsA("Backpack") then watch(child) end
        end)

        _LP.CharacterAdded:Connect(function(char)
            for tool in pairs(tracked) do teardown(tool, false) end
            for _, c in pairs(pendingHandle) do pcall(function() c:Disconnect() end) end
            table.clear(pendingHandle)
            for container in pairs(watchers) do unwatch(container) end
            if not enabled then return end
            watch(char)
            task.defer(function() if enabled then watchAll() end end)
        end)

        table.insert(CT_JANITORS, function()
            for tool in pairs(tracked) do if not tool.Parent then teardown(tool, false) end end
            for tool, c in pairs(pendingHandle) do
                if not tool.Parent then pcall(function() c:Disconnect() end); pendingHandle[tool] = nil end
            end
            for container in pairs(watchers) do if not container.Parent then unwatch(container) end end
        end)

        local function rebuildIfNeeded(tool, entry, deep)
            local handle = tool:FindFirstChild("Handle"); if not handle then return end
            local rep = handle:FindFirstChild("LocalReplica")
            local mainPart = rep and rep:FindFirstChild("MainPart")
            local motor = mainPart and mainPart:FindFirstChildOfClass("Motor6D")
            local broken = (not rep) or (not mainPart) or (not motor) or motor.Part0 ~= handle
            if broken then
                local item = ctMatchItem(tool)
                buildReplica(handle, skinFor((item and item.key == "Bat") and "Bat" or "Medusa"))
            end
            if broken or deep then
                for _, d in ipairs(tool:GetDescendants()) do hideNode(entry, d) end
            end
        end

        local function integrityPass(deep)
            if not enabled then return end
            watchAll()
            local bp = _LP:FindFirstChildOfClass("Backpack")
            if bp then for _, ch in ipairs(bp:GetChildren()) do tryRegister(ch) end end
            local chr = _LP.Character
            if chr then for _, ch in ipairs(chr:GetChildren()) do tryRegister(ch) end end
            for tool, entry in pairs(tracked) do
                if not tool.Parent then teardown(tool, false)
                else rebuildIfNeeded(tool, entry, deep) end
            end
        end

        _G.AmbitiousCustomToolsRecheck = function() pcall(integrityPass, true) end

        _G.AmbitiousSetCustomToolSkin = function(cat, key)
            if not ASSETS[key] or ASSETS[key].cat ~= cat then return end
            _G.AmbitiousCustomToolSkins[cat] = key
            for tool, entry in pairs(tracked) do
                if tool.Parent and entry.cat == cat then
                    local handle = tool:FindFirstChild("Handle")
                    if handle then pcall(buildReplica, handle, key) end
                end
            end
            markConfigDirty()
            pcall(_S.doSaveConfig)
        end

        task.spawn(function()
            local n = 0
            while true do
                task.wait(0.4)
                if enabled then
                    n = n + 1
                    pcall(integrityPass, (n % 5) == 0)
                end
            end
        end)

        _LP.CharacterAdded:Connect(function()
            task.delay(0.6, function() if enabled then pcall(integrityPass, true) end end)
        end)

        _G.AmbitiousCustomTools = {
            setEnabled = function(on)
                on = on and true or false
                enabled = on
                _G.AmbitiousCustomToolsEnabled = on
                if on then
                    watchAll()
                    pcall(integrityPass, true)
                else
                    for tool in pairs(tracked) do teardown(tool, true) end
                    for _, c in pairs(pendingHandle) do pcall(function() c:Disconnect() end) end
                    table.clear(pendingHandle)
                    for container in pairs(watchers) do unwatch(container) end
                end
            end,
            isEnabled = function() return enabled end,
        }
    end

    -- CUSTOM SOUNDS
    do
        local SOUNDS = {
            -- Sons por SKIN (prioridade sobre categoria)
            -- Formato: skinKey = { ... dados de som ... }
            -- Se nao houver entrada para o skin, usa a entrada da categoria (Bat/Medusa)
            _skinSounds = {
                Knife       = { ids = { "rbxassetid://7801336419", "rbxassetid://129582509517716" }, minDelay = 0.73 },
                Katana      = { id = "rbxassetid://6996693998", minDelay = 0.4 },
                -- Machado (alternado)
                Machado     = { ids = { "rbxassetid://135595810064855", "rbxassetid://6241709963" }, minDelay = 0.6 },
                Foice2      = { ids = { "rbxassetid://138158731526545", "rbxassetid://85904277663068" }, minDelay = 0.6 },
                -- Adaga (mesmo do Knife)
                Adaga       = { ids = { "rbxassetid://7801336419", "rbxassetid://129582509517716" }, minDelay = 0.5 },
                Adaga2      = { ids = { "rbxassetid://7801336419", "rbxassetid://129582509517716" }, minDelay = 0.5 },
                -- Star (alternado)
                Star        = { ids = { "rbxassetid://138158731526545", "rbxassetid://85904277663068" }, minDelay = 0.5 },
            },
            -- Sons por CATEGORIA (fallback)
            Bat = {
                ids = {
                    "rbxassetid://7801336419",
                    "rbxassetid://129582509517716",
                },
                minDelay = 0.73,
            },
            Medusa = { id = "rbxassetid://3102797479", doublePlay = true, delay = 0.5 },
        }
        local hooked = setmetatable({}, { __mode = "k" })
        local enabled = false
        local tracked = setmetatable({}, { __mode = "k" })
        local watchers = setmetatable({}, { __mode = "k" })
        local pendingHandle = setmetatable({}, { __mode = "k" })
        local teardown

        local function playCustom(entry)
            local cs = entry.sound
            if not cs or not cs.Parent then return end
            local d = entry.data
            if entry.timer then pcall(task.cancel, entry.timer); entry.timer = nil end

            if d.ids then
                local now = tick()
                if now - (entry.lastSoundTime or 0) < (d.minDelay or 0) then
                    return
                end
                entry.lastSoundTime = now

                entry.soundIndex = entry.soundIndex or 1
                if entry.soundIndex > #d.ids then entry.soundIndex = 1 end
                cs.SoundId = d.ids[entry.soundIndex]
                entry.soundIndex = entry.soundIndex + 1
                if entry.soundIndex > #d.ids then entry.soundIndex = 1 end
            elseif d.id then
                cs.SoundId = d.id
            end

            pcall(function() cs:Stop(); cs.TimePosition = d.skip or 0; cs.Volume = 1; cs:Play() end)
            if d.doublePlay and d.delay then
                entry.timer = task.delay(d.delay, function()
                    entry.timer = nil
                    if not enabled then return end
                    if cs and cs.Parent then pcall(function() cs:Stop(); cs.TimePosition = d.skip or 0; cs.Volume = 1; cs:Play() end) end
                end)
            end
        end

        local function hookSound(entry, snd)
            if not snd:IsA("Sound") then return end
            if snd.Name == "CustomSound" then return end
            if hooked[snd] then return end
            if entry.muted[snd] ~= nil then return end
            entry.muted[snd] = snd.Volume
            hooked[snd] = true
            local function trigger()
                if not enabled then return end
                if snd.Playing or snd.TimePosition > 0 then
                    pcall(function() snd.Volume = 0; snd:Stop() end)
                    playCustom(entry)
                end
            end
            local c1 = snd:GetPropertyChangedSignal("Playing"):Connect(trigger)
            local c2 = snd:GetPropertyChangedSignal("TimePosition"):Connect(trigger)
            table.insert(entry.conns, c1); table.insert(entry.conns, c2)
            local c3
            c3 = snd.AncestryChanged:Connect(function(_, parent)
                if parent then return end
                pcall(function() c1:Disconnect() end); pcall(function() c2:Disconnect() end); pcall(function() c3:Disconnect() end)
                hooked[snd] = nil; entry.muted[snd] = nil
                if entry.timer then pcall(task.cancel, entry.timer); entry.timer = nil end
            end)
            table.insert(entry.conns, c3)
            if snd.Playing then trigger() end
        end

        local function setupTool(tool)
            if tracked[tool] then return end
            local item = ctMatchItem(tool); if not item then return end
            -- Tenta pegar som especifico do skin ativo; fallback para categoria
            local activeSkin = _G.AmbitiousCustomToolSkins and _G.AmbitiousCustomToolSkins[item.key]
            local skinSounds = SOUNDS._skinSounds
            local data = (activeSkin and skinSounds and skinSounds[activeSkin]) or SOUNDS[item.key]
            if not data then return end
            local handle = tool:FindFirstChild("Handle")
            if not handle then
                if pendingHandle[tool] then return end
                local c
                c = tool.ChildAdded:Connect(function(child)
                    if child.Name == "Handle" then
                        pcall(function() c:Disconnect() end); pendingHandle[tool] = nil
                        if enabled then setupTool(tool) end
                    end
                end)
                pendingHandle[tool] = c
                return
            end
            local old = handle:FindFirstChild("CustomSound")
            if old then pcall(function() old:Destroy() end) end
            local cs = Instance.new("Sound")
            cs.Name = "CustomSound"
            if data.ids then cs.SoundId = data.ids[1] else cs.SoundId = data.id end
            cs.Volume = 1; cs.Looped = false
            cs.RollOffMode = Enum.RollOffMode.Inverse
            cs.MaxDistance = 1000; cs.MinDistance = 1000; cs.Parent = handle
            local entry = { sound = cs, data = data, conns = {}, muted = {}, soundIndex = 1, lastSoundTime = 0 }
            tracked[tool] = entry
            for _, d in ipairs(tool:GetDescendants()) do hookSound(entry, d) end
            table.insert(entry.conns, tool.DescendantAdded:Connect(function(d) if tracked[tool] then hookSound(entry, d) end end))
            table.insert(entry.conns, tool.AncestryChanged:Connect(function(_, parent) if not parent then teardown(tool) end end))
        end

        function teardown(tool)
            local entry = tracked[tool]
            if not entry then return end
            if entry.timer then pcall(task.cancel, entry.timer); entry.timer = nil end
            for _, conn in ipairs(entry.conns) do pcall(function() conn:Disconnect() end) end
            if entry.sound then pcall(function() entry.sound:Destroy() end) end
            for snd, vol in pairs(entry.muted) do
                hooked[snd] = nil
                if snd and snd.Parent then pcall(function() snd.Volume = vol end) end
            end
            tracked[tool] = nil
        end

        local function tryRegister(inst) if not enabled then return end; if inst:IsA("Tool") and ctMatchItem(inst) then setupTool(inst) end end
        local function unwatch(container)
            local conns = watchers[container]
            if not conns then return end
            for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
            watchers[container] = nil
        end

        local function watch(container)
            if not container or watchers[container] then return end
            watchers[container] = { container.ChildAdded:Connect(tryRegister) }
            for _, child in ipairs(container:GetChildren()) do tryRegister(child) end
        end

        local function watchAll()
            watch(_LP:FindFirstChildOfClass("Backpack"))
            watch(_LP.Character)
        end

        _LP.ChildAdded:Connect(function(child) if enabled and child:IsA("Backpack") then watch(child) end end)

        _LP.CharacterAdded:Connect(function(char)
            for tool in pairs(tracked) do teardown(tool) end
            for _, c in pairs(pendingHandle) do pcall(function() c:Disconnect() end) end
            table.clear(pendingHandle)
            for container in pairs(watchers) do unwatch(container) end
            if not enabled then return end
            watch(char)
            task.defer(function() if enabled then watchAll() end end)
        end)

        table.insert(CT_JANITORS, function()
            for tool in pairs(tracked) do if not tool.Parent then teardown(tool) end end
            for tool, c in pairs(pendingHandle) do
                if not tool.Parent then pcall(function() c:Disconnect() end); pendingHandle[tool] = nil end
            end
            for container in pairs(watchers) do if not container.Parent then unwatch(container) end end
        end)

        -- Atualiza o som de todas as tools ativas quando o skin muda
        local function refreshSoundsForCat(cat)
            if not enabled then return end
            local activeSkin = _G.AmbitiousCustomToolSkins and _G.AmbitiousCustomToolSkins[cat]
            local skinSounds = SOUNDS._skinSounds
            local newData = (activeSkin and skinSounds and skinSounds[activeSkin]) or SOUNDS[cat]
            if not newData then return end
            for tool, entry in pairs(tracked) do
                local item = ctMatchItem(tool)
                if item and item.key == cat then
                    entry.data = newData
                    entry.soundIndex = 1
                    entry.lastSoundTime = 0
                    if entry.sound and entry.sound.Parent then
                        if newData.ids then
                            entry.sound.SoundId = newData.ids[1]
                        elseif newData.id then
                            entry.sound.SoundId = newData.id
                        end
                    end
                end
            end
        end
        _G.AmbitiousRefreshSoundsForCat = refreshSoundsForCat

        -- Troca o som de um skin especifico em tempo real
        local function setSkinSound(skinKey, soundData)
            SOUNDS._skinSounds[skinKey] = soundData
            -- Atualiza tools que estao com esse skin ativo agora
            for tool, entry in pairs(tracked) do
                local item = ctMatchItem(tool)
                if item then
                    local activeSkin = _G.AmbitiousCustomToolSkins and _G.AmbitiousCustomToolSkins[item.key]
                    if activeSkin == skinKey then
                        entry.data = soundData
                        entry.soundIndex = 1
                        entry.lastSoundTime = 0
                        if entry.sound and entry.sound.Parent then
                            if soundData.ids then
                                entry.sound.SoundId = soundData.ids[1]
                            elseif soundData.id then
                                entry.sound.SoundId = soundData.id
                            end
                        end
                    end
                end
            end
        end
        _G.AmbitiousSetSkinSound = setSkinSound
        _G.AmbitiousGetSkinSounds = function() return SOUNDS._skinSounds end

        _G.AmbitiousCustomSounds = {
            setEnabled = function(on)
                on = on and true or false; enabled = on; _G.AmbitiousCustomSoundsEnabled = on
                if on then watchAll()
                else
                    for tool in pairs(tracked) do teardown(tool) end
                    for _, c in pairs(pendingHandle) do pcall(function() c:Disconnect() end) end
                    table.clear(pendingHandle)
                    for container in pairs(watchers) do unwatch(container) end
                end
            end,
            isEnabled = function() return enabled end,
        }
    end

    _G.AmbitiousRainbowToolsEnabled = false
    _G.AmbitiousTransparentToolsEnabled = false
    _G.AmbitiousCustomToolsEnabled = false
    _G.AmbitiousCustomSoundsEnabled = false

    -- ============================================================
    -- CUSTOM ATTACK ANIMATION
    -- Toca uma AnimationTrack customizada no personagem local sempre
    -- que a tool e ativada (Activated). Funciona client-side apenas:
    -- outros jogadores veem a animacao padrao do jogo, mas o proprio
    -- jogador ve a animacao customizada sobreposta.
    -- ============================================================
    do
        local _LP2 = game:GetService("Players").LocalPlayer

        -- Tabela de IDs de animacao por skin de BAT.
        -- [ADDED] Invincible Slash Attack (139163079496925) e Sword Aura Sabre (122004540368995)
        -- Animacoes tocam SOMENTE na categoria Bat e SOMENTE ao bater (Activated).
        local ATTACK_ANIMS = {
            -- Knife  : apunhalar rapido
            Knife  = "rbxassetid://3337894550",
            -- Katana : Invincible Slash (preciso)
            Katana = "rbxassetid://139163079496925",
        }
        -- Fallback: Invincible Slash se skin nao tiver entrada
        local ATTACK_ANIM_DEFAULT = "rbxassetid://139163079496925"

        local attackAnimEnabled = false
        local loadedTracks = setmetatable({}, { __mode = "k" }) -- [humanoid] = AnimationTrack
        local toolConns = {}
        local charConn = nil

        local function getAnimId()
            local skin = _G.AmbitiousCustomToolSkins and _G.AmbitiousCustomToolSkins["Bat"]
            return ATTACK_ANIMS[skin] or ATTACK_ANIM_DEFAULT
        end

        local function loadTrack(humanoid)
            if not humanoid or not humanoid.Parent then return nil end
            -- [FIX] para track anterior
            if loadedTracks[humanoid] then
                pcall(function() loadedTracks[humanoid]:Stop(0) end)
                pcall(function() loadedTracks[humanoid]:Destroy() end)
                loadedTracks[humanoid] = nil
            end
            local animId = getAnimId()
            -- [FIX] pega o Animator de forma segura (pode estar dentro do Humanoid ou do Character)
            local animator = humanoid:FindFirstChildOfClass("Animator")
            if not animator then
                local char = humanoid.Parent
                if char then animator = char:FindFirstChildOfClass("Animator") end
            end
            if not animator then return nil end
            local ok, track = pcall(function()
                local anim = Instance.new("Animation")
                anim.AnimationId = animId
                return animator:LoadAnimation(anim)
            end)
            if ok and track then
                track.Priority = Enum.AnimationPriority.Action4
                loadedTracks[humanoid] = track
                return track
            end
            return nil
        end

        local _lastPlayAt = 0
        local function playAttack()
            if not attackAnimEnabled then return end
            -- [FIX] debounce: evita spam de animação
            local now = tick()
            if now - _lastPlayAt < 0.3 then return end
            _lastPlayAt = now
            local char = _LP2.Character
            if not char then return end
            local hum = char:FindFirstChildOfClass("Humanoid")
            if not hum then return end
            -- [FIX] tenta carregar track se não existe ou foi destruído
            local track = loadedTracks[hum]
            if not track or not track.Animation then
                track = loadTrack(hum)
            end
            if track then
                -- para a animação anterior se ainda estiver tocando, reinicia
                pcall(function()
                    if track.IsPlaying then track:Stop(0) end
                    track:Play(0.1, 1, 1)
                end)
            end
        end

        local function hookTool(tool)
            if not tool:IsA("Tool") then return end
            local item = nil
            pcall(function()
                local n = tool.Name:lower()
                if n:find("bat") or n:find("slap") then item = "Bat" end
            end)
            if not item then return end
            local c = tool.Activated:Connect(playAttack)
            table.insert(toolConns, { tool = tool, conn = c })
        end

        local function watchChar(char)
            if not char then return end
            for _, c in ipairs(toolConns) do pcall(function() c.conn:Disconnect() end) end
            table.clear(toolConns)
            for _, child in ipairs(char:GetChildren()) do hookTool(child) end
            char.ChildAdded:Connect(function(child) if attackAnimEnabled then hookTool(child) end end)
            -- Pre-carrega o track no humanoid novo
            task.spawn(function()
                local hum = char:WaitForChild("Humanoid", 5)
                if hum and attackAnimEnabled then loadTrack(hum) end
            end)
        end

        local function startAttackAnim()
            attackAnimEnabled = true
            if charConn then pcall(function() charConn:Disconnect() end) end
            charConn = _LP2.CharacterAdded:Connect(function(char)
                task.wait(0.5); watchChar(char)
            end)
            if _LP2.Character then watchChar(_LP2.Character) end
        end

        local function stopAttackAnim()
            attackAnimEnabled = false
            if charConn then pcall(function() charConn:Disconnect() end); charConn = nil end
            for _, c in ipairs(toolConns) do pcall(function() c.conn:Disconnect() end) end
            table.clear(toolConns)
            for hum, track in pairs(loadedTracks) do
                pcall(function() track:Stop(0) end)
            end
        end

        -- Recarrega o track e os sons quando o skin muda
        local _origSetSkin = _G.AmbitiousSetCustomToolSkin
        _G.AmbitiousSetCustomToolSkin = function(cat, key)
            if _origSetSkin then _origSetSkin(cat, key) end
            if cat == "Bat" and attackAnimEnabled then
                local char = _LP2.Character
                local hum = char and char:FindFirstChildOfClass("Humanoid")
                if hum then loadTrack(hum) end
            end
            -- Atualiza sons ao trocar skin
            if _G.AmbitiousRefreshSoundsForCat then
                pcall(_G.AmbitiousRefreshSoundsForCat, cat)
            end
        end

        _G.AmbitiousAttackAnim = {
            setEnabled = function(on)
                if on then startAttackAnim() else stopAttackAnim() end
            end,
            isEnabled = function() return attackAnimEnabled end,
            setAnimId = function(skin, id)
                ATTACK_ANIMS[skin] = id
            end,
        }
    end
    -- ============================================================
    -- FIM CUSTOM ATTACK ANIMATION
    -- ============================================================
end

-- =============== APLICAR VALORES NAS BOXES APÓS GUI ===============
task.spawn(function()
    task.wait(2)
    if _S.normalBox then _S.normalBox.Text = tostring(NS) end
    if _S.carryBox then _S.carryBox.Text = tostring(CS) end
    if _S.holdJumpForceBox then _S.holdJumpForceBox.Text = tostring(holdJumpForce) end
    if _S.fixedStealPctBox then _S.fixedStealPctBox.Text = tostring(_S.fixedStealStopPercent) end
    if _S.customBatSpeedBox then _S.customBatSpeedBox.Text = tostring(_S.BAT_CONFIG_CUSTOM.speedNormal) end
    if _S.customBatSpeedCloseBox then _S.customBatSpeedCloseBox.Text = tostring(_S.BAT_CONFIG_CUSTOM.speedClose) end
    if _S.customBatCloseRangeBox then _S.customBatCloseRangeBox.Text = tostring(_S.BAT_CONFIG_CUSTOM.closeRange) end
    if _S.customBatAttackDistBox then _S.customBatAttackDistBox.Text = tostring(_S.BAT_CONFIG_CUSTOM.attackDist) end
    if _S.autoMeduseRadiusBox then _S.autoMeduseRadiusBox.Text = tostring(_S.autoMeduseRadius) end
    if _S.autoMeduseCooldownBox then _S.autoMeduseCooldownBox.Text = tostring(_S.autoMeduseCooldown) end
    if _S.bypassAimbotSpeedBox then _S.bypassAimbotSpeedBox.Text = tostring(_S.BYPASS_AIMBOT_SPEED) end
    if _S.buttonsSizeBox then _S.buttonsSizeBox.Text = tostring(_S.buttonsSize) end
    if _S.stopTimeBox then _S.stopTimeBox.Text = tostring(_S.autoGrabStopTime) end
    if _S.stretchRezFactorBox then _S.stretchRezFactorBox.Text = tostring(_S.stretchRezFactor) end
    if _S.setHeliToggleVisual then _S.setHeliToggleVisual(heliEnabled) end
    if _S.setAutoBrainrotVisual then _S.setAutoBrainrotVisual(autoBrainrot) end
    if _S.setIgnoreShiftLockVisual then _S.setIgnoreShiftLockVisual(ignoreShiftLock) end
    if _S.heliLevelBtn then
        _S.heliLevelBtn.Text = "LEVEL: " .. ({"LENTO", "MÉDIO", "RÁPIDO"})[heliLevel] .. " (" .. heliSpeeds[heliLevel] .. ")"
    end
    for i = 1, 3 do
        if _S.heliSpeedBoxes[i] then _S.heliSpeedBoxes[i].Text = tostring(heliSpeeds[i]) end
    end
end)
