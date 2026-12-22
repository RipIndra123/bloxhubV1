--[[
	CLIENT UTILITY MENU  (one LocalScript, 100% client side)

	PLACE IN : StarterPlayer > StarterPlayerScripts   (class: LocalScript)

	YOU MUST CONNECT (search for "INTEGRATION POINTS"):
		attackTarget(target)  -> your existing combat system
		collectLoot(item)     -> your existing loot system

	TAGGING (CollectionService):
		Enemies : Model with a Humanoid, tag "FarmableEnemy"
		          (fallback: Models with a Humanoid inside CONFIG.Farm.FallbackEnemyFolderPath)
		Loot    : BasePart or Model, tag from CONFIG.Loot.Tags ("LootChest", "DevilFruit", ...)
]]

--------------------------------------------------------------------------------
-- CONFIGURATION
--------------------------------------------------------------------------------
local CONFIG = {
	MenuToggleKey = Enum.KeyCode.RightShift,
	GuiName = "ClientUtilityMenu",
	CharacterLoadTimeout = 10, -- seconds to wait for Humanoid / HumanoidRootPart

	WalkSpeed = { Min = 16, Max = 120, Default = 32, Step = 1 },
	JumpPower = { Min = 50, Max = 250, Default = 100, Step = 1 }, -- used when Humanoid.UseJumpPower = true
	JumpHeight = { Min = 7.2, Max = 60, Default = 20, Step = 0.5 }, -- used when Humanoid.UseJumpPower = false

	TweenSpeed = 100, -- studs per second for Auto Farm / Auto Loot movement
	TargetSearchInterval = 0.5, -- seconds between target searches
	Movement = {
		HoldDistance = 3, -- closer than this to the goal: hold position directly (no tween)
		RetargetDistance = 6, -- goal moved farther than this: start a new tween
		MinTweenTime = 0.05,
	},

	Farm = {
		EnemyTag = "FarmableEnemy",
		FallbackEnemyFolderPath = { "Enemies" }, -- Workspace.Enemies (used only when no tagged enemy exists)
		HoverHeight = 12, -- studs above the enemy
		AttackInterval = 0.3, -- seconds between attackTarget() calls
	},

	Loot = {
		Tags = { "LootChest", "DevilFruit" }, -- add more loot tags here
		StopDistance = 4, -- studs from the item when collecting
		HeightOffset = 3, -- studs above the item's position
		CollectInterval = 1.5, -- seconds between collectLoot() calls
		MaxAttempts = 4, -- collectLoot() calls before the item is skipped
		IgnoreSeconds = 30, -- how long a skipped item is ignored
	},

	ESP = {
		ShowName = true,
		ShowHealth = true,
		ShowDistance = true,
		HideSameTeam = true, -- also switchable in the menu
		UpdateInterval = 0.15,
		FillColor = Color3.fromRGB(255, 70, 70),
		FillTransparency = 0.75,
		OutlineColor = Color3.fromRGB(255, 255, 255),
		TextColor = Color3.fromRGB(255, 255, 255),
		HealthBarBackground = Color3.fromRGB(30, 30, 30),
		HealthBarFull = Color3.fromRGB(80, 220, 100),
		HealthBarEmpty = Color3.fromRGB(230, 60, 60),
	},

	-- Property names must be valid Lighting properties.
	FullBright = {
		Brightness = 2.5,
		Ambient = Color3.fromRGB(150, 150, 150),
		OutdoorAmbient = Color3.fromRGB(170, 170, 170),
		ExposureCompensation = 0.3,
		GlobalShadows = false,
	},

	FixLag = {
		FogEnd = 1000000,
		BatchSize = 400, -- instances processed per frame during the initial scan
	},

	Toast = { Seconds = 3, Max = 3 },
}

--------------------------------------------------------------------------------
-- SERVICES AND DUPLICATE GUARD
--------------------------------------------------------------------------------
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local CollectionService = game:GetService("CollectionService")
local Lighting = game:GetService("Lighting")
local Workspace = game:GetService("Workspace")

local localPlayer = Players.LocalPlayer
local playerGui = localPlayer:WaitForChild("PlayerGui")

if playerGui:FindFirstChild(CONFIG.GuiName) then
	warn("[UtilityMenu] A menu is already running. This duplicate script was stopped.")
	return
end

-- Forward declarations (assigned below).
local notify = function(_text, _kind) end
local Features = nil

--------------------------------------------------------------------------------
-- CORE UTILITIES: Maid, Scheduler (single shared Heartbeat), Status
--------------------------------------------------------------------------------
local function createMaid()
	local tasks = {}
	local maid = {}

	function maid.add(item)
		tasks[#tasks + 1] = item
		return item
	end

	function maid.clean()
		for index = #tasks, 1, -1 do
			local item = tasks[index]
			tasks[index] = nil
			local kind = typeof(item)
			if kind == "RBXScriptConnection" then
				item:Disconnect()
			elseif kind == "Instance" then
				item:Destroy()
			elseif kind == "function" then
				item()
			end
		end
	end

	return maid
end

local rootMaid = createMaid()

-- One Heartbeat connection drives every periodic task. A failing task is
-- reported, removed and its feature is switched off (no error spam).
local Scheduler = { tasks = {}, connection = nil, snapshot = {} }

function Scheduler.add(name, interval, callback, featureName)
	Scheduler.tasks[name] = {
		name = name,
		interval = interval,
		elapsed = interval,
		callback = callback,
		featureName = featureName,
	}
	if not Scheduler.connection then
		Scheduler.connection = RunService.Heartbeat:Connect(Scheduler.step)
	end
end

function Scheduler.remove(name)
	Scheduler.tasks[name] = nil
	if next(Scheduler.tasks) == nil and Scheduler.connection then
		Scheduler.connection:Disconnect()
		Scheduler.connection = nil
	end
end

function Scheduler.stopAll()
	Scheduler.tasks = {}
	if Scheduler.connection then
		Scheduler.connection:Disconnect()
		Scheduler.connection = nil
	end
end

function Scheduler.step(dt)
	local snapshot = Scheduler.snapshot
	local count = 0
	for _, entry in pairs(Scheduler.tasks) do
		count = count + 1
		snapshot[count] = entry
	end
	for index = 1, count do
		local entry = snapshot[index]
		snapshot[index] = nil
		if Scheduler.tasks[entry.name] == entry then
			Scheduler.run(entry, dt)
		end
	end
end

function Scheduler.run(entry, dt)
	entry.elapsed = entry.elapsed + dt
	if entry.elapsed < entry.interval then
		return
	end
	entry.elapsed = 0
	local ok, err = pcall(entry.callback, dt)
	if ok then
		return
	end
	warn("[UtilityMenu] Task '" .. entry.name .. "' failed: " .. tostring(err))
	Scheduler.remove(entry.name)
	notify("'" .. entry.name .. "' stopped after an error (see Output)", "error")
	if entry.featureName and Features then
		Features.set(entry.featureName, false)
	end
end

-- Text shown in the status strip of the menu.
local Status = { values = { AutoFarm = "Idle", AutoLoot = "Idle" }, listeners = {} }

function Status.set(name, text)
	if Status.values[name] == text then
		return
	end
	Status.values[name] = text
	for _, listener in ipairs(Status.listeners) do
		listener()
	end
end

function Status.summary()
	return "Farm: " .. Status.values.AutoFarm .. "   |   Loot: " .. Status.values.AutoLoot
end

--------------------------------------------------------------------------------
-- UI HELPERS
--------------------------------------------------------------------------------
local THEME = {
	Background = Color3.fromRGB(22, 24, 32),
	Panel = Color3.fromRGB(32, 35, 46),
	Field = Color3.fromRGB(44, 48, 62),
	Accent = Color3.fromRGB(88, 140, 255),
	AccentDim = Color3.fromRGB(58, 90, 170),
	On = Color3.fromRGB(70, 190, 120),
	Off = Color3.fromRGB(70, 74, 90),
	Text = Color3.fromRGB(235, 238, 245),
	SubText = Color3.fromRGB(150, 156, 175),
}

local layoutCounters = setmetatable({}, { __mode = "k" })

-- Creates an instance, applies properties, assigns LayoutOrder automatically
-- when the parent has a UIListLayout, then parents it.
local function create(className, properties, parent)
	local instance = Instance.new(className)
	for key, value in pairs(properties) do
		instance[key] = value
	end
	if parent then
		if instance:IsA("GuiObject") and properties.LayoutOrder == nil and parent:FindFirstChildOfClass("UIListLayout") then
			layoutCounters[parent] = (layoutCounters[parent] or 0) + 1
			instance.LayoutOrder = layoutCounters[parent]
		end
		instance.Parent = parent
	end
	return instance
end

local function createText(className, properties, parent)
	local merged = {
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		Font = Enum.Font.Gotham,
		TextSize = 13,
		TextColor3 = THEME.Text,
	}
	for key, value in pairs(properties) do
		merged[key] = value
	end
	return create(className, merged, parent)
end

local function addCorner(instance, radius)
	return create("UICorner", { CornerRadius = UDim.new(0, radius) }, instance)
end

local function isPointerPress(input)
	return input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch
end

-- Drag tracking shared by the window title bar and sliders (mouse + touch).
local activeDrags = {}

local function trackDrag(startInput, onMove, scrollOwner)
	local scroller = scrollOwner and scrollOwner:FindFirstAncestorOfClass("ScrollingFrame")
	if scroller then
		scroller.ScrollingEnabled = false
	end
	local moveConnection, endConnection

	local function finish()
		if not moveConnection then
			return
		end
		moveConnection:Disconnect()
		endConnection:Disconnect()
		moveConnection = nil
		endConnection = nil
		activeDrags[finish] = nil
		if scroller then
			scroller.ScrollingEnabled = true
		end
	end

	moveConnection = UserInputService.InputChanged:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement or input == startInput then
			onMove(input.Position)
		end
	end)
	endConnection = UserInputService.InputEnded:Connect(function(input)
		local mouseReleased = startInput.UserInputType == Enum.UserInputType.MouseButton1
			and input.UserInputType == Enum.UserInputType.MouseButton1
		if input == startInput or mouseReleased then
			finish()
		end
	end)
	activeDrags[finish] = true
end

local function cancelDrags()
	local pending = {}
	for finish in pairs(activeDrags) do
		pending[#pending + 1] = finish
	end
	for _, finish in ipairs(pending) do
		finish()
	end
end

--------------------------------------------------------------------------------
-- ROOT GUI + TOAST NOTIFICATIONS
--------------------------------------------------------------------------------
local screenGui = create("ScreenGui", {
	Name = CONFIG.GuiName,
	ResetOnSpawn = false,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	DisplayOrder = 50,
}, playerGui)

local function getViewport()
	local size = screenGui.AbsoluteSize
	if size.X < 100 or size.Y < 100 then
		local camera = Workspace.CurrentCamera
		return camera and camera.ViewportSize or Vector2.new(800, 600)
	end
	return size
end

local Toasts = { active = {}, container = nil }
local TOAST_COLORS = {
	success = Color3.fromRGB(52, 168, 98),
	error = Color3.fromRGB(214, 69, 69),
	warning = Color3.fromRGB(224, 160, 48),
	info = Color3.fromRGB(70, 120, 220),
}

function Toasts.init()
	Toasts.container = create("Frame", {
		Name = "Toasts",
		AnchorPoint = Vector2.new(0.5, 0),
		Position = UDim2.new(0.5, 0, 0, 8),
		Size = UDim2.fromOffset(280, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 1,
		ZIndex = 10,
	}, screenGui)
	create("UIListLayout", {
		Padding = UDim.new(0, 4),
		SortOrder = Enum.SortOrder.LayoutOrder,
		HorizontalAlignment = Enum.HorizontalAlignment.Center,
	}, Toasts.container)
end

function Toasts.show(text, kind)
	local color = TOAST_COLORS[kind or "info"] or TOAST_COLORS.info
	local label = createText("TextLabel", {
		Size = UDim2.new(1, 0, 0, 24),
		AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 0.1,
		BackgroundColor3 = THEME.Panel,
		TextWrapped = true,
		Text = text,
	}, Toasts.container)
	addCorner(label, 6)
	create("UIStroke", { Color = color, Thickness = 1.5 }, label)
	create("UIPadding", { PaddingLeft = UDim.new(0, 8), PaddingRight = UDim.new(0, 8) }, label)

	Toasts.active[#Toasts.active + 1] = { frame = label, expires = os.clock() + CONFIG.Toast.Seconds }
	while #Toasts.active > CONFIG.Toast.Max do
		local oldest = table.remove(Toasts.active, 1)
		oldest.frame:Destroy()
	end
	Scheduler.add("Toasts", 0.25, Toasts.prune)
end

function Toasts.prune()
	local now = os.clock()
	local kept = {}
	for _, toast in ipairs(Toasts.active) do
		if toast.expires <= now then
			toast.frame:Destroy()
		else
			kept[#kept + 1] = toast
		end
	end
	Toasts.active = kept
	if #kept == 0 then
		Scheduler.remove("Toasts")
	end
end

Toasts.init()
notify = function(text, kind)
	Toasts.show(text, kind)
end

--------------------------------------------------------------------------------
-- FEATURE MANAGER (shared state: start / stop / conflicts / cleanup)
--------------------------------------------------------------------------------
Features = { registry = {}, order = {}, listeners = {} }

function Features.register(name, label, module, conflicts)
	Features.registry[name] = { name = name, label = label, module = module, conflicts = conflicts or {}, enabled = false }
	table.insert(Features.order, name)
end

function Features.isEnabled(name)
	return Features.registry[name].enabled
end

function Features.onChanged(callback)
	table.insert(Features.listeners, callback)
end

function Features.fire(name)
	local enabled = Features.registry[name].enabled
	for _, listener in ipairs(Features.listeners) do
		listener(name, enabled)
	end
end

function Features.set(name, wantEnabled)
	local feature = Features.registry[name]
	if feature.enabled == wantEnabled then
		Features.fire(name)
		return true
	end
	if wantEnabled then
		return Features.enable(feature)
	end
	Features.disable(feature, true)
	return true
end

function Features.enable(feature)
	for _, otherName in ipairs(feature.conflicts) do
		local other = Features.registry[otherName]
		if other.enabled then
			Features.disable(other, false)
			notify(other.label .. " disabled (conflicts with " .. feature.label .. ")", "info")
		end
	end
	local ok, started, message = pcall(feature.module.start)
	if not ok then
		warn("[UtilityMenu] " .. feature.label .. " failed to start: " .. tostring(started))
		Features.disable(feature, false)
		notify(feature.label .. " failed to start (see Output)", "error")
		return false
	end
	if not started then
		notify(message or (feature.label .. " could not start"), "error")
		Features.fire(feature.name)
		return false
	end
	feature.enabled = true
	notify(feature.label .. " enabled", "success")
	Features.fire(feature.name)
	return true
end

function Features.disable(feature, announce)
	feature.enabled = false
	local ok, err = pcall(feature.module.stop)
	if not ok then
		warn("[UtilityMenu] " .. feature.label .. " failed to stop cleanly: " .. tostring(err))
		notify(feature.label .. " reported an error while stopping", "error")
	end
	if announce then
		notify(feature.label .. " disabled", "info")
	end
	Features.fire(feature.name)
end

function Features.stopAll()
	for _, name in ipairs(Features.order) do
		local feature = Features.registry[name]
		if feature.enabled then
			Features.disable(feature, false)
		end
	end
end

--------------------------------------------------------------------------------
-- CHARACTER TRACKER (respawn safe)
--------------------------------------------------------------------------------
local Character = {
	model = nil,
	humanoid = nil,
	rootPart = nil,
	readyListeners = {},
	goneListeners = {},
	loadThread = nil,
	maid = createMaid(),
}

function Character.onReady(callback)
	table.insert(Character.readyListeners, callback)
end

function Character.onGone(callback)
	table.insert(Character.goneListeners, callback)
end

local function fireListeners(listeners, ...)
	for _, listener in ipairs(listeners) do
		local ok, err = pcall(listener, ...)
		if not ok then
			warn("[UtilityMenu] Character listener failed: " .. tostring(err))
		end
	end
end

function Character.cancelLoad()
	local thread = Character.loadThread
	Character.loadThread = nil
	if thread and coroutine.status(thread) == "suspended" then
		task.cancel(thread)
	end
end

function Character.load(model)
	local humanoid = model:WaitForChild("Humanoid", CONFIG.CharacterLoadTimeout)
	local rootPart = model:WaitForChild("HumanoidRootPart", CONFIG.CharacterLoadTimeout)
	if not humanoid or not rootPart then
		warn("[UtilityMenu] Your character did not finish loading in time.")
		return
	end
	Character.model, Character.humanoid, Character.rootPart = model, humanoid, rootPart
	fireListeners(Character.readyListeners, model, humanoid, rootPart)
end

function Character.handleAdded(model)
	Character.handleRemoving()
	Character.loadThread = task.spawn(Character.load, model)
end

function Character.handleRemoving()
	Character.cancelLoad()
	if Character.model then
		Character.model, Character.humanoid, Character.rootPart = nil, nil, nil
		fireListeners(Character.goneListeners)
	end
end

function Character.getLiveRoot()
	local humanoid, rootPart = Character.humanoid, Character.rootPart
	if humanoid and rootPart and humanoid.Health > 0 and rootPart.Parent then
		return rootPart
	end
	return nil
end

function Character.start()
	Character.maid.add(localPlayer.CharacterAdded:Connect(Character.handleAdded))
	Character.maid.add(localPlayer.CharacterRemoving:Connect(Character.handleRemoving))
	if localPlayer.Character then
		Character.handleAdded(localPlayer.Character)
	end
end

function Character.destroy()
	Character.cancelLoad()
	Character.maid.clean()
end

--------------------------------------------------------------------------------
-- NOCLIP (shared request set: owners "User", "AutoFarm", "AutoLoot")
--------------------------------------------------------------------------------
local Noclip = {
	requests = {},
	count = 0,
	active = false,
	parts = {},
	originals = {},
	stepConnection = nil,
	partMaid = nil,
}

function Noclip.request(owner)
	if Noclip.requests[owner] then
		return
	end
	Noclip.requests[owner] = true
	Noclip.count = Noclip.count + 1
	if Noclip.count == 1 then
		Noclip.activate()
	end
end

function Noclip.release(owner)
	if not Noclip.requests[owner] then
		return
	end
	Noclip.requests[owner] = nil
	Noclip.count = Noclip.count - 1
	if Noclip.count == 0 then
		Noclip.deactivate()
	end
end

function Noclip.releaseAll()
	local owners = {}
	for owner in pairs(Noclip.requests) do
		owners[#owners + 1] = owner
	end
	for _, owner in ipairs(owners) do
		Noclip.release(owner)
	end
end

function Noclip.activate()
	Noclip.active = true
	-- Stepped runs before physics, which is when the Humanoid resets collisions.
	Noclip.stepConnection = RunService.Stepped:Connect(Noclip.step)
	if Character.model then
		Noclip.bindCharacter(Character.model)
	end
end

function Noclip.deactivate()
	Noclip.active = false
	if Noclip.stepConnection then
		Noclip.stepConnection:Disconnect()
		Noclip.stepConnection = nil
	end
	Noclip.unbindCharacter(true)
end

function Noclip.bindCharacter(model)
	Noclip.unbindCharacter(false)
	local partMaid = createMaid()
	Noclip.partMaid = partMaid
	for _, descendant in ipairs(model:GetDescendants()) do
		Noclip.trackPart(descendant)
	end
	partMaid.add(model.DescendantAdded:Connect(Noclip.trackPart))
	partMaid.add(model.DescendantRemoving:Connect(Noclip.untrackPart))
end

function Noclip.unbindCharacter(restore)
	if Noclip.partMaid then
		Noclip.partMaid.clean()
		Noclip.partMaid = nil
	end
	if restore then
		for part, original in pairs(Noclip.originals) do
			if part.Parent then
				part.CanCollide = original
			end
		end
	end
	Noclip.parts = {}
	Noclip.originals = {}
end

function Noclip.trackPart(instance)
	if instance:IsA("BasePart") then
		Noclip.parts[instance] = true
	end
end

function Noclip.untrackPart(instance)
	Noclip.parts[instance] = nil
	Noclip.originals[instance] = nil
end

function Noclip.step()
	for part in pairs(Noclip.parts) do
		if Noclip.originals[part] == nil then
			Noclip.originals[part] = part.CanCollide
		end
		if part.CanCollide then
			part.CanCollide = false
		end
	end
end

Character.onReady(function(model)
	if Noclip.active then
		Noclip.bindCharacter(model)
	end
end)
Character.onGone(function()
	Noclip.unbindCharacter(false)
end)

-----------------------------------------
