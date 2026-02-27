-- =====================================
-- SHIELD PLAYER + DUMMY (BODY + FOOT)
-- 1.5x WIDTH | TEGAK | TIDAK IKUT ANIMASI
-- FINAL VERSION: SOLID + ANTI-MENTAL
-- =====================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local localPlayer = Players.LocalPlayer
local shields = {}

-- ===== SETTINGS BODY =====
local BODY_WIDTH_MULTIPLIER = 1.5
local BODY_HEIGHT_MULTIPLIER = 3
local BODY_DEPTH = 2
local BODY_TRANSPARENCY = 1
local BODY_COLOR = Color3.fromRGB(255, 0, 0)

-- ===== SETTINGS FOOT =====
local FOOT_WIDTH = 10
local FOOT_DEPTH = 10
local FOOT_HEIGHT = 1
local FOOT_OFFSET = 2
local FOOT_TRANSPARENCY = 1
local FOOT_COLOR = Color3.fromRGB(255, 0, 0)

-- ===== CUSTOM PHYSICS =====
local physProps = PhysicalProperties.new(
    0.05, -- density rendah
    0,    -- friction rendah
    0,    -- elasticity 0 → anti mental
    0, 0
)

local function createShield(character)
	if shields[character] then return end
	local root = character:WaitForChild("HumanoidRootPart", 5)
	if not root then return end

	-- ===== BODY SHIELD =====
	local body = Instance.new("Part")
	body.Size = Vector3.new(root.Size.X * BODY_WIDTH_MULTIPLIER, root.Size.Y * BODY_HEIGHT_MULTIPLIER, BODY_DEPTH)
	body.Anchored = true
	body.CanCollide = true
	body.CustomPhysicalProperties = physProps
	body.Transparency = BODY_TRANSPARENCY
	body.Color = BODY_COLOR
	body.Name = "BODY_SHIELD"
	body.Parent = workspace

	-- ===== FOOT SHIELD =====
	local foot = Instance.new("Part")
	foot.Size = Vector3.new(FOOT_WIDTH, FOOT_HEIGHT, FOOT_DEPTH)
	foot.Anchored = true
	foot.CanCollide = true
	foot.CustomPhysicalProperties = physProps
	foot.Transparency = FOOT_TRANSPARENCY
	foot.Color = FOOT_COLOR
	foot.Name = "FOOT_SHIELD"
	foot.Parent = workspace

	shields[character] = {body = body, foot = foot}

	RunService.RenderStepped:Connect(function()
		if character and character.Parent and root.Parent then
			-- BODY: tegak, lock horizontal
			local pos = root.Position
			local lookVector = root.CFrame.LookVector
			local flatLook = Vector3.new(lookVector.X, 0, lookVector.Z).Unit
			body.CFrame = CFrame.lookAt(pos, pos + flatLook)

			-- FOOT: pas di bawah kaki + offset turun
			local footPos = root.Position - Vector3.new(0, root.Size.Y/2 + FOOT_HEIGHT/2 + FOOT_OFFSET, 0)
			foot.CFrame = CFrame.new(footPos)
		else
			if body then body:Destroy() end
			if foot then foot:Destroy() end
			shields[character] = nil
		end
	end)
end

-- ===== SCAN PLAYER =====
for _, player in pairs(Players:GetPlayers()) do
	if player ~= localPlayer then
		if player.Character then
			createShield(player.Character)
		end
		player.CharacterAdded:Connect(createShield)
	end
end

Players.PlayerAdded:Connect(function(player)
	if player ~= localPlayer then
		player.CharacterAdded:Connect(createShield)
	end
end)

-- ===== SCAN DUMMY =====
local function scanModel(model)
	if model:IsA("Model") and model:FindFirstChildOfClass("Humanoid") then
		if Players:GetPlayerFromCharacter(model) == localPlayer then return end
		createShield(model)
	end
end

for _, obj in pairs(workspace:GetDescendants()) do
	scanModel(obj)
end

workspace.DescendantAdded:Connect(function(obj)
	if obj:IsA("Humanoid") then
		task.wait(0.2)
		scanModel(obj.Parent)
	end
end)
