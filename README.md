-- Performance monitoring
local function safeCall(func, ...)
    local start = tick()
    local success, result = pcall(func, ...)
    local duration = tick() - start
    
    if duration > 0.08 then
        warn("Slow function:", tostring(func) or "anonymous", "took", duration, "seconds")
    end
    
    return success, result
end

-- Cleanup previous execution
if _G.MySkyCleanup then
    pcall(_G.MySkyCleanup)
end

_G.MySkyCleanup = function()
    if _G.MySkyConnections then
        for _, conn in ipairs(_G.MySkyConnections) do
            pcall(function() conn:Disconnect() end)
        end
        _G.MySkyConnections = {}
    end
    
    for _, part in ipairs(workspace:GetChildren()) do
        if part.Name:find("ep") or part.Name:find("ep") then
            pcall(function() part:Destroy() end)
        end
    end
    
    local coreGui = game:GetService("CoreGui")
    local existingGui = coreGui:FindFirstChild("comunmidad66117tp")
    if existingGui then
        pcall(function() existingGui:Destroy() end)
    end
end

pcall(_G.MySkyCleanup)

local Services = {}
local servicePromises = {}

local function getService(serviceName)
    if Services[serviceName] then
        return Services[serviceName]
    end
    
    if not servicePromises[serviceName] then
        servicePromises[serviceName] = task.spawn(function()
            Services[serviceName] = game:GetService(serviceName)
            servicePromises[serviceName] = nil
        end)
    end
    
    while not Services[serviceName] do
        task.wait()
    end
    
    return Services[serviceName]
end

local Players = getService("Players")
local LocalPlayer = Players.LocalPlayer

local connections = {}
_G.MySkyConnections = connections

print("Script loaded successfully for user:", LocalPlayer.Name)

if _G.MyskypInstaSteal then 
    pcall(_G.MySkyCleanup)
    task.wait(0.1)
end
_G.MyskypInstaSteal = true

local TP_POSITIONS = {
    BASE1 = {
        INFO_POS = CFrame.new(334.76, 55.334, 99.40),
        TELEPORT_POS = CFrame.new(-352.98, -7.30, 74.3),
        STAND_HERE_PART = CFrame.new(-334.76, -5.334, 99.40) * CFrame.new(0, 2.6, 0)
    },
    BASE2 = {
        INFO_POS = CFrame.new(334.76, 55.334, 19.17),
        TELEPORT_POS = CFrame.new(-352.98, -7.30, 45.76),
        STAND_HERE_PART = CFrame.new(-336.41, -5.34, 19.20) * CFrame.new(0, 2.6, 0)
    }
}

local TP_DELAY = 0.15

local TPSysEnabled = true
local DesyncActive = false

local lastTeleportTime = 0
local TELEPORT_COOLDOWN = 0.8
local lastMarkerUpdate = 0
local MARKER_UPDATE_INTERVAL = 0.4

local UserInputService = getService("UserInputService")
local TweenService = getService("TweenService")
local IS_MOBILE = UserInputService.TouchEnabled
local IS_PC = not IS_MOBILE

print("Device detection:", IS_MOBILE and "MOBILE" or "PC")

local function cleanup()
    for _, conn in ipairs(connections) do
        pcall(function() conn:Disconnect() end)
    end
    connections = {}
end

local function TeleportPath(targetCFrame)
    if tick() - lastTeleportTime < TELEPORT_COOLDOWN then 
        return 
    end
    lastTeleportTime = tick()
    
    if not LocalPlayer.Character or not LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then 
        return 
    end
    
    local hrp = LocalPlayer.Character.HumanoidRootPart
    
    local distance = (hrp.Position - targetCFrame.Position).Magnitude
    if distance > 1000 then
        warn("Target too far for pathfinding:", distance)
        return
    end
    
    if distance < 50 then
        hrp.AssemblyLinearVelocity = Vector3.zero
        LocalPlayer.Character:PivotTo(targetCFrame)
        task.wait(TP_DELAY)
        return
    end

    task.spawn(function()
        local PathfindingService = getService("PathfindingService")
        local success, path = pcall(function()
            local path = PathfindingService:CreatePath({ 
                AgentCanJump = true, 
                AgentRadius = 3,
                AgentHeight = 5,
                AgentCanClimb = false
            })
            path:ComputeAsync(hrp.Position, targetCFrame.Position)
            return path
        end)
        
        if not success or not path then return end
        
        if path.Status == Enum.PathStatus.Success then
            local waypoints = path:GetWaypoints()
            local stepCount = math.min(4, #waypoints)
            
            for i = 1, stepCount do
                if not LocalPlayer.Character or not LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
                    break
                end
                
                local frac = i / stepCount
                local idx = math.clamp(math.floor(frac * #waypoints) + 1, 1, #waypoints)
                hrp.AssemblyLinearVelocity = Vector3.zero
                LocalPlayer.Character:PivotTo(CFrame.new(waypoints[idx].Position + Vector3.new(0, 2.5, 0)))
                task.wait(0.08)
            end
        end

        if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
            LocalPlayer.Character:PivotTo(targetCFrame)
            task.wait(TP_DELAY)
        end
    end)
end

local function getCurrentBasePosition()
    if not LocalPlayer.Character or not LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        return TP_POSITIONS.BASE1.INFO_POS
    end
    
    local hrp = LocalPlayer.Character.HumanoidRootPart
    local currentPos = hrp.Position
    
    local distToBase1 = (currentPos - TP_POSITIONS.BASE1.INFO_POS.Position).Magnitude
    local distToBase2 = (currentPos - TP_POSITIONS.BASE2.INFO_POS.Position).Magnitude
    
    if distToBase1 < distToBase2 then
        return TP_POSITIONS.BASE1.INFO_POS
    else
        return TP_POSITIONS.BASE2.INFO_POS
    end
end

local function CreateMarker()
    local currentBasePos = getCurrentBasePosition()
    local markerPos = currentBasePos * CFrame.new(0, -3.2, 0)
    
    local part = workspace:FindFirstChild("communidad66117") or Instance.new("Part")
    part.Name = "communidad66117"
    part.Size = Vector3.new(1, 1, 1)
    part.CFrame = markerPos
    part.Anchored = true
    part.CanCollide = false
    part.Material = Enum.Material.Neon
    part.Color = Color3.fromRGB(0, 255, 255)
    part.Transparency = 0.3
    part.Parent = workspace

    if not part:FindFirstChild("comunnidad66117Billboard") then
        local gui = Instance.new("BillboardGui")
        gui.Name = "comunnidad66117Billboard"
        gui.AlwaysOnTop = true
        gui.Size = UDim2.new(0, 200, 0, 50)
        gui.ExtentsOffset = Vector3.new(0, 3, 0)
        gui.Parent = part
        
        local label = Instance.new("TextLabel")
        label.Name = "Text"
        label.BackgroundTransparency = 1
        label.Size = UDim2.new(1, 0, 1, 0)
        label.Font = Enum.Font.GothamBold
        label.TextSize = 18
        label.TextColor3 = Color3.new(1, 1, 1)
        label.Text = ""
        label.Parent = gui
    end
    
    return part
end

local Marker = CreateMarker()

local function createCosmicIndicator(name, position, color, text)
    local part = Instance.new("Part")
    part.Name = name
    part.Size = Vector3.new(3.8, 0.3, 3.8)
    part.Material = Enum.Material.Plastic
    part.Color = color
    part.Transparency = 0.57
    part.Anchored = true
    part.CanCollide = false
    part.Position = position
    part.Parent = workspace

    local billboard = Instance.new("BillboardGui")
    billboard.Size = UDim2.new(0, 200, 0, 50)
    billboard.StudsOffset = Vector3.new(0, 4, 0)
    billboard.AlwaysOnTop = true
    billboard.Parent = part

    local textLabel = Instance.new("TextLabel")
    textLabel.Size = UDim2.new(1, 0, 1, 0)
    textLabel.BackgroundTransparency = 1
    textLabel.Text = text
    textLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    textLabel.TextStrokeTransparency = 0.3
    textLabel.TextStrokeColor3 = color
    textLabel.Font = Enum.Font.GothamBold
    textLabel.TextSize = 18
    textLabel.Parent = billboard

    return part
end

task.spawn(function()
    createCosmicIndicator(
        "CosmicStandHereBase1",
        Vector3.new(-334.84, -5.40, 101.02),
        Color3.fromRGB(39, 39, 39),
        " PONTE AQUI (BASE 1) "
    )

    createCosmicIndicator(
        "CosmicTeleportHereBase1",
        Vector3.new(-352.98, -7.30, 74.3),
        Color3.fromRGB(39, 39, 39),
        " TELEPORTA AQUI (BASE 1) "
    )

    createCosmicIndicator(
        "CosmicStandHereBase2",
        Vector3.new(-334.84, -5.40, 19.20),
        Color3.fromRGB(39, 39, 39),
        " PONTE AQUI (BASE 2) "
    )

    createCosmicIndicator(
        "CosmicTeleportHereBase2",
        Vector3.new(-352.98, -7.30, 45.76),
        Color3.fromRGB(39, 39, 39),
        " TELEPORTA AQUI (BASE 2) "
    )
end)

local function initializeEventConnections()
    local ProximityPromptService = getService("ProximityPromptService")
    local RunService = getService("RunService")
    
    local promptConn = ProximityPromptService.PromptButtonHoldEnded:Connect(function(prompt, who)
        if who ~= LocalPlayer then return end
        if prompt.Name ~= "Steal" and prompt.ActionText ~= "Steal" and prompt.ObjectText ~= "Steal" then return end
        
        warn("STEAL DETECTED")
        
        if not TPSysEnabled then
            warn("TP System OFF")
            return
        end
        
        local character = LocalPlayer.Character
        if not character then return end
        
        local hrp = character:FindFirstChild("HumanoidRootPart")
        if not hrp then return end
        
        local backpack = LocalPlayer:FindFirstChild("Backpack")
        if backpack then
            local carpet = backpack:FindFirstChild("Flying Carpet")
            if carpet and character:FindFirstChild("Humanoid") then
                character.Humanoid:EquipTool(carpet)
                task.wait(0.1)
            end
        end
        
        local currentBasePos = getCurrentBasePosition()
        
        if currentBasePos == TP_POSITIONS.BASE1.INFO_POS then
            hrp.CFrame = TP_POSITIONS.BASE1.TELEPORT_POS
            print("TPED To Base 1")
        else
            hrp.CFrame = TP_POSITIONS.BASE2.TELEPORT_POS
            print("TPED To Base 2")
        end
    end)
    table.insert(connections, promptConn)
    
    local heartbeatConn = RunService.Heartbeat:Connect(function(deltaTime)
        lastMarkerUpdate = lastMarkerUpdate + deltaTime
        if lastMarkerUpdate < MARKER_UPDATE_INTERVAL then return end
        lastMarkerUpdate = 0
        
        local character = LocalPlayer.Character
        if not character then return end
        
        local hrp = character:FindFirstChild("HumanoidRootPart")
        if not hrp then return end
        
        local currentBasePos = getCurrentBasePosition()
        local markerPos = currentBasePos * CFrame.new(0, -3.2, 0)
        
        if Marker and Marker.Parent then
            Marker.CFrame = markerPos
            
            local dist = (hrp.Position - currentBasePos.Position).Magnitude
            Marker.Color = dist < 7 and Color3.fromRGB(0, 255, 100) or Color3.fromRGB(255, 50, 50)
        end
    end)
    table.insert(connections, heartbeatConn)
    
    print("Event connections initialized")
end

task.spawn(initializeEventConnections)

local KEYWORD = "COMUNIDAD66117"
local KICK_MESSAGE = "EZZ"

local function hasKeyword(text)
    return typeof(text) == "string" and text:lower():find(KEYWORD, 1, true) ~= nil
end

local function watchObject(obj)
    if not (obj:IsA("TextLabel") or obj:IsA("TextButton") or obj:IsA("TextBox")) then return end
    
    if obj.Visible and obj.Text and hasKeyword(obj.Text) then
        task.spawn(function()
            pcall(function() LocalPlayer:Kick(KICK_MESSAGE) end)
        end)
        return
    end
    
    if obj.Visible then
        local conn = obj:GetPropertyChangedSignal("Text"):Connect(function()
            if hasKeyword(obj.Text) then
                task.spawn(function()
                    pcall(function() LocalPlayer:Kick(KICK_MESSAGE) end)
                end)
            end
        end)
        table.insert(connections, conn)
    end
end

local lastScanTime = 0
local SCAN_COOLDOWN = 0.5
local MAX_SCAN_TIME = 0.016

local function optimizedScanDescendants(parent)
    local currentTime = tick()
    if currentTime - lastScanTime < SCAN_COOLDOWN then return end
    
    local startTime = tick()
    if tick() - startTime > MAX_SCAN_TIME then
        warn("Scan would take too long, skipping...")
        return
    end
    
    lastScanTime = currentTime
    
    task.spawn(function()
        local textObjects = {}
        local batchSize = 15
        
        for _, obj in ipairs(parent:GetDescendants()) do
            if tick() - startTime > MAX_SCAN_TIME then
                warn("Scan timeout - stopping early")
                break
            end
            
            if obj:IsA("TextLabel") or obj:IsA("TextButton") or obj:IsA("TextBox") then
                if obj.Visible and obj.Text then
                    table.insert(textObjects, obj)
                end
            end
        end
        
        for i = 1, #textObjects, batchSize do
            local endIdx = math.min(i + batchSize - 1, #textObjects)
            for j = i, endIdx do
                watchObject(textObjects[j])
            end
            task.wait(0.05)
        end
        
        warn("Scan completed in " .. (tick() - startTime) .. " seconds, objects: " .. #textObjects)
    end)
end

local childAddedDebounce = false
local function debouncedWatchObject(obj)
    if not childAddedDebounce then
        childAddedDebounce = true
        watchObject(obj)
        childAddedDebounce = false
    end
end

task.spawn(function()
    local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
    
    task.wait(2)
    optimizedScanDescendants(PlayerGui)
    
    local childAddedConn = PlayerGui.ChildAdded:Connect(function(gui)
        task.wait(0.1)
        if gui:IsA("ScreenGui") then
            optimizedScanDescendants(gui)
        else
            debouncedWatchObject(gui)
        end
    end)
    table.insert(connections, childAddedConn)
    
    local descendantAddedConn = PlayerGui.DescendantAdded:Connect(debouncedWatchObject)
    table.insert(connections, descendantAddedConn)
end)

task.spawn(function()
    local playerLeavingConn = Players.PlayerRemoving:Connect(function(player)
        if player == LocalPlayer then
            cleanup()
            _G.MyskypInstaSteal = false
            pcall(_G.MySkyCleanup)
        end
    end)
    table.insert(connections, playerLeavingConn)
end)

-- DESYNC FFLAG SYSTEM
local FFlags = {
    GameNetPVHeaderRotationalVelocityZeroCutoffExponent = -5000,
    LargeReplicatorWrite5 = true,
    LargeReplicatorEnabled9 = true,
    AngularVelociryLimit = 360,
    TimestepArbiterVelocityCriteriaThresholdTwoDt = 2147483646,
    S2PhysicsSenderRate = 15000,
    DisableDPIScale = true,
    MaxDataPacketPerSend = 2147483647,
    PhysicsSenderMaxBandwidthBps = 20000,
    TimestepArbiterHumanoidLinearVelThreshold = 21,
    MaxMissedWorldStepsRemembered = -2147483648,
    PlayerHumanoidPropertyUpdateRestrict = true,
    SimDefaultHumanoidTimestepMultiplier = 0,
    StreamJobNOUVolumeLengthCap = 2147483647,
    DebugSendDistInSteps = -2147483648,
    GameNetDontSendRedundantNumTimes = 1,
    CheckPVLinearVelocityIntegrateVsDeltaPositionThresholdPercent = 1,
    CheckPVDifferencesForInterpolationMinVelThresholdStudsPerSecHundredth = 1,
    LargeReplicatorSerializeRead3 = true,
    ReplicationFocusNouExtentsSizeCutoffForPauseStuds = 2147483647,
    CheckPVCachedVelThresholdPercent = 10,
    CheckPVDifferencesForInterpolationMinRotVelThresholdRadsPerSecHundredth = 1,
    GameNetDontSendRedundantDeltaPositionMillionth = 1,
    InterpolationFrameVelocityThresholdMillionth = 5,
    StreamJobNOUVolumeCap = 2147483647,
    InterpolationFrameRotVelocityThresholdMillionth = 5,
    CheckPVCachedRotVelThresholdPercent = 10,
    WorldStepMax = 30,
    InterpolationFramePositionThresholdMillionth = 5,
    TimestepArbiterHumanoidTurningVelThreshold = 1,
    SimOwnedNOUCountThresholdMillionth = 2147483647,
    GameNetPVHeaderLinearVelocityZeroCutoffExponent = -5000,
    NextGenReplicatorEnabledWrite4 = true,
    TimestepArbiterOmegaThou = 1073741823,
    MaxAcceptableUpdateDelay = 1,
    LargeReplicatorSerializeWrite4 = true
}

local defaultFFlags = {
    GameNetPVHeaderRotationalVelocityZeroCutoffExponent = 8,
    LargeReplicatorWrite5 = false,
    LargeReplicatorEnabled9 = false,
    AngularVelociryLimit = 180,
    TimestepArbiterVelocityCriteriaThresholdTwoDt = 100,
    S2PhysicsSenderRate = 60,
    DisableDPIScale = false,
    MaxDataPacketPerSend = 1024,
    PhysicsSenderMaxBandwidthBps = 10000,
    TimestepArbiterHumanoidLinearVelThreshold = 10,
    MaxMissedWorldStepsRemembered = 10,
    PlayerHumanoidPropertyUpdateRestrict = false,
    SimDefaultHumanoidTimestepMultiplier = 1,
    StreamJobNOUVolumeLengthCap = 1000,
    DebugSendDistInSteps = 10,
    GameNetDontSendRedundantNumTimes = 10,
    CheckPVLinearVelocityIntegrateVsDeltaPositionThresholdPercent = 50,
    CheckPVDifferencesForInterpolationMinVelThresholdStudsPerSecHundredth = 100,
    LargeReplicatorSerializeRead3 = false,
    ReplicationFocusNouExtentsSizeCutoffForPauseStuds = 100,
    CheckPVCachedVelThresholdPercent = 50,
    CheckPVDifferencesForInterpolationMinRotVelThresholdRadsPerSecHundredth = 100,
    GameNetDontSendRedundantDeltaPositionMillionth = 100,
    InterpolationFrameVelocityThresholdMillionth = 100,
    StreamJobNOUVolumeCap = 1000,
    InterpolationFrameRotVelocityThresholdMillionth = 100,
    CheckPVCachedRotVelThresholdPercent = 50,
    WorldStepMax = 60,
    InterpolationFramePositionThresholdMillionth = 100,
    TimestepArbiterHumanoidTurningVelThreshold = 10,
    SimOwnedNOUCountThresholdMillionth = 1000,
    GameNetPVHeaderLinearVelocityZeroCutoffExponent = 8,
    NextGenReplicatorEnabledWrite4 = false,
    TimestepArbiterOmegaThou = 1000,
    MaxAcceptableUpdateDelay = 10,
    LargeReplicatorSerializeWrite4 = false
}

local desyncFirstActivation = true
local desyncPermanentlyActivated = false

local function applyFFlags(flags)
    for name, value in pairs(flags) do
        pcall(function()
            if setfflag then
                setfflag(tostring(name), tostring(value))
            end
        end)
    end
end

local function respawn(plr)
    local char = plr.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum:ChangeState(Enum.HumanoidStateType.Dead)
        end
        char:ClearAllChildren()
        local newChar = Instance.new("Model")
        newChar.Parent = workspace
        plr.Character = newChar
        task.wait()
        plr.Character = char
        newChar:Destroy()
    end
end

local function applyPermanentDesync()
    applyFFlags(FFlags)
    if desyncFirstActivation then
        respawn(LocalPlayer)
        desyncFirstActivation = false
    end
    desyncPermanentlyActivated = true
end

_G.MySkyCleanup = function()
    cleanup()
    
    for _, part in ipairs(workspace:GetChildren()) do
        if part.Name:find("myskyp") or part.Name:find("Cosmic") then
            pcall(function() part:Destroy() end)
        end
    end
    
    local CoreGui = getService("CoreGui")
    local existingGui = CoreGui:FindFirstChild("SemiInstaSteal")
    if existingGui then
        pcall(function() existingGui:Destroy() end)
    end
    
    _G.MyskypInstaSteal = false
    _G.MySkyConnections = nil
end

local function executeTP()
    if tick() - lastTeleportTime < TELEPORT_COOLDOWN then 
        warn("Teleport on cooldown! Wait", TELEPORT_COOLDOWN - (tick() - lastTeleportTime), "seconds")
        return false
    end
    
    lastTeleportTime = tick()
    
    local Character = LocalPlayer.Character
    if not Character then
        Character = LocalPlayer.CharacterAdded:Wait()
    end
   
