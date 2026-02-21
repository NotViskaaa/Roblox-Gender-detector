local function identifyGenderByNames(player)
	local character = player.Character or player.CharacterAdded:Wait()
	local isFemale = false

	task.wait(1.5)

	
	for _, item in pairs(character:GetChildren()) do
		
		if item:IsA("Accessory") or item:IsA("CharacterMesh") then
			local itemName = item.Name:lower()

			
			if itemName:find("girl") or itemName:find("woman") or itemName:find("female") or 
				itemName:find("long") or itemName:find("flower") or itemName:find("ponytail") or
				itemName:find("hair") or itemName:find("dress") or itemName:find("skirt") then

				isFemale = true
				break
			end
		end
	end

	if isFemale then
		print("🌸 Detected " .. player.Name .. ": Female")
	else
		print("🛡️ Detected " .. player.Name .. ": Male/Neutral")
	end
end

game.Players.PlayerAdded:Connect(function(player)
	player.CharacterAdded:Connect(function()
		identifyGenderByNames(player)
	end)
end)
